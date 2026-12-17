# 02. Danh sách tính năng

## 1. Quy ước mã tính năng

| Prefix | Nhóm |
|---|---|
| AUTH | Xác thực và tài khoản |
| USER | Người dùng |
| ORG | Tổ chức và phạm vi |
| HR | Hồ sơ nhân sự |
| MEM | Đoàn viên |
| BEN | Chính sách và đề xuất phúc lợi |
| APR | Phê duyệt |
| SUR | Khảo sát |
| ANO | Ẩn danh |
| NOT | Thông báo |
| AUTO | Tự động hóa |
| DASH | Dashboard và báo cáo |
| FILE | Tệp đính kèm |
| AUDIT | Nhật ký |
| ADMIN | Quản trị |

Mỗi tính năng phải được triển khai với kiểm tra quyền ở backend, validation, xử lý lỗi và test case tương ứng.

## 2. AUTH - Xác thực

### AUTH-001: Đăng nhập

- **Actor**: mọi người dùng đang hoạt động.
- **Input**: username/email, password.
- **Output**: access token, refresh token, thông tin user và quyền tóm tắt.
- **Quy tắc**: không trả về password hash; thất bại nhiều lần có thể kích hoạt khóa tạm thời.
- **Lỗi**: thông tin sai, tài khoản bị khóa, tài khoản chưa kích hoạt.

### AUTH-002: Làm mới token

- Kiểm tra refresh token chưa hết hạn và chưa bị thu hồi.
- Token rotation được khuyến nghị.
- Refresh token cũ phải bị vô hiệu hóa sau khi đổi thành công.

### AUTH-003: Đăng xuất

- Thu hồi refresh token hiện tại.
- Có thể thu hồi toàn bộ phiên của người dùng khi đổi mật khẩu hoặc phát hiện rủi ro.

### AUTH-004: Đổi mật khẩu

- Yêu cầu mật khẩu hiện tại.
- Kiểm tra chính sách độ mạnh.
- Thu hồi các phiên khác sau khi đổi thành công.

### AUTH-005: Đặt lại mật khẩu

- Tạo token dùng một lần có thời hạn ngắn.
- Không tiết lộ tài khoản có tồn tại hay không trong response công khai.

## 3. USER/ORG - Người dùng và tổ chức

### USER-001: Xem thông tin tài khoản

Người dùng chỉ được xem thông tin tài khoản của mình; quản trị viên được xem theo quyền.

### USER-002: Khóa/mở khóa tài khoản

- Chỉ admin hoặc vai trò được ủy quyền.
- Bắt buộc audit log.
- Không được tự khóa tài khoản đang thực hiện thao tác cuối cùng nếu gây mất quyền quản trị hệ thống.

### ORG-001: Quản lý đơn vị

- Tạo, sửa, vô hiệu hóa đơn vị.
- Không xóa cứng đơn vị đã có dữ liệu nghiệp vụ.
- Kiểm tra không tạo vòng lặp trong cây tổ chức.

### ORG-002: Gán thành viên vào đơn vị

- Có hiệu lực từ thời điểm được xác định.
- Lưu lịch sử thay đổi.
- Không tự động xóa lịch sử nghiệp vụ cũ khi đổi đơn vị.

### ORG-003: Gán vai trò

- Gán vai trò theo phạm vi toàn hệ thống hoặc đơn vị.
- Mọi thay đổi phải có người thực hiện và lý do nếu là quyền nhạy cảm.

## 4. HR - Hồ sơ nhân sự

### HR-001: Xem hồ sơ cá nhân

- Đoàn viên xem hồ sơ của mình.
- CĐ bộ phận xem hồ sơ trong phạm vi được cấp.
- CĐ Trường xem toàn trường.

### HR-002: Gửi yêu cầu cập nhật hồ sơ

- Người dùng gửi các trường cần thay đổi và minh chứng nếu cần.
- Bản chính thức chưa thay đổi ở bước gửi.
- Trạng thái ban đầu: `SUBMITTED`.

### HR-003: Xác minh yêu cầu cập nhật

- Người có quyền xem giá trị cũ, giá trị mới, lý do và file đính kèm.
- Có thể yêu cầu bổ sung hoặc từ chối.

### HR-004: Phê duyệt thay đổi hồ sơ

- Khi duyệt, ghi giá trị mới và tạo lịch sử.
- Không cho phép sửa ngược dữ liệu mà không có yêu cầu mới.

### HR-005: Xem lịch sử công tác

- Hiển thị các giai đoạn công tác, đơn vị và chức danh theo phạm vi quyền.

### HR-006: Đồng bộ dữ liệu HRM

- Gọi qua adapter, không phụ thuộc trực tiếp vào format của hệ thống ngoài.
- Có mapping, validate, preview và log kết quả.
- Không tự động ghi đè dữ liệu đã được chỉnh sửa nội bộ nếu chưa có policy xung đột.

## 5. MEM - Đoàn viên

### MEM-001: Xem danh sách đoàn viên

- Có filter theo đơn vị, trạng thái và từ khóa.
- Áp dụng data scope.
- Không trả về trường nhạy cảm không cần thiết.

### MEM-002: Xem lịch sử thụ hưởng

- Đoàn viên chỉ xem lịch sử của mình.
- CĐ bộ phận xem trong phạm vi bộ phận.
- CĐ Trường xem toàn trường theo quyền.

## 6. BEN - Phúc lợi

### BEN-001: Quản lý danh mục phúc lợi

- Tạo, sửa, vô hiệu hóa danh mục.
- Không xóa cứng danh mục đã dùng.

### BEN-002: Quản lý chính sách phúc lợi

- Cấu hình điều kiện, định mức, đối tượng, thời hạn và tài liệu yêu cầu.
- Policy mới không làm thay đổi lịch sử đề xuất đã xử lý.

### BEN-003: Xem chính sách khả dụng

- Chỉ hiển thị chính sách người dùng có thể áp dụng.
- Có thể hiển thị lý do không đủ điều kiện nếu không tiết lộ dữ liệu nhạy cảm.

### BEN-004: Tạo đề xuất

- Chọn loại phúc lợi.
- Chọn người thụ hưởng theo quyền.
- Nhập lý do, số tiền/định mức và minh chứng.
- Lưu nháp hoặc gửi.

### BEN-005: Gửi đề xuất

- Kiểm tra đầy đủ dữ liệu.
- Kiểm tra điều kiện và quyền.
- Không cho sửa nội dung chính sau khi gửi, trừ khi được trả lại.

### BEN-006: Theo dõi đề xuất

- Xem trạng thái hiện tại, lịch sử xử lý, người xử lý ở mức được phép và nhận xét.

### BEN-007: Ghi nhận chi trả

- Chỉ người có quyền mới ghi nhận.
- Lưu số tiền thực tế, ngày chi trả, phương thức và mã tham chiếu.
- Không lưu thông tin tài khoản ngân hàng ở log.

## 7. APR - Phê duyệt

### APR-001: Xem hàng đợi phê duyệt

- Chỉ hiển thị hồ sơ đang chờ bước mà người dùng có quyền xử lý.

### APR-002: Phê duyệt

- Kiểm tra trạng thái hiện tại và quyền tại thời điểm thao tác.
- Ghi quyết định bất biến.
- Phát sinh event sau khi transaction thành công.

### APR-003: Từ chối

- Bắt buộc lý do từ chối.
- Chuyển trạng thái kết thúc hoặc trả lại tùy loại workflow.

### APR-004: Trả lại bổ sung

- Ghi rõ nội dung cần bổ sung.
- Người tạo được sửa trong phạm vi cho phép và gửi lại.

## 8. SUR - Khảo sát

### SUR-001: Tạo khảo sát

- Tạo bản nháp với tiêu đề, mô tả, loại khảo sát, audience và thời gian hiệu lực.

### SUR-002: Quản lý câu hỏi

- Hỗ trợ một lựa chọn, nhiều lựa chọn, thang đo và câu hỏi mở.
- Kiểm tra cấu hình bắt buộc trước khi mở.

### SUR-003: Mở/đóng khảo sát

- Chỉ khảo sát hợp lệ mới được mở.
- Không cho chỉnh cấu trúc câu hỏi sau khi đã có câu trả lời, trừ metadata không ảnh hưởng kết quả.

### SUR-004: Trả lời khảo sát định danh

- Kiểm tra audience, thời hạn và trạng thái.
- Có thể giới hạn một câu trả lời mỗi người.

### SUR-005: Xem kết quả khảo sát

- Kết quả được lọc theo quyền.
- Câu trả lời tự luận phải được xử lý để tránh lộ dữ liệu cá nhân không cần thiết.

## 9. ANO - Khảo sát ẩn danh

### ANO-001: Bật chế độ ẩn danh

- Chỉ được cấu hình khi khảo sát đáp ứng chính sách ẩn danh.
- UI phải cảnh báo rằng nội dung phản hồi vẫn có thể tự tiết lộ danh tính.

### ANO-002: Phát hành token

- Token ngẫu nhiên, không chứa user ID.
- Token lưu ở dạng hash.
- Chỉ phát hành cho audience hợp lệ.

### ANO-003: Gửi câu trả lời bằng token

- Xác thực token.
- Kiểm tra chưa sử dụng và khảo sát đang mở.
- Ghi nhận sử dụng token tách biệt với bản ghi câu trả lời.

### ANO-004: Tổng hợp kết quả ẩn danh

- Không join trực tiếp token với câu trả lời trong truy vấn nghiệp vụ.
- Có thể áp dụng ngưỡng tối thiểu trước khi hiển thị thống kê nhóm nhỏ.

## 10. NOT/AUTO - Thông báo và tự động hóa

### NOT-001: Danh sách thông báo

- Phân trang, đánh dấu đã đọc, lọc theo loại.

### NOT-002: Gửi email theo template

- Template không được cho phép chèn HTML nguy hiểm.
- Lưu trạng thái gửi và số lần retry.

### AUTO-001: Phát hiện sinh nhật/thâm niên

- Job chạy theo lịch cấu hình.
- Có idempotency key theo loại sự kiện, đối tượng và ngày nghiệp vụ.

## 11. DASH/FILE/AUDIT/ADMIN

### DASH-001: Dashboard theo phạm vi

Mọi chỉ số phải được tính trên tập dữ liệu mà người dùng được phép xem.

### FILE-001: Upload minh chứng

- Whitelist MIME/type.
- Giới hạn dung lượng.
- Đổi tên file lưu trữ bằng UUID.
- Quét virus nếu hạ tầng hỗ trợ.
- Không dùng tên file do người dùng cung cấp làm path.

### AUDIT-001: Ghi nhật ký nghiệp vụ

Ghi actor, action, resource, resource ID, thời gian, request ID và kết quả. Không ghi password, token, mã OTP hoặc nội dung nhạy cảm không cần thiết.

### ADMIN-001: Quản lý cấu hình

Cấu hình phải phân biệt secret, cấu hình runtime và dữ liệu nghiệp vụ. Thay đổi cấu hình nhạy cảm phải audit.

## 12. Definition of Done chung

Một tính năng chỉ được xem là hoàn thành khi:

- Có đặc tả workflow và quyền.
- Có DTO/schema validation.
- Có API hoặc message contract.
- Có xử lý lỗi.
- Có audit nếu là thao tác nhạy cảm.
- Có unit/integration test phù hợp.
- Có cập nhật tài liệu.
- Không để lộ dữ liệu ngoài data scope.
