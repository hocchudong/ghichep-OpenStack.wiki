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
