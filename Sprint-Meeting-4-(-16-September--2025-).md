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
# User Story 9: Migration
**Khái niệm**
* Migration là công cụ trong Laravel giúp tạo, chỉnh sửa và quản lý cấu trúc cơ sở dữ liệu (Database) bằng mã PHP.
* Được xem như “phiên bản hóa” CSDL (Database Version Control).
* Giúp nhiều lập trình viên làm việc nhóm dễ dàng mà không cần chia sẻ file SQL thủ công.

**Chức năng**
* Tạo bảng (table), cột (column), khóa chính – khóa ngoại.
* Cập nhật hoặc xóa cấu trúc bảng khi cần.
* Đồng bộ CSDL giữa các môi trường phát triển.
* Kết hợp tốt với Seeder để thêm dữ liệu mẫu.

**Ví dụ :**
* Tạo file migration:
```
php artisan make:migration create_users_table
```
* Trong file database/migrations/..._create_users_table.php:
```
public function up(): void
{
    Schema::create('users', function (Blueprint $table) {
        $table->id();
        $table->string('name');
        $table->string('email')->unique();
        $table->timestamps();
    });
}

public function down(): void
{
    Schema::dropIfExists('users');
}
```
* Chạy lệnh để tạo bảng trong database:
```
php artisan migrate
```
# User story 10: Eloquent ORM
**Khái niệm**
* Eloquent ORM là hệ thống quản lý đối tượng – quan hệ (Object Relational Mapping) tích hợp sẵn trong Laravel.
* Giúp làm việc với cơ sở dữ liệu bằng cú pháp hướng đối tượng (OOP) thay vì viết câu lệnh SQL thủ công.
* Mỗi Model trong Laravel tương ứng với một bảng trong Database.

**Chức năng**
* Tương tác dữ liệu: thêm, sửa, xóa, truy vấn dữ liệu một cách dễ dàng.
* Quản lý mối quan hệ giữa các bảng:
> * hasOne (1–1)
> * hasMany (1–Nhiều)
> * belongsToMany (Nhiều–Nhiều)
* Hỗ trợ truy vấn nhanh qua cú pháp ngắn gọn: where(), find(), create(), update(), delete().
* Giúp mã dễ đọc, dễ bảo trì và giảm lỗi khi thao tác CSDL.

**Ví dụ**
* Model: app/Models/Product.php
```
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Product extends Model
{
    protected $fillable = ['name', 'price'];
}
```
* Thao tác với Eloquent:
```
// Thêm sản phẩm mới
Product::create(['name' => 'Laptop', 'price' => 15000000]);

// Lấy tất cả sản phẩm
$products = Product::all();

// Tìm sản phẩm theo id
$product = Product::find(1);

// Cập nhật sản phẩm
$product->price = 14000000;
$product->save();

// Xóa sản phẩm
Product::destroy(1);
```