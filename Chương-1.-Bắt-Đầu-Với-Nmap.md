| [Trang chính](https://github.com/lehoangthan-cyberlab/nmap-study-project/wiki/Ch%C6%B0%C6%A1ng-1.-B%E1%BA%AFt-%C4%90%E1%BA%A7u-V%E1%BB%9Bi-Nmap) / Chương 1. Bắt Đầu Với Nmap |
|-----------------------------------------------------------------------------------------------|

📘 *Bản gốc tiếng Anh: [Nmap Book - Preface](https://nmap.org/book/preface.html)* 
# Chương 1. Bắt Đầu Với Nmap

## Mục Lục
1. Giới Thiệu
2. Tổng Quan và Minh Họa về Nmap
   1. Avatar Online
   2. Cứu Loài Người
   3. MadHat trong Xứ Sở Kỳ Diệu
3. Các Giai Đoạn Của Một Lần Quét Nmap
4. Vấn Đề Pháp Lý
   1. Quét Cổng Không Hợp Pháp Có Phải Là Tội Phạm Không?
   2. Quét Cổng Có Thể Làm Hỏng Máy Tính/Mạng Của Mục Tiêu Không?
   3. Bản Quyền Nmap
5. Lịch Sử và Tương Lai của Nmap
   1. Lịch Sử Nmap
   2. Tương Lai Của Nmap

## Giới Thiệu

**Nmap** (“Network Mapper”) là một công cụ mã nguồn mở miễn phí dùng để khám phá mạng và kiểm tra bảo mật. Nmap rất hữu ích cho các quản trị viên hệ thống và mạng trong các công việc như kiểm kê mạng, quản lý lịch trình nâng cấp dịch vụ và giám sát thời gian hoạt động của máy chủ hoặc dịch vụ. Nmap sử dụng các gói IP thô theo cách mới để xác định các máy chủ có sẵn trên mạng, các dịch vụ (tên ứng dụng và phiên bản) mà các máy chủ này cung cấp, hệ điều hành (và các phiên bản hệ điều hành) mà chúng đang chạy, loại bộ lọc gói tin/firewall đang sử dụng và hàng chục đặc điểm khác. Nó được thiết kế để quét các mạng lớn nhanh chóng, nhưng cũng hoạt động tốt khi quét các máy chủ đơn lẻ. Nmap chạy trên tất cả các hệ điều hành máy tính chính và cả các phiên bản dòng lệnh và đồ họa đều có sẵn.

Chương này sử dụng những câu chuyện hư cấu để cung cấp cái nhìn tổng quan về Nmap và cách nó thường được sử dụng. Một phần quan trọng về vấn đề pháp lý giúp người dùng tránh (hoặc ít nhất nhận thức được) các tình huống sử dụng gây tranh cãi có thể dẫn đến việc hủy tài khoản ISP hoặc thậm chí các cáo buộc dân sự và hình sự. Nó cũng đề cập đến các rủi ro khi làm hỏng các máy tính từ xa, cũng như những vấn đề linh tinh như giấy phép mã nguồn mở của Nmap (dựa trên **GNU GPL**) và bản quyền.
