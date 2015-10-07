Bản dịch bài: "53 things that are new in OpenStack Liberty"

Link gốc: https://www.mirantis.com/blog/53-things-new-openstack-liberty/
- - - 

Phiên bản thứ 12 của OpenStack, Liberty, sẽ ra mắt ngày 15/10, chúng ta có thể chờ đợi điều gì sau 6 tháng phát triển?

##Nova: NFV và triển khai phạm vi lớn
1. NFV: NFV nói riêng hay Neuton nói chung sẽ làm việc nhiều hơn với Nova.
2. Cells management: Cells cho phép triển khai các đám mây OpenStack lớn bằng cách nhóm các tài nguyên dùng chung lại để quản lý dễ dàng hơn. Quản trị viên có thể chia tách các tài nguyên đang sử dụng vào các cells và hệ thống biết sẽ phải tìm chúng ở đâu.

##Neutron: Quản lý tốt hơn thông qua tính năng 'Security' và 'Bandwidth', dễ dàng chuyển sang IPv6
3. IPv6: Neutron đã hỗ trợ IPv6, cho phép cấp phát tự động CIDR, giúp cấu hình mạng dễ dàng hơn.
4. Quality of Service: Quản trị viên có thể điều khiển băng thông bằng cách đặt quota không chỉ cho các projects, mà còn cho các máy ảo.
5. Security: Quản trị viên có thể điều khiển đối tượng được quyền truy cập vào một mạng chỉ định băng cách sử dụng Role based Access Controll (RBAC)
6. LBaaS: LBaaS dựa triên nền tảng Operator-grade Load Balancer (Octavia) và không còn trong giai đoạn thử nghiệm nữa.
7: IPAM: Cho phép các hệ thống quản lý IP của bên thứ ba.

##Cinder: Quản lý tốt hơn thông qua việc cung cấp thêm thông tin về năng lực khả dụng
8. Quota: hỗ trợ tăng cường quota trong các project dạng cây.
9. Caching: các images được sử dụng nhiều sẽ được cache, giúp tăng hiệu năng khi mà không phải liên tục chuyển các image lớn về và cho phép tạo máy ảo nhanh hơn từ volume nhanh hơn trên các image này.
10. Dễ sử dụng: Cinder client có thể request các tính năng mà backend hỗ trợ, người dùng sẽ không thể yêu cầu các tính năng không được hỗ trợ.

##Glance: Bảo mật tốt hơn thông qua Image Signing và xác thực
11. Image Verification: Glance cho phép người dùng 'kí' vào một image với private key của họ, việc này sẽ đảm bảo việc xác thực image không chèn thêm các mã độc.
12. S3 proxy: Glance có thể được sử dụng đa truy cập từ nhiều nơi với S3 bac   kend thông qua HTTP proxy.

##Swift: Tăng cường hiệu năng và khả năng vận hành
13. Hiệu năng: Hiệu năng tốt hơn khi có các ổ đĩa chậm, loại bỏ các điểm trễ và giới hạn việc di chuyển dữ liệu trong lúc quản lý các Cluster.
14. Vận hành Ring: Người vận hành có thể dùng công cụ phân tích ring (ring-builder-analyzer) để kiểm tra việc vận hành ring nhanh chóng 
15. Bulk upload: người dùng có thể đặt metadata cho từng object.
16: Erasure Coding: người dùng có thể 

##Keystone: Quản lý Hybrid cloud dễ  dàng hơn
17. Hybrid Cloud: Liên kết nhiều đám mây sẽ đòi hỏi khả năng của dịch vụ xác thực (IDP) cao hơn. Liberty cho phép điểu khiển WebSSO cho các backend IDP riêng biệt.
18. Nhiều hybrid cloud hơn: Phân biệt các ngươi dùng từ nhiều đám mây khác nhau nhưng có chung username.

##Horizon: Dễ dàng khởi tạo máy ảo hơn
19. Khởi tạo máy ảo: Liberty có một dialog khởi tạo máy ảo (có thể tăt và bật qua các thông sô cấu hình)
20. Quản lý mạng: Dễ dàng biết được các sự kiện đang diễn ra trên topo mạng mới.
21. Hybrid cloud management: điều khiển WebSSO của IDP qua Horizon.

##Heat: Hội tụ
22. Hội tụ: Heat đang chuyển sang một mo hình mới mà các nhà phát triển hy vọng sẽ mang lại một trải nghiệm tốt hơn cho người dùng. Liberty có sẵn một lượng các kiến trúc 'hội tụ', làm cơ sở cho các  workflow.
23. Tài nguyên mới: Heat có thể điều khiển các dịch vụ và endpoint của Keystone, cũng như Barbican và Designate.

##Magnum: các hình thức hõ trợ mới, và HA
24. Mesos support: Magnum đã hỗ trợ Mesos 
25. HA: hỗ trợ Multi-master Kubernetes bay, tức là có thể triển khai HA bằng cách dùng Magnum và cấu hình giá trị của master node lớn hơn 1.
26. Khả năng mở rộng: Kubernetes tích hợp với Neutron load balancers.

##Kolla: Containers và triển khai dễ dàng
27. Lựa chọn: Các image docker đã lên đến gần 90 container cho OpenStack từ CentOS, Fedora, Oracle Linux, Red hat Enterprise Linux, và Ubuntu container base images dùng RDO, RHOS hoặc Source.
28. Triển khai: sử dụng Ansible đê triển khai các container này trên bare metal với HA đầy đủ bao gồm 3 node controller hoặc nhiều hơn, lên đến 100 compute nodes, 10 node storage, và 1 node network.
29. Dịch vụ: Sử dụng Docker + Ansible  để triển khai các dịch vụ sau: HAProxy, Keepalived, MariaDB + Galera, RabbitMQ, memcached, Keystone, Glance, Nova, Neutron (LinuxBridge hoặc OVS), Heat, Cinder (Ceph only) và Swift.
30. Cấu hình: người vận hành có thể ghi đề bất cử thông số cấu hình OpenStack nào thông qua công cụ triển khai.

##Murano: Kiểm soát tốt hơn khi tạo và triển khai ứng dụng trên đám mây OpenStack.
31. Developer control: Murano cho phép ứng dụng chia thành các phiên bản, do đó ứng dụng có thể update.
32. User control: Người dùng có thể chọn mạng sử dụng cho môi trường và ứng dụng được triển khai
33. Resource control: môi trường có thể được loại bỏ nếu cần thiết.
34. Infrastructure control: Murano dùng Glance Artifact Repository làm backend.
35. Orchestration control: có thể triển khai Heat template và file

##Ceilometer: kiểm soát cluster tốt hơn thông qua alarm trigger thời gian thực và phương thức tạo alarm dễ dàng hơn
36. Giám sát thời gian thực: có thể trigger một alarrm dựa trên các sự kiện theo thời gian thực.
37. Hiệu năng: tăng cường nova polling thông qua việc cache metadata của tài nguyên, và thực hiện không đồng bộ các thông số mới trong Gnocchi.
38. Dễ sử dụng: Hầu hết các thông số đo có thể được tạo với yaml file.
39. Tích hợp với các hệ thống khác: Ceilometer có thể gửi các metric tới Gnocchi 

##Trove: Tăng cường hỗ trợ các tính năng mới cho MariaDB, MongoDB và Redis
40. MariaDB: hỗ trợ cho MariaDB, chứ không phải MySQL driver.
41. Clustering: cluster tốt hơn thông qua việc tích hợp  Percona
42. Redis: hoàn thiện hỗ trợ Redis backup và nhân bản.

##Sahara: dễ sử dụng hơn
43. Độ linh hoạt: dùng lại tài nguyên dữ liệu bằng cách đưa các thông số khác nhau vào URL nguồn của dữ liệu.
44. Tính hiệu quả: Chia sẻ nguồn dữ liệu giữa các tenant khác nhau nên không cần thiết phải nhân bản các khối dữ liệu lớn.
45. Hỗ trợ tăng cường: hỗ trợ cho MapR 5.0.0, cũng như dùng Manila làm nguồn dữ liệu
46: Tiện lợi: Tạo nhiều cluster đồng thời.

##Zaqar: Tăng cướng tính linh hoạt, bảo mật và hiệu năng
47. Độ linh hoạt: Zaqar hỗ trợ URL kí trước, do đó có thể cho phép mọt user không xác thực truy cập vào một hàng đợi nhất định mà không cần phải cấp quyền vào toàn bộ hệ thống.
48. Bảo mật: API được bảo vệ bởi Role Based Access Control, cho phép quyết định chính xác ai được phép truy cập vào đâu.
49. Tiện lợi: Zaqar hỗ trợ vận chuyển trên Websocket, cho phép giao tiếp hai chiều qua một kênh đơn.

##Barbican: kiểm soát tốt hơn tính bảo mật và quota
50. Bảo mật: Bạn có thể quay vòng Master key dùng để mã hóa khóa mức project, do đó bạn có thể dùng một Master Key mới để thay thể một key cũ.
51. Quản trị: nếu bạn muốn kiểm soát tốt hơn số lượng secret key mà project, hoặc thậm chí một user cụ thể, có thể upload, Barbican sẽ giới hạn quota
52. Tiện lợi: Quản trị project có thể tạo CA cho từng project, và sau đó người dùng có thể tạo các chứng thực tự kí x.509 từ các CA của project của họ.

##Congress: 
53. Độ linh hoạt: cung cấp nhiều hơn các hàm gọi API cho người dùng can thiệp

