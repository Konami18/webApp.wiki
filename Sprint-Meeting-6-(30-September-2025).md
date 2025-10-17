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

<img width="1224" height="449" alt="image" src="https://github.com/user-attachments/assets/d2160950-7ef1-47c7-ad18-cbcb9be6894a" />
