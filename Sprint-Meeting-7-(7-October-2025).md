# User story 14: Phát triển Refful API trong Laravel

Miêu tả:
Phát triển RESTful API trong Laravel là việc xây dựng hệ thống backend có khả năng cung cấp, quản lý và trao đổi dữ liệu theo chuẩn REST thông qua Laravel — giúp các ứng dụng khác (web, mobile, IoT, v.v.) có thể tương tác với server một cách dễ dàng, hiệu quả và an toàn.

code:
# 📘 apiController

Đây là controller dùng để lấy danh sách `User` và trả về dữ liệu dạng JSON.

## 💡 Mã nguồn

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
Demo:
<img width="1920" height="1080" alt="wiki_w7" src="https://github.com/user-attachments/assets/a209127a-71a1-4a63-be08-9a0a96143745" />






User story 15: API Controller

Miêu tả:


code:



Demo