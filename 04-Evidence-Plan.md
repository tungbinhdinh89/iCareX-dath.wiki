# 04 — Kế hoạch thu thập bằng chứng

## Mục tiêu và phạm vi mẫu

Nghiên cứu định tính quy mô nhỏ phù hợp một người thực hiện. Dự kiến phỏng vấn 4–6 người trực tiếp chăm sóc xe, có cả xe máy và ô tô nếu tuyển được; sau đó mời 3–5 người thử luồng. Đây là mục tiêu tổ chức công việc, không phải ngưỡng xác nhận thị trường. Có thể trùng người giữa hai đợt nhưng phải ghi rõ hiệu ứng đã quen sản phẩm.

Tuyển từ người quen/cộng đồng tiếp cận được, hỏi kinh nghiệm chăm sóc xe gần đây; tránh chỉ chọn người làm phần mềm. Ghi nguồn tuyển, loại xe và giới hạn thiên lệch. Không thu biển số, giấy tờ hoặc hóa đơn có dữ liệu cá nhân nếu không cần.

## Kế hoạch theo câu hỏi

| ID | Giả định | Câu hỏi/phương pháp | Ủng hộ | Phản bác | Chưa kết luận |
|---|---|---|---|---|---|
| EP01 | A01/A02 | Phỏng vấn lần đổ nhiên liệu/bảo dưỡng gần nhất; quan sát cách tìm thông tin | Có tình huống cụ thể và truy xuất được dữ liệu | Không cần ghi, giải pháp hiện tại đã đủ, không muốn đổi | Chỉ trả lời giả định, không nhớ tình huống |
| EP02 | A02/A05 | Thử ghi nhiên liệu và cập nhật ODO trên điện thoại bằng prototype | Tự hoàn thành, hiểu đơn vị, không thiếu dữ liệu thiết yếu | Bỏ cuộc hoặc phải đoán ODO/tiền; thao tác quá bất tiện | Prototype lỗi khiến không phân biệt lỗi UI với nhu cầu |
| EP03 | A03/A04/A07 | Thiết lập một kế hoạch rồi giải thích hạn và dữ liệu cũ | Tìm được baseline/chu kỳ, giải thích đúng điều kiện đến trước | Không biết nguồn chu kỳ; hiểu nhầm km tự cập nhật | Chỉ hoàn thành nhờ hướng dẫn của tác giả |
| EP04 | A06 | Yêu cầu tìm tổng chi phí một tháng và giải thích con số | Tìm được và dùng được cho câu hỏi thực tế | Không quan tâm báo cáo hoặc không hiểu nhóm chi phí | Không có dữ liệu phù hợp để đánh giá |
| EP05 | A08 | Reload giữa tác vụ rồi tiếp tục | Người thử tiếp tục được, mức gián đoạn chấp nhận được | Bỏ tác vụ/đánh giá đăng nhập lại là cản trở rõ | Thử quá ngắn, người thử đã được báo trước |

## Câu hỏi phỏng vấn không dẫn dắt

1. Lần gần nhất anh/chị đổ nhiên liệu hoặc bảo dưỡng là khi nào? Đã lưu thông tin ở đâu?
2. Nếu cần biết lần thay dầu gần nhất, anh/chị tìm như thế nào?
3. Đã từng không nhớ hoặc bỏ qua một mốc chưa? Khi đó xử lý ra sao?
4. Anh/chị dựa vào đâu để biết chu kỳ phù hợp với xe?
5. Khi ghi chi phí, thông tin nào thường có sẵn và thông tin nào khó tìm?
6. Hiện có điều gì trong cách quản lý đang dùng mà anh/chị muốn giữ nguyên?
7. Lúc cần ghi thông tin thường dùng thiết bị nào, có mạng hay không?

Không hỏi dẫn dắt “Ứng dụng này giúp anh/chị tiết kiệm nhiều đúng không?”. Không coi lời hứa sẽ dùng là hành vi sử dụng.

## Giao thức thử prototype

Cho ba nhiệm vụ: ghi nhiên liệu; thiết lập/hoàn thành bảo dưỡng; tìm chi phí tháng. Dùng dữ liệu giả cố định, không cần mật khẩu thật. Đo thời gian từ lúc đọc xong nhiệm vụ tới kết quả, số lỗi, số lần cần trợ giúp và lời giải thích của người tham gia.

Mục tiêu thử nội bộ: một lần ghi nhiên liệu không quá 90 giây sau khi quen form; phần lớn người thử hoàn thành ba nhiệm vụ không cần tác giả làm thay. Đây là tín hiệu định hướng, không phải NFR hay kết quả đã đạt. Báo cáo số người thực tế và từng tình huống thay vì suy rộng tỷ lệ thị trường.

## Lưu bằng chứng và quyền riêng tư

Dùng mã P01…; xin đồng ý trước khi ghi âm/ảnh. Ghi ngày, kịch bản, câu trả lời và quan sát tách biệt. Bản thô giữ riêng; Wiki chỉ chứa tổng hợp ẩn danh. Cho phép người tham gia dừng hoặc yêu cầu loại dữ liệu của họ. Mỗi phát hiện có mã EV và liên kết quyết định.

Nếu chưa có prototype, dùng phác thảo/form đơn giản; đánh dấu chính xác phương tiện thử. Không cần làm giao diện hoàn chỉnh trước khi học được điều cần học.

---
[Trang chủ](Home) · [Kế hoạch](15-Project-Plan) · [Truy vết](16-Traceability)