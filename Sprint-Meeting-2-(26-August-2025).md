# User story 2 : Laravel
## 1. Giới thiệu về Laravel
Laravel là một framework của PHP – tức là một “bộ khung” giúp lập trình viên xây dựng website nhanh hơn, dễ hơn và có tổ chức hơn.
Nó được xây dựng dựa trên Symfony, và hoạt động theo mô hình MVC (Model – View – Controller), giúp chia tách rõ ràng:
* Model: quản lý dữ liệu và kết nối cơ sở dữ liệu
* View: hiển thị giao diện cho người dùng
* Controller: xử lý logic, điều khiển dữ liệu và luồng xử lý
## 2. Các tính năng nổi bật của Laravel
* Cấu trúc MVC: Giúp tách biệt logic, giao diện và dữ liệu → mã dễ quản lý, dễ bảo trì.
* Eloquent ORM: Làm việc với cơ sở dữ liệu bằng cú pháp hướng đối tượng, không cần viết SQL thuần.
* Blade Template Engine: Tạo giao diện linh hoạt, dễ hiểu, có thể chèn mã PHP gọn gàng vào HTML.
* Routing & Middleware: Quản lý đường dẫn web, xử lý yêu cầu trước khi đến Controller.
* Migration & Seeder: Quản lý và cập nhật cấu trúc, dữ liệu mẫu trong cơ sở dữ liệu tiện lợi.
* Bảo mật cao: Tích hợp sẵn các cơ chế chống tấn công như CSRF, XSS và SQL Injection.
* Công cụ Artisan CLI: Hỗ trợ tạo model, controller, migration nhanh bằng dòng lệnh.
* Cộng đồng & Package phong phú: Dễ mở rộng tính năng và có nhiều tài nguyên học tập.
## 3. Thiết lập môi trường phát triển Laravel
### **Tạo myWeb sử dụng laravel framework (sử dụng compose)** 
**1. Cài đặt các công cụ cần thiết**
* PHP (phiên bản ≥ 8.0)
* Composer: Trình quản lý gói cho PHP (dùng để cài Laravel và các thư viện liên quan).
* Web server: Apache hoặc Nginx (thường dùng XAMPP, Laragon).
* Cơ sở dữ liệu: MySQL, MariaDB, hoặc SQLite.
* Code Editor: Visual Studio Code hoặc PHPStorm.

**2. Cài đặt Laravel**
* Mở terminal và chạy lệnh:
``` 
composer create-project laravel/laravel ten_du_an
```
* Hoặc cài đặt toàn cục:
```
composer global require laravel/installer
laravel new ten_du_an
```
**3. Chạy ứng dụng**
* Di chuyển vào thư mục dự án:
```
cd ten_du_an
```
* Khởi động server:
```
php artisan serve
```
* Truy cập trình duyệt tại địa chỉ:
```
http://localhost:8000
```
**4. Cấu hình môi trường (.env)**
* File .env chứa các thiết lập hệ thống:
```
APP_NAME=Laravel
APP_ENV=local
APP_KEY=base64:...
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_DATABASE=ten_csdl
DB_USERNAME=root
DB_PASSWORD=
```