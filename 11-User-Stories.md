# 11 — User Stories và Acceptance Criteria

## Quy ước

Tác nhân chính là chủ xe. Các story dưới đây là yêu cầu đề xuất theo phạm vi đã chốt, chưa phải nhu cầu đã được phỏng vấn xác nhận. Mỗi story liên kết giả định/nhu cầu tại trang 16. Acceptance Criteria là điều phải kiểm tra, chưa có trạng thái Pass.

| ID / FR | User Story | Acceptance Criteria |
|---|---|---|
| US01 / FR01 | Là người dùng mới, tôi muốn tạo tài khoản để lưu dữ liệu xe riêng | Email chuẩn hóa không trùng; mật khẩu hợp lệ; lỗi theo trường; không lưu mật khẩu thô |
| US02 / FR01 | Là người dùng quay lại, tôi muốn đăng nhập/đăng xuất để kiểm soát truy cập | Sai thông tin không cấp phiên; logout thu hồi phiên; API từ chối phiên bị thu hồi; xóa cache tài khoản |
| US03 / FR01 | Là chủ xe, tôi muốn cập nhật hồ sơ và mật khẩu để quản lý tài khoản | Sửa tên; email chỉ đọc; đổi mật khẩu cần mật khẩu cũ; thu hồi các phiên sau đổi |
| US04 / FR02 | Là chủ xe, tôi muốn thêm và sửa thông tin từng xe để phân biệt dữ liệu | Bắt buộc tên/loại/ngày và ODO ban đầu; xem danh sách/chi tiết; chỉ owner sửa được |
| US05 / FR02 | Là chủ xe ngừng dùng một xe, tôi muốn lưu trữ để giữ lịch sử | Archive chặn hoạt động mới và nhắc chủ động; restore không reset chu kỳ; không có xóa cứng UI |
| US06 / FR03 | Là chủ xe, tôi muốn cập nhật ODO để nhắc kilomet dựa trên số đo đã biết | Nguyên không âm; không ngày tương lai; kiểm tra chuỗi; bản ghi quá khứ không làm lùi ODO hiện tại; liên kết nguồn chỉ sửa từ nguồn |
| US07 / FR04 | Là chủ xe, tôi muốn ghi và điều chỉnh lần đổ nhiên liệu để theo dõi chi phí | Lít/tiền dương; CRUD; request lặp không tạo trùng; sửa/xóa cập nhật ODO, báo cáo và hạn |
| US08 / FR05 | Là chủ xe, tôi muốn ghi dịch vụ nhiều hạng mục để giữ lịch sử sửa/bảo dưỡng | Ít nhất một dòng; tổng bằng các dòng và >0; lưu tất cả hoặc rollback; đọc/sửa/xóa theo quyền |
| US09 / FR06 | Là chủ xe, tôi muốn cấu hình kỳ bảo dưỡng theo hạng mục để theo dõi đúng nhu cầu | Time/Distance/Either đủ trường; baseline hợp lệ; tên không trùng trong xe; pause/resume; chỉ xóa plan chưa có completion |
| US10 / FR07 | Là chủ xe, tôi muốn hiểu hạng mục nào cần chú ý để sắp xếp bảo dưỡng | Đúng năm trạng thái; hiện lý do/ngày/km; Either lấy mức ưu tiên; ODO cũ/thiếu có cảnh báo |
| US11 / FR08 | Là chủ xe, tôi muốn ghi việc bảo dưỡng đã làm để cập nhật kỳ kế tiếp | Mở dịch vụ với plan chọn sẵn; chỉ dòng Maintenance liên kết mới reset plan; sửa/xóa completion tính lại từ lịch sử |
| US12 / FR09 | Là chủ xe, tôi muốn nhận và đọc nhắc hạn để không phải tự tra mọi kế hoạch | Lưu inbox; chống trùng plan/kỳ/mức; badge không tính nhắc hết hiệu lực; đọc không hoàn thành; từ chối quyền trình duyệt vẫn dùng inbox |
| US13 / FR10 | Là chủ xe, tôi muốn lọc lịch sử để tìm hoạt động cũ | Lọc xe/ngày/loại/từ khóa; phân trang ổn định; ODO nguồn không xuất hiện trùng hoạt động; xe archive chỉ đọc |
| US14 / FR11 | Là chủ xe, tôi muốn xem chi phí để đối chiếu việc sử dụng xe | Một/tất cả xe, ngày/nhóm/tháng; tổng không cộng trùng; biểu đồ khớp bảng; mặc định loại archive, có tùy chọn thêm |
| US15 / FR12 | Là chủ xe, tôi muốn điều chỉnh nhắc và cảnh báo ODO để phù hợp cách sử dụng | Bật/tắt lưu theo user; ngưỡng ODO nguyên dương mặc định 30; bật lại đánh giá hiện hành; tắt không xóa lịch sử |

## Ví dụ nghiệm thu Given–When–Then

**US10:** Given baseline 10.000 km, chu kỳ 3.000 km, ngưỡng 300 km; When ODO là 12.700; Then trạng thái Soon, còn 300 km. Khi là 13.000 thì Due; khi 13.001 thì Overdue.

**US11:** Given xe có plan thay dầu và lọc gió; When lưu dịch vụ chỉ liên kết thay dầu; Then chỉ kỳ thay dầu cập nhật, lọc gió giữ mốc.

**US07:** Given requestId đã tạo một fuel record; When gửi lại cùng payload/ID; Then trả kết quả cũ và tổng chi phí không tăng lần nữa. Cùng ID khác payload trả conflict.

**US14:** Given nhiên liệu 200.000, dòng sửa chữa 100.000 và bảo dưỡng 150.000; When xem báo cáo chứa các ngày tương ứng; Then tổng 450.000 VNĐ.

**Quy tắc chung:** dữ liệu của tài khoản khác không được đọc, sửa, xóa hay liên kết; version cũ trả conflict; khi lỗi, không báo lưu thành công và không để dữ liệu nửa chừng.

---
[Trang chủ](Home) · [Kế hoạch](15-Project-Plan) · [Truy vết](16-Traceability)