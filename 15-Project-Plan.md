# 15 — Kế hoạch cá nhân và backlog

## Cách tổ chức một người

Người thực hiện chịu trách nhiệm toàn bộ phân tích, UI, backend, test, DevOps và tài liệu. Dùng một GitHub Project, một backlog, WIP tối đa **một Issue triển khai chính**. Phân loại công việc theo vai trò để theo dõi khối lượng, không tạo thành viên hoặc reviewer giả.

Chưa có deadline/quỹ giờ thực tế trong yêu cầu này. Lịch dưới đây dùng 14 tuần tương đối, là **đề xuất lập kế hoạch**, không xác nhận lịch học phần. Tuần 1–2 nghiên cứu/chọn công nghệ và tuần 3–4 use case/scenario tương ứng các mốc người dùng đã cung cấp. Ngày nộp còn lại phải kiểm tra theo lớp.

## Milestone và đầu ra

| Mốc | Tuần tương đối | Công việc | Điều kiện ra mốc |
|---|---|---|---|
| M0 — Discovery | 1–2 | EP01, desk research, giả định, scope dự kiến | Nguồn rõ, không giả kết quả, quyết định có lý do |
| M1 — Design | 3–4 | Stories, UC/scenario, BR/NFR, dữ liệu, ADR, thử form | Phạm vi và test mục tiêu rõ; auth thống nhất |
| M2 — Dữ liệu cơ bản | 5–7 | Skeleton/CI, auth, xe, ODO, fuel | I1 chạy FE→API→DB, ownership và transaction có test |
| M3 — Bảo dưỡng | 8–10 | Service, plan, evaluator, completion, notifications | I2 khép kín vòng nhắc→thực hiện→kỳ tiếp theo |
| M4 — Hoàn thiện | 11–12 | Timeline, báo cáo, settings, usability, hardening | I3 đủ FR, dữ liệu đối chiếu đúng |
| M5 — Nghiệm thu | 13–14 | Performance, restore, deploy, báo cáo/slide/demo, dự phòng | Có kết quả AT/NFR và gói bàn giao tái lập |

Test và tài liệu làm cùng feature, không dồn toàn bộ tới M5. Khoảng cuối để sửa lỗi, không dành cho thêm tính năng lớn. Nếu công việc đã có skeleton, kiểm kê thực tế để đóng task tương ứng có bằng chứng, không tự đánh dấu hoàn tất theo giả định.

## Backlog dự kiến

Mã Txx là mã lập kế hoạch, **chưa phải số GitHub Issue đã tạo**. Owner của mọi task là người thực hiện; trạng thái khởi tạo là Backlog cho tới khi kiểm tra đầu ra thật.

| Task | Công việc / đầu ra | Phụ thuộc | Mốc | Ước lượng tương đối |
|---|---|---|---|---|
| T01 | Setup repo, Wiki, Project, nguồn yêu cầu | — | M0 | S |
| T02 | Thực hiện EP01, tổng hợp phỏng vấn ẩn danh | T01 | M0 | M |
| T03 | Desk research 5 alternatives, quyết định scope | T01 | M0 | M |
| T04 | Stories, UC, BR/NFR, mô hình dữ liệu, đồng bộ auth | T02,T03 | M1 | L |
| T05 | Prototype nhỏ và EP02–EP05 | T04 | M1 | M |
| T06 | Skeleton layer, Compose dev, CI build/test | T04 | M2 | M |
| T07 | Identity/JWT/session/owner + integration tests | T06 | M2 | L |
| T08 | Xe + archive/restore + UI | T07 | M2 | M |
| T09 | ODO invariant/version, test chuỗi quá khứ | T08 | M2 | L |
| T10 | Fuel CRUD/idempotency + form + test | T09 | M2 | M |
| T11 | Service nhiều dòng/transaction + UI | T09 | M3 | L |
| T12 | Plan CRUD/pause/resume + baseline validation | T09 | M3 | M |
| T13 | Strategy/evaluator + test ngày/km/biên | T12 | M3 | L |
| T14 | Completion/sửa lịch sử/domain events | T11,T13 | M3 | L |
| T15 | Worker/inbox/dedup/supersede + FE | T14 | M3 | L |
| T16 | Timeline lọc/phân trang/nguồn hoạt động | T10,T11 | M4 | M |
| T17 | Dashboard/reports DAO + bảng/biểu đồ đối chiếu | T10,T11 | M4 | M |
| T18 | Profile/settings/responsive/error states | T07,T15 | M4 | M |
| T19 | E2E, ownership/concurrency/security regression | T10,T14,T15,T18 | M4–M5 | L |
| T20 | Đo NFR05, backup/restore, deploy/health/log | T17,T19 | M5 | L |
| T21 | Báo cáo, slide, demo script, traceability cuối | T20 | M5 | M |

S/M/L chỉ để so sánh, không phải giờ đã cam kết. Trước khi kéo vào To Do, tách task L thành phần 1–2 buổi có đầu ra kiểm tra được; hiệu chỉnh lịch theo quỹ giờ thật.

## Workflow

Backlog → To Do → In Progress → Review → Done. Review là self-review có checklist và kết quả CI; không giả đây là review độc lập. Việc bị chặn giữ trạng thái phù hợp, gắn nhãn Blocked và ghi lý do/việc cần để mở chặn.

Mỗi Issue chứa mục tiêu, FR/US/NFR, phạm vi, checklist, Acceptance Criteria, phụ thuộc, milestone, đầu ra/test và thời gian dự kiến. PR nhỏ giúp xem diff dù chỉ một người. Không bắt buộc tự approve PR theo cơ chế reviewer bên ngoài.

## Definition of Ready

- Hiểu mục tiêu và mã yêu cầu.
- Có acceptance criteria, dữ liệu test và nhánh lỗi chính.
- Phụ thuộc sẵn sàng; không còn câu hỏi chặn triển khai.
- Khối lượng đủ nhỏ và có slot thời gian.

## Definition of Done

- Chạy được luồng đúng phạm vi; xử lý quyền, validation và lỗi liên quan.
- Test phù hợp chạy đạt, CI xanh, self-review diff.
- Migration/OpenAPI/tài liệu thay đổi được cập nhật.
- Có bằng chứng đầu ra, không chỉ ảnh giao diện.
- Issue và traceability phản ánh thực tế; không còn lỗi chặn acceptance criteria.

## Nhịp kiểm soát cá nhân

Đầu tuần chọn việc theo dependency và giờ có thể dành. Cuối tuần ghi đã làm, trở ngại, actual effort và cập nhật dự báo. Sau mỗi milestone chạy lại luồng demo hoàn chỉnh. Nếu trễ, ưu tiên sửa nguyên nhân và hoãn mở rộng; không hạ yêu cầu bảo mật/toàn vẹn để kịp làm trang trí.

## Bàn giao

Source, migration/seed, Compose, README, Wiki/spec/rules, UC và sơ đồ, OpenAPI, test report có expected/actual/Pass-Fail, báo cáo học phần, slide và video/kịch bản demo khi cần. Repository/Project URL, tên/MSSV và deadline được người thực hiện điền trước công bố.

---
[Trang chủ](Home) · [Kế hoạch](15-Project-Plan) · [Truy vết](16-Traceability)