# 14 — Nền tảng kỹ thuật

## Kiến trúc và stack đã chọn

Backend monolith, một database, một backend instance ở v1. Web là frontend riêng gọi REST API; production phục vụ cùng origin qua Nginx. Đây là thiết kế dự án, không yêu cầu hệ thống phân tán.

| Thành phần | Lựa chọn |
|---|---|
| Frontend | React + TypeScript strict + Vite |
| UI/routing | MUI cộng đồng, React Router |
| Data/form | TanStack Query, React Hook Form + Zod, Fetch wrapper |
| Biểu đồ | Chart.js + react-chartjs-2 |
| Backend | ASP.NET Core Web API, .NET 10 LTS |
| Persistence | PostgreSQL 17, EF Core 10, Npgsql tương thích |
| Auth | ASP.NET Core Identity + JWT, session/refresh token do backend quản lý |
| Scheduler | BackgroundService + PeriodicTimer; thông báo DB |
| API/logging | OpenAPI + Swagger UI; Serilog qua ILogger |
| Test | xUnit, PostgreSQL integration, Vitest/React Testing Library, Playwright |
| Deploy/CI | Docker Compose, Nginx production, GitHub Actions |

Hangfire chỉ thay scheduler nếu cần persistent jobs và có ADR; Redis chưa dùng; không thêm broker, Kubernetes, Swarm vào MVP. Pin phiên bản ổn định và kiểm tra tương thích khi khởi tạo; bảng trên là lựa chọn dự án, không thay changelog/documentation của package.

## Clean Architecture

```mermaid
flowchart TD
    API["Api"] --> APP["Application"]
    API --> INF["Infrastructure"]
    APP --> DOM["Domain"]
    INF --> APP
    INF --> DOM
```

- Domain: entity, invariant, policy/strategy và domain event thuần; không EF/HTTP/Identity/Serilog.
- Application: use case, DTO, interface persistence/clock/current user; không DbContext/IQueryable/HttpContext.
- Infrastructure: EF, mapping, repository/DAO, auth adapter, clock và tích hợp.
- Api: controller, middleware, auth, OpenAPI, DI; tham chiếu Infrastructure để composition root, không để controller truy vấn DB trực tiếp.

## Pattern có mục đích

| Pattern | Áp dụng |
|---|---|
| Repository | Truy cập entity/aggregate theo use case; không trả IQueryable ra ngoài |
| Unit of Work | Dựa trên DbContext scoped; Application sở hữu commit; tránh tự SaveChanges ở từng repository |
| Service Layer | Entry point nghiệp vụ; controller mỏng |
| DAO | Query projection cho báo cáo; không thêm lớp bọc CRUD trùng repository |
| DI / DTO | Phụ thuộc interface nhỏ; contract không lộ EF entity |
| Strategy | Time/Distance/Either, cùng evaluator dùng cho request và worker |
| Factory | Khởi tạo plan hợp lệ, có thể dùng static factory nhỏ |
| State | Enum/guard trước; chỉ State classes khi hành vi trạng thái thực sự phức tạp |
| Observer/Domain Events | Sự kiện nội bộ ODO/service thay đổi; handler được await, idempotent, nhất quán cùng transaction |
| CQRS | Chỉ use case phức tạp khi có lợi ích; một DB; không bắt buộc MediatR |

Không báo cáo enum là GoF State hoặc method gọi trực tiếp là Domain Event. SOLID được đánh giá qua trách nhiệm, khả năng thay thế, interface nhỏ và hướng phụ thuộc, không qua số lượng interface.

## Quyết định auth hiện hành

Identity lưu password hash. Access JWT TTL 15 phút; refresh ngẫu nhiên chỉ lưu hash, rotation, session tuyệt đối 7 ngày. Backend kiểm tra `sid` còn hiệu lực mỗi request; logout revoke, đổi password revoke toàn bộ. JWT validate issuer/audience/signature/expiry. Built-in bearer token của MapIdentityApi không được mặc định coi là JWT; dùng cấu hình phát/kiểm tra JWT đúng contract đã chọn.

Token FE chỉ giữ memory, reload phải login lại; không localStorage/sessionStorage/IndexedDB. DB lưu phiên không thay việc client cần gửi token. Auth policy phải được kiểm thử bằng integration tests. Các TTL là cấu hình dự án; nếu thay cần ADR. Spec cũ dùng cookie phải đồng bộ trước code.

## API, frontend và worker

- Resource REST: auth, vehicles, odometer-readings, fuel-records, service-records, maintenance-plans, notifications, activities, reports, settings.
- HTTP: 201 tạo; 200/204 thành công; 400 validation; 401 auth; 403 cấm; 404 ngoài quyền/không có; 409 conflict; 500 lỗi không dự kiến. ProblemDetails có code/traceId.
- Danh sách page/pageSize, mặc định 20, tối đa 100; date ISO, timestamp UTC. Không nhận owner từ payload làm nguồn xác thực.
- Frontend theo feature; query key đủ bộ lọc; invalidation theo ảnh hưởng; clear cache khi logout; Zod không thay backend validation.
- Worker quét khoảng 60 giây và khi khởi động, tạo DI scope mỗi đợt; dùng cùng logic hạn, DB unique chống trùng. Không giữ DbContext scoped trong singleton.
- Domain events in-process không bền qua restart; worker đánh giá DB là đường phục hồi. Chưa gửi email/push, chưa cần outbox.

## Cấu trúc repository dự kiến

```text
src/frontend/
src/backend/VehicleCare.Domain/
src/backend/VehicleCare.Application/
src/backend/VehicleCare.Infrastructure/
src/backend/VehicleCare.Api/
tests/unit/
tests/integration/
tests/e2e/
docs/spec.md
docs/rules.md
docs/adr/
docs/research/
deploy/
.github/workflows/
```

Wiki dùng cho giải thích/quyết định; spec/rules trong repo là nguồn chuẩn chi tiết. Không cập nhật hai bản yêu cầu độc lập.

## ADR và thử nghiệm kỹ thuật sớm

ADR-001 monolith/Clean; ADR-002 JWT/session; ADR-003 scheduler; ADR-004 persistence/transaction; ADR-005 deployment. Cần spike ngắn cho session revoke, EF transaction/version theo xe và vòng worker restart. Mỗi spike có câu hỏi, giới hạn thời gian và kết luận, không biến thành triển khai toàn bộ trước khi chốt scope.

## CI và vận hành

CI chạy lint/typecheck/test/build frontend; build/unit/architecture/integration backend với PostgreSQL test riêng; E2E luồng chính; build image. Compose phục vụ web/API/DB; DB không public; volume bền vững; migration chạy có kiểm soát; Nginx TLS/proxy. GitHub Actions chỉ deploy bằng secrets môi trường đáng tin cậy, không cấp secrets cho PR không tin cậy. Log không chứa password/token; kiểm tra backup/restore trước demo.

## Tài liệu nền tảng

- [Identity cho API/SPA](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/identity-api-authorization?view=aspnetcore-10.0)
- [JWT Bearer](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/configure-jwt-bearer-authentication?view=aspnetcore-10.0)

Các nguồn này hỗ trợ cơ chế auth; không biến mọi lựa chọn trong ví dụ của framework thành yêu cầu đồ án.

---
[Trang chủ](Home) · [Kế hoạch](15-Project-Plan) · [Truy vết](16-Traceability)