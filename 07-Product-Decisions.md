# 07 — Quyết định sản phẩm

## Quy ước

Keep = tiếp tục; Revise = điều chỉnh; Reject = không đưa vào phạm vi hiện tại; Investigate further = chưa đủ dữ liệu. Quyết định do người thực hiện dự án chịu trách nhiệm. Ràng buộc học tập được phép làm cơ sở, nhưng không đổi tên thành bằng chứng người dùng.

| ID | Quyết định | Cơ sở | Kết quả | Điều kiện xem lại |
|---|---|---|---|---|
| DEC01 | Giữ chủ xe cá nhân là đối tượng | Định hướng đã thống nhất; EV03 cho thấy phạm vi doanh nghiệp rộng | Keep; một owner/xe | Nghiên cứu xác định nhóm mục tiêu khác có nhu cầu rõ hơn |
| DEC02 | Web responsive trước | Một người, stack đã chọn, chức năng không bắt buộc thiết bị | Keep; mobile là tương lai | EP02 cho thấy web không phù hợp tác vụ chính |
| DEC03 | Nhập ODO và chi phí thủ công | Chưa tích hợp dữ liệu xe; A02 | Investigate further về mức chấp nhận; vẫn là cơ chế v1 | EP01/EP02 cho thấy người dùng không thể duy trì |
| DEC04 | Kết hợp nhiên liệu, dịch vụ, kế hoạch | EV01/EV02 và mục tiêu đồ án | Keep tạm thời; cần xác minh giá trị sử dụng | Kết quả EP03/EP04 |
| DEC05 | Bỏ admin/đội xe/GPS/thanh toán khỏi v1 | Không phục vụ luồng cá nhân đã chốt | Reject trong v1 | Có thay đổi phạm vi được ghi nhận |
| DEC06 | Inbox là kênh chính; không hứa nhắc khi web đóng | Giới hạn triển khai | Keep | Có nghiên cứu nhu cầu push và ngân sách triển khai |
| DEC07 | JWT/session do backend quản lý, token FE ở memory | rules.md; ràng buộc kỹ thuật hiện tại | Keep kỹ thuật, Investigate further UX | EP05; cần ADR nếu thay đổi |
| DEC08 | Chia toàn bộ FR/NFR thành các đợt | Một người và yêu cầu nghiệm thu | Revise cách tổ chức công việc, không giảm yêu cầu | Milestone trễ; cần thương lượng phạm vi chính thức |
| DEC09 | Không khẳng định lợi thế thị trường đã được xác nhận | Chưa có nghiên cứu sơ cấp | Keep cách trình bày thận trọng | Có dữ liệu mới |

## Những điều chưa quyết định

Chưa chốt tính phù hợp lâu dài của nhập liệu thủ công; chưa có số liệu duy trì sử dụng; chưa chọn công nghệ mobile; chưa lập mô hình thu phí. Không đưa các mục này vào kết luận đã kiểm chứng.

## Quản lý thay đổi

Khi thay đổi quan trọng: ghi ngày, nguồn, quyết định cũ/mới, lý do, FR/US/Issue/test bị ảnh hưởng; cập nhật spec, rules và Wiki liên quan. Nếu ảnh hưởng cam kết đồ án, trao đổi với giảng viên theo quy trình học phần. Việc sửa tài liệu không tự động có nghĩa đã được giảng viên duyệt.

---
[Trang chủ](Home) · [Kế hoạch](15-Project-Plan) · [Truy vết](16-Traceability)
