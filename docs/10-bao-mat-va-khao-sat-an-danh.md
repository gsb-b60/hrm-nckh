# 10. Bảo mật và khảo sát ẩn danh

## 1. Mục tiêu

Bảo vệ tài khoản, dữ liệu nhân sự, hồ sơ phúc lợi, file minh chứng và câu trả lời khảo sát. Bảo mật phải được thực hiện ở gateway, service, database, object storage, frontend và quy trình vận hành.

## 2. Mô hình đe dọa tối thiểu

Cần xem xét:

- Đăng nhập sai nhiều lần.
- Đánh cắp access/refresh token.
- Truy cập chéo đơn vị bằng cách đổi ID.
- Privilege escalation.
- ID enumeration.
- Upload file độc hại.
- SQL injection/XSS/CSRF.
- Replay request hoặc event.
- Lộ dữ liệu qua log, email, backup.
- Truy ngược danh tính khảo sát ẩn danh.
- Suy luận danh tính từ nhóm phản hồi quá nhỏ.

## 3. Tài khoản và mật khẩu

- Hash password bằng Argon2id hoặc bcrypt với cost phù hợp.
- Không lưu password rõ.
- Chính sách độ dài tối thiểu và kiểm tra password phổ biến.
- Giới hạn đăng nhập thất bại.
- Khóa tạm thời có backoff.
- Không tiết lộ username/email có tồn tại trong luồng quên mật khẩu.
- Thu hồi phiên sau đổi password hoặc sự kiện rủi ro.

## 4. Token và session

- Access token ngắn hạn.
- Refresh token random, lưu hash.
- Refresh token rotation.
- Thu hồi token bị nghi ngờ.
- Không log token.
- Nếu dùng cookie: `HttpOnly`, `Secure`, `SameSite` phù hợp.
- Nếu dùng Authorization header: không lưu token lâu dài trong localStorage nếu có thể tránh.

## 5. Authorization

- Gateway xác thực.
- Service kiểm tra role và data scope.
- Resource ownership phải kiểm tra ở truy vấn backend.
- Không tin user ID/role/scope từ body hoặc query.
- Không cho admin kỹ thuật có quyền nghiệp vụ mặc định.
- Kiểm thử horizontal và vertical privilege escalation.

## 6. Bảo vệ dữ liệu

Phân loại tối thiểu:

- Công khai trong hệ thống.
- Nội bộ.
- Dữ liệu cá nhân.
- Dữ liệu nhạy cảm.
- Dữ liệu khảo sát ẩn danh.

Quy tắc:

- Chỉ thu thập trường cần thiết.
- Chỉ trả về trường cần cho use case.
- Mã hóa truyền tải bằng TLS.
- Mã hóa at-rest cho trường đặc biệt nhạy cảm theo policy.
- Backup phải được bảo vệ.
- Có retention và quy trình xóa/vô hiệu hóa.

## 7. API security

- Validate DTO bằng schema.
- Whitelist field, không bind trực tiếp toàn bộ object vào entity.
- Rate limit login, anonymous response và endpoint tốn tài nguyên.
- CORS allowlist.
- Security headers.
- Timeout và body size limit.
- SQL query parameterized.
- Không trả stack trace.
- Kiểm tra HTTP method và content type.
- Chống replay bằng idempotency/nonce khi cần.

## 8. File security

- Allowlist loại file.
- Kiểm tra MIME thực tế, không chỉ extension.
- Giới hạn size.
- Đổi tên bằng UUID.
- Không phục vụ file executable trực tiếp.
- Virus scan nếu có.
- Object storage private.
- Signed URL ngắn hạn.
- Kiểm tra quyền khi tải.
- Audit upload/download/delete.

## 9. Audit và log

Log được phép:

- Request ID/correlation ID.
- Actor ID đã hash/kiểm soát nếu cần.
- Operation.
- Result.
- Duration.
- Error code.

Không log:

- Password.
- Access/refresh token.
- OTP.
- Token khảo sát rõ.
- Nội dung nhạy cảm không cần thiết.
- Toàn bộ file hoặc câu trả lời ẩn danh.

Audit nghiệp vụ phải chống sửa/xóa trái phép theo quyền vận hành.

## 10. Thiết kế khảo sát ẩn danh

### 10.1. Mục tiêu

Cho phép xác nhận một người thuộc audience được tham gia mà không lưu liên kết trực tiếp giữa danh tính và câu trả lời.

### 10.2. Luồng phát hành token

1. Người có quyền tạo khảo sát ẩn danh.
2. Xác định audience.
3. Sinh token random bằng CSPRNG.
4. Lưu `hash(token)` trong Anonymity Service.
5. Gửi token qua kênh phù hợp hoặc hiển thị cho người được cấp.
6. Không lưu token rõ trong database.
7. Không đưa user ID vào token.

### 10.3. Luồng sử dụng token

1. Client gửi token qua HTTPS body/header.
2. Anonymity Service hash token và tìm bản ghi.
3. Kiểm tra survey, hạn, trạng thái và chưa sử dụng.
4. Atomically mark token `USED`.
5. Sinh `submissionReference` không chứa user ID.
6. Gửi submission reference và câu trả lời sang Survey Service.
7. Survey Service lưu response, không nhận user ID.

### 10.4. Atomic one-time use

Cần transaction hoặc conditional update:

```sql
UPDATE participation_tokens
SET status = 'USED', used_at = now()
WHERE token_hash = :hash
  AND status = 'ISSUED'
  AND expires_at > now()
RETURNING id;
```

Nếu không có row trả về, token hết hạn, đã dùng hoặc không hợp lệ.

### 10.5. Dữ liệu không được lưu

Trong response ẩn danh không lưu:

- User ID.
- Email.
- Employee code.
- IP đầy đủ nếu không bắt buộc cho security policy.
- Token rõ.
- Link trực tiếp token ID với response ID.

Nếu cần chống abuse bằng fingerprint/IP, phải đánh giá lại vì dữ liệu này có thể làm suy yếu ẩn danh; cần retention rất ngắn và giới hạn truy cập.

### 10.6. Kết quả nhóm nhỏ

Nếu nhóm kết quả quá nhỏ, hiển thị thống kê có thể làm người đọc suy đoán. Cần có ngưỡng tối thiểu `k` trước khi hiển thị breakdown theo đơn vị hoặc nhóm.

### 10.7. Giới hạn của ẩn danh

Cơ chế không thể ngăn:

- Người gửi tự nêu tên trong nội dung.
- Suy đoán từ thời điểm, nội dung hoặc nhóm quá nhỏ.
- Thiết bị/người dùng bị lộ token trước khi gửi.
- Quyền truy cập hạ tầng bị lạm dụng nếu secret/database bị compromise.

Tài liệu, UI và policy phải mô tả trung thực các giới hạn này; không tuyên bố bảo vệ tuyệt đối.

## 11. Sự kiện bảo mật

Ghi nhận:

- Login success/failure.
- Password reset.
- Token refresh failure.
- Account lock.
- Permission denied bất thường.
- Bulk download.
- Anonymous token abuse.
- File scan failure.

Có thể đưa cảnh báo cho hành vi bất thường nhưng không thu thập dư thừa dữ liệu ẩn danh.

## 12. Security testing

- Brute-force login.
- Token replay.
- Refresh token rotation.
- IDOR bằng cách đổi resource ID.
- Cross-organization access.
- Broken access control.
- SQL injection/XSS.
- Upload file giả MIME.
- CORS sai cấu hình.
- Queue message giả mạo.
- Anonymous token reuse.
- Kiểm tra không có đường join trực tiếp danh tính và response.
