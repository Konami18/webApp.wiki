# User story 8: Database Model
**Khái niệm:**
* Database Model (Model cơ sở dữ liệu) là phần trung gian giữa ứng dụng và cơ sở dữ liệu.
* Mỗi Model đại diện cho một bảng (table) trong cơ sở dữ liệu.
* Thông qua Model, bạn có thể thêm, sửa, xóa, truy vấn dữ liệu mà không cần viết câu lệnh SQL.
* Laravel sử dụng Eloquent ORM để quản lý Model → giúp thao tác dữ liệu dễ hiểu và nhanh chóng hơn.

**Chức năng:**
* Liên kết với bảng dữ liệu tương ứng (ví dụ: Model User liên kết với bảng users).
* Định nghĩa thuộc tính (các cột trong bảng).
* Xây dựng quan hệ giữa các bảng:
> * 1 – Nhiều (One to Many)
> * Nhiều – Nhiều (Many to Many)
> * 1 – 1 (One to One)
* Tương tác dữ liệu dễ dàng qua Eloquent: truy vấn, thêm, xóa, cập nhật,...

**Ví dụ:**
* Tạo Model cho bảng products bằng lệnh:
```
php artisan make:model Product
```
* File: app/Models/Product.php
```
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Product extends Model
{
    use HasFactory;

    // Cột có thể gán dữ liệu hàng loạt
    protected $fillable = ['name', 'price', 'description'];
}
```
**Ví dụ thao tác với Model**
```
// Lấy tất cả sản phẩm
$products = Product::all();

// Thêm sản phẩm mới
Product::create(['name' => 'Laptop', 'price' => 15000000, 'description' => 'Máy tính xách tay']);

// Cập nhật sản phẩm
$product = Product::find(1);
$product->price = 14000000;
$product->save();

// Xóa sản phẩm
Product::destroy(1);
```