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
_**> * 1 – Nhiều (One to Many)**_
_**> * Nhiều – Nhiều (Many to Many)**_
_**> * 1 – 1 (One to One)**_
* Tương tác dữ liệu dễ dàng qua Eloquent: truy vấn, thêm, xóa, cập nhật,...