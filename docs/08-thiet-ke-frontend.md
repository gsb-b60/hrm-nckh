# 08. Thiết kế frontend

## 1. Công nghệ và mục tiêu

- Next.js + TypeScript.
- Tailwind CSS.
- Component library tương thích Tailwind.
- Gọi API qua API Gateway.
- Không đặt nghiệp vụ bảo mật trong client.
- Responsive cho desktop, tablet và mobile.

Frontend chịu trách nhiệm trình bày, nhập liệu, điều hướng và trải nghiệm người dùng. Backend chịu trách nhiệm xác thực, phân quyền, validation cuối cùng và workflow.

## 2. Cấu trúc route đề xuất

```text
app/
├── (public)/
│   ├── login/
│   ├── forgot-password/
│   └── reset-password/
├── (protected)/
│   ├── dashboard/
│   ├── profile/
│   ├── benefits/
│   ├── surveys/
│   ├── notifications/
│   └── settings/
├── (department)/
│   ├── members/
│   ├── benefit-requests/
│   └── reports/
├── (school-union)/
│   ├── policies/
│   ├── approvals/
│   ├── surveys/
│   └── reports/
└── (admin)/
    ├── users/
    ├── roles/
    ├── organization/
    ├── audit-logs/
    └── system/
```

Tên route có thể thay đổi, nhưng phải giữ ranh giới theo role và feature.

## 3. Layout

### Public layout

Dùng cho đăng nhập và khôi phục tài khoản:

- Không hiển thị dữ liệu nghiệp vụ.
- Hiển thị lỗi đủ dùng nhưng không tiết lộ account enumeration.
- Responsive.

### Protected layout

- Sidebar/menu theo quyền.
- Header có user menu, notification và logout.
- Breadcrumb.
- Khu vực nội dung.
- Error boundary.
- Loading boundary.

### Admin layout

Tách navigation quản trị để tránh người dùng nghiệp vụ nhầm với giao diện thông thường.

## 4. Authentication state

- Access token có thời hạn ngắn.
- Refresh token nên được bảo vệ bằng HttpOnly Secure cookie nếu kiến trúc phù hợp.
- Không lưu refresh token trong localStorage.
- Khi access token hết hạn, client gọi refresh một lần và queue các request đang chờ.
- Nếu refresh thất bại, xóa session và chuyển về login.
- Không render trang bảo mật chỉ dựa trên role trong local storage.

## 5. Authorization ở frontend

Frontend có thể dùng permission để:

- Ẩn menu.
- Ẩn button.
- Điều hướng.
- Hiển thị empty/forbidden state.

Nhưng backend vẫn phải kiểm tra lại. Nếu API trả `403`, frontend hiển thị trang/khối không có quyền thay vì giả định dữ liệu rỗng.

## 6. Component dùng chung

### Form

- Label rõ ràng.
- Hiển thị required.
- Validation tại client để phản hồi nhanh.
- Backend error vẫn được map lại.
- Không mất dữ liệu khi validation thất bại.

### Table

- Server-side pagination.
- Loading state.
- Empty state.
- Error state.
- Filter được bookmark/share nếu phù hợp.
- Không render toàn bộ danh sách lớn.

### Status badge

Mỗi trạng thái có:

- Mã trạng thái.
- Nhãn tiếng Việt.
- Màu không chỉ dựa vào màu để truyền tải ý nghĩa.
- Tooltip hoặc mô tả khi cần.

### Confirmation dialog

Dùng trước các thao tác:

- Duyệt.
- Từ chối.
- Hủy.
- Xóa/vô hiệu hóa.
- Gửi khảo sát.

Dialog phải hiển thị tác động và yêu cầu lý do nếu backend bắt buộc.

## 7. Màn hình chính

### 7.1. Đăng nhập

- Username/email.
- Password.
- Hiển thị/ẩn password.
- Remember device chỉ khi có policy.
- Link quên mật khẩu.
- Loading và lỗi.

### 7.2. Dashboard cá nhân

- Thông tin hoàn thiện hồ sơ.
- Đề xuất đang xử lý.
- Khảo sát cần trả lời.
- Thông báo mới.
- Lối tắt đến hồ sơ và phúc lợi.

### 7.3. Hồ sơ cá nhân

- Chia nhóm thông tin.
- Trường chỉ đọc và trường được yêu cầu thay đổi.
- Hiển thị lịch sử yêu cầu cập nhật.
- Không hiển thị thông tin không thuộc scope.

### 7.4. Danh sách thành viên

- Search, filter đơn vị/trạng thái.
- Pagination.
- Link tới chi tiết nếu có quyền.
- Không render các trường nhạy cảm trong bảng tổng quan.

### 7.5. Chính sách phúc lợi

- Danh mục.
- Điều kiện.
- Định mức hiển thị theo policy.
- Tài liệu cần nộp.
- Trạng thái hiệu lực.

### 7.6. Tạo đề xuất

Các bước nên tách rõ:

1. Chọn loại phúc lợi.
2. Xem điều kiện.
3. Chọn người thụ hưởng.
4. Nhập nội dung.
5. Đính kèm.
6. Kiểm tra và gửi.

Có thể lưu nháp. Khi gửi, hiển thị bản tóm tắt và xác nhận.

### 7.7. Chi tiết đề xuất

- Thông tin đề xuất.
- Trạng thái hiện tại.
- Timeline xử lý.
- Minh chứng.
- Comment.
- Action theo quyền.
- Không hiển thị actor nhạy cảm nếu policy không cho phép.

### 7.8. Hàng đợi phê duyệt

- Filter theo trạng thái, loại, đơn vị, thời gian.
- Chỉ trả record người dùng có thể duyệt.
- Action approve/reject/return.
- Modal yêu cầu comment phù hợp.

### 7.9. Tạo khảo sát

- Metadata.
- Câu hỏi kéo thả hoặc sắp xếp.
- Required.
- Loại câu hỏi.
- Audience.
- Chế độ định danh/ẩn danh.
- Thời gian mở/đóng.
- Preview trước khi publish.

### 7.10. Trả lời khảo sát

- Hiển thị tiến độ.
- Lưu nháp nếu policy cho phép.
- Không hiển thị dữ liệu danh tính trong flow ẩn danh.
- Cảnh báo không nhập thông tin tự nhận diện nếu khảo sát ẩn danh.

### 7.11. Dashboard

- Card chỉ số.
- Biểu đồ.
- Filter phạm vi/thời gian.
- Timestamp dữ liệu cập nhật.
- Export theo quyền.
- Hiển thị empty state nếu chưa đủ dữ liệu.

## 8. Responsive

- Mobile-first.
- Bảng rộng có thể chuyển thành card hoặc horizontal scroll.
- Form nhiều cột chuyển thành một cột ở màn hình nhỏ.
- Action nguy hiểm luôn dễ nhận biết nhưng không chiếm vị trí nhầm với submit.
- Không đặt thông tin nhạy cảm ở tooltip chỉ hiển thị trên hover vì mobile không có hover.

## 9. Trạng thái giao diện

Mọi trang gọi API cần xử lý:

```text
idle
loading
success
empty
validation-error
forbidden
not-found
server-error
retryable-error
```

Không dùng cùng một thông báo cho empty và error.

## 10. Data fetching và cache

- Dùng client API tập trung.
- Cache theo query key ổn định.
- Invalidate cache sau mutation thành công.
- Không cache dữ liệu nhạy cảm lâu hơn policy.
- Không gọi API lặp do render.
- Hủy request khi component unmount nếu cần.

## 11. Upload file

- Kiểm tra phần mở rộng, MIME và dung lượng ở client để UX.
- Backend/File Service vẫn kiểm tra lại.
- Hiển thị tiến trình upload.
- Cho phép retry hợp lý.
- Không hiển thị link object storage trực tiếp.

## 12. Accessibility

- Label liên kết input.
- Keyboard navigation.
- Focus rõ ràng.
- Contrast đạt mức phù hợp.
- Không truyền trạng thái chỉ bằng màu.
- Modal có focus trap và đóng đúng cách.
- Error được liên kết với field.

## 13. Quy tắc không đặt logic ở frontend

Không thực hiện các quyết định sau chỉ ở frontend:

- Người dùng có đủ điều kiện nhận phúc lợi.
- Ai là người phê duyệt.
- Một đề xuất có được chuyển trạng thái không.
- Một người có thuộc đơn vị hay không.
- Token ẩn danh còn hợp lệ hay không.
- Số tiền cuối cùng được duyệt.

Frontend chỉ hiển thị kết quả backend và hỗ trợ nhập liệu.
