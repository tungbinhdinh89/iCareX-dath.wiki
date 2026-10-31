# 10 — Phạm vi bản web đầu tiên

## Định nghĩa phiên bản

Trong Wiki, MVP/v1 là bản web có luồng giá trị hoàn chỉnh và đáp ứng phạm vi FR01–FR12, NFR01–NFR10 hiện đã đăng ký. Phạm vi này lớn hơn một prototype khám phá ý tưởng; các bản I1/I2 chỉ là increment để kiểm tra sớm, không thay bản nghiệm thu cuối.

## Luồng giá trị

Đăng nhập → thêm xe → ghi chi phí/ODO và cấu hình kế hoạch → xem trạng thái/nhắc → ghi nhận dịch vụ thật → xem kỳ tiếp theo, lịch sử và báo cáo.

## Bao gồm

- Tài khoản riêng, hồ sơ, đổi mật khẩu; nhiều xe một tài khoản.
- Xe máy/ô tô dùng nhiên liệu; ngày theo Việt Nam, VNĐ/km/lít.
- Xe: thêm/xem/sửa, archive/restore; không xóa cứng.
- ODO thủ công và ODO liên kết hoạt động; kiểm tra dữ liệu quá khứ.
- CRUD nhiên liệu và dịch vụ nhiều hạng mục.
- Plan theo Time/Distance/Either; baseline, chu kỳ, ngưỡng; pause/resume.
- Trạng thái hạn, completion liên kết và tính lại khi sửa lịch sử.
- Inbox lưu DB, đọc thông báo, worker; browser notification có điều kiện khi web mở.
- Timeline, tìm/lọc/phân trang; dashboard và báo cáo chi phí.
- Cài đặt nhắc và ngưỡng ODO cũ; responsive và trạng thái UI đầy đủ.
- Quyền sở hữu, transaction/concurrency, test, log, Compose, CI và bằng chứng chạy lại.

## Ngoài phạm vi

Mobile riêng, admin dashboard quản lý người dùng, chia sẻ xe, đội xe/tài xế, gara, đặt lịch, thanh toán, GPS/OBD, AI, xe điện, OCR/ảnh hóa đơn, offline sync, CSV, tiêu hao nhiên liệu/chi phí mỗi km, nhắc đăng kiểm/bảo hiểm, quên mật khẩu qua email, email/SMS/Web Push khi đóng trình duyệt.

## Ràng buộc demo và dữ liệu

Prototype có thể dùng mock data để học về luồng. Bản nghiệm thu phải có backend và PostgreSQL thật cho các hành vi đã cam kết. Seed dùng dữ liệu giả, không chứa credentials thật. Chỉ báo hoàn thành khi API commit thành công.

## Điều kiện hoàn thành

1. FR/NFR có liên kết test/minh chứng; không còn lỗi chặn luồng chính và truy cập chéo tài khoản.
2. Dữ liệu chi phí, ODO và kỳ bảo dưỡng khớp tình huống kiểm thử.
3. Build/test/lint/typecheck đạt; chạy được từ checkout sạch; đã thử backup/restore.
4. Có README, OpenAPI, use case, mô hình dữ liệu, báo cáo, slide và kịch bản demo phù hợp yêu cầu học phần thực tế.
5. Ghi giới hạn còn lại; mobile giữ trong roadmap, không dùng lời hứa tương lai thay chức năng thiếu.

---
[Trang chủ](Home) · [Kế hoạch](15-Project-Plan) · [Truy vết](16-Traceability)