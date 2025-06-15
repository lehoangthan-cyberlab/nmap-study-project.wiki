| [Trang chính](https://github.com/lehoangthan-cyberlab/nmap-study-project/wiki/) / Lời nói đầu |
|-----------------------------------------------------------------------------------------------|

📘 *Bản gốc tiếng Anh: [Nmap Book - Preface](https://nmap.org/book/preface.html)* 

# Tóm tắt nội dung chương
> Chương này trình bày các cách cài đặt Nmap trên các hệ điều hành phổ biến, bao gồm Linux, Windows và macOS. Ngoài ra, hướng dẫn biên dịch từ mã nguồn cũng được đề cập.
---

# **Mục lục**
1. [Giới Thiệu](#giới-thiệu)
2. [Đối Tượng Người Đọc và Cấu Trúc](#đối-tượng-người-đọc-và-cấu-trúc)
3. [Quy Ước](#quy-ước)
4. [Tài Nguyên Khác](#tài-nguyên-khác)
5. [Yêu Cầu Nhận Xét](#yêu-cầu-nhận-xét)
6. [Lời Cảm Ơn](#lời-cảm-ơn)
   - [Công Nghệ Sử Dụng Để Tạo Ra Cuốn Sách Này](#công-nghệ-sử-dụng-để-tạo-ra-cuốn-sách-này)
7. [Tham Khảo TCP/IP](#tham-khảo-tcpip)

---

## Giới Thiệu
Vào ngày 1 tháng 9 năm 1997, tôi đã phát hành một công cụ quét bảo mật có tên là **Nmap** trong số báo thứ 51 của tạp chí Phrack. Mục tiêu của tôi là hợp nhất các công cụ quét cổng chuyên dụng đang bị phân mảnh thành một công cụ miễn phí mạnh mẽ và linh hoạt, cung cấp giao diện đồng nhất và triển khai hiệu quả tất cả các kỹ thuật quét cổng thực tế. Lúc đó, Nmap chỉ bao gồm ba tệp (chưa đầy 2,000 dòng mã nguồn) và chỉ hỗ trợ hệ điều hành **Linux**. Nó được viết ra cho mục đích cá nhân của tôi và được phát hành với hy vọng rằng người khác cũng sẽ thấy nó hữu ích.

Từ những khởi đầu khiêm tốn đó, và nhờ vào sức mạnh của phát triển mã nguồn mở, **Nmap** đã phát triển trở thành công cụ quét bảo mật mạng phổ biến nhất trên thế giới, với hàng triệu người dùng trên toàn cầu. Qua các năm, **Nmap** tiếp tục bổ sung các chức năng nâng cao như phát hiện hệ điều hành từ xa, phát hiện phiên bản/dịch vụ, và **Nmap Scripting Engine**. Hiện nay, nó hỗ trợ tất cả các nền tảng chính của **Unix**, **Windows** và **Mac OS** với cả giao diện dòng lệnh và giao diện đồ họa. Các tạp chí như **Linux Journal**, **Info World**, **LinuxQuestions.Org**, và **Codetalker Digest** đã công nhận **Nmap** là "công cụ bảo mật của năm". Nó thậm chí còn xuất hiện trong chín bộ phim, bao gồm **The Matrix Reloaded**, **The Girl with the Dragon Tattoo**, **The Bourne Ultimatum**, và **Die Hard 4**.

**Nmap** (“**Network Mapper**”) là một công cụ miễn phí và mã nguồn mở dành cho khám phá mạng và kiểm tra bảo mật. Nhiều quản trị viên hệ thống và mạng cũng thấy nó hữu ích cho các tác vụ như quản lý kho tài sản mạng, quản lý lịch nâng cấp dịch vụ, và giám sát thời gian hoạt động của máy chủ hoặc dịch vụ. **Nmap** sử dụng các gói **IP** thô theo những cách mới để xác định các máy chủ có sẵn trên mạng, các dịch vụ (tên và phiên bản ứng dụng) mà các máy chủ này đang cung cấp, hệ điều hành (và phiên bản **OS**) mà chúng đang chạy, loại bộ lọc gói/bức tường lửa đang được sử dụng, và hàng chục đặc điểm khác. Nó được thiết kế để quét các mạng lớn một cách nhanh chóng, nhưng cũng hoạt động tốt khi quét các máy chủ đơn lẻ.

Mặc dù **Nmap** vô cùng mạnh mẽ, nó cũng rất phức tạp. Hơn 100 tùy chọn dòng lệnh cung cấp khả năng biểu đạt cho các chuyên gia mạng, nhưng có thể gây khó khăn cho người mới bắt đầu. Một số tùy chọn của nó thậm chí chưa bao giờ được tài liệu hóa. Cuốn sách này tài liệu hóa tất cả các tính năng của **Nmap** và, quan trọng hơn, dạy cách sử dụng chúng hiệu quả nhất. Việc viết cuốn sách này đã mất gần bốn năm, với việc liên tục cập nhật khi **Nmap** phát triển.

Cuốn sách này được dành tặng cho cộng đồng người dùng và nhà phát triển **Nmap**. Sự đam mê, ý tưởng, bản vá, yêu cầu tính năng, tranh cãi, báo cáo lỗi, và những lời phàn nàn vào ban đêm của các bạn đã hình thành nên **Nmap** như ngày hôm nay.

— **Gordon "Fyodor" Lyon** <fyodor@nmap.org>

---

## Đối Tượng Người Đọc và Cấu Trúc

Cuốn sách này tài liệu hóa công cụ quét bảo mật Nmap miễn phí, từ các kiến thức cơ bản về quét cổng dành cho người mới bắt đầu đến các kỹ thuật tạo gói tin được sử dụng bởi các hacker nâng cao. Nó sẽ hữu ích cho người dùng Nmap (hoặc những người có ý định sử dụng Nmap) ở tất cả các cấp độ kinh nghiệm.

Bắt đầu với các kiến thức cơ bản, cuốn sách này cung cấp một cái nhìn tổng quan về **Nmap** thông qua ví dụ trong Chương 1. Tiếp theo, Chương 2 sẽ hướng dẫn cách tải về, biên dịch và cài đặt **Nmap**. Các chương từ 3 đến 5 sẽ đề cập đến các tính năng theo thứ tự mà bạn có thể sử dụng khi thực hiện kiểm tra xâm nhập. Đầu tiên là phát hiện máy chủ ("quét ping"), để xác định các máy chủ có sẵn trên mạng. Sau đó, quét cổng sẽ được trình bày chi tiết. Trong Chương 5, tất cả các kỹ thuật quét của **Nmap** sẽ được mô tả, kèm theo lời khuyên và ví dụ. Quét một mạng lớn có thể mất khá nhiều thời gian, vì vậy Chương 6 sẽ cung cấp các lời khuyên tối ưu hóa hiệu suất. Chương 7 sẽ mô tả chi tiết về việc phát hiện phiên bản dịch vụ và ứng dụng, trong đó **Nmap** sẽ truy vấn các cổng để xác định chính xác những gì đang chạy thay vì chỉ đoán dựa trên số cổng. Chương 8 sẽ giới thiệu một trong những tính năng được yêu thích nhất của **Nmap**: phát hiện hệ điều hành từ xa. Chương 9 sẽ giải thích về **Nmap Scripting Engine (NSE)**, cho phép người dùng viết (và chia sẻ) các script đơn giản để tự động hóa một loạt các tác vụ mạng. Chương yêu thích của tôi là Chương 10: **Phát hiện và phá vỡ tường lửa và hệ thống phát hiện xâm nhập**. Để cân bằng, sau đó sẽ là một chương về cách phòng thủ chống lại các cuộc quét của **Nmap**. Chương 12 sẽ cung cấp tài liệu đầy đủ về Zenmap, giao diện đồ họa đa nền tảng của **Nmap** và trình xem kết quả. Hai chương tiếp theo sẽ đề cập đến các định dạng xuất dữ liệu và tệp dữ liệu. Bốn chương cuối cùng là tài liệu tham khảo cho toàn bộ gia đình công cụ: **Nmap**, **Ndiff**, **Ncat**, và **Nping**. Đây là các tài nguyên nhanh chóng để tra cứu các tùy chọn dòng lệnh cụ thể hoặc tóm tắt tính năng ngắn gọn.

Rải rác trong cuốn sách là các hướng dẫn chi tiết về việc thực hiện các tác vụ thông dụng như quét mạng để tìm một cổng TCP mở cụ thể hoặc phát hiện điểm truy cập không dây bằng cách quét từ phía có dây. Đầu tiên, mỗi vấn đề sẽ được mô tả, sau đó một giải pháp hiệu quả sẽ được cung cấp. Một phần thảo luận cuối cùng sẽ mô tả giải pháp chi tiết hơn và có thể cung cấp các giải pháp thay thế và cái nhìn sâu sắc về các vấn đề tương tự.

---

## Quy Ước

Kết quả của **Nmap** được sử dụng xuyên suốt cuốn sách này để minh họa các nguyên lý và tính năng. Kết quả này thường được chỉnh sửa để cắt bỏ những dòng không liên quan đến nội dung đang được trình bày. Các thông tin về ngày/thời gian và số phiên bản in ra bởi **Nmap** thường bị loại bỏ, vì một số độc giả cảm thấy chúng gây phân tâm. Thông tin nhạy cảm như tên máy chủ, địa chỉ **IP** và địa chỉ **MAC** có thể bị thay đổi hoặc xóa bỏ. Các thông tin khác có thể bị cắt hoặc dòng văn bản được bao lại sao cho vừa vặn với trang in. Những chỉnh sửa tương tự cũng được thực hiện đối với kết quả của các ứng dụng khác. Ví dụ 1 cung cấp cái nhìn về khả năng của **Nmap** đồng thời minh họa cách định dạng kết quả đầu ra.

### Ví Dụ 1. Một lần quét Nmap điển hình

```python
# nmap -A -T4 scanme.nmap.org

Starting Nmap ( https://nmap.org )
Nmap scan report for scanme.nmap.org (64.13.134.52)
Host is up (0.034s latency).
Not shown: 994 filtered ports
PORT      STATE  SERVICE VERSION
22/tcp    open   ssh     OpenSSH 4.3 (protocol 2.0)
| ssh-hostkey: 1024 60:ac:4d:51:b1:cd:85:09:12:16:92:76:1d:5d:27:6e (DSA)
|_2048 2c:22:75:60:4b:c3:3b:18:a2:97:2c:96:7e:28:dc:dd (RSA)
53/tcp    open   domain
70/tcp    closed gopher
80/tcp    open   http    Apache httpd 2.2.3 ((CentOS))
| http-methods: Potentially risky methods: TRACE
|_See https://nmap.org/nsedoc/scripts/http-methods.html
|_html-title: Go ahead and ScanMe!
113/tcp   closed auth
31337/tcp closed Elite
Device type: general purpose
Running: Linux 2.6.X
OS details: Linux 2.6.18 (CentOS 5.4)
Network Distance: 10 hops

TRACEROUTE (using port 113/tcp)
HOP RTT      ADDRESS
[Cut first eight hops for brevity]
9   20.29 ms xe6-2.core1.svk.layer42.net (69.36.239.221)
10  19.58 ms scanme.nmap.org (64.13.134.52)

Nmap done: 1 IP address (1 host up) scanned in 25.97 seconds
```

### Quy Ước Định Dạng Đặc Biệt

Định dạng đặc biệt được sử dụng cho một số token nhất định, chẳng hạn như tên tệp và lệnh ứng dụng. Bảng 1 trình bày các quy ước định dạng phổ biến nhất.

### Bảng 1. Quy Ước Định Dạng
| Loại Token          | Ví Dụ                                                       |
|---------------------|-------------------------------------------------------------|
| **Chuỗi văn bản**    | Tôi cảm thấy phấn khích hơn với các cổng ở trạng thái mở hơn là các cổng báo cáo là đóng hoặc bị lọc. |
| **Tùy chọn dòng lệnh** | Một trong những tùy chọn mạnh mẽ nhưng ít được hiểu đúng của **Nmap** là `--packet-trace`. |
| **Tên tệp**          | Sử dụng tùy chọn `-iL` với tên tệp đầu vào như `C:\net\dhcp-leases.txt` hoặc `/home/h4x/hosts-to-pwn.lst`. |
| **Nhấn mạnh**        | Sử dụng **Nmap** từ máy tính công tác hoặc trường học để tấn công các ngân hàng và mục tiêu quân sự là một ý tưởng tồi. |
| **Lệnh ứng dụng**    | **Trinity** đã quét **Matrix** với lệnh `nmap -v -sS -O 10.2.2.2`. |
| **Biến thay thế**    | Giả sử `<source>` là máy tính đang chạy **Nmap** và `<target>` là microsoft.com. |

