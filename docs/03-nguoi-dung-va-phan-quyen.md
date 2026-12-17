# 03. Người dùng và phân quyền

## 1. Mục tiêu

Hệ thống dùng RBAC kết hợp data scope. RBAC trả lời câu hỏi người dùng được làm hành động gì; data scope trả lời người dùng được làm trên dữ liệu nào.

Không được coi việc ẩn nút ở frontend là biện pháp bảo mật. Mọi endpoint phải kiểm tra quyền ở backend.

## 2. Vai trò

### 2.1. MEMBER - Đoàn viên

Quyền mặc định:

- Xem và chỉnh sửa các phần được phép trong hồ sơ của chính mình.
- Gửi yêu cầu cập nhật hồ sơ.
- Xem chính sách áp dụng cho mình.
- Tạo đề xuất thuộc loại được phép.
- Xem đề xuất do mình tạo hoặc liên quan trực tiếp đến mình.
- Trả lời khảo sát được chỉ định.
- Gửi góp ý.
- Xem thông báo của mình.

Không được:

- Xem danh sách toàn bộ đoàn viên.
- Phê duyệt đề xuất.
- Xem dashboard cấp bộ phận/trường.
- Xem danh tính người gửi phản hồi ẩn danh.

### 2.2. DEPARTMENT_UNION - Công đoàn bộ phận

Quyền mặc định:

- Xem đoàn viên thuộc các đơn vị được gán.
- Xác minh yêu cầu cập nhật hồ sơ trong phạm vi.
- Tạo đề xuất phúc lợi cho đoàn viên trong phạm vi.
- Theo dõi đề xuất của bộ phận.
- Xem dashboard bộ phận.
- Gửi hoặc quản lý khảo sát ở phạm vi được cấp.

Không được:

- Truy cập dữ liệu ngoài scope.
- Thay đổi chính sách cấp toàn trường nếu không có quyền riêng.
- Truy ngược danh tính câu trả lời ẩn danh.

### 2.3. SCHOOL_UNION - Công đoàn Trường

Quyền mặc định:

- Quản lý dữ liệu và nghiệp vụ toàn trường.
- Quản lý chính sách phúc lợi.
- Phê duyệt các bước thuộc cấp trường.
- Tạo khảo sát toàn trường.
- Xem dashboard tổng thể.
- Xuất báo cáo trong phạm vi nghiệp vụ.

### 2.4. SYSTEM_ADMIN - Quản trị hệ thống

Quyền kỹ thuật:

- Quản lý tài khoản, trạng thái tài khoản và gán vai trò.
- Quản lý cấu hình kỹ thuật.
- Xem health/operational metrics.
- Xem audit kỹ thuật theo policy.

Quản trị viên không tự động có quyền nghiệp vụ xem hồ sơ nhân sự, chính sách hoặc câu trả lời ẩn danh. Có thể tách `SYSTEM_ADMIN` khỏi `SCHOOL_UNION` để giảm quyền tối thiểu.

## 3. Quyền hành động

Các quyền nên được biểu diễn dạng resource-action:

```text
user:read
user:update
user:lock
organization:read
organization:manage
profile:read:self
profile:read:scope
profile:update:request
profile:update:approve
benefit:policy:manage
benefit:request:create
benefit:request:read:self
benefit:request:read:scope
benefit:request:approve
benefit:payment:record
survey:create
survey:manage
survey:respond
survey:result:read
survey:anonymous:manage
report:read:department
report:read:school
file:upload
file:read
file:delete
admin:role:assign
audit:read
```

## 4. Ma trận quyền cấp cao

| Resource/action | MEMBER | DEPARTMENT_UNION | SCHOOL_UNION | SYSTEM_ADMIN |
|---|---:|---:|---:|---:|
| Xem tài khoản của mình | Có | Có | Có | Có |
| Quản lý tài khoản khác | Không | Không | Theo quyền | Có |
| Xem hồ sơ của mình | Có | Có | Có | Không mặc định |
| Xem hồ sơ trong scope | Không | Có | Có | Không mặc định |
| Gửi yêu cầu cập nhật | Có | Có | Có | Không mặc định |
| Phê duyệt thay đổi hồ sơ | Không | Theo scope | Có | Không mặc định |
| Quản lý chính sách phúc lợi | Không | Không mặc định | Có | Không mặc định |
| Tạo đề xuất | Có thể | Có | Có | Không mặc định |
| Phê duyệt đề xuất | Không | Theo workflow | Có | Không mặc định |
| Ghi nhận chi trả | Không | Không mặc định | Theo quyền | Không mặc định |
| Trả lời khảo sát | Có | Có | Có | Không mặc định |
| Xem kết quả tổng hợp | Cá nhân | Bộ phận | Toàn trường | Không mặc định |
| Quản lý khảo sát | Không | Theo scope | Có | Không mặc định |
| Quản lý tài khoản | Không | Không | Theo quyền | Có |
| Xem audit kỹ thuật | Không | Không | Không mặc định | Có |

## 5. Data scope

### 5.1. SELF

Chỉ bản ghi có `subjectUserId` bằng người dùng hiện tại.

### 5.2. ORGANIZATION

Bản ghi thuộc đơn vị mà người dùng được gán và các đơn vị con được phép.

### 5.3. SCHOOL

Toàn bộ dữ liệu thuộc tenant/trường hiện tại.

### 5.4. SYSTEM

Dữ liệu vận hành kỹ thuật, không đồng nghĩa với quyền xem dữ liệu nghiệp vụ.

## 6. Gán vai trò

Một `RoleAssignment` cần có:

```text
id
userId
roleCode
scopeType: SELF | ORGANIZATION | SCHOOL | SYSTEM
scopeId: nullable tùy scope
validFrom
validTo: nullable
assignedBy
createdAt
```

Quy tắc:

- Không cho phép assignment hết hạn vẫn được dùng.
- Có thể có nhiều assignment; quyền hiệu lực là hợp nhất các assignment còn hiệu lực.
- Không được gán quyền rộng hơn quyền của người gán.
- Thay đổi assignment phải có audit.
- Cache quyền phải bị invalidated sau thay đổi.

## 7. Luồng kiểm tra quyền

1. Gateway xác thực access token.
2. Gateway chuyển `userId`, `roles`, `requestId` và context xuống service.
3. Service lấy policy từ token/cache hoặc authorization service.
4. Service xác định resource và data scope thực tế.
5. Service kiểm tra hành động.
6. Service truy vấn với điều kiện scope, không lấy toàn bộ rồi lọc ở frontend.
7. Nếu thất bại, trả lỗi `401` hoặc `403` phù hợp.

## 8. Quy tắc bảo mật

- Không tin `userId`, `role` hoặc `scope` do client gửi trong body.
- `userId` cho thao tác self lấy từ token.
- Các endpoint thay đổi dữ liệu phải kiểm tra phiên bản/trạng thái hiện tại.
- Không dùng ID tuần tự dễ đoán cho tài nguyên công khai nếu có nguy cơ enumeration.
- Không cho phép admin kỹ thuật đọc câu trả lời ẩn danh chỉ vì có quyền database.
- Không dùng quyền frontend để thay thế guard backend.

## 9. Ví dụ policy

```json
{
  "subject": "user-123",
  "action": "benefit.request.approve",
  "resource": "benefit-request-456",
  "scope": {
    "type": "ORGANIZATION",
    "ids": ["department-1"]
  },
  "decision": "ALLOW"
}
```

## 10. Kiểm thử phân quyền bắt buộc

- Member truy cập hồ sơ member khác phải bị từ chối.
- CĐ bộ phận A truy cập dữ liệu bộ phận B phải bị từ chối.
- Người đã hết hạn role phải bị từ chối.
- User đổi role phải nhận quyền mới sau khi cache invalidation.
- Admin kỹ thuật không được tự động xem câu trả lời ẩn danh.
- Dashboard phải cho cùng kết quả scope như API danh sách.
