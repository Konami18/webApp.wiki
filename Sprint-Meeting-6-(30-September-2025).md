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

**Các nơi thường dùng @csrf**
* Đăng nhập: login.blade.php
* Đăng ký: register.blade.php
* Đăng xuất: logout.blade.php
* Form thêm/sửa/xóa dữ liệu CRUD

## Validation
**Validation là gì?**

Validation (xác thực dữ liệu) là quá trình kiểm tra tính hợp lệ của dữ liệu đầu vào trước khi lưu vào CSDL hoặc xử lý.

→ Dùng để ngăn người dùng nhập sai, thiếu, hoặc dữ liệu không hợp lệ.

**Cách Laravel Validation hoạt động**

Laravel có sẵn hệ thống kiểm tra dữ liệu tự động qua:
* Controller
* Request riêng (FormRequest)
* Validator thủ công
**Cách dùng phổ biến nhất (trong Controller)**
```
public function store(Request $request)
{
    $validated = $request->validate([
        'name'  => 'required|min:3|max:100',
        'email' => 'required|email|unique:users',
        'age'   => 'nullable|integer|min:18',
    ]);

    // Nếu hợp lệ, tiếp tục xử lý
    User::create($validated);
    return redirect()->back()->with('success', 'Thêm người dùng thành công');
}
```
