# 15 — Kế hoạch cá nhân và backlog đến 05/12/2026

## Mục tiêu và ràng buộc

Deadline nghiệm thu được chốt là **05/12/2026**. Từ ngày lập kế hoạch
31/10/2026, dự án còn 36 ngày lịch, vì vậy đây là kế hoạch tăng tốc cho một
người thực hiện với sự hỗ trợ của Copilot agent. Không tạo reviewer, team hay
vai trò giả; chủ repository chịu trách nhiệm quyết định, tích hợp, chạy kiểm
thử và nộp sản phẩm.

Hiện trạng đã kiểm kê:

- Backend ASP.NET Core 10/Clean Architecture, entity, migration, domain rules,
  health endpoint và test nền tảng đã có.
- Frontend React/Vite vẫn là prototype dùng mock data trong bộ nhớ.
- Auth, API nghiệp vụ, nối frontend–backend, worker nhắc, CI và triển khai
  production chưa hoàn thành.
- Wiki/spec đã mô tả FR01–FR12, NFR01–NFR10 và AT01–AT17; các mục này là mục
  tiêu cần kiểm chứng, không được xem là đã đạt chỉ vì đã viết tài liệu.

Để bảo vệ deadline, v1 chỉ tập trung vào luồng giá trị đã chốt: đăng nhập →
quản lý xe/ODO → ghi fuel/service → tính hạn và completion → lịch sử/báo cáo →
kiểm thử và bàn giao. Mobile riêng, GPS/OBD, OCR, email/push, đội xe, thanh
toán và các mở rộng trong trang 10 không nằm trong lịch này.

## Lịch theo tuần và mốc kiểm chứng

| Mốc | Thời gian | Phạm vi chính | Đầu ra bắt buộc | Điều kiện qua mốc |
|---|---|---|---|---|
| M0 — Baseline | 31/10–01/11 | Chốt scope, issue, Project, kiểm kê code, CI tối thiểu | Baseline hiện trạng, board, tiêu chí demo | Không còn task không có owner/AC; chạy được build/test nền |
| M1 — Nền tảng truy cập | 02/11–08/11 | Auth/session, ownership, xe, archive/restore, API contract | API auth + vehicle thật, migration, integration tests | Hai tài khoản không đọc chéo; lỗi 401/403/409 rõ |
| M2 — Dữ liệu chi phí | 09/11–15/11 | ODO, fuel, service nhiều dòng, transaction/idempotency | CRUD API và test invariant/rollback; FE form lõi | Luồng ghi dữ liệu thật qua API, không còn mock trên luồng lõi |
| M3 — Bảo dưỡng và nhắc | 16/11–22/11 | Plan, evaluator, completion, worker/inbox | Tính hạn và kỳ kế tiếp, chống trùng/restart | Demo được nhắc → hoàn thành → kỳ tiếp theo; AT07–AT09 có bằng chứng |
| M4 — Trải nghiệm và đối chiếu | 23/11–29/11 | FE integration, timeline, dashboard/report, settings | Màn hình v1, lọc/phân trang, bảng/biểu đồ khớp API | Luồng chính responsive; AT10, AT12, AT14–AT15 chạy đạt |
| M5 — Nghiệm thu và bàn giao | 30/11–05/12 | E2E, security, NFR, backup/restore, deploy, báo cáo/demo | Test report, evidence, README/OpenAPI, slide/script, release | Checkout sạch chạy được; không còn blocker; nộp trước 05/12 |

Mỗi tuần chừa tối thiểu một buổi cho sửa lỗi và cập nhật bằng chứng. Nếu một
mốc trễ, đóng băng mở rộng và ưu tiên luồng chính, ownership, toàn vẹn dữ liệu
và tài liệu bàn giao; không giảm yêu cầu bảo mật để bù lịch.

## Backlog cam kết

Mã Txx là mã truy vết trong Wiki; số Issue được ghi lại sau khi tạo trên
GitHub. Tất cả task có **Owner: chủ repository + Copilot agent hỗ trợ theo
phạm vi được giao**. Trạng thái ban đầu là Backlog; không đánh dấu Done nếu
chưa có output và bằng chứng.

| Task | Loại | Issue | Công việc / đầu ra kiểm tra được | Phụ thuộc | Hạn | Mốc | Size |
|---|---|---:|---|---|---|---|---|
| T01 | Enhancement | [#1](https://github.com/tungbinhdinh89/Vehicles_management_dath/issues/1) | Baseline repo, scope, Project, CI/build-test tối thiểu và issue map | — | 01/11 | M0 | S |
| T02 | Completed | [#2](https://github.com/tungbinhdinh89/Vehicles_management_dath/issues/2) | Auth/session/ownership, ProblemDetails, API contract và integration test; đăng ký/đăng nhập đã implement | T01 | 08/11 | M1 | L |
| T03 | Feature | [#3](https://github.com/tungbinhdinh89/Vehicles_management_dath/issues/3) | Vehicle archive/restore và ODO invariant/version, migration + API/UI | T02 | 10/11 | M1 | L |
| T04 | Feature | [#4](https://github.com/tungbinhdinh89/Vehicles_management_dath/issues/4) | Fuel và service nhiều dòng: CRUD, transaction, idempotency, rollback | T03 | 15/11 | M2 | L |
| T05 | Feature | [#5](https://github.com/tungbinhdinh89/Vehicles_management_dath/issues/5) | Maintenance plan, baseline, evaluator Time/Distance/Either và trạng thái | T03,T04 | 19/11 | M3 | L |
| T06 | Feature | [#6](https://github.com/tungbinhdinh89/Vehicles_management_dath/issues/6) | Completion, tính lại lịch, inbox/worker/dedup và browser permission fallback | T04,T05 | 22/11 | M3 | L |
| T07 | Enhancement | [#7](https://github.com/tungbinhdinh89/Vehicles_management_dath/issues/7) | Nối FE với API: xe, ODO, fuel, service, loading/error/empty states | T02,T04 | 26/11 | M4 | L |
| T08 | Enhancement | [#8](https://github.com/tungbinhdinh89/Vehicles_management_dath/issues/8) | Plan/notification UI, timeline, filter/pagination, dashboard/report/settings | T06,T07 | 29/11 | M4 | L |
| T09 | Enhancement | [#9](https://github.com/tungbinhdinh89/Vehicles_management_dath/issues/9) | CI đầy đủ, E2E/ownership/concurrency/security, NFR05/NFR06/NFR09/NFR10 | T06,T08 | 02/12 | M5 | L |
| T10 | Enhancement | [#10](https://github.com/tungbinhdinh89/Vehicles_management_dath/issues/10) | Compose/deploy/health, migration, backup/restore, logging và checkout sạch | T09 | 03/12 | M5 | M |
| T11 | Enhancement | [#11](https://github.com/tungbinhdinh89/Vehicles_management_dath/issues/11) | Traceability, test report expected/actual, README/OpenAPI, báo cáo/slide/demo | T09,T10 | 04/12 | M5 | M |
| T12 | Fix | [#12](https://github.com/tungbinhdinh89/Vehicles_management_dath/issues/12) | UAT cuối, sửa blocker, tag/release và bàn giao trước deadline | T11 | 05/12 | M5 | M |

Task L phải được tách thành commit/PR nhỏ theo vertical slice, nhưng vẫn giữ
một WIP tối đa **một việc triển khai chính**. T07 và T08 có thể chạy song song
ở mức chuẩn bị giao diện, nhưng không được tích hợp khi contract/API liên quan
chưa đạt T02–T06.

## Workflow và cách dùng GitHub Project

Board: [VehicleCare — Delivery 05/12/2026](https://github.com/users/tungbinhdinh89/projects/1).
Dùng các trạng thái mặc định của GitHub Project: **Todo → In Progress →
In Review → Done**. Backlog/Ready được thể hiện bằng Todo và dependency;
Blocked được ghi bằng label hoặc comment nêu rõ lý do. Không giả đây là review
độc lập. Chỉ chủ repository và Copilot agent làm việc; issue được gắn mốc trong
tiêu đề/body và liên kết dependency bằng `blocked-by`.

### Quy trình bắt buộc cho từng issue

Mọi thay đổi thuộc loại **feature**, **enhancement**, **fix** hoặc **bug** phải
đi qua một issue riêng và một branch riêng. Không triển khai trực tiếp trên
`main`, không gom nhiều issue không liên quan vào cùng branch/PR.

1. Tạo hoặc xác nhận issue với prefix loại việc trong tiêu đề:
   `[Feature]`, `[Enhancement]`, `[Fix]` hoặc `[Bug]`. Issue phải có scope,
   acceptance criteria, dependency, test/evidence và Definition of Done.
2. Tạo branch từ `main` theo quy ước:
   `feature/<issue>-<slug>`, `enhancement/<issue>-<slug>`,
   `fix/<issue>-<slug>` hoặc `bug/<issue>-<slug>`.
3. Chuyển issue sang **In Progress**, implement theo vertical slice, commit
   nhỏ và liên kết commit với issue. Không thay đổi yêu cầu giữa chừng mà không
   cập nhật issue/AC.
4. Chạy test, build, self-review và cập nhật tài liệu/changelog liên quan.
   Mở PR từ branch ticket về `main`, liên kết bằng `Fixes #<issue>` hoặc
   `Refs #<issue>` tùy trạng thái thực tế.
5. Chuyển issue/PR sang **In Review**. PR phải nêu scope, file chính, test đã
   chạy, rủi ro, migration/deploy note và checklist bảo mật. Agent chỉ được
   self-review; không tự nhận là approval độc lập.
6. **Dừng để chủ repository xác nhận approve PR.** Agent không được tự approve,
   merge, bật auto-merge hoặc bypass branch protection.
7. Chỉ sau khi chủ repository approve, chủ repository hoặc agent theo lệnh
   rõ ràng mới merge PR vào `main`. Sau merge, chờ chủ repository xác nhận lần
   nữa trước khi đóng issue; không tự đóng issue chỉ vì PR đã merge.
8. Khi được xác nhận đóng, cập nhật issue/Project về **Done**, ghi link PR,
   commit merge và evidence. Nếu chưa được xác nhận, giữ issue mở và ghi
   trạng thái chờ xác nhận.

Nếu phát hiện lỗi mới trong PR, tạo issue/branch mới nếu khác scope; không âm
thầm mở rộng ticket đang review. Hotfix vẫn phải có issue và PR, chỉ được rút
gọn checklist khi có lý do vận hành rõ ràng.

Mỗi Issue phải có mục tiêu, phạm vi không làm, FR/US/NFR liên quan, acceptance
criteria, phụ thuộc, deadline, output/test và bằng chứng cần cập nhật. Khi
agent hoàn thành một phần, chủ repository kiểm tra diff, chạy lệnh xác nhận và
quyết định chuyển trạng thái.

### Definition of Ready

- Có mục tiêu và mã yêu cầu rõ.
- Có acceptance criteria, dữ liệu test và nhánh lỗi chính.
- Phụ thuộc đã Done hoặc đã có kế hoạch tích hợp cụ thể.
- Khối lượng đủ nhỏ để tạo output kiểm chứng trong một đến hai buổi.

### Definition of Done

- Luồng đúng phạm vi chạy qua API thật; có ownership, validation và lỗi liên quan.
- Test phù hợp chạy đạt; self-review diff và ghi môi trường/kết quả.
- Migration/OpenAPI/tài liệu backend liên quan được cập nhật.
- Có evidence (log/test report/screenshot hoặc URL), không chỉ mô tả giao diện.
- Traceability, issue và changelog phản ánh đúng trạng thái; không có blocker.

## Nhịp kiểm soát và bàn giao

Cuối mỗi ngày làm việc ghi commit, actual effort, blocker và dự báo ngày hoàn
thành vào Issue. Cuối mỗi tuần chạy lại demo end-to-end và cập nhật ma trận
truy vết. Ngày 04/12 là hạn đóng tính năng; ngày 05/12 chỉ dành cho UAT cuối,
sửa blocker đã biết và nộp.

Gói bàn giao gồm source, migration/seed giả, Compose, README, Wiki/spec/rules,
OpenAPI, test report có expected/actual/Pass-Fail, báo cáo học phần, slide,
kịch bản demo, link repository và GitHub Project. Không đưa credential thật
vào seed, log, issue hay tài liệu.

---
[Trang chủ](Home) · [Kế hoạch](15-Project-Plan) · [Truy vết](16-Traceability)
