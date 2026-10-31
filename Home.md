# VehicleCare — Nền tảng dự án

**Đồ án tổng hợp chuyên ngành Công nghệ phần mềm · Dự án cá nhân · Web app trước, mobile trong tương lai.**

VehicleCare là ứng dụng quản lý chi phí nhiên liệu, sửa chữa, bảo dưỡng và nhắc hạn chăm sóc xe máy, ô tô cá nhân. Dữ liệu được tổ chức theo từng xe; người dùng nhập ODO và các hoạt động thực tế để theo dõi lịch sử, chi phí và kỳ bảo dưỡng.

## Trạng thái và mục đích

Wiki phiên bản 1.0, ngày 31/10/2026, là bản nền tảng trước implementation. Đã có định hướng, đặc tả và quy tắc kỹ thuật; tài liệu này bổ sung phân tích sản phẩm, kế hoạch nghiên cứu và backlog cá nhân. Deadline nghiệm thu là **05/12/2026**. Chưa có bằng chứng phỏng vấn, kiểm thử usability hoặc nghiệm thu chức năng được cung cấp. Prototype dùng mock data, nếu có, không được xem là hệ thống đã hoàn thành.

Người thực hiện là **một sinh viên**, đảm nhiệm phân tích, thiết kế, lập trình, kiểm thử, triển khai và viết báo cáo. Người dùng thử cung cấp phản hồi; giảng viên hướng dẫn góp ý học thuật, không được mặc định là người review mọi thay đổi code.

## Mục tiêu

1. Hoàn thành luồng quản lý xe → ghi nhận chi phí/ODO → theo dõi hạn → ghi bảo dưỡng → xem lịch sử và báo cáo.
2. Thực hành monolith, Clean Architecture, SOLID và kiểm thử nghiệp vụ có bằng chứng.
3. Hoàn thành toàn bộ FR01–FR12 và NFR01–NFR10 đã đăng ký; mọi giảm phạm vi phải được ghi nhận trước khi thay đổi cam kết.

## Liên kết dự án

| Tài nguyên | Trạng thái |
|---|---|
| Repository mã nguồn | [tungbinhdinh89/Vehicles_management_dath](https://github.com/tungbinhdinh89/Vehicles_management_dath) |
| GitHub Project | [VehicleCare — Delivery 05/12/2026](https://github.com/users/tungbinhdinh89/projects/1), private board cá nhân |
| Đặc tả và quy tắc | Đề xuất đặt `docs/spec.md`, `docs/rules.md` trong repository |
| Bằng chứng nghiên cứu | Đề xuất `docs/research/`; chỉ công khai bản đã ẩn danh |
| Prototype/demo | Chưa cung cấp URL; ghi rõ mock hoặc tích hợp backend thật |
| Báo cáo, test và triển khai | Bổ sung liên kết khi có đầu ra thực tế |

Không bắt buộc lập GitHub Organization chỉ để phục vụ tài liệu này; repository cá nhân và Project đủ cho quy mô một người, trừ khi học phần có quy định khác.

## Cách đọc tài liệu

- Trang 01–08 giải thích vấn đề, bằng chứng và quyết định sản phẩm.
- Trang 09–13 xác định phạm vi, hành vi người dùng và điều kiện nghiệm thu.
- Trang 14–16 hướng dẫn thiết kế kỹ thuật, công việc và truy vết.
- “Đã khảo sát” chỉ áp dụng cho tài liệu công khai đã đọc; không có nghĩa đã dùng thử sản phẩm.
- “Giả định” và “mục tiêu” chưa phải kết quả thực nghiệm. Không đánh dấu Done nếu chưa có đầu ra.

## Những việc cần chốt tiếp

- Họ tên/MSSV và xác nhận lịch nộp thực tế của học phần.
- Quỹ thời gian thực tế mỗi tuần; kế hoạch tăng tốc hiện tính từ 31/10/2026.
- Người tham gia nghiên cứu phù hợp.
- Đồng bộ phần auth của spec cũ sang quyết định Identity + JWT trong rules.
- Kiểm chứng trải nghiệm phải đăng nhập lại khi reload trong phương án token chỉ giữ ở bộ nhớ.

## Mục lục

- [VehicleCare — Nền tảng dự án](Home)
- [01 — Vấn đề và định hướng giải pháp](01-Project-Direction)
- [02 — Lựa chọn web trước, mobile sau](02-Platform-Rationale)
- [03 — Giả định và rủi ro](03-Critical-Assumptions)
- [04 — Kế hoạch thu thập bằng chứng](04-Evidence-Plan)
- [05 — Nghiên cứu người dùng và tình trạng bằng chứng](05-User-Research)
- [06 — Phân tích năm giải pháp thay thế](06-Existing-Solutions)
- [07 — Quyết định sản phẩm](07-Product-Decisions)
- [08 — Business Canvas 3×3](08-Business-Canvas)
- [09 — Impact–Effort Matrix và ưu tiên](09-Feature-Prioritization)
- [10 — Phạm vi bản web đầu tiên](10-MVP-Scope)
- [11 — User Stories và Acceptance Criteria](11-User-Stories)
- [12 — Use case, scenario và luồng chính](12-Use-Cases-and-User-Flows)
- [13 — Yêu cầu và quy tắc nghiệp vụ](13-Requirements-and-Business-Rules)
- [14 — Nền tảng kỹ thuật](14-Technical-Foundation)
- [15 — Kế hoạch cá nhân và backlog](15-Project-Plan)
- [16 — Truy vết và nghiệm thu](16-Traceability)

---
[Trang chủ](Home) · [Kế hoạch](15-Project-Plan) · [Truy vết](16-Traceability)