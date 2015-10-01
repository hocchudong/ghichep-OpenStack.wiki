Bản dịch bài: "CPU Model Selection for High Throughput Computing"

Link gốc ( Source) : http://greenstack.die.upm.es/2015/08/02/cpu-model-selection-for-high-throughput-computing/
- - - 
#CPU Model Selection for High Throughput Computing

Là một phần của công việc để điều chỉnh cấu hình của CERN đám mây,  chúng tôi đã khám phá các tùy chọn khác nhau để điều chỉnh tính toán khối lượng công việc chuyên sâu.

Một tùy chọn trong cấu hình Nova cho phép mô hình của CPU có thể hiển thị trong VM để được cấu hình giữa các lựa chọn thay thế khác nhau.

Các lựa chọn là như sau:

- Host passthrough cung cấp một cái nhìn chính xác của các bộ vi xử lý nằm phía dưới.
- Mô hình host cung cấp khung nhìn của mô hình xử lý mà gần với bộ xử lý cơ bản. Ví dụ như một loạt các tần số khác nhau trong các dòng bộ xử lý giống nhau
- Tùy chỉnh cho phép các quản trị viên để cung cấp một khung nhìn lựa chọn chính xác các bộ vi xử lý
- Không cung cấp cho các cấu hình mặc định hypervisor

Có một số yếu tố để xem xét cho lựa chọn này

- Migration giữa các hypervisors phải được thực hiện với bộ xử lý tương tự. Vì vậy, nếu host passthrough được cấu hình và VM migrated sang một một thế hệ máy chủ mỏi với một bộ xử lý khác nhau, hoạt động này sẽ thất bại
- Hiệu suất sẽ thay đổi theo host passthrough, các ứng dụng có thể sử dụng đầy đủ tính năng thiết lập của bộ xử lý.  

Tác động chính xác về hiệu năng sẽ khác nhau tùy theo ứng dụng. High Energy Physics sử dụng benchmark HEPSec06.  Chúng tôi quan sát xung quanh việc giảm 4% hiệu suất của CPU với ứng dụng sử dụng ràng buộc sử dụng mô hình máy chủ. Di chuyển về mặc định mới một chi phí là 5%

<img src=http://i.imgur.com/188HnOh.png width="80%" height="80%" border="1">

Với những khác biệt đáng kể, các đám mây CERN được cấu hình như vậy mà

- hypervisor chạy tính toán khối lượng công việc chuyên sâu được cấu hình cho hiệu suất tối đa (passthrough). Những khối lượng công việc nói chung là dễ dàng để tái tạo như vậy không có nhu cầu cho việc di chuyển giữa các hypervisor (chẳng hạn như bảo hành thay thế) nhưng thay vì các trường hợp mới có thể được tạo ra trên các phần cứng mới và các trường cũ đã bị xóa
- hypervisors chạy dịch vụ được cấu hình với host model để họ có thể được di chuyển giữa các thế hệ thiết bị và giữa các hypervisor nếu cần thiết như một sự can thiệp

Trong tương lai, chúng ta sẽ quan tâm đến việc thiết lập này là một lựa chọn cho việc tạo máy ảo như dữ liệu meta vào lệnh boot nova hoặc một tài sản cụ thể về một hình ảnh để người dùng cuối có thể chọn tùy chọn thích hợp cho khối lượng công việc của họ.

##host-passthrough
```sh
# cat /proc/cpuinfo
processor       : 0
vendor_id       : GenuineIntel
cpu family      : 6
model           : 62
model name      : Intel(R) Xeon(R) CPU E5-2650 v2 @ 2.60GHz
stepping        : 4
microcode       : 1
cpu MHz         : 2593.748
cache size      : 4096 KB
physical id     : 0
siblings        : 1
core id         : 0
cpu cores       : 1
apicid          : 0
initial apicid  : 0
fpu             : yes
fpu_exception   : yes
cpuid level     : 13
wp              : yes
flags           : fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush mmx fxsr sse sse2 ss syscall nx pdpe1gb rdtscp lm constant_tsc arch_perfmon rep_good unfair_spinlock pni pclmulqdq ssse3 cx16 pcid sse4_1 sse4_2 x2apic popcnt tsc_deadline_timer aes xsave avx f16c rdrand hypervisor lahf_lm xsaveopt fsgsbase smep erms
bogomips        : 5187.49
clflush size    : 64
cache_alignment : 64
address sizes   : 46 bits physical, 48 bits virtual
power management:

```

###host-model
``sh
cat /proc/cpuinfo
processor       : 0
vendor_id       : GenuineIntel
cpu family      : 6
model           : 42
model name      : Intel Xeon E312xx (Sandy Bridge)
stepping        : 1
microcode       : 1
cpu MHz         : 2593.748
cache size      : 4096 KB
physical id     : 0
siblings        : 1
core id         : 0
cpu cores       : 1
apicid          : 0
initial apicid  : 0
fpu             : yes
fpu_exception   : yes
cpuid level     : 13
wp              : yes
flags           : fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush mmx fxsr sse sse2 ss syscall nx pdpe1gb rdtscp lm constant_tsc rep_good unfair_spinlock pni pclmulqdq ssse3 cx16 pcid sse4_1 sse4_2 x2apic popcnt tsc_deadline_timer aes xsave avx f16c rdrand hypervisor lahf_lm xsaveopt fsgsbase smep erms
bogomips        : 5187.49
clflush size    : 64
cache_alignment : 64
address sizes   : 46 bits physical, 48 bits virtual
power management:
```
#none
```sh
processor       : 0
vendor_id       : GenuineIntel
cpu family      : 6
model           : 13
model name      : QEMU Virtual CPU version 1.5.3
stepping        : 3
microcode       : 1
cpu MHz         : 2593.748
cache size      : 4096 KB
physical id     : 0
siblings        : 1
core id         : 0
cpu cores       : 1
apicid          : 0
initial apicid  : 0
fpu             : yes
fpu_exception   : yes
cpuid level     : 4
wp              : yes
flags           : fpu de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pse36 clflush mmx fxsr sse sse2 syscall nx lm rep_good unfair_spinlock pni cx16 hypervisor lahf_lm
bogomips        : 5187.49
clflush size    : 64
cache_alignment : 64
address sizes   : 46 bits physical, 48 bits virtual
power management:
Previous blogs in this series are
```
