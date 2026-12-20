# Đặc tả bài 1: Kiểm thử đơn vị và giai đoạn 2 CI/CD

**Hệ thống:** UniPortal  
**Phạm vi:** Các module thuần của đăng ký học phần, học phí và quy tắc xuất phiếu. Mỗi module nhận tham số trực tiếp, trả kết quả hoặc ngoại lệ theo hợp đồng dưới đây.

Các yêu cầu `CR`, `SC`, `PR`, `TF` dùng cho giai đoạn 1. `InstallmentCalculator` cũng thuộc bộ kiểm thử đơn vị. Các yêu cầu `EP` dùng cho module mới ở giai đoạn 2. Nghiệp vụ xuất phiếu trên giao diện được mô tả ở cuối để nhóm quan sát khi laptop trình chiếu cập nhật.

## 1. Giới hạn tín chỉ

Hợp đồng của module:

```php
CreditLoadPolicy::evaluate(int $currentCredits, int $requestedCredits): array
```

`currentCredits` là tổng tín chỉ đang đăng ký trong học kỳ; `requestedCredits` là tín chỉ của học phần muốn thêm. Kết quả gồm `allowed`, `code`, `current_credits`, `requested_credits`, `total_credits`, `max_credits`.

| Mã | Yêu cầu |
|---|---|
| CR01 | `currentCredits` phải không âm và `requestedCredits` phải lớn hơn 0. Dữ liệu ngoài miền này trả `allowed=false`, `code=REG_CREDIT_INPUT`. |
| CR02 | `total_credits` bằng `currentCredits + requestedCredits`; `max_credits` luôn bằng 30. |
| CR03 | Nếu tổng tín chỉ không vượt 30, trả `allowed=true`, `code=null`. Nếu vượt 30, trả `allowed=false`, `code=REG_CREDIT_LIMIT`. |

## 2. Trùng lịch học

Hợp đồng của module:

```php
ScheduleConflictChecker::hasConflict(array $registeredSlots, array $candidate): bool
```

Mỗi lịch có `weekday` (ngày trong tuần), `start_time` và `end_time` (dạng `HH:mm` hoặc `HH:mm:ss`). Giờ kết thúc phải sau giờ bắt đầu.

| Mã | Yêu cầu |
|---|---|
| SC01 | Trả `true` khi lịch muốn thêm giao thời gian với ít nhất một lịch đã đăng ký trong cùng ngày. |
| SC02 | Trả `false` khi khác ngày hoặc hai khoảng thời gian không giao nhau. Hai lịch chỉ tiếp giáp tại cùng một thời điểm bắt đầu/kết thúc được xem là không trùng. |
| SC03 | Thời gian sai định dạng hoặc khoảng thời gian không hợp lệ làm phát sinh `InvalidArgumentException`. |

## 3. Học phần tiên quyết

`PrerequisiteChecker::missingCourseIds(array $requiredCourseIds, array $passedCourseIds): array` nhận trực tiếp hai danh sách mã học phần. `isSatisfied` nhận cùng hai tham số và trả `bool`; module không truy vấn dữ liệu sinh viên.

| Mã | Yêu cầu |
|---|---|
| PR01 | Chỉ thỏa điều kiện khi mọi học phần tiên quyết đều nằm trong danh sách đã đạt. Danh sách tiên quyết rỗng được xem là thỏa. |
| PR02 | Danh sách học phần còn thiếu không chứa mã trùng lặp, kể cả khi đầu vào có giá trị lặp. |

## 4. Học phí và số dư đã đóng thừa

Hợp đồng của module:

```php
TuitionCalculator::calculate(int $credits, int $creditBalance = 0): array
```

`creditBalance` là số tiền sinh viên đóng dư và được xem là đã thanh toán trước. Kết quả có `base`, `creditBalance`, `total`; đơn vị tiền là đồng Việt Nam.

| Mã | Yêu cầu |
|---|---|
| TF01 | Đơn giá là 450.000 đồng cho mỗi tín chỉ. `base = max(0, credits) × 450.000`. Không áp dụng học bổng hoặc giảm khác. |
| TF02 | Toàn bộ `max(0, creditBalance)` được trừ khỏi `base`, không làm tròn số dư theo mệnh giá. `total = max(0, base − max(0, creditBalance))`. |
| TF03 | Giá trị âm của `credits` hoặc `creditBalance` được tính là 0. `total` không được âm. |

## 5. Chia học phí thành các đợt

`InstallmentCalculator::split(int $totalAmount, int $numberOfInstallments): array` nhận tổng tiền không âm và số đợt từ 1 đến 12; giá trị ngoài miền làm phát sinh `InvalidArgumentException`. Danh sách trả về có tổng bằng chính xác `totalAmount`. Nếu chia không hết, phần dư được cộng lần lượt vào các đợt đầu, tối đa một đồng mỗi đợt.

## 6. Quy tắc tín chỉ khi xuất phiếu (giai đoạn 2)

```php
RegistrationSlipCreditPolicy::evaluate(array $credits): array
```

`credits` là danh sách số tín chỉ nguyên không âm của những đăng ký `active` đã được chọn đúng sinh viên và học kỳ. Hàm không truy vấn cơ sở dữ liệu. Kết quả có `allowed` (bool), `code` (string hoặc null), `totalCredits` (int), `maxCredits` (int).

| Mã | Yêu cầu |
|---|---|
| EP01 | `totalCredits` bằng tổng các phần tử `credits`; `maxCredits` luôn là 30. |
| EP02 | Danh sách rỗng trả `allowed=false`, `code=REG_EXPORT_EMPTY`. |
| EP03 | Nếu tổng lớn hơn 30, trả `allowed=false`, `code=REG_EXPORT_CREDIT_LIMIT`. |
| EP04 | Danh sách không rỗng và tổng không vượt 30 trả `allowed=true`, `code=null`. |

## 7. Hành vi quan sát trên giao diện ở giai đoạn 2

Chức năng này chỉ có ở **giai đoạn 2**. Trang **Đăng ký của tôi** hiển thị tên học kỳ đăng ký một lần tại tiêu đề phía trên danh sách và có một nút **Xuất phiếu đăng ký** cho học kỳ đó.

| Mã | Yêu cầu |
|---|---|
| EX01 | Chỉ sinh viên đã đăng nhập được xuất phiếu. Dữ liệu phiếu lấy theo sinh viên trong phiên đăng nhập, không theo mã sinh viên do trình duyệt cung cấp. |
| EX02 | Phiếu chỉ gồm những đăng ký `active` của sinh viên đó trong học kỳ được yêu cầu. Đăng ký `cancelled`, đăng ký của sinh viên khác và đăng ký ở học kỳ khác không xuất hiện. |
| EX03 | Phiếu có tên học kỳ ở đầu, mã sinh viên, họ tên, ngày xuất, từng dòng gồm số thứ tự, mã lớp, mã môn, tên môn, số tín chỉ và dòng tổng tín chỉ. Các dòng học phần sắp theo thứ tự đăng ký. |
| EX04 | Nếu không có học phần có hiệu lực trong học kỳ, hệ thống không tạo file và hiển thị lý do **“Học kỳ này chưa có học phần đang đăng ký.”**; mã nghiệp vụ là `REG_EXPORT_EMPTY`. |
| EX05 | Nếu tổng tín chỉ của các dòng xuất vượt 30, hệ thống không tạo file và hiển thị lý do vượt giới hạn; mã nghiệp vụ là `REG_EXPORT_CREDIT_LIMIT`. Tổng tín chỉ không vượt 30 được phép xuất. |
| EX06 | Khi hợp lệ, hệ thống tải về file HTML tên `phieu-dang-ky-<ma-hoc-ky>.html`. File có thể mở, in hoặc lưu thành PDF từ trình duyệt. |
| EX07 | Thao tác xuất phiếu chỉ đọc dữ liệu; không tạo, hủy hoặc sửa đăng ký, hóa đơn, thanh toán hay số dư học phí. |

Hệ thống chọn dữ liệu đăng ký theo sinh viên và học kỳ trước khi gọi `RegistrationSlipCreditPolicy`. Nhóm kiểm thử tự động **module thuần** nêu trên bằng PHPUnit; việc mở trang và kiểm tra file xuất là minh chứng demo cho luồng CI/CD.
