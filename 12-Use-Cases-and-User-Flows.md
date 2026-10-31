# 12 — Use case, scenario và luồng chính

## Tác nhân và ranh giới

Khách đăng ký/đăng nhập. Chủ xe đã xác thực quản lý dữ liệu của mình. Worker là thành phần nội bộ, không phải người dùng hoặc admin. Backend, database và giao diện thuộc ranh giới VehicleCare.

Use-case diagram UML được cung cấp riêng trong `diagrams/vehiclecare-use-cases.svg` và nguồn PlantUML `.puml` của gói tài liệu. Khi đưa lên Wiki, chép thư mục `diagrams` cùng các trang.
/Users/nguyenstephen/Downloads/VehicleCare-GitHub-Wiki/wiki/diagrams/vehiclecare-use-cases.svg



## Danh mục use case

| ID | Tên | Yêu cầu |
|---|---|---|
| UC01 | Quản lý đăng ký và phiên | FR01 |
| UC02 | Quản lý xe | FR02 |
| UC03 | Quản lý ODO | FR03 |
| UC04 | Quản lý nhiên liệu | FR04 |
| UC05 | Ghi dịch vụ và hoàn thành plan | FR05, FR08 |
| UC06 | Thiết lập kế hoạch | FR06 |
| UC07 | Xem trạng thái và xử lý nhắc | FR07, FR09 |
| UC08 | Tra cứu lịch sử | FR10 |
| UC09 | Dashboard và báo cáo | FR11 |
| UC10 | Hồ sơ và cài đặt | FR01, FR12 |

## Tiền/hậu điều kiện chung

UC02–UC10 cần phiên hợp lệ và kiểm tra owner; chỉ các mutation trên xe đang sử dụng được chấp nhận. Lỗi quyền trả 401/404 phù hợp; dữ liệu sai trả lỗi theo trường; version cũ trả 409 kèm hướng dẫn tải lại. Thành công thay đổi dữ liệu phải được commit; lỗi transaction không để dữ liệu một phần. Query không làm thay đổi nghiệp vụ.

## Scenario UC01 — Đăng ký và quản lý phiên

**Kích hoạt:** khách chọn đăng ký/đăng nhập. **Tiền điều kiện:** có kết nối, chưa cần phiên cho register/login.

1. Nhập email, tên, mật khẩu/xác nhận khi đăng ký; backend chuẩn hóa và kiểm tra.
2. Tạo tài khoản bằng Identity, sau đó người dùng đăng nhập.
3. Backend xác thực, tạo session và token; frontend mở khu vực cá nhân.
4. Khi đăng xuất, backend revoke session; frontend xóa token và query cache.

**Nhánh lỗi:** email trùng, password policy, login sai/rate limit, refresh hết hạn hoặc reuse. **Hậu điều kiện:** chỉ phiên hợp lệ truy cập được; logout/đổi mật khẩu làm phiên tương ứng mất hiệu lực. Reload yêu cầu đăng nhập lại theo quyết định auth hiện tại.

## Scenario UC02 — Quản lý xe

**Kích hoạt:** chọn Thêm/Sửa/Lưu trữ/Khôi phục xe.

1. Nhập/xem thông tin và mốc ban đầu.
2. Kiểm tra ngày, ODO và owner; nếu sửa mốc phải kiểm tra toàn chuỗi liên quan.
3. Lưu và cập nhật danh sách/chi tiết.
4. Archive giữ lịch sử, chặn ghi mới; restore đánh giá lại plan theo dữ liệu hiện hành.

**Nhánh lỗi:** trường thiếu, mốc sai, version cũ, không tìm thấy. **Hậu điều kiện:** thông tin và trạng thái nhất quán; không có xóa cứng xe.

## Scenario UC03 — Quản lý ODO

1. Chọn xe và thao tác trên reading thủ công.
2. Nhập ngày/ODO hoặc xác nhận xóa; backend kiểm tra reading trước/sau và baseline liên quan.
3. Cập nhật reading, ODO hiện tại và trạng thái plan.

**Nhánh:** reading thuộc nhiên liệu/dịch vụ chuyển tới nguồn; mốc ban đầu không xóa trực tiếp; dữ liệu phá vỡ chuỗi bị từ chối. **Hậu điều kiện:** nhập quá khứ không ghi đè ODO mới nhất bằng giá trị cũ.

## Scenario UC04 — Ghi và điều chỉnh nhiên liệu

1. Chọn xe, ngày, ODO, lít, tiền và ghi chú.
2. Gửi requestId khi tạo; validate dữ liệu và kiểm tra quyền/chuỗi.
3. Lưu nhiên liệu và reading liên kết trong đơn vị thay đổi nhất quán.
4. Tính lại dữ liệu liên quan; trả kết quả; frontend làm mới danh sách/báo cáo.

**Nhánh:** retry cùng ID trả dữ liệu đã tạo; khác payload conflict. Sửa/xóa dùng version, cập nhật/xóa reading nguồn và kiểm tra ảnh hưởng. **Hậu điều kiện:** không trùng chi phí hoặc reading mồ côi.

## Scenario UC05 — Dịch vụ và hoàn thành bảo dưỡng

1. Từ xe hoặc nhắc, mở form; nếu từ nhắc, chọn sẵn plan.
2. Nhập ngày, ODO và các dòng Repair/Maintenance với tiền.
3. Tùy chọn liên kết từng dòng Maintenance tới plan cùng xe; không lặp plan trong dịch vụ.
4. Validate, ghi dịch vụ/dòng/reading; tìm completion mới nhất của các plan bị ảnh hưởng.
5. Tính kỳ, trạng thái và notification; commit; trả kết quả.

**Nhánh:** tổng bằng 0, plan sai xe, completion trước baseline hoặc trùng ngày cùng plan bị từ chối. Lỗi ở một bước ghi rollback toàn bộ. Sửa/xóa dịch vụ tìm lại completion còn hợp lệ, không luôn lấy bản vừa sửa làm mới nhất.

**Hậu điều kiện:** chỉ plan được liên kết thay đổi mốc; chi phí tính một lần.

## Scenario UC06 — Cấu hình kế hoạch

1. Chọn xe và hạng mục; chọn Time/Distance/Either.
2. Nhập baseline, ý nghĩa baseline, chu kỳ và ngưỡng tương ứng.
3. Kiểm tra dữ liệu, tên trùng trong xe và quan hệ lịch sử; lưu.
4. Hiển thị hạn và trạng thái; pause/resume không đặt lại chu kỳ.

**Nhánh:** chỉ xóa nếu chưa có completion; plan đã có lịch sử phải pause. **Hậu điều kiện:** baseline không tạo dịch vụ hoặc chi phí giả.

## Scenario UC07 — Xem và xử lý nhắc

1. Worker khởi động/định kỳ hoặc mutation làm đánh giá plan.
2. Hệ thống tạo/tái sử dụng nhắc hiện hành theo plan/kỳ/mức; loại nhắc lỗi thời khỏi badge.
3. Chủ xe mở inbox, xem lý do và đánh dấu đã đọc.
4. Muốn ghi việc đã làm thì chuyển UC05.

**Nhánh:** từ chối browser permission vẫn đọc inbox; pause/archive/tắt nhắc dừng nhắc chủ động; restart đánh giá từ DB. **Hậu điều kiện:** đọc nhắc không hoàn thành plan, quét lặp không tạo trùng.

## Scenario UC08 — Tra cứu lịch sử

1. Chọn xe/ngày/loại/từ khóa và trang.
2. Backend trả hoạt động sắp xếp ổn định theo ngày và khóa phụ.
3. Mở chi tiết hoặc chuyển form nguồn.

**Nhánh:** không có kết quả hiển thị empty state; from > to báo lỗi. **Hậu điều kiện:** reading tự sinh không thành hoạt động riêng trùng; xe archive chỉ đọc.

## Scenario UC09 — Báo cáo

1. Chọn một/tất cả xe, khoảng ngày và nhóm chi phí; tùy chọn gồm archive.
2. Backend tổng hợp fuel amount và service item amount.
3. Hiển thị tổng, biểu đồ và bảng đối chiếu.

**Nhánh:** không có dữ liệu tổng bằng 0; khoảng ngày sai bị từ chối. **Hậu điều kiện:** không cộng lại tổng service; sửa/xóa hoạt động được phản ánh sau làm mới.

## Scenario UC10 — Hồ sơ và cài đặt

1. Đọc hồ sơ/cấu hình của user hiện tại.
2. Sửa tên, đổi mật khẩu hoặc cấu hình nhắc/ngưỡng ODO cũ.
3. Validate và lưu; đổi mật khẩu thu hồi session; bật nhắc đánh giá trạng thái hiện tại.

**Nhánh:** email chỉ đọc; mật khẩu cũ sai không đổi; ngưỡng không nguyên dương bị từ chối. **Hậu điều kiện:** tắt nhắc không xóa lịch sử; dữ liệu không lẫn giữa tài khoản.

## UF01 — Ghi chi phí nhiên liệu

```mermaid
flowchart TD
    A["Chọn xe đang sử dụng"] --> B["Nhập ngày, ODO, lít, tiền"]
    B --> C{"Dữ liệu hợp lệ?"}
    C -->|Không| B
    C -->|Có| D["Gửi yêu cầu lưu"]
    D --> E{"Commit thành công?"}
    E -->|Có| F["Cập nhật lịch sử và báo cáo"]
    E -->|Lỗi| G["Giữ form, báo lỗi hoặc conflict"]
    G --> B
```

## UF02 — Từ nhắc đến hoàn thành bảo dưỡng

```mermaid
flowchart TD
    A["Mở nhắc hiện hành"] --> B["Xem xe, hạn và lý do"]
    B --> C{"Đã thực hiện bảo dưỡng?"}
    C -->|Chưa| D["Đọc nhắc, giữ nguyên kỳ"]
    C -->|Rồi| E["Nhập dịch vụ và liên kết plan"]
    E --> F{"Hợp lệ và lưu được?"}
    F -->|Không| E
    F -->|Có| G["Tính kỳ tiếp theo và cập nhật nhắc"]
```

## UF03 — Sửa/xóa dữ liệu quá khứ

```mermaid
flowchart TD
    A["Mở hoạt động nguồn"] --> B["Sửa hoặc xác nhận xóa"]
    B --> C{"Version và chuỗi hợp lệ?"}
    C -->|Không| D["Giải thích lỗi, tải lại hoặc sửa"]
    D --> B
    C -->|Có| E["Cập nhật và tính lại dữ liệu trong transaction"]
    E --> F{"Commit được?"}
    F -->|Không| G["Rollback và báo lỗi"]
    F -->|Có| H["Hiển thị ODO, kỳ, chi phí và nhắc đã cập nhật"]
```

Trong UF03, các thay đổi dữ liệu nhất quán phải được tính/lưu trong cùng transaction; nút cuối mô tả kết quả người dùng thấy sau commit, không cho phép commit dữ liệu nửa chừng rồi mới sửa nghiệp vụ.

---
[Trang chủ](Home) · [Kế hoạch](15-Project-Plan) · [Truy vết](16-Traceability)