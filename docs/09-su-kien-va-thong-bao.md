# 09. Sự kiện và thông báo

## 1. Mục tiêu

Event và notification tách các tác vụ phụ khỏi request chính, giúp hệ thống phản hồi nhanh và có thể retry. Event chỉ được phát hành sau khi thay đổi nghiệp vụ đã commit thành công.

## 2. Event envelope

Mọi event dùng envelope thống nhất:

```json
{
  "eventId": "uuid",
  "eventName": "BenefitRequestApproved",
  "eventVersion": 1,
  "occurredAt": "2027-01-10T08:00:00Z",
  "producer": "approval-service",
  "correlationId": "uuid",
  "causationId": "uuid",
  "payload": {}
}
```

- `eventId` unique.
- `eventVersion` tăng khi breaking change.
- `correlationId` liên kết toàn bộ flow.
- `causationId` chỉ ra event/command dẫn tới event hiện tại.
- Không đưa password, token rõ, dữ liệu khảo sát nhạy cảm hoặc dữ liệu không cần thiết vào payload.

## 3. Event chính

### Identity

```text
UserCreated
UserActivated
UserLocked
UserUnlocked
PasswordChanged
LoginFailed
```

Payload chỉ gồm reference và metadata cần thiết.

### Organization

```text
OrganizationUnitCreated
OrganizationUnitChanged
MembershipChanged
RoleAssignmentChanged
```

### HR

```text
ProfileChangeRequested
ProfileChangeApproved
ProfileChangeRejected
EmployeeProfileUpdated
EmploymentHistoryChanged
```

### Benefit/Approval

```text
BenefitRequestCreated
BenefitRequestSubmitted
BenefitRequestNeedsRevision
BenefitRequestApproved
BenefitRequestRejected
BenefitPaymentRecorded
```

### Survey/Anonymity

```text
SurveyOpened
SurveyClosed
SurveyArchived
AnonymousTokenIssued
AnonymousResponseSubmitted
```

### Automation

```text
BirthdayDetected
WorkAnniversaryDetected
ScheduledBenefitReminder
```

## 4. Quy tắc publish event

1. Ghi thay đổi domain.
2. Ghi outbox record trong cùng transaction.
3. Worker publish record chưa gửi.
4. Broker xác nhận.
5. Đánh dấu outbox đã gửi.
6. Retry với backoff.
7. Đưa dead-letter nếu vượt giới hạn.

Không publish event trước khi transaction commit.

## 5. Consumer idempotency

Consumer phải xử lý được việc nhận trùng:

- Lưu `eventId` đã xử lý.
- Hoặc tạo unique constraint theo business key.
- Kiểm tra trạng thái trước khi side effect.
- Không gửi notification trùng.
- Không tạo payment trùng.

## 6. Mapping consumer

| Event | Consumer | Hành động |
|---|---|---|
| `BenefitRequestSubmitted` | Approval | Tạo approval instance |
| `BenefitRequestApproved` | Notification | Gửi thông báo kết quả |
| `BenefitRequestApproved` | Reporting | Cập nhật aggregate |
| `ProfileChangeApproved` | Notification | Thông báo người gửi |
| `BirthdayDetected` | Notification | Tạo lời chúc/thông báo |
| `AnonymousResponseSubmitted` | Reporting | Cập nhật thống kê |
| `RoleAssignmentChanged` | Gateway/Identity cache | Invalidate quyền |
| `UserLocked` | Notification/Audit | Ghi security event |

## 7. Notification model

### Kênh

- In-app: bắt buộc cho các workflow quan trọng.
- Email: dùng template cấu hình.
- Push: có thể mở rộng.

### Trạng thái

```text
PENDING → PROCESSING → SENT
                    ├→ FAILED
                    └→ RETRYING → SENT/DEAD_LETTER
```

### Retry

- Retry lỗi mạng, timeout, SMTP tạm thời.
- Không retry vô hạn lỗi template, địa chỉ sai hoặc dữ liệu không hợp lệ.
- Exponential backoff.
- Dead-letter queue và màn hình theo dõi vận hành.

## 8. Template

Template cần có:

- `code`.
- `version`.
- `channel`.
- `subject`.
- `body`.
- `locale` nếu mở rộng đa ngôn ngữ.
- Biến được phép.
- Status active/inactive.

Phải whitelist biến để tránh template truy cập dữ liệu tùy ý.

## 9. Automation job

### Job phát hiện sinh nhật

- Chạy theo timezone nghiệp vụ.
- Đọc ngày sinh đã được phân quyền.
- Tạo business key duy nhất theo employee và ngày.
- Không chạy trùng khi nhiều instance service hoạt động.
- Dùng Redis distributed lock hoặc cơ chế scheduler có leader.

### Job phát hiện thâm niên

- Xác định mốc theo policy.
- Tạo event nếu mốc chưa từng xử lý.
- Không suy diễn dữ liệu nếu ngày bắt đầu công tác thiếu.

### Job dọn dữ liệu tạm

- Xóa/ẩn token hết hạn theo retention policy.
- Dọn idempotency key hết hạn.
- Không xóa audit hoặc dữ liệu pháp lý khi chưa có policy.

## 10. Dead-letter và vận hành

Mỗi queue quan trọng cần:

- Queue chính.
- Retry queue.
- Dead-letter queue.
- Metric queue depth.
- Số lần retry.
- Link tới event/correlation ID.
- Cơ chế replay có kiểm soát.

Replay không được bỏ qua idempotency.

## 11. Event versioning

- Không đổi nghĩa field cũ âm thầm.
- Thêm field không bắt buộc thường tương thích.
- Breaking change dùng version mới.
- Consumer phải bỏ qua field chưa biết.
- Lưu schema event trong repository.

## 12. Notification privacy

- Email không chứa toàn bộ thông tin nhạy cảm.
- Notification preview không nêu lý do nhạy cảm của đề xuất nếu không cần.
- Không gửi câu trả lời ẩn danh trong notification.
- Link notification phải kiểm tra authorization khi mở.
