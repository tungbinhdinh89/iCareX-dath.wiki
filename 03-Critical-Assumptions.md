# 03 — Giả định và rủi ro

## Danh mục giả định

| ID | Giả định cần kiểm chứng | Nếu sai | Ưu tiên | Trạng thái |
|---|---|---|---|---|
| A01 | Chủ xe mục tiêu gặp khó khăn khi nhớ lịch/lưu lịch sử | Giá trị nhắc lịch yếu | Cao | Chưa xác minh với người dùng |
| A02 | Người dùng duy trì nhập ODO và chi phí thủ công | Nhắc km và báo cáo thiếu dữ liệu | Cao nhất | Chưa xác minh |
| A03 | Kết hợp thời gian/km hữu ích hơn chỉ nhắc ngày | Có thể đơn giản hóa luồng cấu hình sau đánh giá | Cao | Có tiền lệ sản phẩm, chưa chứng minh nhu cầu địa phương |
| A04 | Người dùng biết hoặc tìm được chu kỳ/baseline | Không thiết lập được kế hoạch đúng | Cao | Chưa xác minh |
| A05 | Web responsive phù hợp bối cảnh ghi nhanh | Có nguy cơ không duy trì sử dụng | Cao | Chưa thử usability |
| A06 | Báo cáo theo xe và loại chi phí có ích | Ưu tiên báo cáo có thể cần điều chỉnh | Trung bình | Chưa xác minh |
| A07 | Người dùng hiểu cảnh báo theo ODO được cập nhật thủ công | Có thể hiểu nhầm trạng thái là thời gian thực | Cao | Chưa thử khả năng hiểu |
| A08 | Reload yêu cầu login lại vẫn chấp nhận được ở v1 | Cần xem lại vòng đời phiên | Cao | Chưa thử |

## Giả định điều tra trước

Chọn A02 vì nếu người dùng không cung cấp dữ liệu đều đặn, cả nhắc kilomet và tổng hợp chi phí đều mất giá trị. Không chọn chỉ vì dễ khảo sát. Câu hỏi là người dùng thực sự có dữ liệu và ghi lại được hay không, không chỉ họ có thích ý tưởng hay không.

## Rủi ro triển khai một người

| ID | Rủi ro | Dấu hiệu theo dõi | Cách xử lý |
|---|---|---|---|
| R01 | Phạm vi lớn so với thời gian | Milestone trượt; tồn nhiều việc dở | WIP = 1; chia lát cắt hoàn chỉnh; hoãn phần ngoài v1 |
| R02 | Sai khi sửa/xóa dữ liệu quá khứ | ODO, kỳ và báo cáo lệch nhau | Test nghiệp vụ trước UI nâng cao; transaction theo xe |
| R03 | Pattern làm tăng lớp không cần thiết | Một CRUD qua nhiều wrapper không có trách nhiệm riêng | Review mục đích abstraction; State/CQRS có điều kiện |
| R04 | Chưa đủ người tham gia nghiên cứu | Chỉ có ý kiến tác giả | Mở rộng tuyển đúng đối tượng; ghi giới hạn, không giả kết quả |
| R05 | Self-host gián đoạn/mất dữ liệu | DB không có backup thử phục hồi | Compose, volume, backup/restore; có phương án demo local |
| R06 | Không có reviewer độc lập | Lỗi tác giả không tự thấy | Checklist, CI, test, self-review sau khoảng nghỉ; xin góp ý khi có thể |

Mỗi tuần cập nhật rủi ro, quyết định và tác động lịch. Không dùng việc thêm Kubernetes/Swarm để giải quyết rủi ro chưa được đo trong MVP.

---
[Trang chủ](Home) · [Kế hoạch](15-Project-Plan) · [Truy vết](16-Traceability)