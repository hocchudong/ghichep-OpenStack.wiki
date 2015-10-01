Bản dịch bài: "OpenStack CPU topology for High Throughput Computing"

Link gốc ( Source) : http://www.sebastien-han.fr/blog/2014/06/02/start-considering-ceph-as-a-backend-for-openstack-cinder-replace-lvm/
- - - 
# OpenStack CPU topology for High Throughput Computing

Chúng tôi đang bắt đầu xem xét các tính năng mới nhất của OpenStack Juno và Kilo như là một phần của CERN OpenStack cloud để tối ưu hóa một số ứng dụng tính toán khác nhau.

Chúng tôi sẽ phá vỡ các mẹo và kỹ thuật trong một loạt các blog nhỏ.  Tương ứng với mỗi blog cũng sẽ có một bộ tài liệu tương ứng để đảm bảo việc cung cấp đủ tài liệu.

Trong thế hệ CPU mới, một máy chủ bao gồm nhiều cấp độ xử lý

- Socket nơi mỗi con chip được được chèn vào.
- Core nơi mỗi bộ xử lý chứa nhiều tiến trình mà có thể chạy song xong nhiều tiến trình
- Thread ( được thiết lập khi  kích hoạt SMT) có thể cho phép nhiều luồng xử lý được hoạt động trên cùng một core

Phần cứng điển hình được sử dụng bởi CERN là một hệ thống 2 socket. Điều này cung cấp hiệu suất tối ưu cho các ứng dụng thông lượng cao. Mục đích không phải là xử lý một sự kiện duy nhất càng nhanh càng tốt mà là để xử lý số lượng tối đa của các sự kiện trong một khoảng thời gian nhất định (trong tổng số ngan sách tính toán có sẵn). Khi giả của bộ vi xử lý khác nhau tùy theo hiệu suất, các hệ thống được lựa chọn không phri là nhanh nhất có thể mà cho hiệu hiệu suất tốt nhất.

Một ví dụ điển hình của phương pháp này là sử dụng SMT dẫn đến gia tăng 20% trong tổng số throughput mặc rù mỗi mội thread độc lập chạy chạm hơn. Như vậy, cấu hình tiêu biểu là
```sh
 lscpu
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
CPU MHz:               2999.953
BogoMIPS:              5192.93
Virtualization:        VT-x
L1d cache:             32K
L1i cache:             32K
L2 cache:              256K
L3 cache:              20480K
NUMA node0 CPU(s):     0-7,16-23
NUMA node1 CPU(s):     8-15,24-31
```
Mặc định trong OpenStack, các CPU ảo trong VM được phân bố như một bộ vi xử lý độc lập. Điều này có nghĩa rằng đối với 32vCPU VM, nó sẽ xuất hiện như 32 socket

- 1 core trên socket
- 1 thread trên mỗi socket

Là một phần của các cuộc khảo sát liên tục, chúng tôi tự hỏi về tác dụng của việc ràng buộc CPU lên các ứng dụng.

Với OpenStack Juno, có một cơ chế để vượt qua các cấu trúc liên kết mong muốn. Điều này có thể thực hiện thông qua flavors hoặc tính chất của image. 

Những cái tên hơi khác nhau giữa 2 trường hợp. Với flavor bắt đầu bằng hw: và với image properties bắt đầu bằng hw_

. Cấu hình flavor được thiết lập với quản trị viên cloud, image properties được thiết lập bởi các thành viên trong project. Quản trị viên hạ tầng cloud có thể thiết lập giá trị cực đại (tức là hw_max_cpu_cores) để các thành viên trong project không thế thiết lập vượt quá giá trị tối đa này
```sh
$ openstack image set –property hw_cpu_cores=8 –property hw_cpu_threads=2 –property hw_cpu_sockets=2 0215d732-7da9-444e-a7b5-798d38c769b5
```
Khi VM được booted cấu hình sẽ được thiết lập cho máy ảo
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
NUMA node(s):          1
Vendor ID:             GenuineIntel
CPU family:            6
Model:                 62
Stepping:              4
CPU MHz:               2593.748
BogoMIPS:              5187.49
Hypervisor vendor:     KVM
Virtualization type:   full
L1d cache:             32K
L1i cache:             32K
L2 cache:              4096K
NUMA node0 CPU(s):     0-31
```
Trong khi điều này mang lại khả năng để xây dựng những kiến trúc thú vị, nhưng lợi ích về hiệu xuất là không rõ rangfl Các tiêu chuẩn của High Energy Physics benchmark cho thấy không có sự thay đổi nào đáng kể. Cho rằng không có ánh xạ trực tiếp giữa core của VM và core vật lý, điều này có thể bởi bì core không được gắn vào socket/cores/threads tương ứng.
