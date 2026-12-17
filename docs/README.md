# Hệ thống quản lý thông tin nhân sự và phúc lợi số

## 1. Mục đích tài liệu

Thư mục `docs/` là bộ tài liệu kỹ thuật dùng làm nguồn tham chiếu chính trong quá trình phân tích, thiết kế, lập trình, kiểm thử và triển khai hệ thống. Nội dung được chuẩn hóa từ các tài liệu đề xuất của dự án và được viết theo hướng có thể sử dụng trực tiếp khi phát triển phần mềm.

Các tài liệu hành chính, kinh phí, thời gian thực hiện, hợp đồng và thông tin lớp học không thuộc phạm vi của bộ tài liệu này.

## 2. Phạm vi hệ thống

Hệ thống hỗ trợ quản lý thông tin nhân sự/đoàn viên, chính sách phúc lợi, đề xuất và phê duyệt phúc lợi, khảo sát, góp ý ẩn danh, thông báo và báo cáo quản trị.

Ba nhóm nghiệp vụ chính:

- Đoàn viên, cán bộ, giảng viên, người lao động.
- Công đoàn bộ phận.
- Công đoàn Trường và quản trị viên hệ thống.

Hệ thống không thay thế toàn bộ hệ thống HRM hiện có. Việc tích hợp HRM được thiết kế thông qua adapter/interface, chưa giả định API cụ thể của hệ thống bên ngoài.

## 3. Quyết định kỹ thuật chính

| Hạng mục | Quyết định |
|---|---|
| Frontend | Next.js + TypeScript |
| Backend | NestJS + TypeScript |
| Kiến trúc | Microservices ngay từ đầu |
| Giao tiếp công khai | REST/HTTPS qua API Gateway |
| Giao tiếp nội bộ đồng bộ | REST nội bộ |
| Giao tiếp bất đồng bộ | RabbitMQ |
| Cơ sở dữ liệu | PostgreSQL |
| Cache/lock/idempotency | Redis |
| Lưu trữ file | MinIO local; S3-compatible/MinIO production |
| Xác thực phiên bản đầu | Tài khoản nội bộ, chưa tích hợp SSO |
| Phân quyền | RBAC kết hợp phạm vi dữ liệu theo đơn vị |
| Reverse proxy | Nginx |
| Gateway nghiệp vụ | NestJS API Gateway |
| UI styling | Tailwind CSS và component library tương thích |

## 4. Danh sách tài liệu

1. [Phạm vi hệ thống](01-pham-vi-he-thong.md)
2. [Danh sách tính năng](02-danh-sach-tinh-nang.md)
3. [Người dùng và phân quyền](03-nguoi-dung-va-phan-quyen.md)
4. [Quy trình nghiệp vụ](04-quy-trinh-nghiep-vu.md)
5. [Kiến trúc microservices](05-kien-truc-microservices.md)
6. [Mô hình dữ liệu](06-mo-hinh-du-lieu.md)
7. [Thiết kế API](07-thiet-ke-api.md)
8. [Thiết kế frontend](08-thiet-ke-frontend.md)
9. [Sự kiện và thông báo](09-su-kien-va-thong-bao.md)
10. [Bảo mật và khảo sát ẩn danh](10-bao-mat-va-khao-sat-an-danh.md)
11. [Validation và xử lý lỗi](11-validation-va-xu-ly-loi.md)
12. [Kiểm thử](12-kiem-thu.md)
13. [Quy ước phát triển](13-quy-uoc-phat-trien.md)
14. [Triển khai kỹ thuật](14-quy-trinh-trien-khai.md)

## 5. Thứ tự đọc trước khi coding

1. Đọc phạm vi hệ thống để hiểu ranh giới sản phẩm.
2. Đọc danh sách tính năng để hiểu yêu cầu chức năng.
3. Đọc phân quyền và quy trình nghiệp vụ.
4. Đọc kiến trúc microservices và mô hình dữ liệu.
5. Đọc thiết kế API và frontend.
6. Đọc bảo mật, validation, event và thông báo.
7. Đọc kiểm thử, quy ước phát triển và triển khai.

## 6. Nguyên tắc sử dụng tài liệu

- Tài liệu này là đặc tả kỹ thuật, không phải cam kết rằng mọi thành phần đã được triển khai.
- Khi code khác tài liệu, phải cập nhật tài liệu hoặc ghi rõ quyết định thay đổi.
- Không để frontend tự quyết định quyền; quyền phải được kiểm tra ở backend.
- Không cho service truy cập trực tiếp database của service khác.
- Dữ liệu nhạy cảm không được đưa vào log thông thường.
- Mọi workflow có trạng thái phải kiểm tra chuyển trạng thái ở backend.
- Mọi event có thể được nhận lại; consumer phải có cơ chế idempotency.

## 7. Thuật ngữ

- **Đoàn viên**: người sử dụng thuộc phạm vi tổ chức công đoàn.
- **Công đoàn bộ phận**: đơn vị quản lý đoàn viên ở phạm vi bộ phận.
- **Công đoàn Trường**: cấp quản trị và phê duyệt phạm vi toàn trường.
- **Phúc lợi**: chế độ, khoản hỗ trợ hoặc hoạt động chăm lo được cấu hình trong hệ thống.
- **RBAC**: phân quyền dựa trên vai trò.
- **Scope**: phạm vi dữ liệu mà người dùng được phép truy cập.
- **Event**: sự kiện đã xảy ra trong một service.
- **Idempotency**: xử lý một thông điệp nhiều lần nhưng chỉ tạo ra một kết quả nghiệp vụ.
- **Blind tokenization**: cơ chế tách token tham gia khảo sát khỏi dữ liệu câu trả lời.

## 8. Trạng thái tài liệu

Đây là bộ đặc tả ban đầu cho dự án chưa bắt đầu lập trình. Các phần phụ thuộc vào quy chế nghiệp vụ chi tiết, hạ tầng thực tế hoặc API HRM bên ngoài phải được xác nhận trước khi triển khai production.
