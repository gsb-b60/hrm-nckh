# 04. Quy trình nghiệp vụ

## 1. Quy ước workflow

Mỗi workflow phải có:

- Trạng thái hiện tại.
- Actor được phép thực hiện chuyển trạng thái.
- Điều kiện trước khi chuyển.
- Dữ liệu bắt buộc.
- Event phát sinh sau transaction.
- Notification cần gửi.
- Audit log.

Không chuyển trạng thái bằng cách nhận một giá trị tùy ý từ frontend. Backend phải kiểm tra transition hợp lệ dựa trên trạng thái hiện tại và quyền của actor.

## 2. Đăng nhập

```mermaid
sequenceDiagram
    participant U as Người dùng
    participant F as Frontend
    participant G as API Gateway
    participant I as Identity Service

    U->>F: Nhập username và password
    F->>G: POST /auth/login
    G->>I: Chuyển tiếp request
    I->>I: Kiểm tra tài khoản và password hash
    I-->>G: Access token + refresh token
    G-->>F: Session response
    F-->>U: Mở giao diện theo quyền
```

Quy tắc:

- Không phân biệt quá chi tiết lỗi username không tồn tại và password sai.
- Ghi security event cho đăng nhập thất bại theo policy.
- Không ghi password, token hoặc credential vào log.
- Nếu tài khoản bị khóa, chỉ cho phép luồng khôi phục theo policy.

## 3. Cập nhật hồ sơ nhân sự

### 3.1. Trạng thái

```text
DRAFT → SUBMITTED → UNDER_REVIEW → APPROVED
                              └──→ REJECTED
                              └──→ NEEDS_REVISION → SUBMITTED
```

### 3.2. Luồng chính

1. Người dùng mở hồ sơ của mình.
2. Người dùng chọn trường được phép yêu cầu thay đổi.
3. Nhập giá trị mới, lý do và file minh chứng nếu cần.
4. Lưu nháp hoặc gửi yêu cầu.
5. `hr-service` validate dữ liệu và tạo `ProfileChangeRequest`.
6. Công đoàn bộ phận nhận notification.
7. Người có quyền xem giá trị cũ và mới.
8. Người xử lý duyệt, từ chối hoặc yêu cầu bổ sung.
9. Khi duyệt, `hr-service` cập nhật hồ sơ chính thức trong transaction.
10. Service phát sinh `ProfileUpdateApproved`.
11. Notification và audit được xử lý.

### 3.3. Quy tắc

- Hồ sơ chính thức không thay đổi ở bước `SUBMITTED`.
- Một yêu cầu chỉ có thể được xử lý một lần ở cùng một bước.
- Duyệt phải dùng optimistic locking hoặc điều kiện trạng thái trong câu lệnh update.
- Khi duyệt, lưu snapshot trước/sau trong audit phù hợp với chính sách dữ liệu.
- Trường nhạy cảm có thể yêu cầu cấp duyệt cao hơn.

## 4. Đề xuất phúc lợi

### 4.1. Trạng thái

```text
DRAFT
  → SUBMITTED
  → VALIDATING
  → PENDING_APPROVAL
  → APPROVED
  → PAYMENT_PENDING
  → PAID
  → COMPLETED

SUBMITTED → REJECTED
VALIDATING → NEEDS_REVISION
PENDING_APPROVAL → NEEDS_REVISION
APPROVED → CANCELLED (chỉ trước khi chi trả và nếu policy cho phép)
```

### 4.2. Luồng chính

1. Actor mở loại phúc lợi được phép.
2. Hệ thống tải policy phiên bản hiện hành.
3. Actor nhập người thụ hưởng, lý do, số tiền và minh chứng.
4. Có thể lưu nháp.
5. Khi gửi, backend kiểm tra:
   - Actor có quyền tạo không.
   - Người thụ hưởng có thuộc scope không.
   - Policy còn hiệu lực không.
   - Điều kiện và định mức có hợp lệ không.
   - Hồ sơ có bị trùng đề xuất đang xử lý không.
6. Đề xuất chuyển `VALIDATING`.
7. Nếu hợp lệ, tạo approval instance và chuyển `PENDING_APPROVAL`.
8. Người duyệt nhận notification.
9. Người duyệt phê duyệt, từ chối hoặc trả lại.
10. Khi được duyệt, bộ phận chi trả ghi nhận thanh toán.
11. Hệ thống phát sinh lịch sử thụ hưởng và notification.

### 4.3. Kiểm tra đề xuất trùng

Một đề xuất có thể bị coi là trùng nếu cùng:

- Người thụ hưởng.
- Loại phúc lợi.
- Sự kiện nghiệp vụ.
- Khoảng thời gian policy quy định.
- Trạng thái chưa kết thúc.

Quy tắc cụ thể phải nằm trong policy, không hard-code trong frontend.

## 5. Phê duyệt nhiều cấp

```mermaid
flowchart TD
    A[Đề xuất được gửi] --> B[Validate nghiệp vụ]
    B -->|Không hợp lệ| C[Trả lại hoặc từ chối]
    B -->|Hợp lệ| D[Tạo Approval Instance]
    D --> E[Người duyệt cấp hiện tại]
    E -->|Từ chối| C
    E -->|Yêu cầu bổ sung| F[NEEDS_REVISION]
    F --> A
    E -->|Duyệt| G{Còn bước?}
    G -->|Có| H[Chuyển bước tiếp theo]
    H --> E
    G -->|Không| I[APPROVED]
    I --> J[Chờ ghi nhận chi trả]
```

Quy tắc:

- Approval step phải lưu thứ tự, actor/group được phép và điều kiện.
- Không tin danh sách người duyệt do client gửi.
- Một quyết định phải có actor, timestamp, action và comment khi cần.
- Xử lý cạnh tranh bằng version hoặc conditional update.
- Khi bước cuối được duyệt, chỉ `approval-service` được phát hành kết quả chính thức.

## 6. Tự động hóa sự kiện

### 6.1. Phát hiện sinh nhật/thâm niên

1. `automation-service` chạy job theo lịch.
2. Đọc dữ liệu cần thiết qua API hoặc read model được phép.
3. Xác định sự kiện của ngày nghiệp vụ.
4. Tạo idempotency key, ví dụ `birthday:{employeeId}:{yyyy-mm-dd}`.
5. Nếu key chưa tồn tại, tạo `BirthdayDetected`.
6. `notification-service` tạo thông báo.
7. Nếu policy yêu cầu, `benefit-service` tạo đề xuất hoặc task cần xử lý.
8. Ghi kết quả job và lỗi.

### 6.2. Chống trùng

- Mỗi event nghiệp vụ có `eventId` và idempotency key.
- Consumer phải lưu trạng thái xử lý hoặc dùng unique constraint.
- Retry không được tạo thêm notification/đề xuất.

## 7. Tạo và quản lý khảo sát

### 7.1. Trạng thái

```text
DRAFT → SCHEDULED → OPEN → CLOSED → ARCHIVED
```

### 7.2. Luồng

1. Người có quyền tạo khảo sát bản nháp.
2. Thêm câu hỏi và validation cấu trúc.
3. Chọn audience và chế độ định danh/ẩn danh.
4. Kiểm tra khảo sát trước khi mở.
5. Mở ngay hoặc lên lịch.
6. Người tham gia trả lời khi khảo sát `OPEN`.
7. Hệ thống kiểm tra hạn, audience và giới hạn số lần.
8. Đóng khảo sát theo thao tác hoặc lịch.
9. Tạo read model/tổng hợp kết quả nếu cần.

Không cho sửa cấu trúc ảnh hưởng đến ý nghĩa dữ liệu sau khi đã có câu trả lời.

## 8. Khảo sát ẩn danh

### 8.1. Tạo token

1. `survey-service` tạo khảo sát ẩn danh.
2. `anonymity-service` nhận danh sách audience tối thiểu cần phát hành token.
3. Sinh token ngẫu nhiên đủ entropy.
4. Chỉ lưu token hash và metadata vận hành cần thiết.
5. Trả token qua kênh được phép hoặc phát hành link.

### 8.2. Gửi câu trả lời

1. Người dùng nhập token.
2. `anonymity-service` kiểm tra hash, trạng thái và hạn dùng.
3. Service đánh dấu token đã dùng trong transaction.
4. Service tạo một submission reference không chứa user ID.
5. `survey-service` lưu câu trả lời theo submission reference không thể join ngược qua API nghiệp vụ.
6. Kết quả được tổng hợp theo khảo sát.

### 8.3. Quy tắc

- Token không chứa user ID, email hoặc thông tin có thể đoán được.
- Không log token dạng rõ.
- Không gửi `userId` sang survey response storage.
- Không cung cấp endpoint tra ngược token → câu trả lời.
- Cần cảnh báo rằng nội dung câu trả lời có thể tự tiết lộ danh tính.

## 9. Notification

Các trạng thái gửi:

```text
PENDING → PROCESSING → SENT
                    └→ FAILED → RETRYING
```

Notification được phát sinh sau khi transaction nghiệp vụ thành công. Không gửi email trong cùng transaction chính nếu việc gửi có thể làm rollback hoặc làm request chậm; nên dùng outbox/event.

## 10. Hủy và lỗi workflow

- Chỉ cho hủy ở trạng thái được policy cho phép.
- Không xóa cứng bản ghi đã phát sinh quyết định hoặc chi trả.
- Lỗi kỹ thuật phải retry hoặc đưa vào dead-letter queue.
- Lỗi nghiệp vụ phải trả message rõ ràng và không retry vô hạn.
- Mọi transition lỗi phải có mã lỗi ổn định để frontend xử lý.

## 11. Audit workflow

Mỗi transition cần ghi:

```text
workflowType
resourceId
fromStatus
toStatus
action
actorId
actorRole
comment
occurredAt
requestId
```

Không ghi file nhạy cảm hoặc nội dung phản hồi ẩn danh vào audit nếu không cần thiết.
