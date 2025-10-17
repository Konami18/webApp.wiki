* ____Route: định nghĩa đường dẫn web.____
* ____Controller: xử lý logic.____
* ____View: hiển thị giao diện.____
> → Cả 3 kết hợp tạo thành mô hình MVC trong Laravel.
***

# User Story 5: Route (Ai sẽ xử lý?)
**Định nghĩa:**
* Là thành phần định nghĩa đường dẫn (URL) mà người dùng truy cập.
* Khi người dùng gõ một URL, Route sẽ quyết định hàm hoặc Controller nào được gọi để xử lý yêu cầu đó.

**Chức năng:**
* Xác định URL → hành động cần thực hiện.
* Chuyển dữ liệu từ người dùng đến Controller.

**Ví dụ 👍 **
```
// File: routes/web.php
Route::get('/hello', function () {
    return 'Xin chào Laravel!';
});
```
Khi truy cập http://localhost:8000/hello, trình duyệt sẽ hiển thị:
Xin chào Laravel!

# User story 6: Controller ( Xử lý như thế nào?)
**Định nghĩa:**
* Là nơi xử lý logic ứng dụng — nhận yêu cầu từ Route, thao tác dữ liệu (Model) và gửi kết quả cho View.

**Chức năng:**
* Tách riêng phần xử lý logic ra khỏi Route.
* Giúp mã dễ bảo trì, dễ mở rộng theo mô hình MVC.

**Ví dụ:**
* Tạo Controller:
```
php artisan make:controller HelloController
```
* Trong file app/Http/Controllers/HelloController.php:
```
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class HelloController extends Controller
{
    public function index() {
        return view('hello', ['name' => 'Laravel']);
    }
}
```
* Cập nhật Route:
```
Route::get('/hello', [App\Http\Controllers\HelloController::class, 'index']);
```
# User story 7: View (Hiển thị kết quả ra sao?)
**Định nghĩa:**
* Là phần giao diện người dùng (UI) — nơi hiển thị nội dung web.
* Laravel dùng Blade Template Engine để viết View gọn hơn.

**Ví dụ:**
* Tạo file resources/views/hello.blade.php
```
<!DOCTYPE html>
<html>
<head>
    <title>Chào Laravel</title>
</head>
<body>
    <h1>Xin chào, {{ $name }}!</h1>
</body>
</html>
```