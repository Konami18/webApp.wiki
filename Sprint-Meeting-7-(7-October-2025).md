# User story 14: Phát triển Refful API trong Laravel

**Miêu tả:**
* RESTful API là giao diện cho phép ứng dụng khác (web, mobile, frontend) gửi và nhận dữ liệu qua các phương thức HTTP như:
> * GET: lấy dữ liệu
> * POST: thêm dữ liệu
> * PUT: cập nhật dữ liệu
> * DELETE: xóa dữ liệu
* Laravel hỗ trợ sẵn các công cụ để tạo API nhanh, chuẩn REST, dễ mở rộng và quản lý.

**Code :**
* routes/api.php
```
use App\Http\Controllers\ProductController;
Route::apiResource('products', ProductController::class);
```
* app/Http/Controllers/ProductController.php
```
namespace App\Http\Controllers;

use App\Models\Product;
use Illuminate\Http\Request;

class ProductController extends Controller
{
    public function index() {
        return response()->json(Product::all());
    }

    public function store(Request $request) {
        $product = Product::create($request->all());
        return response()->json($product, 201);
    }

    public function show($id) {
        return response()->json(Product::findOrFail($id));
    }

    public function update(Request $request, $id) {
        $product = Product::findOrFail($id);
        $product->update($request->all());
        return response()->json($product);
    }

    public function destroy($id) {
        Product::destroy($id);
        return response()->json(null, 204);
    }
}
```
* app/Models/Product.php
```
namespace App\Models;
use Illuminate\Database\Eloquent\Model;

class Product extends Model {
    protected $fillable = ['name', 'price', 'description'];
}
```
**Demo :**


# User story 15: API Controller
**Miêu tả :**
API Controller: là controller chuyên xử lý dữ liệu API, trả về JSON thay vì giao diện

→ Dùng để tạo API cho web, mobile hoặc frontend (React, Vue, Flutter, …).

**Code :**
```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Http\JsonResponse;
use App\Models\User;

class apiController extends Controller
{
    public function jsonGetUser(): JsonResponse
    {
        $user = User::all();
        $jsonUser = json_decode(json: $user, associative: true);
        return response()->json(data: $jsonUser);
    }
}




```
**Demo:**


<img width="1920" height="1080" alt="wiki_w7" src="https://github.com/user-attachments/assets/a209127a-71a1-4a63-be08-9a0a96143745" />