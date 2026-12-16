HỆ THỐNG QUẢN LÝ SỰ KIỆN/CÂU LẠC BỘ SINH VIÊN

1. Giới thiệu đề tài

* Học phần: Lập trình Web
* Chủ đề: Chủ đề 6 - Hệ thống quản lý sự kiện/Câu lạc bộ sinh viên.
* Số lượng thành viên: 5 thành viên.

Xây dựng cổng thông tin cho câu lạc bộ hoặc khoa nhằm công bố sự kiện, nhận đăng ký tham gia, điểm danh và thống kê số lượng người tham gia.

Hệ thống hỗ trợ quản lý hoạt động câu lạc bộ, giúp sinh viên dễ dàng tìm kiếm, theo dõi và đăng ký các sự kiện.

2. Công nghệ sử dụng

* Frontend: HTML, CSS, JavaScript.
* Backend: PHP.
* Database: MySQL.
* Kết nối cơ sở dữ liệu: PDO.
* Kiến trúc: MVC.
* Xử lý dữ liệu bất đồng bộ: JavaScript Fetch API.
* Môi trường chạy local: XAMPP.
* Công cụ lập trình: Visual Studio Code.

3. Các chức năng chính

3.1. Quản lý câu lạc bộ và sự kiện

* Thêm, xem, sửa, xóa thông tin câu lạc bộ.
* Quản lý thông tin sự kiện.
* Quản lý thông báo sự kiện.

3.2. Quản lý đăng ký tham gia

* Cho phép thành viên đăng ký sự kiện.
* Cho phép thành viên hủy đăng ký.
* Quản lý số lượng chỗ còn lại.
* Ngăn chặn đăng ký trùng lặp.

3.3. Điểm danh và thống kê

* Điểm danh người tham gia sự kiện.
* Chỉ cho phép điểm danh người đã đăng ký hợp lệ.
* Thống kê số lượng người đăng ký theo sự kiện.

3.4. Tìm kiếm và lọc

* Tìm kiếm sự kiện.
* Lọc theo thời gian.
* Lọc theo câu lạc bộ.
* Lọc theo trạng thái sự kiện.

3.5. Quản lý người tham gia

* Hiển thị danh sách người đăng ký.
* Quản lý thông tin người tham gia.
* Hỗ trợ ban tổ chức theo dõi tình trạng đăng ký.

3.6. Xử lý dữ liệu bằng Fetch API

* Xây dựng Endpoint JSON phục vụ đăng ký sự kiện.
* Cập nhật điểm danh bằng Fetch API.

4. Vai trò người dùng

Vai trò Chức năng
Khách/Thành viên Xem sự kiện, đăng ký tham gia
Ban tổ chức Tạo sự kiện, quản lý đăng ký và điểm danh
Admin Quản lý câu lạc bộ, tài khoản và toàn bộ sự kiện

5. Quy tắc nghiệp vụ

* Không cho phép đăng ký sau hạn hoặc khi sự kiện đã đầy/đóng.
* Một người không được đăng ký trùng sự kiện.
* Chỉ ban tổ chức của câu lạc bộ hoặc Admin được sửa sự kiện.
* Chỉ người đăng ký hợp lệ mới được điểm danh.
* Người dùng chỉ được hủy đăng ký của mình trước thời hạn.

6. Cấu trúc thư mục dự kiến

lap-trinh-web-nhom/
│
├── README.md
├── about.php
│
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
│
├── app/
│   ├── controllers/
│   ├── models/
│   └── views/
│
├── config/
│   └── database.php
│
├── database/
│
└── public/
    └── index.php

7. Hướng dẫn cài đặt và chạy project local

Bước 1: Chuẩn bị môi trường

Cài đặt:

* XAMPP.
* Visual Studio Code.
* Git.

Bước 2: Lấy mã nguồn

Clone repository về máy:

git clone <LINK_REPOSITORY_NHOM>

Hoặc tải mã nguồn bằng chức năng Download ZIP trên GitHub.

Bước 3: Đưa project vào XAMPP

Sao chép thư mục project vào:

C:\xampp\htdocs\

Bước 4: Khởi động dịch vụ

Mở XAMPP Control Panel và nhấn Start tại:

* Apache.
* MySQL.

Bước 5: Thiết lập cơ sở dữ liệu

1. Truy cập http://localhost/phpmyadmin.
2. Tạo cơ sở dữ liệu cho dự án.
3. Import file SQL trong thư mục database nếu dự án đã có file dữ liệu.
4. Cấu hình thông tin kết nối cơ sở dữ liệu trong file config/database.php theo môi trường máy tính.

Bước 6: Chạy chương trình

Mở trình duyệt và truy cập:

http://localhost/lap-trinh-web-nhom/public/

8. Danh sách màn hình tối thiểu

* Danh sách sự kiện.
* Chi tiết sự kiện.
* Đăng ký của tôi.
* Dashboard ban tổ chức.
* Quản lý người tham gia.
* Điểm danh.
* Thống kê.

9. Kịch bản demo

1. Ban tổ chức tạo sự kiện có giới hạn 2 chỗ.
2. Hai thành viên đăng ký tham gia.
3. Thành viên thứ ba đăng ký và bị từ chối do sự kiện đã đầy.
4. Ban tổ chức điểm danh một người tham gia.
5. Xem thống kê số lượng đăng ký và điểm danh.

10. Kiểm thử hệ thống

Các tình huống kiểm thử chính:

1. Đăng ký sự kiện còn chỗ thành công.
2. Đăng ký trùng bị từ chối.
3. Sự kiện hết hạn không nhận đăng ký.
4. Sự kiện đủ chỗ không nhận thêm người.
5. Người không thuộc ban tổ chức không được sửa sự kiện.
6. Điểm danh người chưa đăng ký bị từ chối.
7. Fetch cập nhật số chỗ còn lại chính xác.
8. Hủy đăng ký sai hoặc vi phạm CSRF bị từ chối.

⸻

Repository: [https://github.com/chauanh07tq-design/lap-trinh-web-prj]

Học phần: Lập trình Web
