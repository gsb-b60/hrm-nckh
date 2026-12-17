# 14. Quy trình triển khai kỹ thuật

## 1. Mục tiêu

Tài liệu này mô tả cách chuẩn bị môi trường, chạy các service, quản lý database, queue, object storage, log và backup. Không mô tả tiến độ hành chính của đề tài.

## 2. Môi trường

### Local

Dùng Docker Compose cho:

- PostgreSQL hoặc các database service.
- Redis.
- RabbitMQ.
- MinIO.
- Mailpit/MailHog để kiểm thử email.

Service NestJS và Next.js có thể chạy bằng hot reload ngoài container nếu thuận tiện.

### Test/CI

- Database riêng cho test.
- Broker riêng hoặc container ephemeral.
- Object storage test.
- Không gọi hệ thống HRM thật.
- Không gửi email thật.

### Production

- Secret manager.
- TLS.
- Database backup.
- Monitoring/log aggregation.
- Network policy giữa service.
- Object storage private.
- Queue có persistence.

## 3. Cấu hình môi trường

Mỗi service cần `.env.example` và schema validate:

```text
NODE_ENV
PORT
LOG_LEVEL
DATABASE_URL
REDIS_URL
RABBITMQ_URL
JWT_PUBLIC_KEY hoặc JWT_SECRET theo mô hình
ACCESS_TOKEN_TTL
REFRESH_TOKEN_TTL
FILE_STORAGE_ENDPOINT
FILE_STORAGE_BUCKET
FILE_STORAGE_ACCESS_KEY
FILE_STORAGE_SECRET_KEY
SMTP_HOST
SMTP_PORT
SMTP_USER
SMTP_PASSWORD
```

Không ghi giá trị secret thật vào repository hoặc tài liệu public.

## 4. Khởi động local

Thứ tự gợi ý:

1. Khởi động hạ tầng bằng Docker Compose.
2. Kiểm tra health PostgreSQL, Redis, RabbitMQ và MinIO.
3. Chạy migration từng service.
4. Seed dữ liệu development.
5. Khởi động service backend.
6. Khởi động API Gateway.
7. Khởi động frontend.
8. Kiểm tra login và health endpoint.

Mỗi service cần cung cấp command tương ứng trong README của service.

## 5. Health check

### Liveness

Trả lời service process còn chạy; không nhất thiết kiểm tra dependency.

### Readiness

Chỉ trả sẵn sàng khi dependency bắt buộc có thể sử dụng hoặc policy cho phép degraded mode.

Không expose thông tin secret/version nhạy cảm trong health public.

## 6. Migration

- Migration chạy tự động trong pipeline hoặc job riêng, không chạy mỗi lần app boot production nếu không kiểm soát.
- Backup/snapshot trước migration có nguy cơ.
- Migration lớn cần chiến lược expand/contract.
- Không xóa column đang được version cũ sử dụng.
- Sau migration chạy smoke test.

## 7. Seed dữ liệu

Seed development có thể tạo:

- Admin kỹ thuật.
- Người dùng ở từng role.
- Đơn vị mẫu.
- Policy phúc lợi mẫu.
- Survey mẫu.

Password seed phải là giá trị test rõ ràng và không được dùng production. Dữ liệu giả không chứa thông tin thật.

## 8. Build và release

Pipeline tối thiểu:

1. Cài dependency lockfile.
2. Lint.
3. Typecheck.
4. Unit test.
5. Integration/contract test.
6. Build service.
7. Scan dependency/image.
8. Build Docker image.
9. Tag immutable version.
10. Publish image.
11. Deploy migration theo kế hoạch.
12. Deploy service.
13. Smoke test.

## 9. Deployment microservices

- Không deploy service phụ thuộc contract mới trước khi consumer tương thích.
- Event schema phải backward-compatible trong giai đoạn chuyển tiếp.
- Cấu hình replica theo tải.
- Graceful shutdown để không mất message đang xử lý.
- Consumer dừng nhận message mới trước khi shutdown.
- Có timeout cho request nội bộ.

## 10. Queue vận hành

Theo dõi:

- Queue depth.
- Consumer count.
- Processing latency.
- Retry count.
- Dead-letter count.
- Oldest message age.

Khi replay dead-letter:

- Xác định nguyên nhân.
- Sửa lỗi trước.
- Replay theo batch nhỏ.
- Kiểm tra idempotency.
- Theo dõi side effect.

## 11. Backup và khôi phục

Backup:

- PostgreSQL theo service.
- Object storage metadata và object.
- Cấu hình cần thiết không chứa secret rõ.
- RabbitMQ chỉ backup khi cần giữ message/policy phù hợp.

Khôi phục phải kiểm thử định kỳ:

- Khôi phục database.
- Khôi phục object/file metadata.
- Kiểm tra ID reference.
- Chạy health/readiness.
- Xác nhận workflow tiếp tục được.

## 12. Logging và monitoring

Cần có:

- Centralized structured logs.
- Metrics.
- Alert lỗi 5xx tăng.
- Alert queue backlog.
- Alert database connection exhaustion.
- Alert login failure bất thường.
- Alert file scan failure.
- Alert job automation thất bại.

Không gửi log nhạy cảm sang dịch vụ monitoring không được phép.

## 13. Tích hợp HRM

Giai đoạn chưa có API HRM thật:

- Dùng mock adapter.
- Dùng file import có schema rõ.
- Có contract test cho adapter.
- Không hard-code endpoint giả trong domain.

Khi có API thật:

1. Thu thập tài liệu authentication, rate limit, schema và error.
2. Viết external DTO.
3. Viết mapper.
4. Viết integration test sandbox.
5. Xác định conflict policy.
6. Chạy dry-run.
7. Theo dõi sync report.
8. Mới bật ghi dữ liệu production.

## 14. Security deployment checklist

- TLS bật.
- Secret không nằm trong image/log.
- Database không public.
- Object bucket private.
- RabbitMQ management UI giới hạn mạng.
- Default password đã đổi.
- CORS allowlist.
- Rate limit.
- Backup mã hóa.
- Container chạy non-root nếu phù hợp.
- Image/dependency được scan.
- Audit log được bảo vệ.

## 15. Smoke test sau triển khai

- Health/readiness của từng service.
- Đăng nhập.
- Refresh/logout.
- Xem profile.
- Tạo đề xuất mẫu.
- Kiểm tra queue event.
- Gửi notification test.
- Upload/download file mẫu.
- Tạo survey test.
- Anonymous token test.
- Kiểm tra dashboard.
- Kiểm tra log không lộ secret.

## 16. Rollback

Rollback phải xác định:

- App image version.
- Database migration có rollback hay forward-fix.
- Event/schema compatibility.
- Queue message đã phát hành.
- Cache invalidation.
- Object/file đã tạo.

Không rollback tùy tiện database khi đã có dữ liệu nghiệp vụ; ưu tiên forward-fix hoặc migration tương thích.
