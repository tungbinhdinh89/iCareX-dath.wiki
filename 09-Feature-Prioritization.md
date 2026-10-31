# 09 — Impact–Effort Matrix và ưu tiên

## Cách đánh giá

Impact 1–3 là đóng góp dự kiến cho luồng cốt lõi; Effort 1–3 là độ khó tương đối cho một người, gồm backend, frontend và test. Đây là ước lượng thiết kế, chưa phải dữ liệu năng suất. Hạng mục nền như quyền truy cập có thể bắt buộc dù không là tính năng nhìn thấy.

| Feature | Nội dung | FR | Impact | Effort | Đợt |
|---|---|---|---|---|---|
| F01 | Tài khoản và hồ sơ | FR01 | 3 | 2 | I1 |
| F02 | Xe, archive/restore | FR02 | 3 | 2 | I1 |
| F03 | Chuỗi ODO và chỉnh sửa | FR03 | 3 | 3 | I1 |
| F04 | Nhiên liệu | FR04 | 3 | 2 | I1 |
| F05 | Dịch vụ nhiều hạng mục | FR05 | 3 | 3 | I2 |
| F06 | Cấu hình kế hoạch | FR06 | 3 | 2 | I2 |
| F07 | Tính trạng thái hạn | FR07 | 3 | 3 | I2 |
| F08 | Completion và tính lại lịch | FR08 | 3 | 3 | I2 |
| F09 | Inbox và worker | FR09 | 3 | 3 | I2 |
| F10 | Tra cứu lịch sử | FR10 | 2 | 2 | I3 |
| F11 | Dashboard/báo cáo | FR11 | 2 | 2 | I3 |
| F12 | Cài đặt và UX nhất quán | FR12 | 2 | 2 | Xuyên suốt, hoàn thiện I3 |

## Ma trận bốn nhóm

| | Effort thấp/vừa | Effort cao |
|---|---|---|
| Impact cao | Tài khoản, xe, nhiên liệu, cấu hình plan | ODO, dịch vụ, tính hạn, completion, notification |
| Impact vừa/thấp | Lịch sử, báo cáo cơ bản, cài đặt | Mobile, GPS, OCR, quản lý đội xe: ngoài phạm vi, chưa ước lượng chi tiết |

Không hoãn tính hạn chỉ vì khó: đó là giá trị cốt lõi. Ngược lại không thêm dashboard admin vì CRUD dễ làm nhưng không phục vụ mục tiêu đã chốt.

## Nguyên tắc triển khai

- I1 tạo được dữ liệu có owner và báo cáo kiểm tra tối thiểu, chưa tuyên bố MVP hoàn chỉnh.
- I2 khép kín vòng bảo dưỡng; logic tính hạn thuần được làm/test sớm để giảm rủi ro.
- I3 hoàn thiện trải nghiệm và báo cáo; kiểm thử, bảo mật, logging, CI thực hiện từ các đợt trước.
- Tất cả F01–F12 vẫn bắt buộc cho bản bàn giao đã chốt. Đợt là thứ tự, không phải quyền bỏ tính năng.
- Khi quá tải: bỏ trang trí và mở rộng trước; nếu vẫn không đủ, ghi change request thay vì âm thầm bỏ FR/NFR.

---
[Trang chủ](Home) · [Kế hoạch](15-Project-Plan) · [Truy vết](16-Traceability)