# User story 14: Phát triển Refful API trong Laravel

**Miêu tả:**
* RESTful API là giao diện cho phép ứng dụng khác (web, mobile, frontend) gửi và nhận dữ liệu qua các phương thức HTTP như:
> * GET: lấy dữ liệu
> * POST: thêm dữ liệu
> * PUT: cập nhật dữ liệu
> * DELETE: xóa dữ liệu
* Laravel hỗ trợ sẵn các công cụ để tạo API nhanh, chuẩn REST, dễ mở rộng và quản lý.

code:
# User story 15: API Controller
API Controller: là controller chuyên xử lý dữ liệu API, trả về JSON thay vì giao diện

→ Dùng để tạo API cho web, mobile hoặc frontend (React, Vue, Flutter, …).

## Mã nguồn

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