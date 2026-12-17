# 11. Validation và xử lý lỗi

## 1. Nguyên tắc

- Validate ở frontend để hỗ trợ UX.
- Validate bắt buộc ở backend.
- Validate domain/policy sau validate schema.
- Không tin dữ liệu từ client, service khác hoặc event nếu chưa kiểm tra contract.
- Lỗi phải ổn định bằng error code.
- Không trả dữ liệu nhạy cảm trong lỗi.

## 2. Các lớp validation

### 2.1. Transport validation

Kiểm tra:

- JSON hợp lệ.
- Content type.
- Field được phép.
- Kiểu dữ liệu.
- Độ dài.
- Format email/UUID/date.
- Kích thước body.

### 2.2. Domain validation

Kiểm tra:

- Trạng thái hiện tại.
- Điều kiện phúc lợi.
- Quan hệ người dùng - đơn vị.
- Quyền actor.
- Khoảng thời gian policy.
- Quy tắc không trùng.

### 2.3. Persistence validation

Kiểm tra:

- Unique constraint.
- Optimistic version.
- Transaction.
- Not-null.
- Check constraint.
- Idempotency.

## 3. Quy tắc trường dữ liệu

### Tài khoản

- Username không rỗng, normalize trước khi unique.
- Email normalize lowercase nếu dùng đăng nhập.
- Password không được validate/log ở dạng hiển thị lại.

### Hồ sơ

- Ngày sinh không ở tương lai.
- Ngày kết thúc công tác không trước ngày bắt đầu.
- Số điện thoại theo format được chấp nhận.
- Field nhạy cảm cần quyền và lý do thay đổi nếu policy yêu cầu.

### Tiền

- Không âm nếu policy không cho phép.
- Không dùng số thực binary.
- Số tiền đề xuất không vượt định mức.
- Currency phải rõ ràng.

### Ngày giờ

- API dùng ISO-8601.
- Database lưu UTC.
- Hiển thị theo timezone nghiệp vụ.
- Không dùng local time không timezone cho event hoặc deadline.

### File

- Extension và MIME allowlist.
- Size trong giới hạn.
- Tên file không được dùng làm path.
- File phải thuộc resource/actor được phép.

## 4. Error code

### Authentication

```text
AUTH_INVALID_CREDENTIALS
AUTH_ACCOUNT_LOCKED
AUTH_ACCOUNT_DISABLED
AUTH_TOKEN_EXPIRED
AUTH_REFRESH_REVOKED
AUTH_PASSWORD_POLICY_FAILED
```

### Authorization/resource

```text
FORBIDDEN
RESOURCE_NOT_FOUND
ORGANIZATION_SCOPE_FORBIDDEN
ROLE_ASSIGNMENT_FORBIDDEN
```

### Profile

```text
PROFILE_CHANGE_INVALID_STATUS
PROFILE_FIELD_NOT_EDITABLE
PROFILE_CHANGE_REQUIRES_ATTACHMENT
PROFILE_VERSION_CONFLICT
```

### Benefit/approval

```text
BENEFIT_POLICY_NOT_FOUND
BENEFIT_POLICY_INACTIVE
BENEFIT_NOT_ELIGIBLE
BENEFIT_AMOUNT_EXCEEDED
BENEFIT_DUPLICATE_REQUEST
BENEFIT_REQUEST_INVALID_STATUS
APPROVAL_NOT_ALLOWED
APPROVAL_ALREADY_DECIDED
APPROVAL_COMMENT_REQUIRED
```

### Survey/anonymity

```text
SURVEY_NOT_OPEN
SURVEY_ALREADY_CLOSED
SURVEY_INVALID_STRUCTURE
SURVEY_ALREADY_RESPONDED
SURVEY_TOKEN_INVALID
SURVEY_TOKEN_EXPIRED
SURVEY_TOKEN_ALREADY_USED
ANONYMOUS_RESPONSE_REJECTED
ANONYMOUS_MINIMUM_GROUP_SIZE
```

### File/system

```text
FILE_TYPE_NOT_ALLOWED
FILE_SIZE_EXCEEDED
FILE_SCAN_FAILED
FILE_ACCESS_FORBIDDEN
DUPLICATE_EVENT
IDEMPOTENCY_KEY_REUSED
DEPENDENCY_UNAVAILABLE
```

## 5. Xử lý conflict

### Optimistic locking

Resource có `version`. Update phải có điều kiện:

```sql
UPDATE benefit_requests
SET status = :next_status, version = version + 1
WHERE id = :id
  AND status = :expected_status
  AND version = :expected_version;
```

Nếu số row bằng 0, trả conflict thay vì ghi đè.

### Idempotency conflict

Nếu cùng idempotency key nhưng payload khác, trả `IDEMPOTENCY_KEY_REUSED`, không trả kết quả của request cũ.

## 6. Mapping lỗi frontend

| Error code | Hiển thị |
|---|---|
| `AUTH_INVALID_CREDENTIALS` | Tài khoản hoặc mật khẩu không đúng |
| `FORBIDDEN` | Bạn không có quyền thực hiện thao tác này |
| `RESOURCE_NOT_FOUND` | Không tìm thấy dữ liệu |
| `BENEFIT_NOT_ELIGIBLE` | Hồ sơ chưa đáp ứng điều kiện chính sách |
| `BENEFIT_REQUEST_INVALID_STATUS` | Đề xuất không ở trạng thái phù hợp |
| `PROFILE_VERSION_CONFLICT` | Dữ liệu đã thay đổi, vui lòng tải lại |
| `SURVEY_TOKEN_ALREADY_USED` | Mã tham gia đã được sử dụng |
| `DEPENDENCY_UNAVAILABLE` | Dịch vụ tạm thời chưa sẵn sàng |

Không hiển thị raw exception hoặc SQL.

## 7. Retry policy

Retry tự động chỉ áp dụng cho:

- Timeout tạm thời.
- Connection reset.
- HTTP 502/503/504 theo giới hạn.
- Message broker tạm thời lỗi.

Không retry tự động:

- 400/401/403/404/422.
- Validation error.
- Duplicate nghiệp vụ.
- Token đã dùng.
- File không hợp lệ.

## 8. Validation workflow

Backend phải kiểm tra lại tại mỗi transition:

1. Resource tồn tại.
2. Actor có quyền.
3. Actor có scope.
4. Trạng thái hiện tại cho phép.
5. Dữ liệu bắt buộc đầy đủ.
6. Policy còn hiệu lực.
7. Không conflict.
8. Ghi thay đổi và audit trong transaction.
9. Phát event qua outbox.

## 9. Error observability

Mỗi lỗi server cần có:

- Request ID.
- Correlation ID.
- Service.
- Error code.
- Log kỹ thuật nội bộ.
- Không đưa secret hoặc dữ liệu nhạy cảm vào log.

Client chỉ nhận request ID và error code cần thiết để hỗ trợ.
