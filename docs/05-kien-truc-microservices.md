# 05. Kiến trúc microservices

## 1. Mục tiêu kiến trúc

Hệ thống được thiết kế theo microservices ngay từ đầu để tách ranh giới nghiệp vụ, cho phép các module phát triển và triển khai độc lập. Vì dự án chưa bắt đầu code, các service phải được thiết kế vừa đủ rõ ràng, tránh tạo quá nhiều phụ thuộc mạng hoặc tách service chỉ theo bảng dữ liệu.

## 2. Sơ đồ tổng thể

```mermaid
flowchart LR
    B[Browser/Mobile Web] --> N[Nginx]
    N --> G[API Gateway]
    G --> I[Identity Service]
    G --> O[Organization Service]
    G --> H[HR Service]
    G --> W[Benefit Service]
    G --> A[Approval Service]
    G --> S[Survey Service]
    G --> AN[Anonymity Service]
    G --> R[Reporting Service]
    G --> F[File Service]
    G --> NO[Notification Service]
    G --> AU[Audit Service]
    W -. REST .-> A
    H -. Event .-> AU
    W -. Event .-> NO
    S -. Event .-> NO
    AU --> AQ[(Audit DB)]
    I --> IDB[(Identity DB)]
    O --> ODB[(Organization DB)]
    H --> HDB[(HR DB)]
    W --> WDB[(Benefit DB)]
    A --> ADB[(Approval DB)]
    S --> SDB[(Survey DB)]
    AN --> ANDB[(Anonymity DB)]
    G -.-> RD[(Redis)]
    W -.-> MQ[(RabbitMQ)]
    NO -.-> SMTP[SMTP]
    F --> OBJ[(MinIO/S3)]
```

## 3. Thành phần hạ tầng

### 3.1. Nginx

- Reverse proxy phía ngoài.
- TLS termination nếu phù hợp hạ tầng.
- Chuyển request vào API Gateway.
- Cấu hình body size, timeout và security headers.
- Không chứa logic phân quyền nghiệp vụ.

### 3.2. API Gateway

- Một entry point cho frontend.
- Xác thực access token ở mức biên.
- Route đến service.
- Gắn correlation/request ID.
- Rate limiting cơ bản.
- Chuẩn hóa lỗi giao tiếp.
- Không sở hữu dữ liệu nghiệp vụ.

Gateway vẫn không thay thế authorization bên trong service. Service phải tự kiểm tra quyền và scope khi truy cập resource.

### 3.3. PostgreSQL

- Mỗi service sở hữu database hoặc schema riêng.
- Service không đọc bảng của service khác.
- Migration do service sở hữu quản lý.
- Transaction chỉ bảo đảm trong một service/database.
- Giao dịch liên service dùng saga/event, không dùng distributed transaction mặc định.

### 3.4. Redis

Dùng cho:

- Cache dữ liệu ít thay đổi.
- Rate limit.
- Distributed lock cho job.
- Idempotency key ngắn hạn.
- Session/temporary state nếu cần.

Redis không phải nguồn dữ liệu chính. Mọi dữ liệu cần khôi phục nghiệp vụ phải nằm ở PostgreSQL hoặc object storage.

### 3.5. RabbitMQ

Dùng cho:

- Event nghiệp vụ.
- Notification bất đồng bộ.
- Job nền.
- Retry và dead-letter queue.

Mỗi event cần event name, version, event ID, occurredAt, correlation ID và payload ổn định.

### 3.6. Object storage

- Local development: MinIO.
- Production: MinIO hoặc S3-compatible storage.
- Database chỉ lưu metadata, key, size, mime type, checksum và quan hệ nghiệp vụ.
- Tải file qua File Service, không public bucket trực tiếp.

## 4. Danh sách service

### 4.1. `api-gateway`

Chịu trách nhiệm routing, authentication boundary, request context, rate limit và API public.

### 4.2. `identity-service`

Sở hữu:

- User account.
- Password hash.
- Refresh token/session.
- Password reset.
- Account status.
- Security login event.

Không sở hữu vai trò nghiệp vụ chi tiết nếu role assignment được đặt ở Organization Service; Identity chỉ cung cấp identity claims cơ bản.

### 4.3. `organization-service`

Sở hữu:

- Cây tổ chức.
- Đơn vị công đoàn.
- Quan hệ membership.
- Role assignment.
- Data scope.

### 4.4. `hr-service`

Sở hữu:

- Employee profile.
- Employment history.
- Profile change request.
- HRM adapter.
- Mapping và đồng bộ dữ liệu ngoài.

### 4.5. `benefit-service`

Sở hữu:

- Benefit category.
- Benefit policy.
- Benefit request.
- Eligibility result.
- Payment record metadata.

### 4.6. `approval-service`

Sở hữu:

- Workflow definition.
- Approval instance.
- Approval step.
- Decision.
- Actor/role snapshot tại thời điểm quyết định.

### 4.7. `survey-service`

Sở hữu:

- Survey metadata.
- Question/option.
- Audience reference.
- Định danh response nếu khảo sát không ẩn danh.
- Aggregation theo policy.

### 4.8. `anonymity-service`

Sở hữu:

- Token hash.
- Token status.
- Survey anonymity configuration.
- One-time use transaction.
- Metadata tối thiểu phục vụ chống gian lận.

Service này không sở hữu câu trả lời nội dung.

### 4.9. `notification-service`

Sở hữu template, notification, delivery attempt và retry state.

### 4.10. `automation-service`

Chạy scheduler/job, đọc dữ liệu qua contract đã định nghĩa, tạo event nghiệp vụ và bảo đảm idempotency.

### 4.11. `reporting-service`

Xây dựng read model hoặc aggregate phục vụ dashboard. Không bypass data scope. Dữ liệu báo cáo có thể eventually consistent và phải ghi rõ thời điểm cập nhật.

### 4.12. `file-service`

Quản lý upload, metadata, signed access, kiểm tra loại file, dung lượng và quyền tải xuống.

### 4.13. `audit-service`

Nhận audit event từ các service, lưu append-oriented log và cung cấp truy vấn theo quyền.

## 5. Nguyên tắc sở hữu dữ liệu

1. Mỗi dữ liệu nghiệp vụ có một service owner.
2. Không dùng shared database để bỏ qua API contract.
3. Service khác chỉ nhận bản sao cần thiết qua event hoặc read model.
4. ID của resource có thể được tham chiếu giữa service nhưng không biến service nhận thành owner.
5. Không dùng foreign key database xuyên service.
6. Xóa hoặc vô hiệu hóa phải phát event nếu service khác cần biết.

## 6. Giao tiếp

### 6.1. Đồng bộ

Dùng REST nội bộ khi caller cần kết quả ngay, ví dụ kiểm tra quyền hoặc lấy policy hiện hành.

Yêu cầu:

- Timeout rõ ràng.
- Retry có giới hạn và chỉ áp dụng thao tác an toàn.
- Circuit breaker cho dependency không ổn định.
- Correlation ID.
- Contract test.

### 6.2. Bất đồng bộ

Dùng RabbitMQ khi:

- Tác vụ không cần kết quả ngay.
- Có nhiều consumer.
- Cần retry.
- Cần tách notification, audit, reporting khỏi request chính.

Event không phải command. Event mô tả việc đã xảy ra; command yêu cầu service thực hiện hành động.

## 7. Outbox và nhất quán dữ liệu

Khi một service vừa thay đổi dữ liệu vừa cần phát event:

1. Ghi thay đổi nghiệp vụ và outbox record trong cùng transaction.
2. Worker đọc outbox chưa gửi.
3. Publish event.
4. Đánh dấu đã gửi.
5. Retry khi broker tạm thời lỗi.

Consumer phải idempotent vì event có thể được nhận nhiều lần.

## 8. HRM adapter

Tạo interface trong `hr-service`:

```ts
interface ExternalHrmAdapter {
  fetchEmployees(input: FetchEmployeesInput): Promise<ExternalEmployeePage>;
  fetchEmployee(id: string): Promise<ExternalEmployee | null>;
  healthCheck(): Promise<AdapterHealth>;
}
```

Các adapter cụ thể không được làm lan format của hệ thống ngoài vào domain model. Cần có:

- External DTO.
- Mapping layer.
- Validation.
- Conflict policy.
- Sync cursor/checkpoint.
- Dry-run/preview.
- Error report.

## 9. Quan sát hệ thống

Mỗi request/event nên có:

- `requestId`.
- `correlationId`.
- `traceId` nếu dùng tracing.
- service name.
- operation.
- duration.
- result/status.

Metrics tối thiểu:

- Request count/error/latency.
- Queue depth.
- Consumer failure/retry.
- Database connection pool.
- Job success/failure.
- Notification delivery.
- File upload failure.

## 10. Quy tắc triển khai ban đầu

Trong local development có thể chạy nhiều service bằng Docker Compose. Mỗi service phải có:

- Dockerfile.
- Health endpoint.
- Environment schema.
- Migration command.
- Seed command nếu cần.
- Graceful shutdown.
- Log format thống nhất.
- README riêng nếu service đủ lớn.

## 11. Rủi ro kiến trúc

- Microservices tăng chi phí vận hành và debug.
- Distributed transaction khó hơn transaction đơn service.
- Eventual consistency cần hiển thị trạng thái rõ ràng.
- API contract phải được version và kiểm thử.
- Nếu service quá nhỏ, số lượng network call tăng không cần thiết.

Do đó, ranh giới service phải dựa trên bounded context và quyền sở hữu nghiệp vụ, không chỉ dựa trên từng bảng database.
