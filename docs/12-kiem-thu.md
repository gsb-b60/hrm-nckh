# 12. Kiểm thử

## 1. Mục tiêu

Kiểm thử phải chứng minh hệ thống:

- Đúng nghiệp vụ.
- Đúng phân quyền và data scope.
- Không làm hỏng workflow khi retry/concurrency.
- Không lộ dữ liệu nhạy cảm.
- Có thể giao tiếp ổn định giữa microservices.
- Có thể vận hành và phục hồi lỗi.

## 2. Chiến lược test

```text
Unit test
  ↓
Integration test
  ↓
Contract test
  ↓
Service/API test
  ↓
End-to-end test
  ↓
Security/performance test
```

Không chỉ test happy path; mọi feature cần có nhánh lỗi và quyền bị từ chối.

## 3. Unit test

Dùng cho:

- Eligibility rule.
- Amount calculation.
- State transition.
- Permission policy.
- Token hash/verify.
- Idempotency key.
- Date/time event detection.
- DTO/domain mapper.
- Error mapping.

Ví dụ:

```text
Given policy có định mức 1.000.000
When request là 1.500.000
Then eligibility trả về amount exceeded
```

## 4. Integration test

Kiểm tra service với database, Redis, object storage giả lập và broker test:

- Migration chạy được.
- Unique constraint hoạt động.
- Transaction rollback.
- Conditional update tránh double approval.
- Token one-time dùng đồng thời chỉ thành công một request.
- Outbox được ghi cùng transaction.
- Retry không tạo side effect trùng.

## 5. Contract test

Mỗi service cung cấp contract cho:

- REST endpoint.
- Event envelope.
- Error code.
- Version.
- Required/optional field.

Contract test phải bắt breaking change trước khi service consumer bị lỗi.

## 6. Authorization test

Bắt buộc có test:

- Member chỉ xem self.
- Member không approve.
- CĐ bộ phận A không xem bộ phận B.
- CĐ Trường xem được scope toàn trường.
- Role hết hạn bị từ chối.
- User có nhiều role nhận quyền hợp nhất đúng policy.
- Admin kỹ thuật không được xem response ẩn danh mặc định.
- Dashboard áp dụng scope.

## 7. Workflow test

### 7.1. Profile

- DRAFT → SUBMITTED.
- SUBMITTED → UNDER_REVIEW.
- UNDER_REVIEW → APPROVED.
- UNDER_REVIEW → REJECTED.
- NEEDS_REVISION → SUBMITTED.
- Không approve khi đã REJECTED.
- Hai người approve đồng thời chỉ một quyết định hợp lệ.

### 7.2. Benefit

- Tạo nháp.
- Gửi hợp lệ.
- Gửi thiếu file.
- Không đủ điều kiện.
- Trùng đề xuất.
- Approve từng cấp.
- Reject thiếu comment bị từ chối.
- Ghi payment hai lần không tạo hai payment.

### 7.3. Survey

- Mở khảo sát hợp lệ.
- Không mở khảo sát thiếu câu hỏi bắt buộc.
- Không trả lời khi đã đóng.
- Không sửa schema sau khi có response nếu ảnh hưởng kết quả.
- Người ngoài audience bị từ chối.

## 8. Anonymous survey test

- Token hợp lệ gửi được một response.
- Token đã dùng không gửi lần hai.
- Token hết hạn bị từ chối.
- Token sai bị từ chối.
- Hai request đồng thời với cùng token chỉ một request thành công.
- Response không có user ID.
- Log không chứa token rõ.
- Không có API join token → response.
- Nhóm nhỏ không hiển thị breakdown nếu dưới ngưỡng.
- Nội dung response được lưu đúng câu hỏi nhưng không kèm identity.

## 9. API test

Mỗi endpoint cần test:

- Request hợp lệ.
- Missing field.
- Wrong type.
- Unknown field nếu whitelist.
- Không xác thực.
- Không có quyền.
- Resource không tồn tại.
- Conflict.
- Dependency lỗi.
- Pagination/filter/sort.
- Idempotency retry.

## 10. Event/queue test

- Publish sau commit.
- Không publish nếu transaction rollback.
- Consumer xử lý event một lần.
- Consumer xử lý event trùng.
- Retry theo backoff.
- Dead-letter sau số lần tối đa.
- Replay không tạo side effect trùng.
- Event version tương thích.

## 11. File test

- MIME hợp lệ.
- Extension giả MIME.
- File vượt size.
- File scan fail.
- Người ngoài scope tải file.
- Signed URL hết hạn.
- Xóa file không xóa metadata sai resource.

## 12. Security test

- Brute force.
- IDOR.
- SQL injection.
- XSS trong lý do/comment/câu hỏi.
- CSRF nếu dùng cookie.
- CORS.
- JWT giả/sai signature/hết hạn.
- Refresh token reuse.
- Privilege escalation.
- Sensitive data trong log.
- Header/body size abuse.

## 13. Performance test

Đo:

- Login throughput.
- Danh sách benefit có pagination.
- Dashboard aggregate.
- Mở khảo sát nhiều người.
- Gửi notification hàng loạt.
- Consumer queue throughput.
- Database query latency.
- File upload/download.

Mỗi test phải ghi rõ dataset, concurrency, duration và ngưỡng chấp nhận trước khi chạy.

## 14. E2E test

Luồng tối thiểu:

1. Admin tạo user và gán role.
2. User đăng nhập.
3. User gửi cập nhật hồ sơ.
4. CĐ bộ phận xác minh.
5. CĐ Trường duyệt.
6. User tạo đề xuất.
7. CĐ bộ phận gửi/đề xuất.
8. CĐ Trường phê duyệt.
9. Ghi payment.
10. User nhận notification.
11. Người có quyền tạo khảo sát ẩn danh.
12. Người tham gia gửi response.
13. Người quản trị xem aggregate không thấy identity.

## 15. Test data

- Dùng dữ liệu giả, không dùng thông tin cá nhân thật trong test.
- Có fixture cho từng role/scope/status.
- Seed độc lập và reset được.
- Test không phụ thuộc thứ tự chạy.
- Secret test không dùng trong production.

## 16. Acceptance criteria dạng Given/When/Then

```text
Given người dùng thuộc Công đoàn bộ phận A
And đề xuất thuộc bộ phận A đang chờ phê duyệt
When người dùng gửi quyết định phê duyệt
Then hệ thống trả thành công nếu role hợp lệ
And trạng thái chuyển sang bước tiếp theo
And ghi approval decision
And phát BenefitRequestApproved nếu là bước cuối
```

## 17. Definition of Done cho test

- Test pass ở local/CI.
- Không có test flaky chưa được xử lý.
- Coverage tập trung vào domain quan trọng, không chạy theo phần trăm mù quáng.
- Có test quyền cho endpoint mới.
- Có test migration/contract nếu thay đổi schema/event.
- Có test regression cho bug đã sửa.
- Test security không báo lộ secret/dữ liệu nhạy cảm.
