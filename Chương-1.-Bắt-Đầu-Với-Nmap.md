| [Trang chính](https://github.com/lehoangthan-cyberlab/nmap-study-project/wiki/Ch%C6%B0%C6%A1ng-1.-B%E1%BA%AFt-%C4%90%E1%BA%A7u-V%E1%BB%9Bi-Nmap) / Chương 1. Bắt Đầu Với Nmap |
|-----------------------------------------------------------------------------------------------|

📘 *Bản gốc tiếng Anh: [Nmap Book - Chapter 1. Getting Started with Nmap](https://nmap.org/book/intro.html)* 

# Chương 1. Bắt Đầu Với Nmap
> **Tóm tắt nội dung chương:** ...
## Mục Lục
1. [Giới Thiệu](#giới-thiệu)
2. [Tổng Quan và Minh Họa về Nmap]()
   1. [Avatar Online]()
   2. [Cứu Loài Người]()
   3. [MadHat trong Xứ Sở Kỳ Diệu]()
3. [Các Giai Đoạn Của Một Lần Quét Nmap]()
4. [Vấn Đề Pháp Lý]()
   1. [Quét Cổng Không Hợp Pháp Có Phải Là Tội Phạm Không?]()
   2. [Quét Cổng Có Thể Làm Hỏng Máy Tính/Mạng Của Mục Tiêu Không?]()
   3. [Bản Quyền Nmap]()
5. [Lịch Sử và Tương Lai của Nmap]()
   1. [Lịch Sử Nmap]()
   2. [Tương Lai Của Nmap]()

## Giới Thiệu

**Nmap** (“Network Mapper”) là một công cụ mã nguồn mở miễn phí dùng để khám phá mạng và kiểm tra bảo mật. Nmap rất hữu ích cho các quản trị viên hệ thống và mạng trong các công việc như kiểm kê mạng, quản lý lịch trình nâng cấp dịch vụ và giám sát thời gian hoạt động của máy chủ hoặc dịch vụ. Nmap sử dụng các gói IP thô theo cách mới để xác định các máy chủ có sẵn trên mạng, các dịch vụ (tên ứng dụng và phiên bản) mà các máy chủ này cung cấp, hệ điều hành (và các phiên bản hệ điều hành) mà chúng đang chạy, loại bộ lọc gói tin/firewall đang sử dụng và hàng chục đặc điểm khác. Nó được thiết kế để quét các mạng lớn nhanh chóng, nhưng cũng hoạt động tốt khi quét các máy chủ đơn lẻ. Nmap chạy trên tất cả các hệ điều hành máy tính chính và cả các phiên bản dòng lệnh và đồ họa đều có sẵn.

Chương này sử dụng những câu chuyện hư cấu để cung cấp cái nhìn tổng quan về Nmap và cách nó thường được sử dụng. Một phần quan trọng về vấn đề pháp lý giúp người dùng tránh (hoặc ít nhất nhận thức được) các tình huống sử dụng gây tranh cãi có thể dẫn đến việc hủy tài khoản ISP hoặc thậm chí các cáo buộc dân sự và hình sự. Nó cũng đề cập đến các rủi ro khi làm hỏng các máy tính từ xa, cũng như những vấn đề linh tinh như giấy phép mã nguồn mở của Nmap (dựa trên **GNU GPL**) và bản quyền.

---

## Tổng Quan và Minh Họa về Nmap

Đôi khi cách tốt nhất để hiểu một công cụ là xem nó hoạt động như thế nào trong thực tế. Phần này bao gồm các ví dụ sử dụng **Nmap** trong những tình huống (phần lớn là) hư cấu nhưng mang tính điển hình. Người mới sử dụng Nmap không nên kỳ vọng hiểu hết mọi thứ ngay từ đầu. Mục đích ở đây chỉ là cung cấp một cái nhìn tổng quan rộng về các tính năng, vốn sẽ được trình bày chi tiết hơn trong các chương sau.

Các “giải pháp” được trình bày xuyên suốt cuốn sách này sẽ minh họa thêm nhiều tác vụ phổ biến khác của Nmap, dành cho các chuyên viên kiểm thử bảo mật và quản trị viên mạng.

### Avatar Online

Felix đến công ty làm việc vào ngày 15 tháng 12 như thường lệ, dù anh không kỳ vọng có nhiều nhiệm vụ cụ thể trong dịp này. Công ty chuyên kiểm thử xâm nhập nhỏ tại San Francisco nơi anh làm việc đang yên ắng vì kỳ nghỉ lễ sắp đến. Trong giờ hành chính, Felix dành thời gian theo đuổi sở thích gần đây của mình: chế tạo các ăng-ten Wi-Fi mạnh để phục vụ đánh giá mạng không dây và khám phá qua hình thức war driving. Tuy vậy, anh vẫn hy vọng sẽ có thêm các hợp đồng mới. Hacking từ lâu đã là sở thích và niềm đam mê của anh, bắt đầu từ thời thơ ấu với việc mày mò mọi thứ liên quan đến mạng máy tính, bảo mật, hệ thống Unix và hệ thống điện thoại. Đôi lúc, sự tò mò ấy khiến anh đi quá xa, suýt nữa bị cuốn vào vụ truy tố của chiến dịch **Operation Sundevil** năm 1990. May mắn thay, Felix đã trưởng thành mà không có tiền án, nhưng vẫn giữ được kiến thức sâu rộng về các lỗ hổng bảo mật. 

Giờ đây là một chuyên gia, anh có thể thực hiện các cuộc xâm nhập mạng tương tự như trước kia, nhưng với lợi thế là được miễn trừ trách nhiệm pháp lý thông qua hợp đồng — và còn được trả lương! Thay vì giấu giếm các hoạt động sáng tạo của mình, anh có thể tự hào trình bày chúng trước ban quản trị của khách hàng trong các buổi báo cáo. Vì vậy, Felix hoàn toàn không phàn nàn khi ông chủ của anh ngắt ngang việc hàn ăng-ten để thông báo rằng bộ phận bán hàng vừa ký được hợp đồng kiểm thử xâm nhập với công ty game trực tuyến **Avatar Online**.

**Avatar Online (AO)** là một công ty nhỏ đang phát triển thế hệ tiếp theo của trò chơi nhập vai trực tuyến nhiều người chơi (**MMORPG**). Sản phẩm của họ, lấy cảm hứng từ vũ trụ ảo **Metaverse** trong tiểu thuyết *Snow Crash* của **Neal Stephenson**, rất hấp dẫn nhưng vẫn còn tuyệt mật. Sau khi chứng kiến vụ rò rỉ mã nguồn nổi tiếng của trò chơi sắp ra mắt từ **Valve Software**, AO đã nhanh chóng thuê các chuyên gia bảo mật. Nhiệm vụ của Felix là khởi động một cuộc đánh giá lỗ hổng từ bên ngoài (**external vulnerability assessment**, tức từ bên ngoài firewall), trong khi các đồng nghiệp khác đảm nhận kiểm tra bảo mật vật lý, đánh giá mã nguồn, tấn công kỹ thuật xã hội (**social engineering**), và các mảng khác. Felix được phép khai thác bất kỳ lỗ hổng nào tìm thấy.

Bước đầu tiên của một bài đánh giá lỗ hổng là **khám phá mạng (network discovery)**. Giai đoạn trinh sát này nhằm xác định các dải địa chỉ IP mà mục tiêu đang sử dụng, các host nào đang hoạt động, những dịch vụ nào đang được cung cấp, các thông tin tổng thể về cấu trúc mạng, và chính sách firewall/bộ lọc nào đang được áp dụng.

Việc xác định các dải IP cần quét thông thường sẽ là một quy trình phức tạp, bao gồm tra cứu cơ sở dữ liệu từ ARIN (hoặc các cơ quan đăng ký IP khác), truy vấn DNS và thử chuyển vùng tên miền (**zone transfer**), cùng nhiều kỹ thuật điều tra web khác. Nhưng trong trường hợp này, **Avatar Online** đã chỉ định rõ ràng các mạng cần được kiểm tra: mạng nội bộ tại **6.209.24.0/24** và hệ thống sản xuất/DMZ tại **6.207.0.0/22**. Dù vậy, Felix vẫn kiểm tra lại thông tin **whois** để xác nhận các dải IP này thực sự được cấp phát cho AO<sup>[[1]](#footnote-1)</sup>. Trong đầu, Felix vô thức diễn giải lại ký hiệu **CIDR**[^2] và nhận ra rằng tổng cộng có 1.280 địa chỉ IP. Không vấn đề gì.

Vốn là người cẩn trọng, Felix bắt đầu bằng một kỹ thuật gọi là **quét danh sách (list scan)** với tùy chọn `-sL` của Nmap. Tùy chọn này đơn giản chỉ liệt kê mọi địa chỉ IP trong các dải chỉ định và thực hiện **reverse DNS lookup** (trừ khi tùy chọn `-n` được sử dụng). Một lý do để thực hiện bước này trước là vì yếu tố **tàng hình**: tên máy chủ có thể hé lộ các lỗ hổng tiềm ẩn và giúp hiểu rõ hơn về mạng mục tiêu — tất cả đều không gây báo động[^3]. Tuy nhiên, mục đích chính của Felix là để xác minh các dải IP được cung cấp có chính xác hay không. Quản trị viên hệ thống có thể đã nhầm lẫn, và việc quét sai công ty sẽ là một thảm họa. Dù đã ký hợp đồng với Avatar Online, cho phép xâm nhập hệ thống của họ, Felix sẽ không được bảo vệ nếu vô tình tấn công một máy chủ của công ty khác! Lệnh anh sử dụng và một phần kết quả được trình bày trong **Ví dụ 1.1** dưới đây.

### Ví dụ 1.1. Quét danh sách với Nmap đối với các địa chỉ IP của Avatar Online

```bash
nmap -sL 6.209.24.0/24 6.207.0.0/22
```

<span id="footnote-1">[1]:</span> These IP addresses are actually registered to the United States Army Yuma Proving Ground, which is used to test a wide variety of artillery, missiles, tanks, and other deadly weapons. The moral is to be very careful about who you scan, lest you accidentally hit a highly sensitive network. The scan results in this story are not actually from this IP range.