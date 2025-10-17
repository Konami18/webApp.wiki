- nội dung môn học
- code bằng framework nào 
- cách tính điểm, cách học hiệu quả
- nội dung thi giữa kỳ, cuối kỳ
- làm quen với code php , lavarel
- cài môi trường code
- điều kiện học trên coursera
# User Story 1: PHP
##  1. Giới thiệu PHP
PHP là một ngôn ngữ lập trình mã nguồn mở, chuyên dùng để phát triển ứng dụng web động.
Khi người dùng truy cập trang web, server sẽ chạy mã PHP, sau đó trả về kết quả là HTML/CSS/JS cho trình duyệt.
Dễ học, cú pháp gần giống C, Java.
Tích hợp tốt với CSDL MySQL,MongoDB…
Nhiều thư viện/framework hỗ trợ
Framework Laravel giúp tăng tốc phát triển web.

## 2. Cú pháp
* Thẻ PHP : Mã phải bắt đầu `<?php...?>`
* Dấu chấm phẩy : Mọi câu lệnh phải kết thúc bằng ;.
* Biến : Bắt buộc phải bắt đầu bằng $ (ví dụ: $ten_bien = "giá trị";).
* Xuất dữ liệu : Sử dụng echo hoặc print để hiển thị nội dung ra trình duyệt.
* Khối lệnh : Sử dụng { } cho các cấu trúc điều kiện (if, else) hoặc hàm.

## 3.Cấu trúc điều khiển
### if-else
Dùng để kiểm tra điều kiện và thực hiện hành động nếu điều kiện đúng
```
$age = 18;

if ($age >= 18) {
    echo "Đủ tuổi đăng ký tài khoản!";
} else {
    echo "Chưa đủ tuổi!";
}
```
### switch-case
Dùng để so sánh 1 biến với nhiều giá trị khác nhau, thay cho nhiều if – else if
```
switch ($day) {
    case "Monday":
        echo "Hôm nay là Thứ Hai";
        break;
    case "Tuesday":
        echo "Hôm nay là Thứ Ba";
        break;
    default:
        echo "Không rõ ngày!";
}
```
### vòng lặp
1. for (Biết trước số lần lặp)
```
for ($i = 1; $i <= 5; $i++) {
    echo "Lần lặp thứ $i <br>";
}
```
2. While (Lặp khi điều kiện còn đúng)
```
$i = 1;
while ($i <= 5) {
    echo "Giá trị hiện tại: $i <br>";
    $i++;
}
```
3.Do...while (Chạy ít nhất 1 lần, sau đó mới kiểm tra điều kiện)
```
$i = 1;
do {
    echo "Số: $i <br>";
    $i++;
} while ($i <= 5);
```
4. Foreach (Duyệt qua mảng hoặc danh sách dữ liệu)
```
$users = ["An", "Bình", "Cường"];

foreach ($users as $user) {
    echo "Xin chào, $user <br>";
}
```
## 4.Hàm
* Định nghĩa hàm
```
function tinhChuVi($canh) {
    return $canh * 4;
}

echo tinhChuVi(5); // 20
```
* Hàm có tham số mặc định
```
function tinhDienTich($dai, $rong = 10) {
    return $dai * $rong;
}

echo tinhDienTich(5); // 50
```

## 5. Vai trò của PHP trong phát triển ứng dụng Web
* Tạo trang web động:
* Giúp hiển thị nội dung thay đổi theo dữ liệu (ví dụ: tin tức, sản phẩm, tài khoản người dùng...)
* Xử lý logic phía server:
* Thực hiện tính toán, kiểm tra, xử lý form, xác thực người dùng trước khi gửi kết quả về trình duyệt
* Kết nối cơ sở dữ liệu (CSDL):
* Lưu trữ và truy xuất dữ liệu từ MySQL, PostgreSQL... thông qua Eloquent ORM trong Laravel
* Quản lý người dùng:
* Xử lý đăng ký, đăng nhập, phân quyền (admin, user), bảo vệ các chức năng riêng tư
* Bảo mật:
* Hỗ trợ mã hóa mật khẩu, chống SQL Injection, CSRF, XSS và các lỗ hổng phổ biến
* Xây dựng hệ thống lớn:
* Laravel có kiến trúc MVC, giúp chia nhỏ chức năng, dễ mở rộng, dễ bảo trì và làm việc nhóm
# 2 n Sprint Meeting on 26 August 2025
# user story 1
# user story 2
# tạo webapp sử dụng lavarel framework 
