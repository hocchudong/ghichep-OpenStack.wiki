Bản dịch bài: "The OpenStack Big Tent"

Link gốc: http://greenstack.die.upm.es/2015/08/12/the-openstack-big-tent/
- - - 
#Mái nhà lớn OpenStack

Tác giả : rbowen

Nguồn : Planet OpenStack

Tuần tới tôi sẽ diễn thuyết tại hội nghị LinuxCon về mái nhà lớn OpenStack. Nội dung sơ lược sẽ như sau.

##Mái nhà lớn OpenStack
<ul>
OpenStack rất lớn và phức tạp. Nó bao hàm rất nhiều những thành phần tương tác khác nhau. Điều này đôi khi có thể gây khó khăn khi phải tìm hiểu xem những thành phần ấy có chức năng gì, điều kiện để chúng hoạt động là gì, chúng đã được tối ưu chưa, làm cách nào để những mảnh ghép ấy tạo nên một hệ thống hoàn chỉnh. 
</ul>
##Vấn đề
<ul>
Trong một nỗ lực để giảm thiểu sự rắc rối này, hội đồng kỹ thuật của OpenStack đã định nghĩa những thành phần nào của bản ra mắt tích hợp và những thành phần nào thì không phải, để bạn-những người sử dụng nắm rõ được dữ liệu đầu vào, đầu ra. Một trong những tác dụng phụ không mong muốn của biện pháp này là những dự án mới sẽ bị đối xử không công bằng, dẫn tới việc họ sẽ khó tiếp cận nguồn tài nguyên, các nhà phát triển cũng như có một vị trí ngang hàng trong những nghị nhà phát triển.
</ul>
<ul>
Với chiều hướng phát triển hiện tại của OpenStack, vấn đề này ngày càng trở nên nghiêm trọng.
</ul>
<ul>
Với bản Liberty, hội đồng kỹ thuật đã có một cái nhìn khác về việc điều gì đã khiến một dự án trở thành một phần của OpenStack, điều gì làm cho việc phát triển dự án tốt hơn, cũng như cho người dùng.
</ul>
##Bạn có đang làm OpenStack không?
<ul>
Câu hỏi đã luôn đặt ra với những dự á muốn trở thành một phần của OpenStack, thứ này có phải là OpenStack không? Để trả lời câu hỏi này, một số những tiêu chí đã được áp dụng, bao gồm khả năng vận hành tương tác với những phần đã có, độ chín, độ phân hóa ( ví dụ, dự án này phải có được phát triển hoàn toàn bởi một công ty hay được phát triển bởi sự tham gia của nhiều công ty ) , và một số tiêu chí khác. Quá trình này là sự ấp ủ, 1 một dự án kh đã trải qua giai đoạn này, nó sẽ trở thành một phần của ấn bản tích hợp
</ul>
<ul>
Với việc OepnStack ngày càng phát triển, những câu hỏi ngày càng trở nên khó trả lời hơn, càng ngày càng có nhiều dự án bị bỏ ngoài "mái nhà lớn" OpenStack, gây mất mát cho tất cả mọi người, và cho việc tạo nhiều ra nhiều hơn những nhầm lẫn cho những người đang cố sử dụng OpenStack.
</ul>
<ul>
Trong những tháng gần đây,  Hội đồng kỹ thuật đã quyết định thay đổi câu hỏi đặt ra. Thay vì hỏi rằng " Thứ này có phải là OpenStack không>", câu hỏi sẽ là: " Bạn có đang làm OpenStack không?"
Điều này thay đổi cách nhiều của chúng ta trong việc quyết định một số phương diện.
</ul>
##OpenStack chính là mọi người !
<ul>
Dẫn lời Thierry Carrez Sean Dague đã nói trong bài phát biểu ở hội nghị, OpenStack là tập hợp của đội ngũ những người làm việc vì sự phát triển của tổng thể dự án. Hướng đến mục tiêu ấy, chúng tôi chào đón mọi người cùng ngồi vào bàn làm việc, nếu như họ là OpenStack.
</ul>
<ul>Vậy … Chúng ta sẽ xác định như thế nào?
1 thứ là OpenStack khi đáp ứng tiêu chí:
<ul> 1)	Nằm trong mục tiêu chung của OpenStack: tạo nên 1 nền tảng mã nguồn mở điện toán đám mây phổ biến đáp ứng nhu cầu của public cloud cũng như private cloud bất kể quy mô, bằng việc triển khai đơn giản, tính tùy biến lớn.</ul>
<ul>2)	Theo tôn chỉ của OpenStack: Mã nguồn mở, Cộng đồng mở, Phát triển mở, Thiết kế mở.</ul>
<ul>3)	Phấn đấu đạt được sự tương thích với các phần đã có trong OpenStack.</ul>
<ul>4)	Nằm dưới sự kiểm soát của hội đồng kĩ thuật.</ul>
</ul>
##Tag
<ul>
Có thể điều này giải quyết được 1 vấn đề, nhưng nó lại tạo ra 1 vấn đề khác. Với tư cách là một người sử dụng OpenStack, tôi thực sự vẫn cần được biết những gì được đưa vào và những gì được tạo ra.
</ul>
<ul>Sẽ không bao giờ còn xuất hiện 1 ấn bản duy nhất có thể định nghĩa đc OpenStack, làm sao tôi biết được tôi cần những phần nào, những phần nào là không quan trọng.
</ul>
<ul>Để góp phần giải quyết vấn đề này, một hệ thống gắn mác được định nghĩa bởi cộng đồng sẽ được áp dụng trong nhiều phần của OpenStack, bắt đầu với tag “tc-approved-release” sẽ ban đầu định nghĩa những gì phản ánh ấn bản tích hợp. Những tag này sẽ giúp cho dự án phát triển. Những nhà đóng gói như CentOS Cloud Sig, có thể sử dụng những tag này để xác định những gì đã được bao gồm trong gói.
</ul>
##Ai là người tham gia
<ul>
Như kết quả của những thay đổi trên, chúng tôi ngay lập tức đã có một số dự án nằm trong OpenStack, mà trước đó đang còn được xem xét. 
<ul>•	MagnetoDB – KV Store
</ul>
<ul>•	Murano – App catalog
</ul>
<ul>•	Mistral – Workflow
</ul>
<ul>•	Magnum – Containers
</ul>
<ul>•	Congress – Enforcement
</ul>
<ul>•	Congress – Enforcement
</ul>
</ul>
##Bước tiếp theo?
<ul>Mọi người sẽ tiếp tục hi vọng vào 1 ấn bản, và chính điều này làm cho việc tiếp tục “tiến về phía trước” trở nên hơi mập mờ. Cứ mỗi 6 tháng sẽ có 1 ấn bản bao gồm những thứ được gắn mác “tc-approved-release”. Nó sẽ được quyết định dự án có thể tham gia, hoặc không tham gia tùy theo ý thích. Họ có thể ra mắt ấn bản theo lịch của họ, như đã bàn năm trước.
</ul>
<ul>
Vẫn còn một số chi tiết cần được làm rõ, tuy nhiên xét về lợi ích tổng thể của cộng đồng thì có vẻ rất lớn, bằng việc chúng ta đưa vào nhiều ý tưởng, nhiều những người có đam mê vào “mái nhà lớn”. 
</ul>