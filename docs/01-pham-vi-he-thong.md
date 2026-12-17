# 01. Phạm vi hệ thống

## 1. Mục tiêu sản phẩm

Hệ thống cung cấp một nền tảng web để tập trung hóa thông tin nhân sự/đoàn viên và số hóa các quy trình chăm lo phúc lợi. Hệ thống giúp người dùng tự phục vụ thông tin cá nhân, gửi và theo dõi đề xuất, tham gia khảo sát; đồng thời giúp các cấp công đoàn xử lý, phê duyệt và phân tích dữ liệu.

Mục tiêu kỹ thuật:

- Quản lý dữ liệu tập trung, có lịch sử thay đổi.
- Phân quyền theo vai trò và phạm vi đơn vị.
- Số hóa workflow đề xuất và phê duyệt.
- Tự động phát hiện một số sự kiện từ dữ liệu nhân sự.
- Bảo vệ câu trả lời khảo sát ẩn danh.
- Cung cấp API rõ ràng để frontend và các service giao tiếp.
- Có khả năng tích hợp HRM sau này mà không phụ thuộc vào một API cụ thể.

## 2. Đối tượng sử dụng

### 2.1. Đoàn viên/cán bộ/giảng viên/người lao động

Người dùng cuối, chủ yếu thao tác với hồ sơ cá nhân, phúc lợi, khảo sát và thông báo.

### 2.2. Công đoàn bộ phận

Người dùng quản lý đoàn viên thuộc một hoặc nhiều đơn vị được cấp quyền, tạo đề xuất, xác minh hồ sơ và theo dõi các nghiệp vụ trong phạm vi bộ phận.

### 2.3. Công đoàn Trường

Người dùng có quyền quản trị nghiệp vụ cấp toàn trường, cấu hình chính sách, phê duyệt đề xuất, tạo khảo sát và xem báo cáo tổng thể.

### 2.4. Quản trị viên hệ thống

Người dùng kỹ thuật quản lý tài khoản, vai trò, cấu hình hệ thống, health check và audit kỹ thuật. Quản trị viên không mặc nhiên được xem dữ liệu khảo sát ẩn danh nếu không có quyền nghiệp vụ riêng.

## 3. Phạm vi chức năng

### 3.1. Xác thực và tài khoản

- Đăng nhập bằng tài khoản nội bộ.
- Đăng xuất.
- Làm mới access token.
- Đổi mật khẩu.
- Yêu cầu đặt lại mật khẩu.
- Khóa và mở khóa tài khoản.
- Theo dõi các lần đăng nhập quan trọng.

### 3.2. Tổ chức và thành viên

- Quản lý cây đơn vị.
- Gán người dùng vào đơn vị.
- Quản lý vai trò.
- Quản lý quan hệ người dùng - đoàn viên - đơn vị.
- Xác định phạm vi dữ liệu cho từng người dùng.

### 3.3. Hồ sơ nhân sự

- Xem hồ sơ cá nhân.
- Gửi yêu cầu cập nhật thông tin.
- Xác minh và phê duyệt thay đổi.
- Quản lý quá trình công tác.
- Lưu lịch sử thay đổi.
- Đồng bộ hoặc nhập dữ liệu qua HRM adapter.

### 3.4. Phúc lợi

- Quản lý danh mục và chính sách phúc lợi.
- Cấu hình điều kiện hưởng.
- Tạo đề xuất phúc lợi.
- Tải minh chứng.
- Kiểm tra điều kiện.
- Phê duyệt nhiều cấp.
- Ghi nhận kết quả chi trả.
- Tra cứu lịch sử thụ hưởng.

### 3.5. Khảo sát và góp ý

- Tạo khảo sát.
- Cấu hình câu hỏi trắc nghiệm, thang đo và tự luận.
- Chỉ định đối tượng tham gia.
- Mở và đóng khảo sát.
- Trả lời khảo sát định danh.
- Trả lời khảo sát ẩn danh.
- Gửi góp ý, sáng kiến hoặc kiến nghị.
- Tổng hợp kết quả theo quyền.

### 3.6. Thông báo và tự động hóa

- Thông báo trong ứng dụng.
- Gửi email theo template.
- Tự động phát hiện ngày sinh, thâm niên hoặc sự kiện được cấu hình.
- Phát sinh event và job xử lý nền.
- Retry tác vụ gửi thông báo.

### 3.7. Dashboard và báo cáo

- Thống kê số lượng đoàn viên.
- Thống kê biến động hồ sơ.
- Thống kê đề xuất và phê duyệt.
- Thống kê chi phúc lợi theo danh mục/đơn vị.
- Thống kê khảo sát.
- Xuất dữ liệu theo quyền.

## 4. Ngoài phạm vi phiên bản đầu

- Chấm công và tính lương.
- Tuyển dụng và quản lý ứng viên.
- Thay thế hoàn toàn hệ thống HRM hiện có.
- Tự động quyết định chi tiền mà không qua phê duyệt.
- Tích hợp SSO trường ở phiên bản đầu.
- Tự động xác minh giấy tờ bằng AI.
- Tự động kết luận danh tính người gửi phản hồi ẩn danh.
- Kết nối một API HRM cụ thể khi chưa có tài liệu chính thức.

## 5. Ranh giới dữ liệu

- `identity-service` sở hữu tài khoản và credential.
- `organization-service` sở hữu cây đơn vị và quan hệ tổ chức.
- `hr-service` sở hữu hồ sơ nhân sự và lịch sử công tác.
- `benefit-service` sở hữu chính sách và đề xuất phúc lợi.
- `approval-service` sở hữu quyết định và bước phê duyệt.
- `survey-service` sở hữu cấu trúc khảo sát và câu trả lời định danh.
- `anonymity-service` sở hữu token và dữ liệu kỹ thuật phục vụ ẩn danh.
- Các service khác chỉ sử dụng dữ liệu qua API hoặc event, không đọc trực tiếp database của nhau.

## 6. Nguyên tắc nghiệp vụ nền tảng

1. Một người dùng có thể có nhiều vai trò nhưng quyền hiệu lực phải được tính hợp nhất theo policy.
2. Quyền truy cập phải bao gồm cả hành động và phạm vi dữ liệu.
3. Dữ liệu đã được phê duyệt không được sửa trực tiếp nếu không tạo quy trình thay đổi mới.
4. Đề xuất phúc lợi phải có lịch sử trạng thái.
5. Một đề xuất không được phê duyệt hai lần ở cùng một bước.
6. Event có thể được gửi lại, nhưng nghiệp vụ không được tạo trùng.
7. File chỉ được truy cập qua endpoint đã kiểm tra quyền.
8. Câu trả lời ẩn danh không được lưu kèm mã người dùng hoặc email.
9. Dashboard phải áp dụng cùng quy tắc phạm vi dữ liệu với API nghiệp vụ.
10. Mọi thao tác quản trị quan trọng phải có audit log.

## 7. Các giả định cần xác nhận khi triển khai

- Quy chế cụ thể của từng loại phúc lợi sẽ được chuyển thành policy có cấu hình.
- Cấu trúc đơn vị và dữ liệu nhân sự ban đầu có thể được nhập bằng file hoặc adapter.
- Hệ thống gửi email sẽ được cung cấp thông tin SMTP ở môi trường triển khai.
- Quy định lưu trữ và thời hạn giữ dữ liệu phải được xác định trước production.
- Cơ chế ẩn danh bảo vệ liên kết danh tính - câu trả lời trong phạm vi dữ liệu hệ thống, nhưng không loại bỏ rủi ro suy luận từ nội dung phản hồi hoặc quy mô nhóm quá nhỏ.
