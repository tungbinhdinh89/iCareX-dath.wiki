# 01 — Vấn đề và định hướng giải pháp

## Bối cảnh và phát biểu vấn đề

Chủ xe có thể cần ghi nhận chi phí sau khi đổ nhiên liệu hoặc thực hiện dịch vụ, đồng thời nhớ lịch chăm sóc nhiều hạng mục có chu kỳ khác nhau. Thông tin có thể nằm trong hóa đơn, ghi chú hoặc trí nhớ. Đây là tình huống cần khảo sát, chưa phải kết luận về hành vi của toàn bộ chủ xe.

**Vấn đề cần kiểm chứng:** chủ xe cá nhân có khó khăn khi tập hợp chi phí và biết hạng mục bảo dưỡng nào sắp đến hạn theo thời gian/km hay không; liệu một nhật ký tập trung có tạo giá trị đủ lớn để họ duy trì nhập dữ liệu?

## Người dùng và bối cảnh sử dụng

| Nhóm | Nhu cầu dự kiến | Vai trò trong dự án |
|---|---|---|
| Người trực tiếp chăm sóc xe máy cá nhân | Ghi nhanh, nhớ lần thay dầu/dịch vụ, xem chi phí | Người dùng mục tiêu |
| Người trực tiếp chăm sóc ô tô cá nhân | Theo dõi nhiều hạng mục và lịch sử dịch vụ | Người dùng mục tiêu |
| Chủ nhiều phương tiện cá nhân | Phân biệt lịch và chi phí từng xe | Trường hợp cần hỗ trợ, không đồng nghĩa đội xe |
| Gara, đơn vị vận tải, người quản lý tài xế | Phân công, kho, đơn việc, vận hành doanh nghiệp | Ngoài phạm vi v1 |

Các thời điểm cần quan sát: vừa đổ nhiên liệu, nhận xe sau bảo dưỡng, kiểm tra xe trước khi sử dụng và cuối tháng muốn tổng hợp chi phí. Chỉ nhập liệu khi đã dừng xe an toàn.

## Định hướng giải pháp

Một tài khoản có nhiều xe. Mỗi xe có nhật ký nhiên liệu, dịch vụ và ODO; kế hoạch bảo dưỡng riêng theo tháng/km; trạng thái hạn và thông báo được tính từ dữ liệu đã ghi. Dashboard hỗ trợ xem nhanh; báo cáo hỗ trợ đối chiếu theo xe, thời gian và loại chi phí.

Ứng dụng không chẩn đoán hỏng hóc và không tự đặt chu kỳ đúng cho mọi mẫu xe. Người dùng nhập chu kỳ phù hợp từ tài liệu xe hoặc thông tin dịch vụ đáng tin cậy. Hệ thống luôn cho biết ngày cập nhật ODO, không giả định đây là số km thời gian thực.

## Giá trị sản phẩm và giá trị học tập

| Sản phẩm cần kiểm chứng | Đồ án cần chứng minh |
|---|---|
| Nhập dữ liệu đủ thuận tiện để duy trì | Form, validation và luồng end-to-end hoạt động |
| Dễ hiểu hạng mục cần chú ý | Logic tính hạn có test biên rõ ràng |
| Tra cứu lịch sử và chi phí nhất quán | Transaction, quyền sở hữu, truy vấn báo cáo đúng |
| Phù hợp nhu cầu chủ xe cá nhân | Phạm vi khả thi cho một người, code bảo trì được |

## Tiêu chí thành công dự kiến

- Người thử hoàn thành ba tác vụ cốt lõi với ít hỗ trợ; ghi chi tiết tại kế hoạch nghiên cứu.
- Kết quả tổng chi phí và kỳ bảo dưỡng đối chiếu được với dữ liệu mẫu.
- FR/NFR có test hoặc minh chứng phù hợp; không coi giao diện đẹp là bằng chứng toàn hệ thống đạt yêu cầu.

Chưa cam kết tỷ lệ tiết kiệm chi phí, giảm hỏng xe hay quy mô thị trường. Những tuyên bố này cần nghiên cứu dài hạn riêng.

---
[Trang chủ](Home) · [Kế hoạch](15-Project-Plan) · [Truy vết](16-Traceability)