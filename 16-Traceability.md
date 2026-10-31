# 16 — Truy vết và nghiệm thu

## Quy ước mã

EV = nguồn đã khảo sát; AN = phân tích của tác giả; A = giả định chưa kiểm chứng; UN = nhu cầu đề xuất; DEC = quyết định; FR/NFR = yêu cầu; US = story; F = feature; UC/UF = use case/flow; T = task dự kiến; AT = acceptance test dự kiến.

Các nhu cầu dưới đây được suy ra từ định hướng và giả định, không phải kết quả phỏng vấn. Một tính năng có thể phục vụ yêu cầu học thuật hoặc kỹ thuật; phải ghi đúng cơ sở thay vì tạo bằng chứng người dùng.

## Ma trận nghiệp vụ

| Cơ sở | Nhu cầu đề xuất | Quyết định | FR / US | Feature | UC / Flow | Task | Test |
|---|---|---|---|---|---|---|---|
| Ràng buộc dữ liệu riêng | UN01: giữ tài khoản/dữ liệu riêng | DEC01,DEC07 | FR01 / US01–03 | F01 | UC01,UC10 | T02,T07,T09 | AT01,AT02 |
| A01, định hướng nhiều xe | UN02: phân biệt và giữ lịch sử xe | DEC01 | FR02 / US04–05 | F02 | UC02 | T03,T07 | AT02,AT03 |
| A02,A07 | UN03: biết ODO và độ mới dữ liệu | DEC03 | FR03 / US06 | F03 | UC03,UF03 | T03,T07,T09 | AT04,AT11 |
| EV01,A02 | UN04: ghi nhận nhiên liệu | DEC04 | FR04 / US07 | F04 | UC04,UF01 | T04,T07 | AT05,AT10 |
| EV02,A01 | UN05: lưu dịch vụ thực tế | DEC04 | FR05 / US08 | F05 | UC05 | T04,T07 | AT06,AT10 |
| EV02,A03,A04 | UN06: cấu hình kỳ phù hợp | DEC04 | FR06 / US09 | F06 | UC06 | T05,T08 | AT07 |
| A03,A07 | UN07: hiểu hạn và lý do | DEC04 | FR07 / US10 | F07 | UC07,UF02 | T05,T06,T08 | AT07 |
| EV02,A01 | UN08: cập nhật kỳ sau thực hiện | DEC04 | FR08 / US11 | F08 | UC05,UF02–03 | T06 | AT08 |
| A01,A07 | UN09: theo dõi việc cần chú ý | DEC06 | FR09 / US12 | F09 | UC07,UF02 | T06,T08 | AT09 |
| EV01,A01 | UN10: tìm hoạt động cũ | DEC04 | FR10 / US13 | F10 | UC08,UF03 | T08 | AT04,AT12,AT14 |
| A06 | UN11: đối chiếu chi phí | DEC04 | FR11 / US14 | F11 | UC09 | T08,T09 | AT10,AT13 |
| A05,A07 | UN12: điều chỉnh và sử dụng thuận tiện | DEC02,DEC06 | FR12 / US15 | F12 | UC10 | T07,T08,T09 | AT09,AT12,AT15 |

## Ma trận phi chức năng

| NFR | Task | Minh chứng dự kiến |
|---|---|---|
| NFR01 | T02,T03,T04,T09 | AT01/02, gọi API thật bằng hai tài khoản |
| NFR02 | T02,T09,T10 | AT16, JWT validation/revoke/rotation, HTTPS, kiểm tra secrets/log |
| NFR03 | T03–T06,T09 | AT05/06/10/11 và constraint/transaction PostgreSQL |
| NFR04 | T07,T08,T09 | AT12 ở ba kích thước, bàn phím, lỗi mạng |
| NFR05 | T09,T10 | AT13, script tải và báo cáo p95, cấu hình máy |
| NFR06 | T06,T09 | AT09, clock kiểm soát và thời gian worker/poll |
| NFR07 | T01,T05,T09 | Architecture test, CI build/test/lint/typecheck |
| NFR08 | T01,T10 | AT13, checkout sạch, restart, backup/restore |
| NFR09 | T03,T05,T06,T08 | AT04/07/08/10, dữ liệu biên |
| NFR10 | T02,T06,T09,T10 | AT17, lỗi API/worker, traceId và health DB |

## Acceptance test dự kiến

Giữ AT01–AT13 của spec; bổ sung AT14–AT17 để rõ phần còn lại. Tất cả đang ở trạng thái **Planned / chưa chạy**.

| ID | Tình huống | Kết quả mong đợi |
|---|---|---|
| AT01 | Email trùng, login sai, logout | Không tạo account/phiên sai; session revoke và FE clear |
| AT02 | A đọc/sửa/xóa/liên kết dữ liệu B | Không truy cập hoặc thay đổi được |
| AT03 | Archive/restore | Lịch sử giữ, chặn ghi và nhắc; restore đánh giá hiện hành |
| AT04 | ODO âm/sai chuỗi/nhập quá khứ | Từ chối sai; hiện tại không lùi |
| AT05 | Retry fuel; sửa/xóa | Không trùng; chi phí/ODO/hạn đúng |
| AT06 | Service nhiều dòng; lỗi giữa transaction | Tổng đúng; rollback toàn bộ |
| AT07 | Ba mode, đúng/trước/sau hạn, cuối tháng | Kết quả và ưu tiên trạng thái đúng |
| AT08 | Completion một plan; nhập cũ; xóa mới nhất | Chỉ plan liên quan; mốc tìm lại đúng |
| AT09 | Worker lặp/restart/pause/archive/permission denied | Không mất/trùng; inbox độc lập quyền browser |
| AT10 | Fuel 200.000 + Repair 100.000 + Maintenance 150.000 | Tổng 450.000; bảng/biểu đồ khớp |
| AT11 | Hai tab sửa cùng version | Yêu cầu xung đột nhận 409; không phá chuỗi xe |
| AT12 | Responsive, keyboard, empty/loading/error | Dùng được, không tràn trang, có retry rõ |
| AT13 | Tải mục tiêu; checkout/restart/restore | Đạt ngưỡng đo và tái lập dữ liệu, có bằng chứng |
| AT14 | Timeline lọc kết hợp và reading nguồn | Không trùng hoạt động, phân trang ổn định, không rò dữ liệu |
| AT15 | Cấu hình ngưỡng/tắt-bật nhắc | Validate, lưu theo owner, không xóa lịch sử, đánh giá lại |
| AT16 | JWT hết hạn/sai issuer/signature; revoke/refresh reuse/password change | Từ chối đúng; rotation một lần; thu hồi đúng phiên; không lộ token |
| AT17 | API/worker lỗi và DB health | ProblemDetails có traceId; log không secrets; worker tiếp tục vòng sau |

## Quy trình cập nhật

Khi tạo Issue thật, thêm URL vào Txx thay vì giả số `#`; backlog chi tiết và
deadline nằm ở trang 15 và GitHub Project. Khi chạy test, bổ sung
ngày/commit/môi trường/input/expected/actual/Pass-Fail và link bằng chứng. Khi
có phỏng vấn, nối EV mới vào UN và ghi DEC nếu thay đổi yêu cầu.

Trước milestone kiểm tra: FR/NFR nào chưa có task/test; task nào không có cơ sở; thay đổi code nào chưa sửa tài liệu; bằng chứng nào bị công khai thông tin riêng tư. Chỉ đánh dấu hoàn tất toàn dự án sau khi toàn bộ phạm vi đã cam kết có bằng chứng phù hợp.

---
[Trang chủ](Home) · [Kế hoạch](15-Project-Plan) · [Truy vết](16-Traceability)