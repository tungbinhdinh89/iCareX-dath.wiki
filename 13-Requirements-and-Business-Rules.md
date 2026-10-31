# 13 — Yêu cầu và quy tắc nghiệp vụ

## Nguồn yêu cầu

Giữ mã FR/NFR/AT của đặc tả VehicleCare để truy vết. Tóm tắt dưới đây đủ để lập backlog; `spec.md` là đặc tả chi tiết, `rules.md` là quy tắc kỹ thuật. Phần cookie của spec cũ cần đồng bộ sang Identity + JWT theo rules; Wiki này dùng quyết định JWT. Chưa sửa trực tiếp hai file nguồn trong gói này.

## Yêu cầu chức năng

| ID | Yêu cầu | Điều kiện chính |
|---|---|---|
| FR01 | Tài khoản/hồ sơ/phiên | Đăng ký, login/logout, sửa tên, đổi password; email chỉ đọc |
| FR02 | Xe | Thêm/xem/sửa, archive/restore, không xóa cứng |
| FR03 | ODO | CRUD manual, reading nguồn qua hoạt động; kiểm tra chuỗi |
| FR04 | Nhiên liệu | CRUD ngày/ODO/lít/tiền; idempotency |
| FR05 | Dịch vụ | CRUD nhiều dòng Repair/Maintenance; transaction |
| FR06 | Plan | Time/Distance/Either; baseline, chu kỳ, ngưỡng; pause/resume/xóa có điều kiện |
| FR07 | Trạng thái | Unknown/NotDue/Soon/Due/Overdue; hiện lý do và ODO cũ |
| FR08 | Completion | Liên kết dòng dịch vụ, tính lại kỳ khi sửa/xóa |
| FR09 | Notification | Inbox, đọc, badge, chống trùng, worker và browser có điều kiện |
| FR10 | Lịch sử | Lọc/tìm/phân trang, không nhân đôi hoạt động |
| FR11 | Dashboard/báo cáo | Theo xe/ngày/nhóm/tháng; tổng và biểu đồ đối chiếu |
| FR12 | Cài đặt/UX | Nhắc, ngưỡng ODO cũ, trạng thái form/danh sách, responsive |

## Quy tắc nghiệp vụ

**BR01 — Ownership:** user lấy từ phiên; không tin UserId client khai. Mọi liên kết activity/reading/plan phải cùng xe và owner. Người ngoài không được suy ra nội dung qua API chi tiết.

**BR02 — Ngày và ODO:** ngày nghiệp vụ không sau ngày hiện tại Việt Nam. ODO nguyên không âm, hợp lệ giữa ngày trước/sau; cùng ngày sắp ODO tăng và cho bằng nhau. ODO hiện tại là lớn nhất của ngày mới nhất. Mốc ban đầu được bảo vệ; thay mốc qua thao tác có kiểm tra. Không hỗ trợ thay/quay vòng đồng hồ.

**BR03 — Baseline:** Time cần ngày, chu kỳ tháng, ngưỡng ngày; Distance cần ODO, chu kỳ km, ngưỡng km; Either cần cả hai. Chu kỳ nguyên dương; ngưỡng nguyên không âm, không vượt chu kỳ tương ứng (ngày giới hạn theo độ dài kỳ). Baseline ngày không tương lai, ODO không vượt hiện tại và phải phù hợp chuỗi. Phân biệt lần đã bảo dưỡng với mốc bắt đầu theo dõi. Baseline không phải chi phí.

**BR04 — Hạn:** dùng completion hợp lệ mới nhất theo ngày, nếu chưa có dùng baseline. Ngày hạn cộng tháng lịch (ngày cuối tháng được chặn về ngày hợp lệ); ODO hạn cộng chu kỳ km. Không liên kết completion trước baseline ở chiều cấu hình; lịch sử cũ có thể lưu như dịch vụ không liên kết. Không có hai completion cùng plan cùng ngày.

**BR05 — Trạng thái:** vượt hạn = Overdue; bằng = Due; chưa đến nhưng còn trong ngưỡng = Soon; xa hơn = NotDue; không đủ dữ liệu = Unknown. Either ưu tiên Overdue > Due > Soon > NotDue. Nếu thiếu một chiều, chỉ chiều còn lại NotDue chưa đủ kết luận, trả Unknown; nếu đã Soon/Due/Overdue thì hiện mức đó kèm thiếu dữ liệu. Pause/archive/ODO cũ là thuộc tính riêng, không giả làm trạng thái tính hạn.

**BR06 — Completion:** chỉ dòng Maintenance có plan mới chuyển kỳ; Repair và Maintenance không liên kết không chuyển. Sửa/xóa tìm lại completion mới nhất còn hợp lệ hoặc baseline. Dịch vụ, dòng, reading và ảnh hưởng lịch được xử lý nhất quán; lỗi rollback.

**BR07 — Chi phí:** VNĐ nguyên dùng decimal/numeric; lít >0, tối đa 3 chữ số thập phân; fuel amount >0. Dịch vụ ít nhất một dòng, mỗi dòng ≥0, tổng >0. Tổng báo cáo = fuel amount + service item amount; không cộng service total lần nữa. Khoảng ngày bao gồm hai đầu; from > to là lỗi. Archive mặc định không tính, có lựa chọn đưa vào.

**BR08 — Notification:** tối đa một nhắc cho plan/kỳ/mức; đổi tên/đọc không tạo kỳ. Nhắc lỗi thời Superseded, không tính badge. Quay về kỳ/mức cũ thì tái sử dụng phù hợp. Pause/archive/tắt nhắc dừng tạo nhắc chủ động; resume/restore/bật lại đánh giá hiện hành. Đọc nhắc không hoàn thành. Server khởi động đánh giá từ dữ liệu DB.

**BR09 — Retry/concurrency:** tạo fuel/service có RequestId; cùng ID/payload trả kết quả đã tạo, khác payload trả 409. Update/delete có version; xung đột không ghi đè im lặng. Mutation ảnh hưởng ODO/lịch phải kiểm soát cạnh tranh theo xe.

## Yêu cầu phi chức năng và cách chứng minh

| ID | Mục tiêu | Minh chứng cần có |
|---|---|---|
| NFR01 | Auth và ownership | Hai user không đọc/sửa/xóa/liên kết chéo; unauthenticated 401 |
| NFR02 | Bảo mật web theo JWT | HTTPS, kiểm tra JWT/session, revoke/rotation, rate limit, secrets ngoài source; token không lưu browser storage/log |
| NFR03 | Toàn vẹn | Constraint/FK/unique, rollback, tổng đúng, conflict 409 |
| NFR04 | Usability | 360/768/1440px, label/focus, không tràn toàn trang, trạng thái có chữ |
| NFR05 | Hiệu năng | 10.000 hoạt động, 10 user đồng thời; danh sách/báo cáo p95 ≤1 giây sau warmup; ghi máy/kịch bản |
| NFR06 | Nhắc và phục hồi | Server bình thường: tạo nhắc thời gian trong 120 giây; tab hoạt động nhận trong tối đa 60 giây tiếp; restart không mất/trùng |
| NFR07 | Bảo trì | Layer đúng; test logic tính hạn; build/test/lint/typecheck đạt |
| NFR08 | Tái lập/bền vững | Checkout sạch chạy được, migration/seed, restart giữ dữ liệu, thử backup/restore |
| NFR09 | Độ đúng | Test cuối tháng, ngày địa phương/UTC, tiền/ODO, khoảng ngày và sửa lịch sử |
| NFR10 | Quan sát/lỗi | ProblemDetails code/traceId, log không secrets, worker phục hồi vòng sau, health DB |

Đây là mục tiêu nghiệm thu dự án đã đề xuất, không phải kết quả đã đo hoặc nguyên văn rubric học phần. Không đăng ký SLA 24/7 hoặc tải lớn. Ghi rõ hardware và tải nền khi đo trên máy demo/self-host.

## Dữ liệu khái niệm

User sở hữu Vehicle và UserSettings. Vehicle có OdometerReading, FuelRecord, ServiceRecord và MaintenancePlan. ServiceRecord có nhiều ServiceItem; dòng Maintenance có thể liên kết một plan. Completion suy ra từ dòng liên kết. Notification thuộc owner/plan/kỳ. Identity và AuthSession/RefreshToken phục vụ bảo mật, không lẫn với chi phí.

Không cascade-delete lịch sử khi archive. Index theo owner, vehicle/date, plan và khóa chống trùng notification. Ngày nghiệp vụ `date`; timestamp kỹ thuật UTC.

---
[Trang chủ](Home) · [Kế hoạch](15-Project-Plan) · [Truy vết](16-Traceability)