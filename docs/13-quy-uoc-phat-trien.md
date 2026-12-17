# 13. Quy ước phát triển

## 1. Mục tiêu

Giữ code và tài liệu nhất quán giữa nhiều microservice, giúp thành viên mới có thể hiểu cách chạy, sửa và kiểm thử mà không phải suy đoán quy ước.

## 2. Monorepo/multirepo

Kiến trúc microservices có thể tổ chức monorepo ở giai đoạn đầu để chia sẻ tooling, hoặc multirepo nếu quy trình triển khai yêu cầu. Dù lựa chọn nào, mỗi service phải giữ ranh giới domain và không import trực tiếp domain code của service khác.

Cấu trúc tham khảo monorepo:

```text
apps/
  api-gateway/
  identity-service/
  organization-service/
  hr-service/
  benefit-service/
  approval-service/
  survey-service/
  anonymity-service/
  notification-service/
  automation-service/
  reporting-service/
  file-service/
  audit-service/
web/
  frontend/
packages/
  shared-contracts/
  config/
  eslint-config/
  tsconfig/
docs/
```

Chỉ chia sẻ:

- Event contract.
- API schema.
- Logger/tracing adapter.
- Error contract.
- Utility thật sự generic.

Không chia sẻ entity hoặc repository của service.

## 3. Quy ước TypeScript/NestJS

- Bật strict mode.
- DTO ở boundary, domain model ở application/domain layer.
- Không trả entity database trực tiếp ra API.
- Controller mỏng; nghiệp vụ ở application service/use case.
- Repository interface ở domain/application, implementation ở infrastructure.
- Guard cho authorization.
- Pipe cho transport validation.
- Interceptor cho request context/response nếu cần.
- Exception filter chuẩn hóa lỗi.
- Không gọi service khác từ entity.

Tên file tham khảo:

```text
create-benefit-request.dto.ts
benefit-request.controller.ts
submit-benefit-request.use-case.ts
benefit-request.repository.ts
benefit-request.entity.ts
benefit-request.mapper.ts
```

## 4. Quy ước Next.js

- Component UI thuần không gọi trực tiếp nhiều API nghiệp vụ.
- API client tập trung.
- Server/client component phải có lý do rõ ràng.
- Form schema được dùng chung giữa validation UX và mapping lỗi, nhưng backend vẫn là nguồn quyết định.
- Không đọc secret ở client bundle.
- Component có loading/empty/error state.
- Route protected phải xử lý session hết hạn.

## 5. Naming

- TypeScript: `camelCase` cho biến/hàm, `PascalCase` cho class/type/component.
- API JSON: `camelCase`.
- PostgreSQL: `snake_case`.
- Event: PascalCase quá khứ, ví dụ `BenefitRequestApproved`.
- Command: động từ mệnh lệnh nếu dùng, ví dụ `ApproveBenefitRequest`.
- Error code: `UPPER_SNAKE_CASE` có prefix domain.
- Environment variable: `UPPER_SNAKE_CASE`.

## 6. Database

- Mọi schema change phải qua migration.
- Không chỉnh database thủ công trong môi trường chia sẻ.
- Migration phải backward-compatible khi cần rolling deploy.
- Không xóa field ngay trong cùng release với code cũ còn dùng.
- Dùng transaction cho thay đổi nghiệp vụ cần atomicity.
- Index phải có lý do truy vấn.
- Không dùng `SELECT *` trong query production quan trọng.

## 7. API và event

- API public phải có OpenAPI.
- Mọi endpoint mới phải mô tả quyền, scope, lỗi và test.
- Không dùng status code tùy tiện.
- Transition dùng action endpoint hoặc command rõ nghĩa.
- Event có version/envelope/correlation ID.
- Event payload không chứa dữ liệu thừa.
- Breaking change phải version.

## 8. Logging

Log dạng structured JSON ở môi trường server.

Mỗi log nên có:

```text
service
level
timestamp
requestId
correlationId
operation
message
errorCode
```

Không log secret, password, token rõ hoặc dữ liệu khảo sát nhạy cảm.

## 9. Biến môi trường và secret

- Tạo `.env.example` không chứa secret thật.
- Validate environment khi service khởi động.
- Secret production dùng secret manager hoặc cơ chế bảo vệ tương ứng.
- Không commit `.env`.
- Tách config local/test/staging/production.
- Ghi rõ đơn vị của timeout, duration và size.

## 10. Git

Branch tham khảo:

```text
main
 develop
 feature/BEN-004-create-benefit-request
 fix/AUTH-002-refresh-token
 chore/update-api-contract
```

Commit nên theo format:

```text
feat(benefit): create benefit request
fix(auth): revoke rotated refresh token
 test(survey): cover anonymous token reuse
 docs(api): document approval endpoints
```

Không commit:

- Secret.
- Dump dữ liệu thật.
- File build không cần thiết.
- Log chứa dữ liệu cá nhân.

## 11. Pull request

PR phải mô tả:

- Vấn đề.
- Giải pháp.
- Service bị ảnh hưởng.
- Migration.
- API/event thay đổi.
- Test đã chạy.
- Rủi ro rollback.
- Cập nhật docs.

Checklist:

- Có authorization test.
- Có validation/error mapping.
- Không có cross-service database access.
- Không lộ dữ liệu nhạy cảm.
- Có idempotency nếu cần.
- Có migration tương thích.

## 12. Tài liệu

Khi thay đổi code làm thay đổi hành vi phải cập nhật tài liệu tương ứng:

- Feature → `02-danh-sach-tinh-nang.md`.
- Workflow → `04-quy-trinh-nghiep-vu.md`.
- Service/event → `05` hoặc `09`.
- Data/schema → `06`.
- API → `07`.
- UI → `08`.
- Security → `10`.
- Error → `11`.
- Test → `12`.

## 13. Code review ưu tiên

Reviewer cần kiểm tra theo thứ tự:

1. Đúng nghiệp vụ và state transition.
2. Không bypass authorization/scope.
3. Đúng transaction/concurrency/idempotency.
4. Không lộ dữ liệu.
5. Contract tương thích.
6. Có test.
7. Hiệu năng và khả năng vận hành.
8. Style/refactor.
