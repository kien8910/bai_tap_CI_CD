# UniPortal – mã khởi đầu bài 1

Đây là ứng dụng Laravel dùng cho bài **Kiểm thử đơn vị và CI/CD**. Bản này chưa có chức năng Xuất phiếu đăng ký học phần và còn các lỗi có chủ đích trong những module được giao. Đọc [đề bài](docs/BAI_1_KIEM_THU_DON_VI_CICD.md), [đặc tả](docs/SRS_BAI_1_DON_VI_CICD.md) và [hướng dẫn](docs/HUONG_DAN_BAI_1_CICD.md) trước khi viết test.

## Chạy unit test

Cần PHP 8.3 trở lên và Composer 2. Tại thư mục này:

```powershell
composer install
Copy-Item .env.example .env
php artisan key:generate
php artisan test tests/Unit
```

Nhóm tự viết các test mới trong `tests/Regression/*Test.php`, dùng `PHPUnit\Framework\TestCase`. Khi đã có file test mới:

```powershell
php artisan test tests/Regression
```

Hai lệnh test trên không cần MySQL. Muốn mở giao diện để xem phiên bản A/B/C, cấu hình MySQL ứng dụng trong `.env`, chạy `php artisan migrate --seed` trên database mới rồi `php artisan serve`.

Mã sửa giai đoạn 1 và mã Xuất phiếu giai đoạn 2 được giảng viên phát sau các mốc trong đề bài; không lấy chúng từ nhánh `main` ban đầu.
