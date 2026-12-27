# Các quyết định của dự án

Khi file này khác với `PROMPT_CV_Management.md`, áp dụng theo file này. Mã `NV` là nghiệp vụ, `KT` là kỹ thuật, `CH` là nghiệp vụ chốt thêm khi duyệt B00.

## 1. Tài liệu và công cụ

- Thư mục gốc của repo là `HRtool`, không tạo thư mục con `cv-management/`.
- Project tham khảo cho frontend là `E:\Work\vss-angular`, chỉ đọc.
- Frontend chia thư mục theo VSS-Angular: `core`, `layouts`, `modules/<feature>/{api,models,pages,services,components}`, `shared`.
- Component UI dùng ng-zorro-antd. Các thư viện còn lại dùng bản Angular CLI 21 cài mặc định, không chép phiên bản từ VSS-Angular.

## 2. Nghiệp vụ đã chốt ngày 27/12/2026

| Mã | Vấn đề | Quyết định |
|---|---|---|
| NV01 | Ai được sửa trực tiếp bản chính thức | Chỉ HR. Nhân viên luôn đi qua bản nháp và duyệt, kể cả khi tự sửa lúc không có yêu cầu |
| NV02 | Nhân viên trong batch chưa có CV | Tạo CV rỗng, trạng thái "Chưa cập nhật", chưa có bản chính thức |
| NV03 | Nhiều yêu cầu cùng lúc cho một nhân viên | Được phép. Một bản được duyệt sẽ đóng mọi yêu cầu tạo trước lúc nộp bản đó |
| NV04 | Hủy yêu cầu | Hủy được cả batch hoặc từng người. CV chỉ chuyển "Hủy yêu cầu" khi không còn yêu cầu nào đang mở |
| NV05 | Yêu cầu bị hủy khi có bản nháp hoặc bản chờ duyệt | Giữ nguyên bản đó, vẫn nộp và duyệt được |
| NV06 | Reject | Phiên bản về `DRAFT`. Kết quả `REJECTED` lưu ở lịch sử duyệt. Nộp lại thì duyệt từ cấp đầu |
| NV07 | Người duyệt cấp Tech Lead | Người phụ trách phòng ban của nhân viên (`departments.lead_user_id`). Dự án chỉ dùng để chọn đối tượng khi HR gửi batch. Không có vai trò Trưởng phòng |
| NV08 | Không có người duyệt hợp lệ | Không ai tự duyệt CV của mình. Phòng ban chưa có lead, hoặc lead là người nộp, thì chuyển cho HR khác. Không còn HR nào thì chuyển cho ADMIN |
| NV09 | Phiên bản theo ngôn ngữ | Mỗi ngôn ngữ có số phiên bản và lượt duyệt riêng. Yêu cầu cập nhật gắn với bản tiếng Việt |
| NV10 | Quá deadline | Vẫn nộp được, đánh dấu quá hạn, nhắc hằng ngày đến khi xong |

NV07 thay thế hai chỗ trong prompt:

- Mục 2.4: TECH_LEAD chỉ xem và duyệt CV của nhân viên thuộc phòng ban mình phụ trách. Phần "hoặc dự án" không còn áp dụng.
- Mục 5: `projects` không có cột người phụ trách.

## 3. Kỹ thuật đã duyệt cùng ERD

| Mã | Quyết định | Lý do |
|---|---|---|
| KT01 | Thêm bảng `cv_translations` giữa `cvs` và `cv_versions`. Con trỏ bản chính thức nằm ở bảng này, không ở `cvs` | NV09 yêu cầu mỗi ngôn ngữ có bản chính thức và số phiên bản riêng |
| KT02 | `cv_translations` có `open_version_id` và `row_version` (`@Version`) | Mỗi ngôn ngữ chỉ có một bản đang mở. Hai request tạo nháp đồng thời thì một request thất bại |
| KT03 | Bảng `approval_tasks` thay cho `approval_actions` | Khi nộp, các bước duyệt được sao chép vào đây. ADMIN sửa cấu hình thì bản đang duyệt không bị ảnh hưởng. Bảng này cũng là lịch sử duyệt |
| KT04 | `cv_versions.status` chỉ có `DRAFT`, `PENDING_APPROVAL`, `APPROVED` | Theo NV06. API trả thêm `lastDecision` để giao diện hiện badge đỏ "Bị từ chối" |
| KT05 | `version_no` chỉ được cấp khi bản được duyệt, trước đó là null | Bỏ một bản nháp không tạo khoảng trống trong dãy 1, 2, 3 |
| KT06 | Bảng `stored_files` giữ metadata MinIO. `cv_attachments` gắn file với phiên bản | Tạo nháp chỉ chép dòng liên kết, không chép file. Chỉ xóa object khi không còn phiên bản nào dùng |
| KT07 | Thêm bảng `refresh_tokens`, chỉ lưu hash của token | Đăng xuất phải thu hồi được token |
| KT08 | Mã phòng ban, mã nhân viên, username là duy nhất kể cả với bản ghi đã xóa mềm. Tạo lại CV cho nhân viên có CV đã xóa mềm thì khôi phục bản ghi cũ và tăng tiếp số phiên bản | Unique index hoạt động bình thường, không mất lịch sử |
| KT09 | Lỗi nghiệp vụ và lỗi validate trả 400 kèm mã lỗi, không dùng 409. Không tìm thấy bản ghi trả 404, sai quyền trả 403, chưa đăng nhập hoặc token hết hạn trả 401 | Danh sách status trong sheet Convention không có 409 |
| KT10 | API tìm kiếm dùng `POST /<resource>/search` | Quy định 19 của sheet Convention: bộ lọc nhiều giá trị dễ vượt độ dài URL |
| KT11 | `created_by`, `updated_by` lưu id user, không khai báo khóa ngoại. Job hệ thống để null | Tránh khóa ngoại vòng ở bảng `users` |
| KT12 | Hai bảng nối `role_group_functions`, `user_role_groups` không có cột của `BaseEntity` | Đây là `@ManyToMany`, không có entity riêng |
| KT13 | Deadline kiểu `DATE`, hết hạn vào cuối ngày theo giờ `Asia/Ho_Chi_Minh` | Đề bài diễn đạt deadline theo ngày |
| KT14 | Khi gán lead cho phòng ban, user phải đang hoạt động và thuộc nhóm quyền TECH_LEAD | Lead không có quyền `CV_APPROVE` thì bước duyệt bị kẹt |

## 4. Nghiệp vụ chốt thêm khi duyệt B00

| Mã | Vấn đề | Quyết định |
|---|---|---|
| CH01 | HR sửa trực tiếp khi nhân viên đang có bản nháp hoặc bản chờ duyệt | Chặn, báo HR biết đang có bản mở. Nếu cho sửa, bản nháp được duyệt sau đó sẽ ghi đè phần HR vừa sửa |
| CH02 | HR sửa trực tiếp CV của chính mình | Không được, phải qua nháp và duyệt |
| CH03 | HR đã duyệt thay cấp Tech Lead duyệt tiếp cấp HR | Được |
| CH04 | Nhắc deadline khi nhân viên đã nộp và đang chờ duyệt | Không nhắc, trừ yêu cầu tạo sau lúc nộp |
| CH05 | ADMIN xem CV | Chỉ xem CV của mình và CV được chuyển đến theo NV08 |
| CH06 | Xóa mềm CV khi còn yêu cầu đang mở hoặc bản chờ duyệt | Chặn, HR phải hủy yêu cầu hoặc xử lý bản chờ duyệt trước |
| CH07 | Đổi ảnh đại diện | Áp dụng ngay, không cần duyệt. File đính kèm đi theo phiên bản và phải duyệt |

## 5. Phạm vi theo task

- Schema hỗ trợ đa ngôn ngữ ngay từ đầu. Từ B08 đến B14 chỉ triển khai và test với `lang=vi`. Tiếng Anh và tiếng Nhật làm ở B16.
- API nhóm quyền (`/role-groups`, `/functions`) làm trong B07.
