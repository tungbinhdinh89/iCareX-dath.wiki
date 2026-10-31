# 02 — Lựa chọn web trước, mobile sau

## Quyết định nền tảng

Phiên bản đầu là **web app responsive**, dùng trên trình duyệt máy tính và điện thoại. Đây là quyết định dựa trên giới hạn triển khai cá nhân và tác vụ dự kiến; mức phù hợp với người dùng cần kiểm chứng qua thử nghiệm.

| Lựa chọn | Phù hợp tác vụ nào? | Giới hạn đối với đồ án |
|---|---|---|
| Web responsive | Nhập liệu cơ bản, xem bảng/lịch sử, báo cáo trên nhiều kích thước màn hình | Cần mạng; thông báo khi web đóng chưa thuộc phạm vi |
| Mobile app riêng | Có tiềm năng cho ghi nhanh, camera, thông báo và offline | Thêm UI, vòng đời app, đóng gói và kiểm thử thiết bị |
| Bảng tính | Ghi chi phí linh hoạt, thử nhu cầu với chi phí thấp | Người dùng tự duy trì công thức, quan hệ dữ liệu và quy trình nhắc |

## Lý do chọn web trong v1

- Tập trung một frontend và một backend để hoàn thành, kiểm thử và trình bày đồ án.
- Giao diện bảng, bộ lọc và báo cáo phù hợp trình duyệt máy tính; responsive hỗ trợ thao tác ngắn trên điện thoại.
- Các chức năng bắt buộc không phụ thuộc camera, GPS hay cảm biến.
- REST API có thể phục vụ mobile sau này, trong khi nghiệp vụ và dữ liệu được quản lý tập trung tại backend.

## Giới hạn được chấp nhận

ODO nhập thủ công; không tự đồng bộ từ xe. Không offline sync. Thông báo trong database luôn có thể đọc khi truy cập; browser notification chỉ là bổ trợ khi môi trường hỗ trợ và web đang hoạt động. Backend ngừng chạy thì không cam kết đánh giá nhắc đúng thời điểm.

Auth hiện chọn token trong bộ nhớ: reload phải đăng nhập lại. Đây là hạn chế UX cụ thể cần thử sớm, không suy luận web nói chung bắt buộc hành vi này. Nếu gây cản trở, lập ADR và cập nhật đồng bộ auth trước khi đổi thiết kế.

## Điều kiện xem xét mobile

Sau khi web hoàn thành, chỉ mở giai đoạn mobile khi có nhu cầu quan sát được về ghi nhanh ngoài máy tính, thông báo khi đóng web hoặc tính năng thiết bị. Thử prototype và đánh giá chi phí trước khi cam kết.

Tái sử dụng API, database và logic phía backend; không cam kết tái sử dụng toàn bộ UI React. Chưa chọn framework mobile. Không thêm PWA, push background hoặc offline vào tiêu chí nghiệm thu v1.

---
[Trang chủ](Home) · [Kế hoạch](15-Project-Plan) · [Truy vết](16-Traceability)