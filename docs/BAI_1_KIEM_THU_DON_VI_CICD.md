# Bài tập 1: Kiểm thử đơn vị, hồi quy và CI/CD

**Hệ thống:** UniPortal  
**Hình thức:** Nhóm, mỗi nhóm một repository GitHub và một laptop trình chiếu  
**Phạm vi kiểm thử:** Chỉ kiểm thử đơn vị bằng PHPUnit. Các ca nhóm viết đặt trong `tests/Regression`; các ví dụ sẵn có nằm ở `tests/Unit`.

## 1. Kịch bản

Ở phiên bản A, hệ thống đã có đăng ký học phần và tính học phí nhưng một số quy tắc tính toán sai. Nhóm viết unit test từ [đặc tả bài 1](SRS_BAI_1_DON_VI_CICD.md), chạy để ghi nhận FAIL, sửa năm module được giao và chạy lại PASS. GitHub Actions chạy lại bộ unit test khi nhóm push nhánh `fix/...`; PR chỉ được merge khi check đạt. Laptop trình chiếu cập nhật `main` thành phiên bản B.

Ở giai đoạn 2, nhóm bổ sung **Xuất phiếu đăng ký học phần**. Mã giai đoạn này có một module thuần `RegistrationSlipCreditPolicy::evaluate(array $credits)` để kiểm thử đơn vị quy tắc tổng tín chỉ và điều kiện xuất phiếu. Nhóm viết unit test mới, chạy lại toàn bộ bộ hồi quy cũ, push nhánh `feature/...`; sau khi CI đạt và merge, laptop trình chiếu cập nhật thành phiên bản C có nút Xuất phiếu.

Các bài trong `tests/Integration` và `tests/Feature` không thuộc sản phẩm kiểm thử của bài này; workflow `regression.yml` của bài chỉ chạy `tests/Unit` và `tests/Regression`. Nhóm vẫn quan sát giao diện để chứng minh chức năng mới đã xuất hiện sau khi merge.

## 2. Giai đoạn 1: thiết kế unit test và sửa lỗi

1. Đọc đặc tả các module `CreditLoadPolicy`, `ScheduleConflictChecker`, `TuitionCalculator`, `PrerequisiteChecker` và `InstallmentCalculator`. Năm file mẫu tương ứng trong `tests/Unit` chỉ minh họa cách gọi hàm và truyền dữ liệu; nhóm tự thiết kế thêm test case trong `tests/Regression`.
2. Với từng test case, ghi rõ hàm, tham số đầu vào, kết quả mong đợi và quy tắc nguồn. Chạy trên máy cá nhân. Lưu log của những ca FAIL và đối chiếu với đặc tả.
3. Sửa các module có lỗi được giao: giới hạn **30 tín chỉ**, hai lịch **tiếp giáp không trùng**, danh sách học phần tiên quyết thiếu **không trùng mã**, trừ **toàn bộ số dư học phí đã đóng thừa**, và chia phần dư học phí cho **các đợt đầu**.
4. Chạy lại `tests/Unit` và `tests/Regression`. Chỉ push nhánh `fix/<ten-nhom>` sau khi các test trong phạm vi đạt. Theo dõi Actions, PR, merge vào `main` và bản B trên laptop trình chiếu.

Không đổi test mong đợi để hợp thức hóa kết quả sai. Không chuyển `LAB_DEFECT_PACK` sang `reference` chỉ để có kết quả PASS.

## 3. Giai đoạn 2: thêm chức năng và chạy hồi quy

1. Cập nhật `main`, tạo nhánh `feature/<ten-nhom>-xuat-phieu`.
2. Trước khi nhận mã tính năng, thiết kế unit test cho `RegistrationSlipCreditPolicy::evaluate(array $credits)` theo [đặc tả](SRS_BAI_1_DON_VI_CICD.md). Hàm nhận danh sách tín chỉ của các đăng ký còn hiệu lực của **một sinh viên trong một học kỳ**; dữ liệu đã được chọn lọc trước khi gọi hàm. Sinh viên tự chọn dữ liệu test và kết quả mong đợi.
3. Nhận gói mã `phase2` từ giảng viên, đặt file đúng vị trí theo [hướng dẫn bài 1](HUONG_DAN_BAI_1_CICD.md). Kiểm tra nút Xuất phiếu và nội dung file tải về trên máy cá nhân.
4. Chạy lại toàn bộ `tests/Unit` và `tests/Regression`, gồm test cũ và test mới. Push nhánh tính năng, theo dõi CI, PR, merge và bản C trên laptop trình chiếu. Nếu check FAIL, bản C chưa được cập nhật.

## 4. Sản phẩm nộp

1. Bảng test case đơn vị với ID, quy tắc nguồn, dữ liệu, kết quả mong đợi và kết quả thực tế.
2. Mã PHPUnit do nhóm viết trong `tests/Regression` và log FAIL trước sửa, PASS sau sửa ở giai đoạn 1.
3. Mã sửa năm module và mã giai đoạn 2, test mới cho `RegistrationSlipCreditPolicy`, log chạy lại toàn bộ unit test.
4. Hai PR, kết quả GitHub Actions và minh chứng laptop trình chiếu ở các phiên bản A, B, C.

## 5. Tiêu chí đánh giá

| Nội dung | Tỷ trọng |
|---|---:|
| Test case đơn vị bám đặc tả, có dữ liệu và kết quả mong đợi rõ ràng | 25% |
| Minh chứng FAIL → sửa đúng năm module → PASS | 25% |
| Test đơn vị cho module giai đoạn 2 và chạy lại bộ hồi quy | 20% |
| Hai lượt CI, PR, tự merge và laptop cập nhật đúng thời điểm | 20% |
| Mã nộp và hướng dẫn chạy lại | 10% |
