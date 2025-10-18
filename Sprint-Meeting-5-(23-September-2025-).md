# User story 11: CRUD
**Khái niệm**
* CRUD là viết tắt của 4 thao tác cơ bản khi làm việc với cơ sở dữ liệu:
> * C – Create: Thêm mới dữ liệu

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b6c39f54-0aaa-41f3-8fed-4abddf2d8a1b" />

> * R – Read: Đọc / truy xuất dữ liệu
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/8e65dce9-869d-4e54-b622-726520d2c81a" />

> * U – Update: Cập nhật dữ liệu
> * D – Delete: Xóa dữ liệu
* Trong Laravel, CRUD được thực hiện dễ dàng nhờ Eloquent ORM và Route – Controller – View

**Ví dụ trong Laravel**
* Route (web.php)
```
use App\Http\Controllers\ProductController;

Route::resource('products', ProductController::class);
```
* Controller (ProductController.php)
```
namespace App\Http\Controllers;
use App\Models\Product;
use Illuminate\Http\Request;

class ProductController extends Controller
{
    // READ: Hiển thị danh sách
    public function index() {
        $products = Product::all();
        return view('products.index', compact('products'));
    }

    // CREATE: Thêm mới
    public function store(Request $request) {
        Product::create($request->all());
        return redirect()->route('products.index');
    }

    // UPDATE: Cập nhật sản phẩm
    public function update(Request $request, $id) {
        $product = Product::find($id);
        $product->update($request->all());
        return redirect()->route('products.index');
    }

    // DELETE: Xóa sản phẩm
    public function destroy($id) {
        Product::destroy($id);
        return redirect()->route('products.index');
    }
}
```
* View (resources/views/products/index.blade.php)
```
<h1>Danh sách sản phẩm</h1>

@foreach($products as $product)
  <p>{{ $product->name }} - {{ $product->price }} VND</p>
@endforeach
```

# User Story 12 : Authentication
**Khái niệm :**
* Authentication (xác thực) là quy trình kiểm tra danh tính người dùng 
* Ví dụ : Khi người dùng đăng nhập bằng email + mật khẩu.
Hệ thống xác nhận: “Người này có thực sự là ai họ nói không?”
> * Nếu đúng → cho phép truy cập.
> * Nếu sai → từ chối truy cập.
*  Authentication ≠ Authorization
> * Authentication: Ai đang đăng nhập vào hệ thống?
> * Authorization: Người đó được làm gì trong hệ thống?

**Cách hoạt động Authentication trong Laravel**
* Khi người dùng đăng nhập:
>  * Laravel kiểm tra thông tin trong bảng users (mặc định).
>  * Nếu đúng, Laravel tạo session hoặc token lưu trạng thái đăng nhập.
>  * Mỗi request sau đó đều được kiểm tra bằng middleware auth.
* Laravel hỗ trợ nhiều “guard” (bộ xác thực):
> * web → dùng session (cho web)
> * api → dùng token (cho API)