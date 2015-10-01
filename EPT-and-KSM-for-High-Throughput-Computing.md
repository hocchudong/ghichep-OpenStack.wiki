Bản dịch bài: "EPT and KSM for High Throughput Computing"

Link gốc ( Source) : http://greenstack.die.upm.es/2015/08/02/ept-and-ksm-for-high-throughput-computing/
- - - 
# EPT and KSM for High Throughput Computing

Là một phần của các phân tích của khối lượng công việc chuyên sâu tính toán của CERN trong một cơ sở hạ tầng ảo hóa, chúng tôi đã kiểm tra các thiết lập khác nhau của KVM để điều chỉnh hiệu suất.

##EPT

EPT là một công nghệ Intel cung cấp hỗ trợ phần cứng cho ảo hóa và là một trong những lựa chọn như là một phần của các trình điều khiển KVM Intel trong Linux. Điều này được bật theo mặc định, nhưng có thể được kiểm soát bằng cách sử dụng các tùy chọn trên các trình điều khiển KVM. Các driver sau đó có thể được nạp lại miễn là tiến trình qemu-KVM không chạy.
```sh
# cat /etc/modprobe.d/kvm_intel.conf
options kvm_intel ept=0
# modprobe -r kvm_intel
# modprobe kvm_intel
```

Trong các nghiên cứu trước đây, EPT đã có tác động tiêu cực đối với High Enegy Physics application. Với những thay đổi trong kiến trúc vi xử lý, kết quả như sau:

<img src=http://i.imgur.com/uY9rktO.png height="80%" border="1">
Cải thiện hiểu suất 6% với EPT tắt. Điều này có vẻ ngạc nhiên vì chức  năng được dùng để cải thiện hiệu suất ảo hơn là tắt nó đi.

Các cấu hình CERN sử dụng hypervisor chạy CentOS 7 và VM chạy Scientific Linux CERN 6. Với cấu hình này, EPT có thể được tắt mà không có vấn đề nhưng một thử nghiệm gần đây với CentOS 7 VM đã chỉ ra rằng chức năng này có một vấn đề mà đã được báo cáo. Chỉ có một CPU được công nhận và phần còn lại được báo cáo là không phản hồi.
KSM

Kernel same-page merging là công nghệ tìm những page nhớ có cùng nội dung trong hệ thống Linux và sát nhập chúng thành một bản copy duy nhất và lưu vào bộ nhớ.  Bản copy được khởi tạo là trong suốt với các tiến trình của hệ điều hành.

Trong ảo hóa, điều này có thế đem lại lợi ích với nhiều máy ảo chạy cùng hệ điều hành. Tuy nhiên cái giá phải trả cho việc quét các page nhớ là tốn tài nguyên hệ thống làm ứng dụng chậm đi.
Chúng tôi đo 4 VM, mỗi VM 8 cores, chạy cùng một hệ điều hành. Kết quả là chi phí xung quanh 1%

<img src=http://i.imgur.com/4bKbtMu.png height="80%" border="1">

Khi tắt KSM, ksmtuned daemon sẽ được stop

Ksmd kernel thread có vẻ vẫn được chạy nhưng sẽ ko sử dụng tài nguyên CPU.  Tắt KSM đồng nghĩa với việc không hợp nhất các trang nhớ là nguyên nhân tăng bộ nhớ sử dụng.




