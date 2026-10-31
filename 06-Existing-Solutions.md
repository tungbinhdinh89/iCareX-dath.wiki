# 06 — Phân tích năm giải pháp thay thế

## Phương pháp và giới hạn

Desk research ngày 30/10/2026 dựa trên trang chính thức của ba sản phẩm; bổ sung phân tích hai quy trình thủ công. Chưa đăng ký, dùng thử hoặc đo trải nghiệm các sản phẩm. Không chấm điểm tốc độ, giá, chất lượng hoặc tuyên bố thiếu tính năng khi nguồn không xác nhận.

## 1. Fuelio — ứng dụng theo dõi chi phí xe

**Nguồn EV01:** [fuel.io](https://www.fuel.io/).

Trang sản phẩm mô tả ghi nhiên liệu, theo dõi chi phí, nhắc dịch vụ và timeline. Nhóm chức năng này gần với nhật ký sử dụng xe của VehicleCare.

**Bài học thiết kế của tác giả:** nên có luồng ghi nhanh và một lịch sử thống nhất. Chỉ sao chép tên tính năng không tạo khác biệt. Chưa đánh giá trực tiếp ngôn ngữ, thao tác nhập hoặc mức phù hợp với người dùng mục tiêu.

## 2. Drivvo — chi phí và bảo dưỡng

**Nguồn EV02:** [FAQ chính thức](https://www.drivvo.com/en/faq/).

FAQ mô tả nền tảng web/mobile, lịch sử dịch vụ và nhắc theo thời gian hoặc ODO. Nhắc lặp có thể được cập nhật sau khi ghi hoạt động liên quan.

**Bài học thiết kế của tác giả:** cần phân biệt xem nhắc với hoàn thành dịch vụ. Vì đã có sản phẩm phục vụ web, không xem “có web app” là lợi thế độc nhất. Cần kiểm chứng tính dễ hiểu của form và giới hạn phạm vi riêng của đồ án.

## 3. Fleetio — giải pháp liên quan cho đội xe

**Nguồn EV03:** [Danh mục tính năng](https://www.fleetio.com/features).

Nguồn liệt kê lịch bảo dưỡng, lịch sử dịch vụ, work orders, phụ tùng và các tích hợp đội xe. Đây là giải pháp liên quan để học cách tổ chức nghiệp vụ, không phải đối thủ cùng phân khúc cá nhân.

**Bài học thiết kế của tác giả:** lịch sử và lịch bảo dưỡng có liên hệ chặt; các chức năng kho, nhân sự và lệnh sửa chữa sẽ làm đồ án cá nhân mở rộng quá mức. Chưa đưa ra đánh giá về giá hoặc hiệu quả vận hành sản phẩm.

## 4. Bảng tính tự thiết kế

**Cơ sở AN01:** phân tích một phương án thủ công, chưa quan sát người tham gia. Có thể dùng các cột xe, ngày, ODO, loại, nội dung, tiền và bảng tổng hợp.

Ưu điểm về mặt thiết kế: linh hoạt, dễ xem dữ liệu và sửa cấu trúc. Đổi lại, người lập bảng tự duy trì công thức, kiểm tra quan hệ và quy trình nhắc; nếu có script thì phải bảo trì thêm. Không khẳng định mọi bảng tính đều không thể nhắc tự động.

**Bài học:** VehicleCare phải chứng minh ích lợi của kiểm tra ODO, liên kết dịch vụ với kế hoạch và báo cáo thống nhất, thay vì chỉ thay bảng tính bằng form.

## 5. Sổ tay/hóa đơn kết hợp lịch nhắc ngày

**Cơ sở AN02:** phân tích quy trình khả dĩ, chưa chứng minh mức phổ biến. Người dùng giữ lịch sử giấy và đặt nhắc ngày riêng cho từng việc.

Ưu điểm: dễ bắt đầu, không cần nhập mọi dữ liệu vào một hệ thống. Hạn chế trong quy trình mô tả: tra cứu và cộng tiền thủ công; nhắc ngày không tự biết số km; người dùng phải tự đồng bộ việc đã làm với lần nhắc tiếp theo.

**Bài học:** giảm số bước ghi nhận và làm rõ dữ liệu nào thật sự bắt buộc; không giả định số hóa luôn tốt hơn cách người dùng đang quen.

## Tổng hợp cơ hội và quyết định

| Bài học | Tác động đến VehicleCare |
|---|---|
| Nhóm chức năng đã có trên thị trường | Không tuyên bố ý tưởng độc nhất hoặc đã tìm thấy khoảng trống thị trường |
| Dữ liệu nguồn liên quan trực tiếp lịch nhắc | Chỉ completion hợp lệ mới chuyển kỳ; sửa lịch sử phải tính lại |
| Nhiều chức năng doanh nghiệp không phục vụ mục tiêu cá nhân | Loại đội xe, tài xế, kho, work order khỏi v1 |
| Quy trình thủ công là phương án cạnh tranh thực tế cần kiểm tra | Phỏng vấn về cách đang dùng và chi phí chuyển đổi |

Định hướng khác biệt **dự kiến** là trải nghiệm tiếng Việt nhất quán, phạm vi gọn và lý do nhắc rõ ràng; chưa chứng minh các sản phẩm khác không có những đặc điểm này. Giá trị học thuật nằm ở quá trình phân tích, thiết kế và kiểm chứng implementation.

---
[Trang chủ](Home) · [Kế hoạch](15-Project-Plan) · [Truy vết](16-Traceability)