1. Route
Route là tuyến đường ánh xạ giữa một URL (hoặc request từ client) và hành động xử lý trong ứng dụng.
Chức năng
Quyết định URL nào sẽ gọi tới Controller hoặc một Closure function.
Cho phép gắn thêm middleware, tham số, và ràng buộc dữ liệu.

2. Controller
Định nghĩa
Controller là class PHP trong app/Http/Controllers/, chịu trách nhiệm xử lý logic của ứng dụng.
Là cầu nối giữa Route (yêu cầu) và View (giao diện).
Chức năng
Nhận dữ liệu từ request (URL, form, API).
Gọi Model để truy xuất cơ sở dữ liệu.
Xử lý business logic (tính toán, validate…).
Trả dữ liệu về View hoặc JSON (nếu API).

3.View
Định nghĩa
View là file giao diện (thường .blade.php) trong resources/views/.
Chứa HTML + Blade Template để hiển thị dữ liệu cho người dùng.
Chức năng
Hiển thị dữ liệu mà Controller gửi sang.
Tách biệt phần giao diện với phần logic.
Hỗ trợ Blade Template