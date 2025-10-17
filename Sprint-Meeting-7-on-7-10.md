User Story 14: Phát triển RESTful API trong Laravel
1. Miêu tả (What is it?)

RESTful API (Representational State Transfer API) là giao diện lập trình ứng dụng cho phép các hệ thống khác nhau giao tiếp với nhau thông qua giao thức HTTP.
Trong Laravel, RESTful API giúp xây dựng các endpoint cho phép CRUD (Create, Read, Update, Delete) dữ liệu mà không cần giao diện web.
Các route thường trả về dữ liệu dạng JSON để client (web, mobile app, Postman, v.v.) có thể sử dụng.

Ví dụ: API quản lý danh sách người dùng, sản phẩm, bài viết...

User Story 15: API Controller
#1. Miêu tả (What is it?)

API Controller là một loại controller chuyên biệt trong Laravel dùng để xử lý các yêu cầu từ API (Application Programming Interface).
Nó chịu trách nhiệm nhận request, gọi logic xử lý (model/service) và trả về dữ liệu ở dạng JSON cho client (web, mobile app, Postman, v.v.).

Khác với các controller thông thường, API Controller không trả về view (HTML) mà chỉ trả về dữ liệu JSON hoặc mã phản hồi HTTP.
2. Code 
//
public function jsonGetUser(): JsonResponse
{
    // Lấy tất cả dữ liệu từ bảng users (thông qua model User)
    $user = User::all();

    // Giải mã JSON (mặc dù thực tế $user chưa phải JSON nên dòng này là thừa)
    $jsonUser = json_decode(json: $user, associative: true);

    // Trả dữ liệu về dạng JSON cho client
    return response()->json(data: $jsonUser);
}
