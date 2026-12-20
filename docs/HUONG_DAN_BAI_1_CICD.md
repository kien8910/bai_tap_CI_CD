# Hướng dẫn kỹ thuật bài 1: Kiểm thử đơn vị và CI/CD

Tài liệu này hướng dẫn thao tác. Nhóm tự thiết kế test case và dữ liệu từ [đặc tả bài 1](SRS_BAI_1_DON_VI_CICD.md). Giảng viên phát mã `phase1` sau khi nhóm lưu bằng chứng FAIL và phát `phase2` sau PR đầu tiên.

Repository nhóm và hai workflow `.github/workflows/regression.yml`, `.github/workflows/auto-pr.yml` đã được giảng viên chuẩn bị. Workflow kiểm tra `tests/Unit` và `tests/Regression`; sinh viên theo dõi kết quả trong Actions.

## 1. Chuẩn bị máy cá nhân

```powershell
git clone https://github.com/OWNER/REPOSITORY.git C:\student-portal-client
cd C:\student-portal-client
composer install
Copy-Item .env.example .env
php artisan key:generate
git switch -c fix/ten-nhom
New-Item -ItemType Directory -Force tests/Regression | Out-Null
```

Unit test của bài này không dùng MySQL. Đọc các file `tests/Unit/*Test.php` để biết cú pháp PHPUnit và cách gọi hàm; tự chọn thêm dữ liệu và viết test mới trong `tests/Regression/*Test.php` bằng `PHPUnit\Framework\TestCase`. Mỗi file phải kết thúc bằng `Test.php`. Chạy:

```powershell
php artisan test tests/Unit
php artisan test tests/Regression
```

Lưu log FAIL và đối chiếu với đặc tả. Không sao chép mã sửa trước bước này.

## 2. Áp dụng mã sửa giai đoạn 1

Giảng viên phát thư mục `phase1` sau khi nhóm có bằng chứng FAIL. Giả sử giải nén gói tại `C:\class-handout`, chạy từ thư mục dự án:

```powershell
$handout = 'C:\class-handout'
Copy-Item "$handout\phase1\app\Services\CreditLoadPolicy.php" app\Services\CreditLoadPolicy.php -Force
Copy-Item "$handout\phase1\app\Services\ScheduleConflictChecker.php" app\Services\ScheduleConflictChecker.php -Force
Copy-Item "$handout\phase1\app\Services\PrerequisiteChecker.php" app\Services\PrerequisiteChecker.php -Force
Copy-Item "$handout\phase1\app\Services\TuitionCalculator.php" app\Services\TuitionCalculator.php -Force
Copy-Item "$handout\phase1\app\Services\InstallmentCalculator.php" app\Services\InstallmentCalculator.php -Force
php artisan test tests/Unit
php artisan test tests/Regression
```

Kiểm tra `git diff`, rồi commit và push nhánh:

```powershell
git add app/Services tests/Regression
git commit -m "Fix unit rules and add regression tests"
git push -u origin fix/ten-nhom
```

Xem **Actions → Regression**, PR và check `regression`. Nếu FAIL, sửa trên máy cá nhân rồi push lại cùng nhánh. Khi PR được merge, laptop trình chiếu cập nhật `main` thành phiên bản B.

## 3. Áp dụng giai đoạn 2

Sau khi nhánh sửa lỗi đã merge:

```powershell
git switch main
git pull --ff-only origin main
git switch -c feature/ten-nhom-xuat-phieu
```

Viết unit test mới cho `RegistrationSlipCreditPolicy::evaluate(array $credits)` trong `tests/Regression`, theo hợp đồng `EP01–EP04`. Không sửa hoặc xóa test giai đoạn 1. Sau khi giảng viên phát `phase2`, sao chép sáu file sau:

```powershell
$handout = 'C:\class-handout'
Copy-Item "$handout\phase2\app\Services\RegistrationSlipCreditPolicy.php" app\Services\RegistrationSlipCreditPolicy.php
Copy-Item "$handout\phase2\app\Services\RegistrationSlipService.php" app\Services\RegistrationSlipService.php
Copy-Item "$handout\phase2\app\Http\Controllers\RegistrationSlipController.php" app\Http\Controllers\RegistrationSlipController.php
Copy-Item "$handout\phase2\resources\views\registrations\slip.blade.php" resources\views\registrations\slip.blade.php
Copy-Item "$handout\phase2\routes\web.php" routes\web.php -Force
Copy-Item "$handout\phase2\resources\views\registrations\index.blade.php" resources\views\registrations\index.blade.php -Force
```

Nếu nhóm đã sửa `routes/web.php` hoặc trang đăng ký, xem `git diff` và chèn route/nút thay vì ghi đè thay đổi của nhóm. Chạy lại **tất cả** unit test:

```powershell
php artisan test tests/Unit
php artisan test tests/Regression
php artisan route:list --name=registrations.export
```

Để quan sát giao diện trên máy cá nhân, cấu hình `.env` với MySQL ứng dụng, chạy `php artisan migrate --seed` trên **database thử nghiệm riêng**, rồi `php artisan serve`. Đăng nhập bằng tài khoản mẫu và mở **Đăng ký của tôi → Xuất phiếu đăng ký**. Việc quan sát giao diện là minh chứng tính năng đã xuất hiện; bộ kiểm thử tự động của bài này chỉ là unit test.

```powershell
git add app/Services/RegistrationSlipCreditPolicy.php app/Services/RegistrationSlipService.php app/Http/Controllers/RegistrationSlipController.php resources/views/registrations routes/web.php tests/Regression
git commit -m "Add registration slip with unit regression tests"
git push -u origin feature/ten-nhom-xuat-phieu
```

Sau khi Actions đạt và PR được merge, laptop trình chiếu cập nhật `main` thành phiên bản C.

## 4. Quan sát laptop trình chiếu

Sau mỗi PR được merge, chờ laptop trình chiếu cập nhật `main`, rồi tải lại trang web để quan sát phiên bản B hoặc C. Nếu Actions hoặc PR chưa đạt, laptop vẫn ở phiên bản trước. Ghi ảnh màn hình và commit tương ứng vào báo cáo nhóm.
