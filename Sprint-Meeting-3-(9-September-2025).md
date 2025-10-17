* ____Route: định nghĩa đường dẫn web.____
* ____Controller: xử lý logic.____
* ____View: hiển thị giao diện.____
> → Cả 3 kết hợp tạo thành mô hình MVC trong Laravel.
***

# User Story 5: Route
** Định nghĩa:**
* Là thành phần định nghĩa đường dẫn (URL) mà người dùng truy cập.
* Khi người dùng gõ một URL, Route sẽ quyết định hàm hoặc Controller nào được gọi để xử lý yêu cầu đó.
** Chức năng:**
* Xác định URL → hành động cần thực hiện.
* Chuyển dữ liệu từ người dùng đến Controller.
Ví dụ : 
```
// File: routes/web.php
Route::get('/hello', function () {
    return 'Xin chào Laravel!';
});
```
Khi truy cập http://localhost:8000/hello, trình duyệt sẽ hiển thị:
Xin chào Laravel!