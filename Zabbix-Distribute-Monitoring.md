Bản dịch bài: "Zabbix Distribute Monitoring"

Link gốc: https://karel.louwagie.net/projects/zabbix/
- - - 
Zabbix là một giải pháp mã nguồn mở có sẵn dùng để giám sát hiệu năng cho những môi trường từ lớn đến nhỏ mà luôn yêu cầu tính sẵn sàng.Tôi sử dụng nó bởi vì nó có cấu trúc phân tán, đơn giản và linh hoạt.

Cấu trúc phân tán
<ul>
Các doanh nghiệp thường có một số lượng lớn những thiêt bị mà đôi khi được đặt tại những địa điểm địa lý riêng biệt nhau. Tình huống của tôi thì cũng tương tự như vậy: Tôi có các máy tính được đặt trên nhiều mạng khác nhau. Đó là một trong những tình huống mà có thể được giải quyết khi sử dụng Zabbix distributed topology ( trong trường hợp này đó là Zabbix-proxy ).
</ul>
<ul>
Zabbix-proxy là một server để xử lý các kiểm tra trên thiết bị ở một mạng internal và gửi lại thông tin đó lại tới Zabbix-server trung tâm. Cấu hình cần thiết là Zabbix-server trung tâm phải thường xuyên lấy các check đó.
<img src="http://i.imgur.com/C8vsQID.png">
</ul>
<ul>
Trong tình huống của toi thì homeserver là thiết bị giám sát Zabbix-proxy trong mạng riêng. Bởi vì môi trường mã nguồn mở của Zabbix thì hoàn toàn có thể compile được Zabbix-proxy từ mã nguồn và nó có thể chạy một số thiết bị như là Raspberry-PI hoặc BeagleBone
</ul>
<ul>
Zabbix-server dưới đây có 3 thành phần chính: database, Zabbix-server process và frontend
</ul>
<ul>
<li>Database( MySQL, PostgreSQL hoặc Oracle ) chứa tất cả cấu hình và dữ liệu giám sát</li>
<li>Zabbix-server process xử lý checks, listens với data tư active agents hoặc proxies và lưu trữ trên database. Nó sau đó sẽ xử lý những dữ liệu đã được thu thập và gửi cảnh báo theo những rule được đặt.</li>
<li>Frontend là nơi xem những cấu hình được quản lý và những dữ liệu thu thập được. Zabbix có một vài cách để combine data vào trong những graph, screen và diagram</li>
</ul>
Tính đơn giản
<ul>
Cấu hinh của Zabbix được tập trung trên web-frontend và nó thường dựa vào cấu trúc phân cấp của nó. Zabbix thường có 1 một số tính năng tốt có thể tiết kiệm được nhiều thời gian. Ví dụ như: nested templating, macro's ( biến tùy chỉnh cho một host/template), host và low-level discovery( tự động dò tìm và add item/hosts), và nhiều hơn nữa. Tất cả những điều đó giúp Zabbix là một giải pháp dễ dàng để cấu hình và duy trì, trong kh vẫn dữ được tính linh hoạt.
</ul>
Tính linh hoạt
<ul>
Zabbix không chỉ hỗ trợ agent-checks, snmp, snmp-trap, jmx và ipmi mà bạn còn có thẻ viết riêng code để check và cảnh báo tất cả những gì mà bạn quan tâm. Phương thức Zabbix xử lý thông tin và đưa ra quyết định cao cấp hơn nhờ được viết bằng những rule riêng. Cách này khiến tất cả các thiết bị có thể được giám sát và bạn có thể nhận được cảnh báo với những gì mà bạn thấy có lợi.
</ul>
Kết luận
<ul>
<li>Zabbix là giải pháp quản lý mạng phân tán dễ dàng và linh hoạt. </li>
<li>Nó phù hợp với những môi trường từ nhỏ đến lớn bởi cấu trúc phân tán của nó.</li>
<li>Nó có thể compile để chạy trên một miề rộng những OS và kiến trúc bởi nó sử dụng mã nguồn mở.</li>
<li>Sự linh hoạt của nó cho phépbạn giám sát và cảnh nó chính xác những gì bạn muốn</li>
</ul>
