# Infinity Dormitory - Hệ thống quản lý ký túc xá

Hệ thống quản lý ký túc xá toàn diện với 3 vai trò chính: Admin, Manager và Student.

## 🚀 Tính năng

### 👨‍💼 Admin
- Quản lý sinh viên (thêm, sửa, xóa, xem danh sách)
- Quản lý tòa nhà và phòng ở
- Quản lý đơn đăng ký KTX
- Quản lý học kỳ
- Quản lý quản lý viên (Manager)
- Phân phòng cho sinh viên

### 🏢 Manager (Quản lý tòa)
- Quản lý sinh viên trong tòa
- Quản lý cơ sở vật chất
- Xử lý yêu cầu sửa chữa
- Gửi thông báo
- Xem báo cáo doanh thu
- Quản lý hồ sơ cá nhân

### 🎓 Student (Sinh viên)
- Xem thông tin phòng ở
- Xem hóa đơn điện nước
- Gửi yêu cầu sửa chữa
- Nhận thông báo
- Quản lý hồ sơ cá nhân

## 📋 Yêu cầu hệ thống

- **Web Server**: Apache 2.4+
- **PHP**: 7.4 trở lên
- **Database**: MySQL 5.7+ hoặc MariaDB 10.4+
- **XAMPP/WAMP/MAMP** hoặc tương đương

## 🛠️ Cài đặt

### 1. Cài đặt XAMPP

Download và cài đặt XAMPP từ: https://www.apachefriends.org/

### 2. Clone/Copy dự án

```bash
# Copy dự án vào thư mục htdocs của XAMPP
cp -r Infinity-Dormitory C:/xampp/htdocs/
```

### 3. Tạo database

```bash
# Mở MySQL từ XAMPP Control Panel hoặc dùng command line
mysql -u root

# Tạo database
CREATE DATABASE infidorm CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
exit;
```

### 4. Import dữ liệu

```bash
# Import file SQL
mysql -u root --default-character-set=utf8mb4 infidorm < infidorm.sql
```

### 5. Cấu hình database

Mở file `database_connection.php` và kiểm tra thông tin kết nối:

```php
$host = "localhost";
$user = "root";
$pass = "";
$db   = "infidorm";
```

### 6. Khởi động dịch vụ

Trong XAMPP Control Panel:
- Start **Apache**
- Start **MySQL**

### 7. Truy cập ứng dụng

Mở trình duyệt và truy cập:
```
http://localhost/Infinity-Dormitory/
```

## 🔑 Tài khoản mặc định

### Admin
- URL: `http://localhost/Infinity-Dormitory/admin/login.php`
- Email: `admin@infidorm.com`
- Password: `123456`

### Manager
- URL: `http://localhost/Infinity-Dormitory/manager/login.php`
- Email: `manager@infidorm.com` hoặc `manager2@infidorm.com`
- Password: `123456`

### Student
- URL: `http://localhost/Infinity-Dormitory/student/login.php`
- Email: `s1@infidorm.com` đến `s19@infidorm.com`
- Password: `123456`

## 📁 Cấu trúc thư mục

```
Infinity-Dormitory/
├── admin/              # Module admin
│   ├── actions/        # Xử lý CRUD operations
│   ├── css/           # Styles cho admin
│   ├── js/            # JavaScript cho admin
│   ├── views/         # Giao diện admin
│   ├── login.php      # Đăng nhập admin
│   └── dashboard.php  # Trang chính admin
├── manager/           # Module manager
│   ├── api/           # API endpoints
│   ├── css/           # Styles cho manager
│   ├── js/            # JavaScript cho manager
│   ├── views/         # Giao diện manager
│   ├── login.php      # Đăng nhập manager
│   └── dashboard.php  # Trang chính manager
├── student/           # Module student
│   ├── api/           # API endpoints
│   ├── css/           # Styles cho student
│   ├── js/            # JavaScript cho student
│   ├── views/         # Giao diện student
│   ├── login.php      # Đăng nhập student
│   └── dashboard.php  # Trang chính student
├── auth/              # Xác thực và phân quyền
├── css/               # Global styles
├── errors/            # Trang lỗi (403, 404)
├── register/          # Module đăng ký KTX
├── database_connection.php  # Kết nối database
├── infidorm.sql       # Database schema và data
├── index.php          # Trang chủ
└── logout.php         # Đăng xuất
```

## 🗄️ Database

Database gồm 13 bảng chính:
- **USERS**: Tài khoản người dùng
- **STUDENT**: Thông tin sinh viên
- **MANAGER**: Thông tin quản lý
- **BLOCK**: Tòa nhà
- **ROOM**: Phòng ở
- **CONTRACT**: Hợp đồng thuê phòng
- **SEMESTER**: Học kỳ
- **FACILITY**: Cơ sở vật chất
- **PROBLEM**: Yêu cầu sửa chữa
- **REVENUE**: Doanh thu
- **UNIT**: Đơn vị tính (điện, nước)
- **REGIFORM**: Đơn đăng ký
- **NOTI**: Thông báo

## 🔧 Khắc phục sự cố

### Lỗi tiếng Việt hiển thị sai

Đảm bảo:
- Database charset: `utf8mb4`
- Collation: `utf8mb4_unicode_ci`
- File PHP có: `mysqli_set_charset($conn, "utf8mb4");`

### Không đăng nhập được

- Xóa cache trình duyệt (Ctrl + Shift + Delete)
- Thử trình duyệt ẩn danh
- Kiểm tra session.save_path trong php.ini

### Không thấy sinh viên

- Kiểm tra có học kỳ Active không
- Kiểm tra sinh viên có IS_ACTIVE = 1
- Kiểm tra có hợp đồng Active trong học kỳ hiện tại

## 📝 Ghi chú

- Password mặc định cho tất cả tài khoản: **123456**
- Đổi password sau khi triển khai thực tế
- Database tự động chuyển học kỳ khi đến ngày bắt đầu học kỳ mới
- Hệ thống hỗ trợ đa tòa nhà, mỗi tòa có 1 manager riêng

## 📄 License

Dự án được phát triển cho mục đích học tập và nghiên cứu.

## 👥 Liên hệ

Mọi thắc mắc vui lòng liên hệ qua email hoặc tạo issue trên repository.
