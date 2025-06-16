| [Trang chính](https://github.com/lehoangthan-cyberlab/nmap-study-project/wiki/Ch%C6%B0%C6%A1ng-1.-B%E1%BA%AFt-%C4%90%E1%BA%A7u-V%E1%BB%9Bi-Nmap) / Chương 1. Bắt Đầu Với Nmap |
|-----------------------------------------------------------------------------------------------|

📘 *Bản gốc tiếng Anh: [Nmap Book - Chapter 1. Getting Started with Nmap](https://nmap.org/book/intro.html)* 

# Chương 1. Bắt Đầu Với Nmap
> **Tóm tắt nội dung chương:** ...
## Mục Lục
1. [Giới Thiệu](#giới-thiệu)
2. [Tổng Quan và Minh Họa về Nmap]()
   1. [Avatar Online]()
   2. [Phim Saving the Human Race]()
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

| [◀ Prev]() | [🔼 Up]() | [🏠 Home]() | [▶ Next]() |
|:----------|:----------|:----------:|----------:|
| Tài Liệu Tham Khảo TCP/IP | Trang chính |  | Tổng Quan và Minh Họa về Nmap |

## Tổng Quan và Minh Họa về Nmap

Đôi khi cách tốt nhất để hiểu một công cụ là xem nó hoạt động như thế nào trong thực tế. Phần này bao gồm các ví dụ sử dụng **Nmap** trong những tình huống (phần lớn là) hư cấu nhưng mang tính điển hình. Người mới sử dụng Nmap không nên kỳ vọng hiểu hết mọi thứ ngay từ đầu. Mục đích ở đây chỉ là cung cấp một cái nhìn tổng quan rộng về các tính năng, vốn sẽ được trình bày chi tiết hơn trong các chương sau.

Các “giải pháp” được trình bày xuyên suốt cuốn sách này sẽ minh họa thêm nhiều tác vụ phổ biến khác của Nmap, dành cho các chuyên viên kiểm thử bảo mật và quản trị viên mạng.

### Avatar Online

Felix đến công ty làm việc vào ngày 15 tháng 12 như thường lệ, dù anh không kỳ vọng có nhiều nhiệm vụ cụ thể trong dịp này. Công ty chuyên kiểm thử xâm nhập nhỏ tại San Francisco nơi anh làm việc đang yên ắng vì kỳ nghỉ lễ sắp đến. Trong giờ hành chính, Felix dành thời gian theo đuổi sở thích gần đây của mình: chế tạo các ăng-ten Wi-Fi mạnh để phục vụ đánh giá mạng không dây và khám phá qua hình thức war driving. Tuy vậy, anh vẫn hy vọng sẽ có thêm các hợp đồng mới. Hacking từ lâu đã là sở thích và niềm đam mê của anh, bắt đầu từ thời thơ ấu với việc mày mò mọi thứ liên quan đến mạng máy tính, bảo mật, hệ thống Unix và hệ thống điện thoại. Đôi lúc, sự tò mò ấy khiến anh đi quá xa, suýt nữa bị cuốn vào vụ truy tố của chiến dịch **Operation Sundevil** năm 1990. May mắn thay, Felix đã trưởng thành mà không có tiền án, nhưng vẫn giữ được kiến thức sâu rộng về các lỗ hổng bảo mật. 

Giờ đây là một chuyên gia, anh có thể thực hiện các cuộc xâm nhập mạng tương tự như trước kia, nhưng với lợi thế là được miễn trừ trách nhiệm pháp lý thông qua hợp đồng — và còn được trả lương! Thay vì giấu giếm các hoạt động sáng tạo của mình, anh có thể tự hào trình bày chúng trước ban quản trị của khách hàng trong các buổi báo cáo. Vì vậy, Felix hoàn toàn không phàn nàn khi ông chủ của anh ngắt ngang việc hàn ăng-ten để thông báo rằng bộ phận bán hàng vừa ký được hợp đồng kiểm thử xâm nhập với công ty game trực tuyến **Avatar Online**.

**Avatar Online (AO)** là một công ty nhỏ đang phát triển thế hệ tiếp theo của trò chơi nhập vai trực tuyến nhiều người chơi (**MMORPG**). Sản phẩm của họ, lấy cảm hứng từ vũ trụ ảo **Metaverse** trong tiểu thuyết *Snow Crash* của **Neal Stephenson**, rất hấp dẫn nhưng vẫn còn tuyệt mật. Sau khi chứng kiến vụ rò rỉ mã nguồn nổi tiếng của trò chơi sắp ra mắt từ **Valve Software**, AO đã nhanh chóng thuê các chuyên gia bảo mật. Nhiệm vụ của Felix là khởi động một cuộc đánh giá lỗ hổng từ bên ngoài (**external vulnerability assessment**, tức từ bên ngoài firewall), trong khi các đồng nghiệp khác đảm nhận kiểm tra bảo mật vật lý, đánh giá mã nguồn, tấn công kỹ thuật xã hội (**social engineering**), và các mảng khác. Felix được phép khai thác bất kỳ lỗ hổng nào tìm thấy.

Bước đầu tiên của một bài đánh giá lỗ hổng là **khám phá mạng (network discovery)**. Giai đoạn trinh sát này nhằm xác định các dải địa chỉ IP mà mục tiêu đang sử dụng, các host nào đang hoạt động, những dịch vụ nào đang được cung cấp, các thông tin tổng thể về cấu trúc mạng, và chính sách firewall/bộ lọc nào đang được áp dụng.

Việc xác định các dải IP cần quét thông thường sẽ là một quy trình phức tạp, bao gồm tra cứu cơ sở dữ liệu từ ARIN (hoặc các cơ quan đăng ký IP khác), truy vấn DNS và thử chuyển vùng tên miền (**zone transfer**), cùng nhiều kỹ thuật điều tra web khác. Nhưng trong trường hợp này, **Avatar Online** đã chỉ định rõ ràng các mạng cần được kiểm tra: mạng nội bộ tại **6.209.24.0/24** và hệ thống sản xuất/DMZ tại **6.207.0.0/22**. Dù vậy, Felix vẫn kiểm tra lại thông tin **whois** để xác nhận các dải IP này thực sự được cấp phát cho AO[[1]](#1). Trong đầu, Felix vô thức diễn giải lại ký hiệu **CIDR**[[2]](#2) và nhận ra rằng tổng cộng có 1.280 địa chỉ IP. Không vấn đề gì.

Vốn là người cẩn trọng, Felix bắt đầu bằng một kỹ thuật gọi là **quét danh sách (list scan)** với tùy chọn `-sL` của Nmap. Tùy chọn này đơn giản chỉ liệt kê mọi địa chỉ IP trong các dải chỉ định và thực hiện **reverse DNS lookup** (trừ khi tùy chọn `-n` được sử dụng). Một lý do để thực hiện bước này trước là vì yếu tố **tàng hình**: tên máy chủ có thể hé lộ các lỗ hổng tiềm ẩn và giúp hiểu rõ hơn về mạng mục tiêu — tất cả đều không gây báo động[[3]](#3). Tuy nhiên, mục đích chính của Felix là để xác minh các dải IP được cung cấp có chính xác hay không. Quản trị viên hệ thống có thể đã nhầm lẫn, và việc quét sai công ty sẽ là một thảm họa. Dù đã ký hợp đồng với Avatar Online, cho phép xâm nhập hệ thống của họ, Felix sẽ không được bảo vệ nếu vô tình tấn công một máy chủ của công ty khác! Lệnh anh sử dụng và một phần kết quả được trình bày trong **Ví dụ 1.1** dưới đây.

### Ví dụ 1.1. Quét danh sách với Nmap đối với các địa chỉ IP của Avatar Online

```python
felix> nmap -sL 6.209.24.0/24 6.207.0.0/22

Starting Nmap ( https://nmap.org )
Nmap scan report for 6.209.24.0
Nmap scan report for fw.corp.avataronline.com (6.209.24.1)
Nmap scan report for dev2.corp.avataronline.com (6.209.24.2)
Nmap scan report for 6.209.24.3
Nmap scan report for 6.209.24.4
...
Nmap scan report for dhcp-21.corp.avataronline.com (6.209.24.21)
Nmap scan report for dhcp-22.corp.avataronline.com (6.209.24.22)
Nmap scan report for dhcp-23.corp.avataronline.com (6.209.24.23)
...
Nmap scan report for 6.207.0.0
Nmap scan report for gw.avataronline.com (6.207.0.1)
Nmap scan report for ns1.avataronline.com (6.207.0.2)
Nmap scan report for ns2.avataronline.com (6.207.0.3)
Nmap scan report for ftp.avataronline.com (6.207.0.4)
Nmap scan report for 6.207.0.5
Nmap scan report for 6.207.0.6
Nmap scan report for www.avataronline.com (6.207.0.7)
Nmap scan report for 6.207.0.8
...
Nmap scan report for cluster-c120.avataronline.com (6.207.2.120)
Nmap scan report for cluster-c121.avataronline.com (6.207.2.121)
Nmap scan report for cluster-c122.avataronline.com (6.207.2.122)
...
Nmap scan report for 6.207.3.255
Nmap done: 1280 IP addresses (0 hosts up) scanned in 331.49 seconds
felix>
```
Sau khi xem xét kết quả, Felix nhận thấy rằng tất cả các máy có bản ghi **reverse-DNS** đều phân giải thành các tên miền thuộc **Avatar Online**. Không có doanh nghiệp nào khác chia sẻ không gian địa chỉ IP này. Ngoài ra, các kết quả còn cung cấp cho Felix một cái nhìn tổng quan về số lượng máy đang được sử dụng và ý tưởng tương đối rõ ràng về mục đích sử dụng của nhiều hệ thống trong số đó.

Giờ đây, anh đã sẵn sàng thực hiện bước tiếp theo có phần xâm nhập hơn: **quét cổng (port scan)**. Felix sử dụng các tính năng của **Nmap** nhằm xác định **ứng dụng và phiên bản phần mềm** đang lắng nghe trên các cổng mạng. Anh cũng yêu cầu Nmap cố gắng **suy đoán hệ điều hành từ xa** thông qua một chuỗi các phép thăm dò TCP/IP cấp thấp — kỹ thuật này được gọi là **OS fingerprinting**.

Loại hình quét này không hề mang tính **ẩn mình (stealthy)**, nhưng điều đó không khiến Felix bận tâm. Ngược lại, anh muốn kiểm tra xem liệu các quản trị viên của **Avatar Online** có phát hiện ra những cuộc quét trắng trợn như thế này hay không.

Sau một lúc cân nhắc, Felix quyết định sử dụng câu lệnh sau:

**`nmap -sS -p- -PE -PP -PS80,443 -PA3389 -PU40125 -A -T4 -oA avatartcpscan-%D 6.209.24.0/24 6.207.0.0/22`**

### Giải thích nhanh về các tùy chọn đã sử dụng

Các tùy chọn này sẽ được trình bày chi tiết hơn trong các chương sau, nhưng dưới đây là phần tóm tắt nhanh:

- `-sS`  
  Kích hoạt kỹ thuật quét cổng TCP hiệu quả được gọi là **SYN scan**. Felix đã có thể thêm chữ `U` vào cuối nếu muốn thực hiện quét UDP song song, nhưng anh để dành việc đó cho sau. Mặc dù SYN scan là chế độ mặc định, việc chỉ định rõ ràng cũng không có hại gì.

- `-p-`  
  Yêu cầu Nmap quét **mọi cổng từ 1–65535**. Đây là cách tiếp cận toàn diện hơn so với mặc định của Nmap, vốn chỉ quét 1.000 cổng phổ biến nhất được chọn lọc từ khảo sát thực tế trên Internet. Cú pháp `-p-` là cách viết rút gọn cho `-p1-65535`. Felix cũng có thể dùng `-p0-65535` nếu muốn quét cả cổng 0, vốn hiếm khi hợp lệ. Tùy chọn `-p` có cú pháp rất linh hoạt, thậm chí cho phép chỉ định riêng danh sách cổng TCP và UDP.

- `-PE -PP -PS80,443 -PA3389 -PU40125`  
  Đây đều là các **kỹ thuật phát hiện host** (host discovery, hay “ping types”) được kết hợp lại nhằm xác định xem các IP mục tiêu có thực sự hoạt động hay không, tránh lãng phí thời gian quét những địa chỉ không tồn tại. Cụ thể:
  - `-PE`: Gửi **ICMP Echo Request** (giống lệnh ping cơ bản).
  - `-PP`: Gửi **ICMP Timestamp Request**.
  - `-PS80,443`: Gửi **TCP SYN packet** đến cổng 80 và 443.
  - `-PA3389`: Gửi **TCP ACK packet** đến cổng 3389 (Remote Desktop).
  - `-PU40125`: Gửi **UDP packet** đến cổng 40125.

  Nếu Nmap nhận được bất kỳ phản hồi nào từ mục tiêu cho một trong các probe này, nó sẽ coi host đó là “up” (đang hoạt động). Đây là tổ hợp sáu probe hiệu quả nhất đã được xác thực qua khảo sát thực nghiệm quy mô lớn trên Internet. Mặc định của Nmap là: `-PE -PS443 -PA80 -PP`.  
  Trong kiểm thử xâm nhập (pen-test), đôi khi bạn cần quét **mọi host**, kể cả những host không trả lời các probe trên — vì rất có thể chúng đang bị lọc mạnh (firewalled) và chỉ mở những cổng rất đặc biệt. Để buộc Nmap quét **mọi IP**, bất kể có phản hồi hay không, hãy dùng tùy chọn `-Pn` thay cho toàn bộ các tùy chọn ping ở trên. Felix chọn khởi động dạng quét này ở chế độ nền (background), vì có thể mất nhiều giờ để hoàn tất.

- `-A`  
  Tùy chọn rút gọn này bật các tính năng Nâng cao và Mạnh mẽ như phát hiện hệ điều hành và dịch vụ.  
  Tại thời điểm viết sách, nó tương đương với `-sV` `-sC` `-O` `--traceroute` (phát hiện phiên bản, Nmap Scripting Engine với tập script mặc định, phát hiện hệ điều hành từ xa, và traceroute).  
  Nhiều tính năng hơn có thể sẽ được thêm vào `-A` sau này.

- `-T4`  
  Thiết lập mức **tốc độ quét "aggressive" (cấp 4 trên 5)**. Tương đương với `-T aggressive`, nhưng ngắn gọn hơn và ít lỗi chính tả. Nói chung, `-T4` được khuyến nghị nếu bạn có kết nối nhanh và ổn định đến mạng mục tiêu.

- `-oA avatartcpscan-%D`  
  Ghi lại kết quả đầu ra ở **mọi định dạng**: chuẩn (`.nmap`), XML (`.xml`), và grepable (`.gnmap`), với tên file là `avatartcpscan-<ngày>.<định_dạng>`. Ví dụ: `avatartcpscan-061625.xml`.  
  Mặc dù tất cả định dạng đều có chứa thông tin thời gian, Felix vẫn thích đưa ngày vào tên file để tiện tra cứu. Kết quả đầu ra chuẩn và thông báo lỗi vẫn được hiển thị qua stdout[^4].

- `6.209.24.0/24 6.207.0.0/22`  
  Đây là các **dải mạng của Avatar Online**, được chỉ định bằng **CIDR notation**. Nmap cũng hỗ trợ nhiều cách biểu diễn khác, ví dụ: `6.209.24.0/24` có thể được viết thành `6.209.24.0-255`.

Vì quá trình quét toàn diện này phải xử lý hơn một nghìn địa chỉ IP, nên Felix để lệnh chạy và quay lại với chiếc ăng-ten Yagi đang chế tạo. Vài giờ sau, anh phát hiện quá trình quét đã hoàn tất và bắt đầu xem qua kết quả. **Ví dụ 1.2** dưới đây minh họa một trong những hệ thống (firewall) được phát hiện.

### Ví dụ 1.2. Kết quả Nmap quét một tường lửa của Avatar Online (AO)

```python
Nmap scan report for fw.corp.avataronline.com (6.209.24.1)
(The 65530 ports scanned but not shown below are in state: filtered)
PORT     STATE  SERVICE    VERSION
22/tcp   open   ssh        OpenSSH 3.7.1p2 (protocol 1.99)
| ssh-hostkey: 1024 7c:14:2f:92:ca:61:90:a4:11:3c:47:82:d5:8e:a9:6b (DSA)
|_2048 41:cf7d:839d:7f66:0ae1:8331:7fd4:5a97:5a (RSA)
|_sshv1: Server supports SSHv1
53/tcp   open   domain     ISC BIND 9.2.1
110/tcp  open   pop3       Courier pop3d
113/tcp  closed auth
143/tcp  open   imap       Courier Imap 1.6.X - 1.7.X
3128/tcp open   http-proxy Squid webproxy 2.2.STABLE5
Device type: general purpose
Running: Linux 2.4.X|2.5.X
OS details: Linux Kernel 2.4.0 - 2.5.20
Uptime 3.134 days
```

Đối với người có kinh nghiệm, điều này cung cấp nhiều thông tin đáng kể về tư thế bảo mật của AO.  
Felix đầu tiên chú ý đến tên miền ngược (reverse DNS)—máy này rõ ràng được thiết lập để làm firewall cho mạng nội bộ của họ.  
Dòng tiếp theo rất quan trọng, nhưng lại thường bị bỏ qua.  
Nó cho biết rằng phần lớn các cổng trên máy này ở trạng thái **filtered**.  
Điều này có nghĩa là Nmap không thể tiếp cận các cổng vì bị chặn bởi các quy tắc firewall.  
Việc tất cả các cổng ngoại trừ một vài cổng được chọn lọc nằm trong trạng thái này là dấu hiệu của năng lực bảo mật.  
Chính sách **deny-by-default** là một câu thần chú trong an ninh vì lý do chính đáng—nó có nghĩa là ngay cả khi ai đó vô tình để ngỏ SunRPC (port 111) trên máy này, các quy tắc firewall cũng sẽ ngăn chặn kẻ tấn công liên lạc với nó.

Felix sau đó kiểm tra từng dòng port một cách kỹ lưỡng.  
Cổng đầu tiên là **Secure Shell (OpenSSH)**.  
Phiên bản 3.7.1p2 là phổ biến, vì nhiều quản trị viên đã nâng cấp lên phiên bản này do các lỗi quản lý bộ đệm có thể khai thác trong các phiên bản trước.  
Nmap cũng ghi nhận rằng script `sshv1` của NSE báo cáo rằng giao thức SSHv1 kém an toàn vẫn được hỗ trợ.  
Một sysadmin thực sự cẩn trọng sẽ chỉ cho phép kết nối SSH từ một số địa chỉ IP đáng tin cậy, nhưng người ta có thể tranh luận về việc mở truy cập trong trường hợp quản trị viên cần truy cập khẩn cấp khi ở xa.  
Bảo mật thường liên quan đến các sự đánh đổi, và điều này có thể là hợp lý.  
Felix ghi chú lại để thử [**Ncrack** một công cụ tấn công brute-force mạng](https://nmap.org/ncrack/), và đặc biệt là công cụ nội bộ của anh dựa trên thời gian nhằm phân loại người dùng SSH.

Felix cũng chú ý đến cổng 53.  
Nó đang chạy **ISC BIND**, vốn có lịch sử lâu dài về các lỗ hổng bảo mật có thể khai thác từ xa.  
Truy cập [trang bảo mật của BIND](http://www.isc.org/products/BIND/bind-security.html) để biết thêm chi tiết.  
BIND 9.2.1 thậm chí còn có một lỗi tràn bộ đệm có thể khai thác, mặc dù bản dựng mặc định không bị ảnh hưởng.  
Felix kiểm tra và thấy rằng server này không bị ảnh hưởng bởi vấn đề libbind, nhưng điều đó không phải là điểm chính.  
Máy chủ này gần như chắc chắn không nên chạy một **nameserver có thể truy cập từ bên ngoài**.  
Một firewall chỉ nên chạy những thành phần thiết yếu nhất để giảm thiểu nguy cơ bị xâm nhập nghiêm trọng.  
Hơn nữa, máy chủ này không là authoritative cho bất kỳ tên miền nào—các nameserver thực sự nằm trên mạng production.  
Một quản trị viên có thể chỉ muốn các máy khách nội bộ liên hệ với nameserver này, nhưng đã không khoá nó lại chỉ cho phép giao tiếp qua giao diện nội bộ.  
Felix sau đó sẽ cố gắng thu thập thông tin quan trọng từ máy chủ không cần thiết này bằng các yêu cầu **zone transfer** và các truy vấn xâm nhập.  
Anh ta cũng có thể thử **cache poisoning**.  
Bằng cách giả mạo địa chỉ IP của `windowsupdate.microsoft.com` hoặc một máy chủ tải xuống quan trọng khác, Felix có thể lừa các người dùng nội bộ không nghi ngờ chạy một chương trình **trojan-horse** cung cấp cho anh quyền truy cập toàn diện vào bên trong firewall.

Hai cổng mở tiếp theo là 110 (**POP3**) và 143 (**IMAP**).  
Lưu ý rằng cổng 113 (**auth**) nằm giữa chúng lại bị đóng thay vì mở.  
POP3 và IMAP là các dịch vụ truy xuất email, giống như BIND, không có lý do chính đáng nào để chạy trên máy chủ này.  
Chúng cũng là rủi ro bảo mật vì thường truyền email và—nghiêm trọng hơn—thông tin xác thực **không mã hoá**.  
Người dùng có lẽ nên kết nối qua **VPN** và kiểm tra email từ một máy chủ nội bộ.  
Các cổng này cũng có thể được gói trong **mã hóa SSL**.  
Khi đó Nmap sẽ liệt kê các dịch vụ này là `ssl/pop3` và `ssl/imap`.  
Felix sẽ thử các cuộc tấn công **liệt kê người dùng** và **đoán mật khẩu** của mình lên các dịch vụ này, điều mà có thể sẽ hiệu quả hơn nhiều so với SSH.

Cổng mở cuối cùng là một **Squid proxy**.  
Đây là một dịch vụ khác có thể được dự định để các máy khách nội bộ sử dụng và **không nên** truy cập được từ bên ngoài (và đặc biệt không nên có trên firewall).  
Ấn tượng ban đầu tích cực của Felix về các quản trị viên bảo mật của AO đang giảm dần.  
Felix sẽ kiểm tra xem liệu anh có thể lợi dụng proxy này để kết nối tới các trang web khác trên Internet hay không.  
Spammer và hacker độc hại thường sử dụng proxy theo cách này để che giấu dấu vết.  
Quan trọng hơn, Felix sẽ thử **proxy để truy cập vào mạng nội bộ**.  
Đây là một cuộc tấn công phổ biến, và cũng là cách mà **[Adrian Lamo](http://en.wikipedia.org/wiki/Adrian_Lamo)** đã xâm nhập vào mạng nội bộ của tờ New York Times vào năm 2002.  
Lamo bị bắt sau khi gọi cho các phóng viên để khoe khoang về các cuộc tấn công của mình đối với NY Times và các công ty khác một cách [chi tiết](http://www.securityfocus.com/news/340).

Các dòng tiếp theo tiết lộ rằng đây là một máy **Linux**, điều này rất giá trị khi thực hiện khai thác.  
Thời gian hoạt động thấp (ba ngày) được phát hiện trong quá trình fingerprint hệ điều hành bằng cách gửi một số probe để lấy giá trị của tuỳ chọn TCP timestamp và **nội suy** về mốc thời gian bắt đầu từ 0.

Felix sau đó kiểm tra đầu ra Nmap của một máy khác, như được trình bày trong **Ví dụ 1.3**.

### Ví dụ 1.3. Một máy AO thú vị khác

```python
Nmap scan report for dhcp-23.corp.avataronline.com (6.209.24.23)
(The 65526 ports scanned but not shown below are in state: closed)
PORT      STATE    SERVICE       VERSION
135/tcp   filtered msrpc
136/tcp   filtered profile
137/tcp   filtered netbios-ns
138/tcp   filtered netbios-dgm
139/tcp   filtered netbios-ssn
445/tcp   open     microsoft-ds  Microsoft Windows XP microsoft-ds
1002/tcp  open     windows-icfw?
1025/tcp  open     msrpc         Microsoft Windows msrpc
16552/tcp open     unknown
Device type: general purpose
Running: Microsoft Windows NT/2K/XP
OS details: Microsoft Windows XP Professional RC1+ through final release

Host script results:
|_nbstat: NetBIOS name: TRACYD, NetBIOS user: <unknown>,  NetBIOS MAC: 00:20:35:00:29:a2:7f (IBM)
|_smbv2-enabled: Server doesn't support SMBv2 protocol
| smb-os-discovery:  
|   OS: Windows XP (Windows 2000 LAN Manager)
|_  Name: WORKGROUP\JOHND
```

Felix mỉm cười khi phát hiện ra chiếc máy Windows XP này trên mạng. Nhờ một loạt các lỗ hổng MS RPC, những máy này rất dễ bị tấn công nếu các bản vá hệ điều hành không được cập nhật. Dòng thứ hai cho thấy trạng thái mặc định là đóng, có nghĩa là firewall không áp dụng chính sách deny-by-default giống như với chính nó. Thay vào đó, họ cố gắng chặn cụ thể các cổng Windows mà họ cho là nguy hiểm trên các cổng 135-139. Bộ lọc này vô cùng thiếu sót, vì MS cung cấp chức năng MS RPC trên nhiều cổng khác trong Windows XP. Cổng TCP 445 và 1025 là hai ví dụ trong lần quét này. Mặc dù Nmap không nhận diện được cổng 16552, Felix đã thấy mẫu này đủ nhiều để biết nó có thể là dịch vụ MS Messenger. Nếu AO áp dụng bộ lọc deny-by-default, cổng 16552 sẽ không thể truy cập được ngay từ đầu. Nhìn qua trang kết quả, Felix thấy vài máy Windows khác trên mạng DHCP này. Felix không thể chờ để thử exploit DCOM RPC yêu thích của mình trên chúng. Nó được viết bởi HD Moore và có thể tải về tại http://www.metasploit.com/tools/dcom.c. Nếu không thành công, Felix sẽ thử một vài lỗ hổng MS RPC mới hơn.

Felix tiếp tục xem xét kỹ các kết quả để tìm các lỗ hổng có thể khai thác để chiếm quyền mạng. Trên mạng sản xuất, anh thấy gw.avataronline.com là một router Cisco kiêm firewall đơn giản cho các hệ thống. Họ mắc sai lầm khi chỉ chặn các cổng đặc quyền (dưới 1024), điều này để lại nhiều dịch vụ SunRPC và các dịch vụ khác có lỗ hổng truy cập được trên mạng đó. Những máy có tên như clust-* mở hàng chục cổng mà Nmap không nhận diện được. Có thể chúng là các daemon tùy chỉnh chạy engine trò chơi của AO. www.avataronline.com là một máy Linux chạy server Apache mở trên cổng HTTP và HTTPS. Đáng tiếc, nó liên kết với phiên bản thư viện OpenSSL có thể bị khai thác. Oops! Trước khi trời tắt nắng, Felix đã có quyền truy cập đặc quyền vào các host trên cả mạng công ty và mạng sản xuất.

*Như Felix đã chứng minh, Nmap thường được các chuyên gia kiểm thử bảo mật và quản trị viên mạng sử dụng để tìm lỗ hổng trên các mạng khách hàng hoặc doanh nghiệp. Các chương sau sẽ mô tả chi tiết hơn các kỹ thuật Felix sử dụng, cũng như nhiều tính năng khác của Nmap.*

### Phim Saving the Human Race
*Hình 1.1. Trinity bắt đầu cuộc tấn công của mình*

![Trinity begins her assault](https://nmap.org/book/images/trinity-hacking-hd-crop-web.jpg)

Trinity đang gặp rắc rối lớn! Sau khi phát hiện ra thế giới mà chúng ta coi là thực lại thực chất là một “Matrix” ảo do các cỗ máy thống trị, Trinity quyết định phản kháng và giải phóng loài người khỏi sự nô lệ tinh thần này. Tệ hơn nữa, thuộc địa ngầm của những người đã được giải phóng (Zion) đang bị tấn công bởi 250.000 robot tuần tra người ngoài hành tinh đầy quyền lực. Hy vọng duy nhất của cô là phải vô hiệu hóa hệ thống cấp điện khẩn cấp cho 27 khối thành phố trong chưa đầy năm phút. Đội trước đã chết khi cố gắng làm việc này. Trong những khoảnh khắc tăm tối nhất của cuộc đời khi mọi hy vọng dường như đã mất hết, bạn nên làm gì? Dĩ nhiên là sử dụng Nmap! Nhưng chưa phải lúc đó.

Cô phải đánh bại hệ thống an ninh ngoại vi trước, vốn trên nhiều mạng bao gồm tường lửa và hệ thống phát hiện xâm nhập (IDS). Cô rất hiểu các kỹ thuật nâng cao để vượt qua những thiết bị này (sẽ được đề cập chi tiết trong chương sau của cuốn sách). Không may, các quản trị viên hệ thống điện khẩn cấp hiểu rõ không được kết nối hệ thống quan trọng này với Internet, dù gián tiếp. Không có kỹ thuật định tuyến nguồn hoặc giả mạo IP ID nào có thể giúp Trinity vượt qua lớp bảo mật “khoảng cách không khí” này. Suy nghĩ nhanh, cô nghĩ ra một kế hoạch thông minh gồm việc nhảy xe máy từ mái tòa nhà gần đó, đáp xuống chốt gác trạm điện và đánh bại tất cả lính bảo vệ. Kỹ thuật nâng cao này không được dạy trong bất kỳ sách hướng dẫn an ninh vật lý nào, nhưng lại rất hiệu quả. Nó thể hiện cách những hacker thông minh nghiên cứu và phát minh các cuộc tấn công riêng, thay vì luôn dùng lối tắt khai thác sẵn có của những kẻ script-kiddie.

Trinity chiến đấu tới phòng máy tính và ngồi xuống tại một terminal. Cô nhanh chóng xác định rằng mạng đang sử dụng dải địa chỉ riêng 10.0.0.0/8. Một lệnh ping tới địa chỉ mạng tạo ra phản hồi từ hàng chục máy. Một quét ping Nmap sẽ cho danh sách đầy đủ các máy có sẵn hơn, nhưng kỹ thuật broadcast đã tiết kiệm được vài giây quý giá. Rồi cô lấy ra Nmap[5]. Terminal cài bản 2.54BETA25. Phiên bản này rất cũ (2001) và kém hiệu quả hơn các phiên bản mới, nhưng Trinity không có thời gian để cài bản mới hơn từ tương lai. Công việc này cũng không lâu. Cô chạy lệnh **`nmap -v -sS -O 10.2.1.3`**. Lệnh này thực thi quét TCP SYN và nhận diện hệ điều hành trên 10.2.1.3 với đầu ra chi tiết. Host này dường như là một thảm họa an ninh — AIX 3.2 với hơn chục cổng mở. Đáng tiếc, đây không phải máy cô cần khai thác. Cô chạy lại lệnh với 10.2.2.2. Lần này hệ điều hành không được nhận diện (cô nên nâng cấp Nmap!) và chỉ mở cổng 22. Đây là dịch vụ quản trị mã hóa Secure Shell. Như bất kỳ nữ hacker xinh đẹp mặc đồ latex nào cũng biết, nhiều server SSH từ thời đó (2001) có lỗ hổng dễ khai thác trong bộ phát hiện tấn công bù trừ CRC32. Trinity lấy ra exploit viết hoàn toàn bằng assembly và dùng nó để thay đổi mật khẩu root của máy thành Z10N0101. Bình thường Trinity dùng mật khẩu an toàn hơn nhiều. Cô đăng nhập với quyền root và phát lệnh tắt hệ thống điện dự phòng khẩn cấp cho 27 khối thành phố, kịp lúc! Dưới đây là hình ảnh cảnh tượng đó:

**Hình 1.2. Trinity quét Matrix**

![Trinity scans the Matrix](https://nmap.org/book/images/trinity-nmapscreen-hd-crop-web.jpg)

Một video quay toàn bộ quá trình hack dưới dạng terminal-view có thể xem tại https://nmap.org/movies.html, trừ khi MPAA phát hiện ra và cử lính tuần tra hoặc luật sư đến với chúng ta.

## MadHat in Wonderland

Câu chuyện này khác với những câu chuyện trước ở chỗ nó thực sự là có thật. Được viết bởi người dùng và đóng góp thường xuyên cho Nmap, Lee “MadHat” Heath, nó mô tả cách ông nâng cấp và tùy chỉnh Nmap cho việc sử dụng hàng ngày trong một doanh nghiệp lớn. Theo đúng tinh thần mã nguồn mở, ông đã phát hành những script quý giá này trên [trang web](http://www.unspecific.com/nmap/) của mình. Các địa chỉ IP đã được thay đổi để bảo vệ danh tính công ty. Phần còn lại của mục này là lời của ông.

Sau khi dành vài thập kỷ học về máy tính và thăng tiến từ hỗ trợ kỹ thuật qua quản trị hệ thống và vào công việc mơ ước của tôi là nhân viên An ninh Thông tin cho một công ty Internet lớn, tôi thấy mình gặp một vấn đề. Tôi được giao toàn bộ trách nhiệm giám sát an ninh cho toàn bộ không gian IP của chúng tôi. Khi tôi bắt đầu vài năm trước, đó là gần 50,000 máy chủ trên toàn thế giới, và số này đã tăng gấp đôi kể từ đó.

Quét tất cả những máy này để tìm các lỗ hổng tiềm năng như một phần của đánh giá hàng tháng hoặc hàng quý đã đủ khó khăn, nhưng ban quản lý muốn việc đó được thực hiện hàng ngày. Kẻ tấn công sẽ không chờ một tuần hoặc một tháng để khai thác một lỗ hổng mới, nên tôi cũng không thể chờ lâu như vậy để tìm và vá nó.

Tìm kiếm các công cụ, tôi nhanh chóng chọn Nmap làm công cụ quét cổng. Nó được xem là công cụ quét tốt nhất, và tôi đã sử dụng nó nhiều năm để xử lý sự cố mạng và kiểm tra bảo mật. Tiếp theo tôi cần phần mềm tổng hợp kết quả Nmap và in ra sự khác biệt giữa các lần chạy. Tôi đã xem xét một số công cụ hiện có, bao gồm [Nlog](http://www.securiteam.com/tools/3T5QMQ0NFK.html) của HD Moore. Không may là không công cụ nào giám sát các thay đổi theo cách tôi mong muốn. Tôi phải biết bất cứ khi nào một router hoặc danh sách kiểm soát truy cập firewall bị cấu hình sai hoặc một máy chủ đang chia sẻ nội dung không phù hợp một cách công khai. Tôi cũng lo lắng về khả năng mở rộng của các giải pháp kia, nên quyết định tự mình giải quyết vấn đề.

Vấn đề đầu tiên xuất hiện là tốc độ. Mạng của chúng tôi nằm ở nhiều nơi trên thế giới, nhưng tôi chỉ được cung cấp một máy chủ duy nhất đặt tại Mỹ để thực hiện quét. Trong nhiều trường hợp, firewall giữa các site làm chậm đáng kể quá trình quét. Quét hết 100,000 máy mất hơn 30 giờ, điều này không thể chấp nhận được với quét hàng ngày. Vì vậy tôi viết một script gọi là nmap-wrapper chạy hàng chục tiến trình Nmap song song, giảm thời gian quét xuống còn 15 giờ, kể cả khi phát hiện hệ điều hành.

Vấn đề tiếp theo là xử lý lượng dữ liệu khổng lồ. Một cơ sở dữ liệu SQL có vẻ là cách tốt nhất để mở rộng và khai thác dữ liệu, nhưng tôi phải bỏ ý tưởng này vì áp lực thời gian. Phiên bản tương lai có thể sẽ hỗ trợ điều đó. Thay vào đó, tôi dùng một file phẳng để lưu kết quả quét mỗi dải địa chỉ lớp C mỗi ngày. Cách mạnh mẽ và mở rộng nhất để phân tích và lưu trữ thông tin này là định dạng XML của Nmap, nhưng tôi chọn định dạng “grepable” (-oG) vì nó dễ dàng phân tích bằng các script đơn giản. Thời gian quét từng máy cũng được lưu để phục vụ báo cáo. Điều này rất hữu ích khi quản trị viên cố gắng đổ lỗi cho scanner gây ra sự cố máy hoặc dịch vụ. Họ không thể khăng khăng rằng dịch vụ bị sự cố lúc 7:12 sáng khi tôi có bằng chứng quét diễn ra lúc 9:45 sáng.

Quá trình quét tạo ra rất nhiều dữ liệu, không có phương pháp truy cập tiện lợi. Công cụ **diff** chuẩn của Unix không đủ thông minh để báo chỉ những thay đổi tôi quan tâm, nên tôi viết một script Perl tên là nmap-diff để cung cấp báo cáo thay đổi hàng ngày. Ví dụ đầu ra điển hình được trình bày ở Ví dụ 1.4.

### Example 1.4. nmap-diff typical output

```python
> nmap-diff.pl -c3
  5 IPs showed changes

  10.12.4.8 (ftp-box.foocompany.biz)
         21/tcp   open   ftp
         80/tcp   open   http
        443/tcp   open   https
       1027/tcp   open   IIS
     + 1029/tcp   open   ms-lsa
      38292/tcp   open   landesk-cba 
  OS: Microsoft Windows Millennium Edition (Me)
      Windows 2000 Professional or Advanced Server
      or Windows XP

  10.16.234.3 (media.foocompany.biz)
         80/tcp   open   http
     +  554/tcp   open   rtsp
     + 7070/tcp   open   realserver

  192.168.10.186 (testbox.foocompany.biz)
    + 8082/tcp   open   blackice-alerts
  OS: Linux Kernel 2.4.0 - 2.5.20

  172.24.12.58 (mtafoocompany.biz)
    +   25/tcp   open   smtp 
  OS: FreeBSD 4.3 - 4.4PRERELEASE

  172.23.76.22 (media2.foocorp.biz)
         80/tcp   open   http
       1027/tcp   open   IIS
     + 1040/tcp   open   netsaint
       1755/tcp   open   wms 
       3372/tcp   open   msdtc
       6666/tcp   open   irc-serv
       7007/tcp   open   afs3-bos
  OS: Microsoft Windows Millennium Edition (Me)
      Windows 2000 Professional or Advanced Server
      or Windows XP
```

Ban lãnh đạo và nhân viên rất ấn tượng khi tôi trình diễn hệ thống mới này tại một hội thảo an ninh nội bộ công ty. Nhưng thay vì để tôi nghỉ ngơi với thành quả này, họ bắt đầu yêu cầu các tính năng mới. Họ muốn có số lượng máy chủ mail và web, ước tính sự tăng trưởng, và nhiều hơn nữa. Tất cả dữ liệu này đều có sẵn từ các lần quét, nhưng rất khó để truy cập. Vì vậy tôi tạo thêm một script Perl khác, nmap-report, giúp việc truy vấn dữ liệu dễ dàng hơn nhiều. Nó nhận các thông số như cổng mở hoặc hệ điều hành và tìm tất cả các hệ thống phù hợp trong một ngày nhất định.

Một vấn đề với cách tiếp cận giám sát an ninh này là nhân viên không phải lúc nào cũng đặt dịch vụ trên các cổng chính thức đã đăng ký với IANA. Ví dụ, họ có thể đặt máy chủ web trên cổng 22 (SSH) hoặc ngược lại. Khi tôi đang cân nhắc cách giải quyết vấn đề này, Nmap đã ra mắt hệ thống phát hiện dịch vụ và phiên bản nâng cao (xem Chương 7, Phát hiện Phiên bản Dịch vụ và Ứng dụng). nmap-report hiện có tính năng quét lại dùng phát hiện phiên bản để báo cáo các dịch vụ thực sự thay vì đoán dựa trên số cổng. Tôi hy vọng sẽ tích hợp sâu hơn tính năng phát hiện phiên bản trong các phiên bản tương lai. Ví dụ 1.5 cho thấy nmap-report liệt kê các máy chủ FTP.

### Example 1.5. nmap-report execution

```python
> nmap-report -p21 -rV
[...]
172.21.199.76 (ftp1.foocorp.biz)
   21/tcp   open   ssl|ftp Serv-U ftpd 4.0

192.168.12.56 (ftp2.foocorp.biz)
   21/tcp   open   ftp     NcFTPd

 192.168.13.130 (dropbox.foocorp.biz)
   21/tcp   open   ftp     WU-FTPD 6.00LS
```
Mặc dù chưa hoàn hảo, những script này đã chứng minh giá trị lớn trong việc giám sát các mạng lớn để phát hiện những thay đổi ảnh hưởng đến an ninh. Vì Nmap bản thân là mã nguồn mở, tôi nghĩ hợp lý khi cũng công khai các script của mình cho cộng đồng. Tôi đã cung cấp chúng miễn phí tại http://www.unspecific.com/nmap.

#### [1]: 
These IP addresses are actually registered to the United States Army Yuma Proving Ground, which is used to test a wide variety of artillery, missiles, tanks, and other deadly weapons. The moral is to be very careful about who you scan, lest you accidentally hit a highly sensitive network. The scan results in this story are not actually from this IP range.
#### [2]:
#### [3]:
#### [4]:
#### [5]: