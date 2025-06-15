| [Trang chính](https://github.com/lehoangthan-cyberlab/nmap-study-project/wiki/) / Lời nói đầu |
|-----------------------------------------------------------------------------------------------|

📘 *Bản gốc tiếng Anh: [Nmap Book - Preface](https://nmap.org/book/preface.html)* 

## Tóm tắt nội dung chương
> Chương này trình bày các cách cài đặt Nmap trên các hệ điều hành phổ biến, bao gồm Linux, Windows và macOS. Ngoài ra, hướng dẫn biên dịch từ mã nguồn cũng được đề cập.
---

# Lời nói đầu

## **Mục lục**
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




