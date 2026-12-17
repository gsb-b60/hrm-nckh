# 07. Thiết kế API

## 1. Phạm vi

API public được frontend gọi qua API Gateway. API nội bộ dùng giữa các service và không được public trực tiếp ra Internet nếu không cần.

## 2. Quy ước URL

```text
/api/v1/{resource}
/api/v1/{resource}/{id}
```

Ví dụ:

```text
POST   /api/v1/auth/login
GET    /api/v1/me
GET    /api/v1/benefit-policies
POST   /api/v1/benefit-requests
GET    /api/v1/benefit-requests/{id}
POST   /api/v1/benefit-requests/{id}/submit
POST   /api/v1/benefit-requests/{id}/approve
```

- Dùng danh từ số nhiều cho collection.
- Dùng action endpoint khi thao tác là transition nghiệp vụ, không ép mọi thứ thành `PATCH status`.
- API version ở path.
- Không đưa dữ liệu nhạy cảm vào query string nếu có thể tránh.

## 3. Header

```text
Authorization: Bearer <access-token>
Content-Type: application/json
X-Request-Id: <uuid tùy chọn>
X-Correlation-Id: <uuid tùy chọn>
Idempotency-Key: <key cho POST có thể retry>
```

Gateway tạo ID nếu client không gửi. Không tin giá trị client gửi để xác định actor; chỉ dùng cho trace context sau khi validate.

## 4. Response thành công

### 4.1. Object

```json
{
  "data": {
    "id": "uuid",
    "status": "ACTIVE"
  },
  "meta": {
    "requestId": "uuid"
  }
}
```

### 4.2. Collection

```json
{
  "data": [],
  "meta": {
    "requestId": "uuid",
    "pagination": {
      "page": 1,
      "pageSize": 20,
      "totalItems": 120,
      "totalPages": 6
    }
  }
}
```

Có thể dùng cursor pagination cho dữ liệu lớn hoặc event log:

```json
{
  "data": [],
  "meta": {
    "nextCursor": "opaque-cursor",
    "hasNextPage": true
  }
}
```

## 5. Response lỗi

```json
{
  "error": {
    "code": "BENEFIT_REQUEST_INVALID_STATUS",
    "message": "Không thể thực hiện thao tác với trạng thái hiện tại.",
    "details": [
      {
        "field": "status",
        "reason": "Expected PENDING_APPROVAL"
      }
    ]
  },
  "meta": {
    "requestId": "uuid"
  }
}
```

`message` dùng cho người dùng hoặc developer tùy loại lỗi; `code` phải ổn định để frontend xử lý. Không trả stack trace, SQL, token hoặc secret.

## 6. HTTP status

| Status | Sử dụng |
|---:|---|
| 200 | GET/action thành công có body |
| 201 | Tạo resource thành công |
| 202 | Đã nhận tác vụ bất đồng bộ |
| 204 | Thành công không có body |
| 400 | Request không hợp lệ |
| 401 | Chưa xác thực hoặc token không hợp lệ |
| 403 | Đã xác thực nhưng không có quyền |
| 404 | Không tìm thấy hoặc không được phép tiết lộ tồn tại |
| 409 | Conflict/trạng thái/duplicate |
| 422 | Dữ liệu đúng format nhưng sai nghiệp vụ |
| 429 | Rate limit |
| 500 | Lỗi không mong muốn |
| 503 | Dependency/service tạm thời không khả dụng |

## 7. Phân trang, lọc, tìm kiếm

Ví dụ:

```text
GET /api/v1/benefit-requests?page=1&pageSize=20&status=PENDING_APPROVAL&sort=-createdAt&search=thăm
```

Quy tắc:

- `pageSize` có giới hạn tối đa.
- Filter phải whitelist theo resource.
- Search phải có escaping.
- Sort chỉ cho phép field đã đăng ký.
- Backend áp dụng data scope trong query.
- Không tải toàn bộ dữ liệu rồi filter ở frontend.

## 8. Authentication API

### `POST /api/v1/auth/login`

Request:

```json
{
  "username": "user@example.com",
  "password": "secret"
}
```

Response:

```json
{
  "data": {
    "accessToken": "jwt",
    "refreshToken": "opaque-token",
    "expiresIn": 900,
    "user": {
      "id": "uuid",
      "displayName": "Người dùng",
      "roles": ["MEMBER"]
    }
  },
  "meta": { "requestId": "uuid" }
}
```

Không trả password, password hash hoặc thông tin giúp dò tài khoản khác.

### `POST /api/v1/auth/refresh`

Request chứa refresh token qua body bảo mật hoặc HttpOnly cookie theo quyết định frontend. Nếu dùng body, không ghi body vào log.

### `POST /api/v1/auth/logout`

Thu hồi phiên hiện tại. Có thể hỗ trợ `logout-all` cho security action.

## 9. User/Profile API

```text
GET   /api/v1/me
PATCH /api/v1/me/preferences
GET   /api/v1/me/profile
POST  /api/v1/profile-change-requests
GET   /api/v1/profile-change-requests/{id}
POST  /api/v1/profile-change-requests/{id}/submit
POST  /api/v1/profile-change-requests/{id}/approve
POST  /api/v1/profile-change-requests/{id}/reject
```

- Endpoint `/me` lấy actor từ token.
- Không nhận `userId` tùy ý trong thao tác self.
- Endpoint quản trị phải kiểm tra scope và role.

## 10. Benefit API

### `GET /api/v1/benefit-policies`

Filter:

```text
status=ACTIVE&eligibleForMe=true&categoryCode=...
```

### `POST /api/v1/benefit-requests`

```json
{
  "policyId": "uuid",
  "beneficiaryEmployeeId": "uuid",
  "reason": "Nội dung đề xuất",
  "requestedAmount": 1000000,
  "attachmentIds": ["uuid"]
}
```

Backend phải lấy policy version hiện hành và kiểm tra beneficiary scope.

### `POST /api/v1/benefit-requests/{id}/submit`

Có thể nhận `Idempotency-Key` để retry an toàn.

### `POST /api/v1/benefit-requests/{id}/approve`

```json
{
  "comment": "Đã kiểm tra hồ sơ"
}
```

Actor được xác định từ token, không từ body.

### `POST /api/v1/benefit-requests/{id}/reject`

```json
{
  "reason": "Thiếu minh chứng"
}
```

Lý do từ chối là bắt buộc.

### `POST /api/v1/benefit-requests/{id}/payment`

```json
{
  "amount": 1000000,
  "paidAt": "2027-01-10T08:00:00Z",
  "paymentMethod": "BANK_TRANSFER",
  "externalReference": "REF-001"
}
```

Chỉ role nghiệp vụ được cấp mới gọi được endpoint này.

## 11. Survey API

```text
POST /api/v1/surveys
GET  /api/v1/surveys
GET  /api/v1/surveys/{id}
POST /api/v1/surveys/{id}/questions
POST /api/v1/surveys/{id}/open
POST /api/v1/surveys/{id}/close
POST /api/v1/surveys/{id}/responses
GET  /api/v1/surveys/{id}/results
```

Khi survey đã có response, API phải từ chối thay đổi question làm sai nghĩa dữ liệu.

## 12. Anonymous Survey API

Có thể tách endpoint public có giới hạn:

```text
POST /api/v1/anonymous-surveys/{surveyId}/verify-token
POST /api/v1/anonymous-surveys/{surveyId}/responses
```

Không trả token đã nhập, user identity hoặc thông tin audience chi tiết không cần thiết.

Response gửi câu trả lời:

```json
{
  "answers": [
    { "questionId": "uuid", "value": 4 },
    { "questionId": "uuid", "value": "Nội dung góp ý" }
  ]
}
```

Token nên truyền qua HTTPS body/header phù hợp, không đưa vào URL để tránh access log.

## 13. File API

```text
POST   /api/v1/files/presign
POST   /api/v1/files/complete
GET    /api/v1/files/{id}/download
DELETE /api/v1/files/{id}
```

Nếu dùng presigned URL:

1. File Service kiểm tra quyền và metadata.
2. Cấp URL ngắn hạn.
3. Client upload trực tiếp object storage.
4. Client gọi complete.
5. Service kiểm tra size/checksum/scan status.

## 14. Internal API

- Đặt prefix nội bộ hoặc network policy riêng.
- Dùng service credential/mTLS nếu hạ tầng yêu cầu.
- Không dùng access token của người dùng làm credential giữa service nếu không có lý do rõ ràng.
- Có timeout, retry và circuit breaker.
- Contract phải version.

## 15. Idempotency

Áp dụng cho:

- Submit request.
- Approve/reject nếu client có thể retry.
- Ghi payment.
- Phát hành token.
- Tạo notification từ event.

Key phải gắn với actor, operation và resource phù hợp. Lưu request fingerprint để phát hiện cùng key nhưng payload khác.

## 16. OpenAPI

Mỗi service public phải có OpenAPI:

- Schema request/response.
- Error code.
- Authentication.
- Example.
- Enum trạng thái.
- Pagination.
- Deprecated field.

Không dùng OpenAPI như thay thế hoàn toàn tài liệu nghiệp vụ; link tới feature và workflow tương ứng.
