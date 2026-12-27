# Danh sách API

Tiền tố chung là `/api/v1`. Mã `NV`, `KT`, `CH` tham chiếu `decisions.md`.

## 1. Quy ước

- Response có dạng `{ "code": "success", "message": "Success", "data": ... }`.
- API tạo mới trả 201, các API thành công khác trả 200. Lỗi validate và lỗi nghiệp vụ trả 400 kèm mã lỗi. Không tìm thấy bản ghi trả 404, sai quyền trả 403, chưa đăng nhập hoặc token hết hạn trả 401 (KT09).
- API danh sách nhận `page` (từ 0), `size`, `sort`. Phần `data` gồm `content`, `page`, `size`, `totalElements`, `totalPages`.
- Trường enum trong response có dạng `{ "code": "UPDATED", "description": "Đã cập nhật" }`.
- `Accept-Language` chọn ngôn ngữ của message, nhận `vi` hoặc `en`. Ngôn ngữ CV truyền riêng qua tham số `lang` (`vi`, `en`, `ja`). Từ B08 đến B14 chỉ hỗ trợ `lang=vi`.
- Cột "Quyền" ghi mã chức năng kiểm tra bằng `@PreAuthorize`. "Đăng nhập" nghĩa là chỉ cần token hợp lệ.

## 2. Mã chức năng theo vai trò

Mọi tài khoản đều thuộc nhóm EMPLOYEE và có thể thuộc thêm nhóm khác.

| Mã chức năng | ADMIN | HR | TECH_LEAD | EMPLOYEE |
|---|---|---|---|---|
| `CV_VIEW` | x | x | x | x |
| `CV_DRAFT_EDIT` | | | | x |
| `CV_CREATE`, `CV_UPDATE`, `CV_DELETE`, `CV_EXPORT` | | x | | |
| `CV_REQUEST_VIEW`, `CV_REQUEST_CREATE`, `CV_REQUEST_CANCEL` | | x | | |
| `CV_APPROVE` | x | x | x | |
| `DASHBOARD_VIEW` | x | x | | |
| `USER_VIEW`, `DEPARTMENT_VIEW`, `PROJECT_VIEW` | x | x | | |
| `USER_MANAGE`, `DEPARTMENT_MANAGE`, `PROJECT_MANAGE` | x | | | |
| `ROLE_GROUP_MANAGE`, `APPROVAL_FLOW_MANAGE` | x | | | |

Phạm vi dữ liệu của `CV_VIEW`, kiểm tra ở tầng Service và Specification:

| Vai trò | CV được xem |
|---|---|
| EMPLOYEE | CV của mình |
| TECH_LEAD | CV của mình và của nhân viên thuộc phòng ban mình phụ trách |
| HR | Toàn bộ |
| ADMIN | CV của mình và CV đang chờ mình duyệt theo NV08 (CH05) |

Truy cập CV ngoài phạm vi trả 403. Nội dung bản nháp `DRAFT` chỉ chủ CV đọc được. Người duyệt đọc được khi bản đã nộp.

## 3. Xác thực và tài khoản (B06)

| Method | Đường dẫn | Mô tả | Quyền |
|---|---|---|---|
| POST | `/auth/login` | Đăng nhập, trả access token và refresh token | Công khai |
| POST | `/auth/refresh` | Đổi refresh token lấy cặp token mới | Công khai |
| POST | `/auth/logout` | Thu hồi refresh token | Đăng nhập |
| GET | `/me` | Thông tin cá nhân, nhóm quyền, mã chức năng | Đăng nhập |
| PUT | `/me/password` | Đổi mật khẩu | Đăng nhập |
| PUT | `/me/avatar` | Đổi ảnh đại diện, multipart (B09) | Đăng nhập |

## 4. Danh mục và nhân viên (B07)

Phòng ban và dự án có cùng bộ API.

| Method | Đường dẫn | Mô tả | Quyền |
|---|---|---|---|
| POST | `/departments/search`, `/projects/search` | Tìm kiếm, phân trang | `*_VIEW` |
| GET | `/departments/{id}`, `/projects/{id}` | Chi tiết | `*_VIEW` |
| POST | `/departments`, `/projects` | Tạo | `*_MANAGE` |
| PUT | `/departments/{id}`, `/projects/{id}` | Sửa, gồm gán lead phòng ban | `*_MANAGE` |
| DELETE | `/departments/{id}`, `/projects/{id}` | Xóa mềm. Phòng ban còn nhân viên thì chặn | `*_MANAGE` |
| POST | `/projects/{id}/members/search` | Danh sách thành viên | `PROJECT_VIEW` |
| POST | `/projects/{id}/members` | Thêm danh sách thành viên | `PROJECT_MANAGE` |
| DELETE | `/projects/{id}/members/{userId}` | Gỡ thành viên | `PROJECT_MANAGE` |
| GET | `/positions` | Danh sách chức danh, phân trang | Đăng nhập |
| POST | `/users/search` | Tìm nhân viên | `USER_VIEW` |
| GET | `/users/{id}` | Chi tiết nhân viên | `USER_VIEW` |
| POST | `/users` | Tạo nhân viên và tài khoản | `USER_MANAGE` |
| PUT | `/users/{id}` | Sửa thông tin, trạng thái, nhóm quyền | `USER_MANAGE` |
| DELETE | `/users/{id}` | Xóa mềm | `USER_MANAGE` |
| POST | `/users/import` | Import Excel, trả danh sách dòng lỗi (B17) | `USER_MANAGE` |
| GET | `/users/import/template` | Tải file mẫu (B17) | `USER_MANAGE` |

## 5. Nhóm quyền (B07)

Phần này không có trong mô tả B07 của prompt, đã chốt làm trong B07 (mục 5 của `decisions.md`).

| Method | Đường dẫn | Mô tả | Quyền |
|---|---|---|---|
| GET | `/role-groups` | Danh sách nhóm, phân trang | `ROLE_GROUP_MANAGE` |
| GET | `/role-groups/{id}` | Chi tiết kèm mã chức năng | `ROLE_GROUP_MANAGE` |
| POST | `/role-groups` | Tạo nhóm | `ROLE_GROUP_MANAGE` |
| PUT | `/role-groups/{id}` | Sửa nhóm và chức năng được gán | `ROLE_GROUP_MANAGE` |
| DELETE | `/role-groups/{id}` | Xóa mềm. Chặn với 4 nhóm mặc định | `ROLE_GROUP_MANAGE` |
| GET | `/functions` | Danh sách mã chức năng, phân trang | `ROLE_GROUP_MANAGE` |

## 6. CV (B08, B09, B17)

| Method | Đường dẫn | Mô tả | Quyền |
|---|---|---|---|
| POST | `/cvs/search` | Tìm theo từ khóa, phòng ban, dự án, chức danh, kỹ năng, trạng thái | `CV_VIEW` |
| GET | `/cvs/{id}?lang=vi` | Bản chính thức theo ngôn ngữ | `CV_VIEW` |
| GET | `/cvs/me?lang=vi` | CV của tôi, kèm thông tin bản đang mở | `CV_VIEW` |
| POST | `/cvs` | HR tạo CV, thành bản chính thức | `CV_CREATE` |
| PUT | `/cvs/{id}?lang=vi` | HR sửa trực tiếp, tạo phiên bản chính thức mới. Chặn theo CH01, CH02 | `CV_UPDATE` |
| DELETE | `/cvs/{id}` | Xóa mềm. Chặn theo CH06 | `CV_DELETE` |
| POST | `/cvs/{id}/attachments?lang=vi` | HR thêm, xóa file bằng hai list `addFiles`, `removeKeys`. Tạo phiên bản mới | `CV_UPDATE` |
| GET | `/cvs/{id}/versions/{versionId}/attachments/{key}` | Tải file đính kèm | `CV_VIEW` |
| POST | `/cvs/export` | Xuất Excel theo bộ lọc | `CV_EXPORT` |

## 7. Bản nháp (B11)

Các API này chỉ thao tác trên CV của người đang đăng nhập.

| Method | Đường dẫn | Mô tả | Quyền |
|---|---|---|---|
| POST | `/cvs/me/draft?lang=vi` | Tạo nháp từ bản chính thức | `CV_DRAFT_EDIT` |
| GET | `/cvs/me/draft?lang=vi` | Đọc nháp, kèm lần reject gần nhất và comment | `CV_DRAFT_EDIT` |
| PUT | `/cvs/me/draft?lang=vi` | Lưu toàn bộ nội dung nháp | `CV_DRAFT_EDIT` |
| POST | `/cvs/me/draft/attachments?lang=vi` | Thêm, xóa file bằng `addFiles`, `removeKeys` | `CV_DRAFT_EDIT` |
| POST | `/cvs/me/draft/submit?lang=vi` | Nộp duyệt | `CV_DRAFT_EDIT` |
| DELETE | `/cvs/me/draft?lang=vi` | Bỏ nháp, chỉ khi đang `DRAFT` | `CV_DRAFT_EDIT` |

## 8. Phiên bản và đa ngôn ngữ (B15, B16)

| Method | Đường dẫn | Mô tả | Quyền |
|---|---|---|---|
| GET | `/cvs/{id}/versions?lang=vi` | Lịch sử phiên bản, phân trang | `CV_VIEW` |
| GET | `/cvs/{id}/versions/{versionId}` | Nội dung một phiên bản | `CV_VIEW` |
| GET | `/cvs/{id}/versions/diff?from=1&to=2&lang=vi` | So sánh hai phiên bản theo từng mục | `CV_VIEW` |
| GET | `/cvs/{id}/translations` | Các ngôn ngữ đã có và mục cần dịch | `CV_VIEW` |

Bản tiếng Anh hoặc tiếng Nhật được tạo khi gọi API tạo nháp hoặc API sửa trực tiếp với `lang` tương ứng.

## 9. Yêu cầu cập nhật (B10)

| Method | Đường dẫn | Mô tả | Quyền |
|---|---|---|---|
| POST | `/update-requests/preview` | Xem trước danh sách nhân viên theo phạm vi | `CV_REQUEST_CREATE` |
| POST | `/update-requests` | Tạo batch | `CV_REQUEST_CREATE` |
| POST | `/update-requests/search` | Danh sách batch kèm tiến độ | `CV_REQUEST_VIEW` |
| GET | `/update-requests/{id}` | Chi tiết batch | `CV_REQUEST_VIEW` |
| POST | `/update-requests/{id}/targets/search` | Nhân viên trong batch và trạng thái | `CV_REQUEST_VIEW` |
| POST | `/update-requests/{id}/cancel` | Hủy cả batch | `CV_REQUEST_CANCEL` |
| POST | `/update-requests/{id}/targets/{targetId}/cancel` | Hủy cho một nhân viên | `CV_REQUEST_CANCEL` |
| POST | `/update-requests/me/search` | Hộp yêu cầu của tôi | Đăng nhập |

## 10. Kiểm duyệt (B12)

| Method | Đường dẫn | Mô tả | Quyền |
|---|---|---|---|
| POST | `/approval-tasks/search` | Danh sách chờ tôi duyệt | `CV_APPROVE` |
| GET | `/approval-tasks/{id}` | Bản nộp, bản chính thức và diff | `CV_APPROVE` |
| POST | `/approval-tasks/{id}/approve` | Duyệt | `CV_APPROVE` |
| POST | `/approval-tasks/{id}/reject` | Từ chối, gồm `reason` bắt buộc và list `comments` theo mục | `CV_APPROVE` |
| GET | `/cvs/{id}/versions/{versionId}/approvals` | Lịch sử duyệt của phiên bản | `CV_VIEW` |
| GET | `/approval-flows` | Danh sách luồng duyệt, phân trang | `APPROVAL_FLOW_MANAGE` |
| GET | `/approval-flows/{id}` | Chi tiết luồng và các bước | `APPROVAL_FLOW_MANAGE` |
| POST | `/approval-flows` | Tạo luồng | `APPROVAL_FLOW_MANAGE` |
| PUT | `/approval-flows/{id}` | Sửa luồng và các bước | `APPROVAL_FLOW_MANAGE` |
| POST | `/approval-flows/{id}/activate` | Bật luồng, luồng đang bật sẽ tắt | `APPROVAL_FLOW_MANAGE` |

Comment được gửi trong request reject. Trước đó giao diện giữ comment ở phía client.

## 11. Thông báo và dashboard (B13, B17)

| Method | Đường dẫn | Mô tả | Quyền |
|---|---|---|---|
| GET | `/notifications` | Thông báo của tôi, phân trang, lọc `unread` | Đăng nhập |
| GET | `/notifications/unread-count` | Số chưa đọc | Đăng nhập |
| PUT | `/notifications/{id}/read` | Đánh dấu đã đọc | Đăng nhập |
| PUT | `/notifications/read-all` | Đánh dấu đọc tất cả | Đăng nhập |
| GET | `/dashboard/summary` | Số CV theo trạng thái và phòng ban, tỷ lệ hoàn thành, số yêu cầu quá hạn | `DASHBOARD_VIEW` |
