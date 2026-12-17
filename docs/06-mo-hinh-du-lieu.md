# 06. Mô hình dữ liệu

## 1. Nguyên tắc

- PostgreSQL là nguồn dữ liệu chính.
- Mỗi microservice sở hữu database/schema riêng.
- Không tạo foreign key xuyên database/service.
- ID dùng UUID để tránh phụ thuộc vào thứ tự tăng và giảm nguy cơ đoán tài nguyên.
- Mỗi bảng nghiệp vụ có `createdAt`, `updatedAt`; dữ liệu cần vô hiệu hóa dùng `deletedAt` hoặc `status`.
- Dữ liệu đã phát sinh lịch sử không xóa cứng nếu ảnh hưởng audit hoặc báo cáo.
- Trường nhạy cảm phải được phân loại và mã hóa/hash theo nhu cầu.

## 2. Quy ước tên

- Bảng dùng `snake_case`, số nhiều hoặc quy ước thống nhất toàn dự án.
- Cột dùng `snake_case` trong database.
- Domain model dùng `camelCase` ở TypeScript.
- Khóa chính: `id UUID`.
- Thời gian: `timestamptz` lưu UTC.
- Tiền: `numeric(18,2)` hoặc đơn vị integer nhỏ nhất; không dùng floating point.
- Trạng thái dùng enum hoặc bảng mã có version rõ ràng.

## 3. Identity Service

### 3.1. `users`

| Cột | Kiểu | Ghi chú |
|---|---|---|
| id | uuid | PK |
| username | varchar | Unique, chuẩn hóa |
| email | varchar | Unique nếu dùng email đăng nhập |
| status | varchar | ACTIVE, LOCKED, DISABLED, PENDING |
| display_name | varchar | Tên hiển thị |
| last_login_at | timestamptz | Có thể null |
| created_at | timestamptz | Bắt buộc |
| updated_at | timestamptz | Bắt buộc |
| deleted_at | timestamptz | Soft delete nếu cần |

Không đặt password trong bảng trả về API. Có thể tách credential sang bảng riêng.

### 3.2. `credentials`

- `id`.
- `user_id` unique.
- `password_hash`.
- `password_changed_at`.
- `failed_attempts`.
- `locked_until`.
- `created_at`, `updated_at`.

Không bao giờ lưu password rõ hoặc log password hash.

### 3.3. `refresh_tokens`

- `id`.
- `user_id`.
- `token_hash` unique.
- `family_id`.
- `expires_at`.
- `revoked_at`.
- `replaced_by_id`.
- `created_at`.
- `last_used_at`.

## 4. Organization Service

### 4.1. `organization_units`

- `id`.
- `parent_id` nullable.
- `code` unique.
- `name`.
- `unit_type`.
- `status`.
- `path` hoặc cơ chế truy vấn cây được chọn.
- `created_at`, `updated_at`.

Phải ngăn tạo vòng lặp parent-child.

### 4.2. `organization_memberships`

- `id`.
- `user_id`.
- `organization_unit_id`.
- `membership_type`.
- `is_primary`.
- `valid_from`.
- `valid_to`.
- `created_at`, `updated_at`.

Index đề xuất:

```text
(user_id, valid_to)
(organization_unit_id, valid_to)
```

### 4.3. `role_assignments`

- `id`.
- `user_id`.
- `role_code`.
- `scope_type`.
- `scope_id` nullable.
- `valid_from`.
- `valid_to` nullable.
- `assigned_by`.
- `created_at`.

Unique/constraint phải ngăn assignment trùng hoàn toàn.

## 5. HR Service

### 5.1. `employee_profiles`

- `id`.
- `user_id` nullable nếu dữ liệu HRM chưa map tài khoản.
- `external_employee_id` nullable.
- `employee_code`.
- `full_name`.
- `date_of_birth` nhạy cảm.
- `gender`.
- `phone` nhạy cảm.
- `email`.
- `job_title`.
- `education_level`.
- `organization_unit_id` dạng reference, không phải FK xuyên service.
- `employment_status`.
- `joined_at`.
- `source`.
- `version`.
- `created_at`, `updated_at`.

Các trường nhạy cảm phải có policy hiển thị và encryption-at-rest nếu cần.

### 5.2. `employment_histories`

- `id`.
- `employee_id`.
- `organization_unit_id` reference.
- `job_title`.
- `started_at`.
- `ended_at`.
- `source`.
- `created_at`.

### 5.3. `profile_change_requests`

- `id`.
- `employee_id`.
- `requested_by`.
- `status`.
- `reason`.
- `submitted_at`.
- `resolved_at`.
- `resolved_by`.
- `version`.
- `created_at`, `updated_at`.

Giá trị trước/sau có thể lưu ở bảng child hoặc JSONB đã kiểm soát schema:

```text
profile_change_items(id, request_id, field_name, old_value, new_value, data_classification)
```

## 6. Benefit Service

### 6.1. `benefit_categories`

- `id`.
- `code` unique.
- `name`.
- `description`.
- `status`.

### 6.2. `benefit_policies`

- `id`.
- `category_id`.
- `version`.
- `name`.
- `eligibility_rules` JSONB có schema kiểm soát.
- `amount_rules` JSONB.
- `required_documents` JSONB.
- `effective_from`.
- `effective_to`.
- `status`.
- `created_by`.
- `created_at`, `updated_at`.

Policy đã được dùng không được chỉnh sửa phá vỡ lịch sử; tạo version mới.

### 6.3. `benefit_requests`

- `id`.
- `request_code` unique.
- `policy_id`.
- `policy_version` snapshot.
- `beneficiary_employee_id` reference.
- `created_by`.
- `organization_unit_id` snapshot/reference.
- `reason`.
- `requested_amount` numeric.
- `approved_amount` numeric nullable.
- `status`.
- `current_approval_instance_id` reference.
- `submitted_at`.
- `completed_at`.
- `version`.
- `created_at`, `updated_at`.

### 6.4. `benefit_payments`

- `id`.
- `benefit_request_id`.
- `amount`.
- `paid_at`.
- `payment_method`.
- `external_reference`.
- `recorded_by`.
- `created_at`.

Không lưu dữ liệu tài khoản ngân hàng trong audit log.

## 7. Approval Service

### 7.1. `workflow_definitions`

- `id`.
- `code`.
- `version`.
- `resource_type`.
- `status`.
- `created_at`.

### 7.2. `workflow_steps`

- `id`.
- `workflow_definition_id`.
- `step_order`.
- `approver_type`.
- `approver_config` JSONB.
- `required`.

### 7.3. `approval_instances`

- `id`.
- `workflow_definition_id`.
- `resource_type`.
- `resource_id`.
- `status`.
- `current_step_order`.
- `created_at`, `updated_at`.

### 7.4. `approval_decisions`

- `id`.
- `approval_instance_id`.
- `step_order`.
- `actor_id`.
- `actor_role_snapshot`.
- `decision`.
- `comment`.
- `created_at`.

## 8. Survey Service

### 8.1. `surveys`

- `id`.
- `title`.
- `description`.
- `mode`: IDENTIFIED hoặc ANONYMOUS.
- `status`.
- `opens_at`.
- `closes_at`.
- `created_by`.
- `created_at`, `updated_at`.

### 8.2. `survey_questions`

- `id`.
- `survey_id`.
- `question_type`.
- `content`.
- `display_order`.
- `required`.
- `config` JSONB.

### 8.3. `survey_responses`

Chỉ dùng cho khảo sát định danh hoặc submission reference đã tách danh tính theo thiết kế ẩn danh.

- `id`.
- `survey_id`.
- `participant_reference` nullable.
- `submitted_at`.
- `created_at`.

Không đặt `user_id` vào bảng câu trả lời ẩn danh.

### 8.4. `survey_answers`

- `id`.
- `response_id`.
- `question_id`.
- `answer_value` hoặc bảng option riêng.
- `created_at`.

## 9. Anonymity Service

### 9.1. `participation_tokens`

- `id`.
- `survey_id`.
- `token_hash` unique.
- `status`.
- `expires_at`.
- `used_at`.
- `created_at`.

Không lưu token rõ sau khi phát hành.

### 9.2. `token_usage`

- `id`.
- `token_id`.
- `survey_id`.
- `submission_reference`.
- `used_at`.
- `request_fingerprint` dạng hạn chế nếu cần chống gian lận; phải đánh giá ảnh hưởng ẩn danh trước khi lưu.

Không tạo foreign key nghiệp vụ từ `submission_reference` đến câu trả lời nếu mục tiêu là tách khả năng truy ngược.

## 10. Notification/File/Audit

### 10.1. `notifications`

- `id`.
- `recipient_user_id`.
- `type`.
- `title`.
- `body` hoặc template reference.
- `read_at`.
- `source_event_id`.
- `created_at`.

Unique phù hợp trên `recipient_user_id + source_event_id + type` để chống trùng.

### 10.2. `file_objects`

- `id`.
- `storage_key`.
- `original_name` chỉ hiển thị, không dùng làm path.
- `mime_type`.
- `size_bytes`.
- `checksum`.
- `scan_status`.
- `owner_type`.
- `owner_id`.
- `created_by`.
- `created_at`.

### 10.3. `audit_logs`

- `id`.
- `actor_id` nullable cho system event.
- `action`.
- `resource_type`.
- `resource_id`.
- `result`.
- `request_id`.
- `correlation_id`.
- `metadata` JSONB đã lọc dữ liệu nhạy cảm.
- `occurred_at`.

## 11. ERD khái quát

```mermaid
erDiagram
    USER ||--o{ ROLE_ASSIGNMENT : receives
    ORGANIZATION_UNIT ||--o{ ORGANIZATION_MEMBERSHIP : contains
    USER ||--o{ ORGANIZATION_MEMBERSHIP : has
    EMPLOYEE_PROFILE ||--o{ PROFILE_CHANGE_REQUEST : receives
    BENEFIT_CATEGORY ||--o{ BENEFIT_POLICY : defines
    BENEFIT_POLICY ||--o{ BENEFIT_REQUEST : governs
    BENEFIT_REQUEST ||--o{ BENEFIT_PAYMENT : has
    APPROVAL_INSTANCE ||--o{ APPROVAL_DECISION : contains
    SURVEY ||--o{ SURVEY_QUESTION : contains
    SURVEY ||--o{ SURVEY_RESPONSE : receives
    SURVEY_RESPONSE ||--o{ SURVEY_ANSWER : contains
    SURVEY ||--o{ PARTICIPATION_TOKEN : issues
```

Đây là ERD liên service ở mức khái niệm. Không triển khai các quan hệ trên thành foreign key xuyên database.

## 12. Index và truy vấn

- Index cho mọi foreign/reference key thường xuyên lọc.
- Index trạng thái + thời gian cho hàng đợi workflow.
- Index `token_hash` unique.
- Index `request_code` unique.
- Không index tùy tiện trường chứa dữ liệu nhạy cảm.
- Kiểm tra `EXPLAIN ANALYZE` cho dashboard và truy vấn danh sách lớn.
- Pagination bắt buộc cho danh sách có thể tăng không giới hạn.

## 13. Migration và seed

Mỗi service phải có:

- Migration versioned.
- Rollback hoặc quy trình forward-fix.
- Seed dữ liệu development rõ ràng.
- Không seed password production.
- Migration không được phụ thuộc thứ tự chạy ngẫu nhiên giữa các service.
