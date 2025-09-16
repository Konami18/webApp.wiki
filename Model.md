model
là một class, là kiểu 1 đối tg
đối tượng được miêu tả thông qua các biến thành viên và các phương thức hoạt động
ví dụ khách hàng, phim

code 
class KhachHang extends Model {
    protected $table = 'khach_hang';
    protected $fillable = ['ten', 'email', 'so_dien_thoai'];
}

