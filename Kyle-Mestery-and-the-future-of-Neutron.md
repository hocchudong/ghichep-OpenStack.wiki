- Bản dịch bài " kyle-mestery-and-the-future-of-neutron "
- Link gốc : https://www.rdoproject.org/forum/discussion/1035/kyle-mestery-and-the-future-of-neutron

====

 Tại LinuxCon 2 tuần trước tôi đã có cơ hội đc trò chuyện trao đổi cùng Kyle về tương lai của Neutron. Kyle rất hào hứng khi trao đổi về đề tài này, anh ấy thực sự rất đam mê dự án này.

 R: Đây là Rich Bowen. Anh ấy đến từ cộng đồng OpenStack tại RedHat. Đây là 1 sự tiếp nối trong series của tôi…. Tôi đang trao đổi với hang loạt những leader về mặt kĩ thuật của nhiều dự án tại OpenStack về những gì có thể xảy ra trong tương lai. Chúng tôi có để ý rằng …. từ khi tôi tham gia vào OpenStack tôi nhận ra rằng mảng networking luôn luôn là nơi xảy ra nhiều rắc rối nhất. Tôi rất vui mừng khi đc tiếp xúc với Kyle Mestery, Một Leader mảng kĩ thuật tại Neutron. Xin trân thành cảm ơn anh đã dành thời gian cho cuộc trao đổi này.

K: Tất nhiên rồi, Rich. Cảm ơn anh rất nhiều. Tôi thực sự cảm thấy rất phấn khởi khi được nói chuyện về dự án này, bởi lẽ networking hiển nhiên rất quan trọng. Network là điều không thể thiếu cho mỗi compute node.</ul>
<ul>R: Hiện tại chúng tôi đang hoạt động cá nhân tại LinuxCon. 2 Người Phỏng vấn nữa của tôi hiện đã online, điều đó lí giải tại sao lại có những tiếng ồn ở xung quanh như vậy. khi tôi thực hiện 2 cuộc phỏng vấn trước tôi chú trọng vào những điểm mới trong Kilo và những gì có thể sẽ có mặt trong Liberty. Tuy nhiên tôi đặc biệt muốn đặt một tầm nhìn xa hơn với Neutron, bởi đây là một vấn đề rất khó, tuy nhiên chỉ trong vài năm trở lại đây chúng ta đã chứng kiến những bước tiến kinh ngạc. Anh có thể cho chúng tôi biết anh nhìn thấy những gì mới ở Liberty, M, N, và O, P.

K: Tôi nghĩ rằng tôi sẽ bắt đầu với một thứ gì đó không “Công nghệ” lắm, mà thay vào đó sẽ là về project này trước.

Neutro, bây giờ hãy nhìn vào những thước đo, như anh đã thấy trong các bản báo cáo và nhận xét về code, bugs, thiết kế tất cả mọi thứ, chúng đều rất lớn và đều nằm trong top 4. Dự án này thực sự rất lớn. Hơn thế nữa chúng tôi còn là dự án có nhiều plugin nhất, nhiều driver nhất. Những vấn đề này đã từng xuất hiện trước đây khi chúng tôi thực hiện dự án…. Chúng tôi đang triển khai một nền tảng cho hệ thống mạng(Networking), một API và một lớp hệ thống mạng(Platform layer), tuy nhiên chúng tôi cũng có những tài liệu tham khảo, và rồi chúng tôi nhóm tất cả những API đã đc triển khai, bất kể chúng là của nhà cung cấp hay là của những dự án Mã Nguồn Mở (Open Sourse) khác, như là OpenDaylight, OpenContrail, và những dự án tương tự.

Và rồi trong thực tế lại tồn tại một vấn đề khác về nhận biết sản phẩm, Neutron là gì vậy? Nó là một nền tảng (Platform)? Hay đó là neutron sự kết hợp giữa triển khai plugin OVS + Ml2 (the OVS + ML2 implementation)? Tôi nghĩ rằng, sau nhiều năm trôi qua đã xuất hiện một mối lo ngại rằng những người gặp vấn đề với Neutron có thể sẽ gặp vấn đề với việc triển khai OVS + ML2 .

Những thành tựu mà chúng tôi đã đạt đc trong năm qua – Juno và Kilo –  đội mà đã làm đc rất nhiều trong việc triển khai – triển khai những nhân tố (agent) lõi (bên trong). Chúng tôi đã làm cho nó trở nên tốt hơn rất nhiều, Kilo sẽ là bản phát hành (release) ổn định cho người dùng. Chúng tôi vẫn đang tiếp tục cải thiện vấn đề này cho Liberty.

Song hành cùng với việc cải thiện, chúng tôi đã giúp đỡ việc sử dụng nền tảng mới này để OpenDaylight, OpenContrails, Midonet, tất cả những project mới này, OVN cũng có thể sử dụng và triển khai APIs này, bởi cũng có rất nhiều nhóm làm việc ở đó.

R: Khi tôi lần đầu biết đến OpenDaylight, đó chính là sự kì diệu của OpenDaylight khi mà tôi có thể vẽ những đường kẻ giữa những đống mạng(network blobs) và việc kết nối tự động xảy ra. Con đường phía trước còn rất dài tuy nhiên anh có nghĩ rằng sẽ có một ngày mà tôi có thể sử dụng OpenStack mà không cần phải qua một trường lớp đào tạo mạng nào không ?

K: Có, đó là mục tiêu quan trọng nhất của chúng tôi. Chúng tôi chắc sẽ có gắng đạt đc mục tiêu ấy. Để những người vận hành mạng có thể cung cấp cho người thuê một mạng lưới (networking) có thể biến đổi phù hợp với nhu cầu, còn với người thuê họ có thể sử dụng nó luôn. Tôi rất mong chờ ngày đó sẽ tới.

Nhìn vào tương lai cái mà chúng tôi đang ngắm tới hơn cả Liberty khi mà khá nhiểu thời gian dành ra để nói về việc Liberty dựa trên khái niệm về L3 network.  Tại thời điểm hiện tại các API  chỉ rõ đây là network của L2 Broadcast domains , chúng tôi cũng có subnet ports, router và nhiều thứ khác nữa. Thực tế chỉ ra rằng có rất nhiều điều hành viên (Operator) đặc biệt là những người làm việc ở dự án tầm cỡ như GoDaddy, RackSpace và Yahoo, họ rất chú trọng đến việc làm rõ nghĩa Networking là gì, và có thể là giới thiệu khái niệm về L3 network. Ví dụ họ chỉ muốn làm L3 network trên từng rack riêng lẻ.

Điều này là rất tuyệt vì chúng tôi đã rành rất nhiều thời gian làm việc với những điều hành viên này để hiểu được những trường hợp của họ, và cuối cùng chúng tôi đã giải quyết đc vấn đề này. Thực tế tôi cũng vừa bước ra khỏi phòng họp. Tôi gọi điện từ xa cho ops giữa cuộc họp cũng vì vấn đề này. Vấn đề đã đc giải quyết và tôi nghĩ những thông số kĩ thuật sẽ đc làm ngay và đc thông qua, ở Mitaka chúng tôi có thể triển khai hệ thống. Việc này sẽ giúp ích nhiều cho nhữn nhà phân phối lớn và những điều hành viên lớn (Large operator), tôi tin đây sẽ là một thay đổi tốt.

R: Trước khi chúng ta nói chuyện trên mic, anh có nói đến vòng tuần hoàn tiếp theo (next cycle), và việc neutron sẽ đc gắn với nó.  Anh có thể cho chúng tôi biết thêm chi tiết.

K: Đã có một vài tiến triển lớn. Cả cộng đồng đã làm việc vất vả để tiếp nhận Neutron, Because…. Một câu chuyện nhanh bên lề khác là Nova networking đã tồn tại đc khá lâu. Neutron đã có mặt khoảng 4 năm trở lại đây. Chúng ta đang tiến gần đến thời điểm mà chúng ta có thể loại bỏ Nova Network. Chúng ta vẫn chưa thực hiện đc điều đó tuy nhiên cộng đồng đã có những tiến triển tốt.

Đầu tiên là, gần đây, một phần trong việc gắn thẻ (tag process) với sự thay đổi của quản trị, ai đó đã đưa ra gói cho người bắt đầu (Starter-kit:compute) tag , bao gồm những gì bạn cần để có thể dựng nên 1 cụm tính toán nhỏ (small compute cluster) sử dụng service của OpenStack mà trước đó đã có Nova network. Điểm thú vị ở đây là chúng tôi với tư cách là Neutron team, chúng tôi đã đẩy Neutron lên đó và nó đi kèm với NovaNetwork, tuy nhiên Monty Taylor đã đưa ra bản vá để biến nó thành Neutron với logic, nếu bạn đưa một ai đó vào vào vận hành cloud này với NovaNetwork bạn không thể thực sự phát triển và mở rộng nó thành Neutron.

Điều đó thật tuyệt. Cộng đồng đã xích lại gần nhau hơn, và chúng ta đều  hòa vào nó, và hiện tại thì Neutron đc khuyên dùng.

Tôi cũng vừa ở cuộc họp báo của OpenStack. Hiện tại đang là defcore midcycle. Cycle mà hiện tại họ đang bắt đầu cho Defcore, họ sẽ tập trung vào Neutron với nhiệm vụ là networking mặc định.</ul>
<ul>R: Quá tuyệt!

K: Vâng. Thật tốt khi đc thấy cộng đồng chung tay và cùng làm việc với Neutron.

R: Dự án này mới đc 5 năm, trong vòng 5 năm tới anh nhìn thấy gì ở tương lai của Neutron.</ul>
<ul>K: Chúng tôi nghĩ rằng chúng tôi đang tiến hóa nó trở thành một nền tảng (platform) trong tương lai- hướng đến đưa nó thành nền tảng lớp (Platform layer) ở thời điểm hiện tại. Tôi mong rằng một trong những dự án lớn về mã nguồn mở về Networking như OpenDaylight, hoặc tương tự có thể trở thành hệ thống mạng mặc định (default networking) – một thứ gì đó thật vững chắc và tuyệt vời.

R: Đó chính là mục tiêu mà họ đề ra khi bắt đầu.

K: Vâng, và họ đã làm rất tốt. Tôi đã từng làm việc với OpenDaylight và họ có một đội rất tuyệt đến từ RedHat, cùng rất nhiều những đội khác HP, Cisco, Brocade, một sự kết hợp tốt, họ làm việc ngày đêm để cho ra sản phẩm tốt
Mục tiêu là để tạo ra 1 nền tảng. Một trong những việc chúng tôi muốn làm đó là triển khai những reference implementation vào gerrit repository của nó để nó có thể có chỗ đứng ngang bằng với những nền tảng khác (không chắc). Chúng tôi sẽ làm nó ở Mitaka. Chúng tôi không làm nó ở Liberty tuy nhiên chúng tôi có thể sẽ.

R: khi tôi đang nghiên cứu trước khi chúng ta trao đổi tôi đã xem qua Neutron Git repository, có vẻ như nó có khá nhiều, nhiều hơn tất cả những project khác – 1 tá các project phụ. Nếu như 1 ai đó muốn thâm gia vào Neutron với tư cách một developer thì có một vị trí đơn giản nào không – 1 cách nào để tham gia dễ dàng không.

K: Lời khuyên của tôi là hãy tiếp cận với openstack trên FreeNode. Có rất nhiều những thành viên kì cựu tại đó và rất nhiều người sẵn sàng giúp đỡ. Chúng tôi có rất nhiều bug trong Lunchpad, và đã thử tạo ra 1 vài cơ hội dễ dàng, đây là 1 cơ hội tốt cho những developer mới bắt đầu, tuy nhiên cũng rất hữu ích cho chúng tôi. Chúng tôi cũng đã cải thiện rất nhiều tài liệu tham khảo DevRef  để dễ dang cho những developer mới. Chúng tôi hi vọng nó sẽ trở nên dễ dàng hơn cho người mới để tham gia và cống hiến.

Team viêt tài liệu ở OpenStack rất tuyệt. kì này chúng tôi có 1 số thành viên ở đó cùng với những người ở Neutrong cải thiện tài liệu cài đặt rất nhiều (install guide). 1 trong những thành tích đó là chúng tôi đã có đc chế độ cài đặt có thể so sánh với NovaNetwork. Bạn luôn có thể làm điều đó trong Neutron tuy nhiên điều này lại không đc ghi lại trong tài liệu tham khảo. Hóa ra có rất nhiều thứ trong DevRef về cài đặt và tinh chỉnh mà lẽ ra phải nằm trong phần cài đặt và networking hướng dẫn, vì vậy chúng tôi chuyển nó vào đấy. Rất nhiều việc hữu ích đã đc làm.

Tôi thực sự rât háo hức, và thật khó tin rằng Liberty đã đc 2 tuần. Chúng tôi đã ra mắt đc 2 tuần và tôi, tại đây, LinuxCon. Tôi chỉ vừa ở cuộc họp chéo giữa các project. Tại thời điểm này chúng tôi đang thực sự tập trung để hoàn thiện Liberty. Sau đó chúng tôi sẽ có một khoảng thời gian nghỉ ngơi nhở, sau đó sẽ đẩy mạnh phát triển Mitaka.
