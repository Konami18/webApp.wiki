# User Story 13
## Session
**Session là gì?**

Session (phiên làm việc) là nơi lưu trữ tạm thời thông tin người dùng trên server trong suốt quá trình họ sử dụng website.
→ Dùng để “nhớ” ai đang đăng nhập, giỏ hàng, quyền truy cập, v.v.

**Ứng dụng**
* Ghi nhớ trạng thái đăng nhập.
* Lưu thông tin người dùng, giỏ hàng.
* Hỗ trợ chức năng Authentication và Authorization.

**Cách hoạt động**
1. Người dùng truy cập website → Server tạo Session ID.
2. Trình duyệt lưu ID đó trong cookie.
3. Mỗi lần gửi yêu cầu, trình duyệt gửi lại ID → Server biết người đó là ai.

**Trong PHP**
```
session_start();
$_SESSION['username'] = 'PhamDuy';
echo $_SESSION['username'];
session_destroy();
```
**Trong Laravel**
* Lưu: session(['key' => 'value']);
* Lấy: session('key');
* Xóa: Session::forget('key');
* Xóa hết: Session::flush();

Driver lưu trữ có thể là: file, database, redis, …

## CSRF
**Mục đích**

CSRF token dùng để bảo vệ các form POST/PUT/DELETE khỏi tấn công giả mạo yêu cầu (Cross-Site Request Forgery)

**Cách hoạt động**
* Laravel tự sinh token CSRF và lưu trong session/cookie của người dùng.
* Khi gửi form, token đó được gửi kèm để xác thực yêu cầu là hợp lệ.
* Nếu token sai hoặc thiếu → Laravel chặn request (lỗi 419 | Page Expired).