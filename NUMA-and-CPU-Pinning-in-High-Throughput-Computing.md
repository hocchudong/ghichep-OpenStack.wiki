Bản dịch bài: "NUMA and CPU Pinning in High Throughput Computing"

Link gốc ( Source) : http://greenstack.die.upm.es/2015/08/03/numa-and-cpu-pinning-in-high-throughput-computing/

# NUMA and CPU Pinning in High Throughput Computing

CERN’s OpenStack cloud chạy trên phiên bản Juno trên hệ điều hành CenOS 7

Các tính năng được mô tả trong blog này được có thể sử dụng ở bản Juno, một số cải tiến hơn được sử dụng ở bản Kilo.

Từ khi phiên bản Juno được cài đặt trên CERN, chúng tôi đã cấu hình KVM độc lập để kiểm tra các tính năng mới nhất, đặc biệt quanh NUMA và CPU pinning.

Tính năng Numa đã xuất hiện trong nhiều bộ xử lý gần đây có nghĩa là truy cập bộ nhớ sẽ không còn đồng nhất. Thay vì là một vùng bộ nhớ lớn được truy cập bởi các bộ vi xử lý, hiệu năng truy cập bộ nhớ sẽ khác nhau và tùy theo tính chất điạ phương của bộ nhớ với bộ xử lý

<img src=http://i.imgur.com/Za0NFUo.png height="80%" border="1">
Một trường hợp điển hình trên đây là nơi VM1 đang chạy trên CPU1 và cần truy cập vào các trang nhớ được phân bổ. Điều quan trọng là bộ nhớ được phân bổ bởi hypervisor để có thể giúp truy cập nhanh nhất cho các VM. Vì vậy, VM kernel cần được nhận thức được kiến trúc bộ nhớ phía dưới của hypervisor

Cấu hình NUMA có thể kiểm tra sử dụng lscpu. Dưới đây là 2 NUMA node trên CERN’s (2 process với 8 physical core và SMT enable)
```sh
# lscpu
Architecture:          x86_64
CPU op-mode(s):        32-bit, 64-bit
Byte Order:            Little Endian
CPU(s):                32
On-line CPU(s) list:   0-31
Thread(s) per core:    2
Core(s) per socket:    8
Socket(s):             2
NUMA node(s):          2
Vendor ID:             GenuineIntel
CPU family:            6
Model:                 62
Model name:            Intel(R) Xeon(R) CPU E5-2650 v2 @ 2.60GHz
Stepping:              4
CPU MHz:               2257.632
BogoMIPS:              5206.18
Virtualization:        VT-x
L1d cache:             32K
L1i cache:             32K
L2 cache:              256K
L3 cache:              20480K
NUMA node0 CPU(s):     0-7,16-23
NUMA node1 CPU(s):     8-15,24-31
```
Core 0-7 và 16-23 được gắn vào node NUMA đầu tiên, và còn lại được gắn vào node thứ 2.

##Phương pháp tiếp cận đầu tiên – numad

Máy ảo trên CERN cloud được phân phối có nhiều kích thước khác nhau. Với mỗi kích thước của VM, NUMA có một ảnh hưởng tương ứng khác nhau

<img src=http://i.imgur.com/HBzFEO2.png width="80%" height="80%" border="1">

Linux cung cấp numad daemon giúp cho việc cân bằng tải tự động, di chuyển bộ nhớ đến bộ xử lý nơi các tiến trình được chạy. 

Trong trường hợp 8 core VMs, numad trên hypervisor cung cấp hiệu suất tăng lên 1.6%. Tuy nhiên với số lượng lớn máy ảo thì hiệu năng tăng lên là khá đáng kể. Hiệu suất được tăng nhiều hơn đối với các máy ảo chạy 4x8 core và 1x32 core.

<img src=http://i.imgur.com/6Ls9P7d.png width="80%" height="80%" border="1">

##Phương pháp tiếp cận thứ hai– phơi bày NUMA cho máy ảo VM

Thực hiện bằng điều chỉnh KVM thích hợp. Với OpenStack Kilo, sử dụng NUMA bằng các thêm extra specs vào flavor và tính chất của image. Trong khi đó, ta cấu hình file XML cho libvirt như sau:
```sh
<cpu mode=’host-passthrough’>
<numa>
<cell id=’0′ cpus=’0-7′ memory=’16777216’/>
<cell id=’1′ cpus=’16-23′ memory=’16777216’/>
<cell id=’2′ cpus=’8-15′ memory=’16777216’/>
<cell id=’3′ cpus=’24-31′ memory=’16777216’/>
</numa>
</cpu>
```
Kiến trúc NUMA VM:
```sh
# lscpu
Architecture: x86_64
CPU op-mode(s): 32-bit, 64-bit
Byte Order: Little Endian
CPU(s): 32
On-line CPU(s) list: 0-31
Thread(s) per core: 2
Core(s) per socket: 8
Socket(s): 2
NUMA node(s): 4
Vendor ID: GenuineIntel
CPU family: 6
Model: 62
Model name: Intel(R) Xeon(R) CPU E5-2650 v2 @ 2.60GHz
Stepping: 4
CPU MHz: 2593.750
BogoMIPS: 5187.50
Hypervisor vendor: KVM
Virtualization type: full
L1d cache: 32K
L1i cache: 32K
L2 cache: 4096K
NUMA node0 CPU(s): 0-7
NUMA node1 CPU(s): 8-15
NUMA node2 CPU(s): 16-23
NUMA node3 CPU(s): 24-31
```
Với cách tiếp cận này và tắt numad trên hypervisor, hiệu suất của các máy ảo cải thiện bằng 9%.

Phương pháp tiếp cận thứ 3 – Pinning CPUs

Từ góc nhìn của hypervisor, các máy ảo xuất hiện như một xử lý đơn cần được xắp xếp trên các CPU có sẵn. Trong kiến trúc NUMA, bộ nhớ truy cập từ bộ xử lý có tính chất địa phương, hypervisor sẽ lên lịch truy cập bộ nhớ cho các process khác nhau. Trong trường hợp CPU  bị ràng buộc trong nhiều trường hợp sẽ rất hữu ích
Với Kilo, kỹ thuật sẽ pin một lõi ảo với một lõi vật lý. File XML:
```sh
<cputune>
<vcpupin vcpu=”0″ cpuset=”0″/>
<vcpupin vcpu=”1″ cpuset=”1″/>
<vcpupin vcpu=”2″ cpuset=”2″/>
<vcpupin vcpu=”3″ cpuset=”3″/>
<vcpupin vcpu=”4″ cpuset=”4″/>
<vcpupin vcpu=”5″ cpuset=”5″/>
```

Điều này có nghĩa là virtual core 1 luôn chạy trên physical core 1.
Với lượng VM lớn có thể cải thiện 3% hiệu năng.

Tóm tắt
Sử dụng NUMA node và CPU pinning có thể giảm chi phí với số lượng VM lớn từ 12,9% đến 3.5%. Khi tính năng được hỗ trợ ở bản Kilo, ta có thể triển khai bằng cách thiết lập các flavor với spu spinning và NUMA cho các loại phần cứng khác nhau để các máy ảo chạy ở một chi phí thấp hơn nhiều.


