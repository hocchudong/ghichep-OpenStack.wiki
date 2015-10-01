Bản dịch bài: "Huge Page support in OpenStack Compute"

Link gốc ( Source) : http://redhatstackblog.redhat.com/tag/huge-pages/
- - - 
# Huge Page support in OpenStack Compute

Bộ nhớ được tách ra thành một loạt các khu vực tiếp giáp gọi là pages. Thay vì truy cập vào từng byte trong bộ nhớ thì sẽ hiệu quả hơn khi truy cập vào từng trang nhớ. Mỗi trang sẽ gồm nhiều byte, số byte thể hiện kích thước của page. Để sử dụng được tài nguyên thì hệ điều hành phải dịch từ địa chỉ ảo sang địa chỉ vật lý mà xác định định trang nhớ yêu cầu.

Để tăng hiệu năng cho việc chuyển đổi, hệ điều hành sẽ truy cập đến Translation Lookaside Buffers (TLB), nơi mà chứa có giới hạn ánh xạ giữa địa chỉ ảo với địa chỉ vật lý của trang mà được truy cập nhiều nhất. Khi ánh xạ không được tìm thấy trong TLB (gọi là TLB miss) bộ nhớ phải quét tất cả bảng trang để tìm ra ánh xạ của địa chỉ yêu cầu. Điều này dẫn đến sự cần thiết của việc tối ưu TLB để đảm bảo quá trình truy cập bộ nhớ của tiến trình được đáp ứng, giảm trường hơn TLB miss.

What are Huge Pages?
Kích thước trang hệ thống 64 bít là 4k được coi là tối ưu đối với nhiều ứng dụng chung. Khi kích thước là 4K cho trang nhớ, số lượng trang lớn là điều dễ hiểu. Số lượng file lớn đồng nghĩ với số lượng lưu trữ ánh xạ địa chỉ trên TLB lớn, và TLB không đủ bộ nhớ để lưu hết các ánh xạ dẫn đến khả năng tiềm tàng TLB misses, và làm giảm hiệu năng chung.

Ngược lại với những trang kích thước lớn cũng làm tăng khả năng lãng phí bộ nhớ khi cấp phát bộ nhớ trong trang và không phải tất cả các trang thực sự được yêu cầu. Kết quả là việc lựa chọn một kích thước trang sao cho việc truy cập nhanh hơn bằng cách sử dụng các trang lớn hơn và đảm bảo sử dụng tối đa bộ nhớ bằng sử dụng các trang nhớ nhỏ. 
Mặc định kích thước trang nhớ là 4KB mà Red Hat Enterprise Linux 7 cung cấp, Transparent Huge Pages (THP) và HugeTLB. Transparent Huge Pages được kích hoạt mặc định sẽ cung cấp 2Mb. Transparent Huge Pages kích thước lớn hơn 2 Mb, ví dụ như 1Gb

Bạn cần đặt trước số trang, kích thước trang trước khi bạn cần chúng. HugeTLB hỗ trợ cả 2MB và 1GB kích thước trang nhớ. Để bộ nhớ cấp phát sử dụng HugeTLB khi khởi động cần phải chỉnh sửa trong file /sys

Chỉnh huge  page sẵn dùng là là một vấn đề cần phải xem xét. Đặc biệt là với trang 1Gb. Khi phân bổ trang nhớ lớn mới, nhân hệ điều hành đã xác định ra khối bộ nhớ liền kề đang không sử dụng để cấp phát cho huge page này. Khi hệ thống đã chạy, hiện tượng phân mảnh dẫn đến việc cấp phát sẽ khó khăn hơn.

##How do I back guest memory with Huge Pages?

Bây giờ chúng ta sẽ có một vài Huge pages là sẵn dùng trong máy compute, những gì chúng ta cần phải làm là gắn huge pages với máy ảo Qemu. OpenStack Compute trong Red Hat Enterprise Linux OpenStack Platform 6 &7, cho phép bạn máy ảo sử dụng huge pages thông qua flavor

Xác định thông qua key hw:mem_page_size, key sẽ kích hoạt sử dụng Huge pages cho VM và chỉ ra kích thước trang nhớ sử dụng. Thành phần nova-scheduler sẽ tính toán số lượng và kích thước trang nhớ còn sẵn dùng trên các máy compute để khởi tạo VM và sẽ thông báo lỗi khi không tìm thấy host phù hợp. Các giá trị hỗ trợ là  large, small, any, 2048 kB và 1048567 kB. Large và small là giá trị đại diện cho kích thước lơn và nhỏ được hỗ trợ bởi hệ thống. ở hệ thống x86_64 thì đó là 2Mb cho large và 4Kb cho small, Khởi tạo máy ảo sử dụng flavor thì kích thước page sẽ được sử dụng

Ví dụ ta khởi tạo một flavor với 2M huge pages.
```sh
$nova flavor-key m1.small.performance set hw:mem_page_size=2048
Update flavor m1.small.performance với huge page size cộng với CPU pinning (hw:cpu_policy) và host aggregate (aggregate_instance_extra_specs:pinned) 
"aggregate_instance_extra_specs:pinned": "true"
"hw:cpu_policy": "dedicated"
"hw:mem_page_size": "2048"
```

Khởi tạo máy ảo với flavor vừa tạo:
```sh
$ nova boot --image rhel-guest-image-7.1-20150224 \
               --flavor m1.small.performance numa-lp-test
```

Nova scheduler sẽ xác định host đủ số lượng huge pages để đặt VM lên.  Tác vụ được thực hiện bởi bộ lọc NUMA TopologyFilter. Nếu như scheduler không tìm thấy host và NUMA node với đủ số lượng trang yêu cầu thì sẽ thông báo lỗi NoVailidHost. Trong trường hợp này bạn phải chuẩn bị host đủ số trang lớn như yêu cầu và kết quả là boot VM thành công

Kiểm tra được tình trạng sử dụng của Hugepages trong /proc/meminfo:
```sh
# grep "Huge" /proc/meminfo
AnonHugePages:    669696 kB
HugePages_Total:    2048
HugePages_Free:     1024
HugePages_Rsvd:        0
HugePages_Surp:        0
Hugepagesize:       2048 kB
```
Như chúng ta thấy có 2048 Huge pages free. Có 1024 trong số đó là sẵn dùng. Bởi vì flavor có 2048 Mb Ram, kích thước mỗi Huge pages là 2Mb nên sẽ có 1024 Hugepages  được sử dụng

Chúng ta có thể dùng câu lệnh virsh để kiểm tra file XML của máy VM để chắc chắn rằng Huge pages đã được sử dụng. Chú ý rằng NUMAToplologyFilter sẽ kiểm tra tất cả các máy compte xem có đủ tài nguyên hay không, nếu như không đủ tài nguyên cung cấp cho máy ảo thì quá trình lên lịch sẽ thất bại.

Đầu tiên kiểm tra các instance chạy trên hypervisor
```sh
 # virsh list
    Id Name                        State
   ----------------------------------------------------
    1  instance-00000001           running
```
 
Sau đó chúng ta hiển thị Libvirt XML file:
```sh
$ virsh dumpxml instance-00000001
   ...
   <memoryBacking>
     <hugepages>
       <page size=’2048’ unit=’KiB’ nodeset=’0’/>
     </hugepages>
   </memorybacking>
   …
   <cputune>
     <vcpupin vcpu='0' cpuset='2'/>
     <vcpupin vcpu='1' cpuset='3'/>
     <emulatorpin cpuset='2-3'/>
   </cputune>
   <numatune>
     <memory mode='strict' nodeset='1'/>
     <memnode cellid='0' mode='strict' nodeset='1'/>
   </numatune>
```sh
Thẻ <memoryBacking> cho thấy kích thước của một page. Máy ảo cấp phát trên CPU core 2 <vcpupin vcpu=’0′ cpuset=’2’/> và <vcpupin vcpu=’1′ cpuset=’3’/>

