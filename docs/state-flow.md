# Luồng trạng thái

Mã `NV`, `KT`, `CH` tham chiếu `decisions.md`.

## 1. Trạng thái cập nhật của CV

Cột `cvs.update_status` có ba giá trị: `UPDATED` (Đã cập nhật), `NOT_UPDATED` (Chưa cập nhật), `REQUEST_CANCELLED` (Hủy yêu cầu).

```mermaid
stateDiagram-v2
    [*] --> UPDATED: HR tạo CV
    [*] --> NOT_UPDATED: Batch tạo CV rỗng, hoặc nhân viên tự tạo nháp đầu tiên
    UPDATED --> NOT_UPDATED: Có yêu cầu mới
    REQUEST_CANCELLED --> NOT_UPDATED: Có yêu cầu mới
    NOT_UPDATED --> UPDATED: Có bản chính thức mới, không còn yêu cầu mở
    NOT_UPDATED --> REQUEST_CANCELLED: Hủy yêu cầu mở cuối cùng
    REQUEST_CANCELLED --> UPDATED: Có bản chính thức mới
```

Service tính lại trạng thái sau mỗi sự kiện, theo thứ tự:

1. Còn ít nhất một dòng `update_request_targets` ở `PENDING` thì đặt `NOT_UPDATED`.
2. Sự kiện là có bản chính thức mới thì đặt `UPDATED`.
3. Sự kiện là hủy yêu cầu và có yêu cầu vừa bị hủy thì đặt `REQUEST_CANCELLED`.

Các yêu cầu được đóng trước khi tính lại. Bản tiếng Việt mới do nhân viên nộp sẽ đóng các yêu cầu có `created_date` không muộn hơn `submitted_at`. HR sửa trực tiếp bản tiếng Việt thì đóng mọi yêu cầu đang mở. Bản tiếng Anh hoặc tiếng Nhật không đóng yêu cầu nào (NV09).

## 2. Trạng thái phiên bản

```mermaid
stateDiagram-v2
    [*] --> DRAFT: Nhân viên tạo nháp
    [*] --> APPROVED: HR tạo hoặc sửa trực tiếp
    DRAFT --> DRAFT: Lưu nháp
    DRAFT --> PENDING_APPROVAL: Nộp duyệt
    PENDING_APPROVAL --> PENDING_APPROVAL: Duyệt, còn cấp sau
    PENDING_APPROVAL --> DRAFT: Reject ở bất kỳ cấp nào
    PENDING_APPROVAL --> APPROVED: Duyệt cấp cuối
    DRAFT --> [*]: Nhân viên bỏ nháp
```

- Bản nháp chép từ bản chính thức và giữ nguyên `section_key` của từng mục. Chưa có bản chính thức thì nháp bắt đầu rỗng.
- Bản `PENDING_APPROVAL` và `APPROVED` không sửa được.
- Khi duyệt cấp cuối, một transaction thực hiện: tăng `last_version_no`, gán `version_no`, chuyển `current_version_id`, xóa `open_version_id`, đóng yêu cầu, tính lại trạng thái CV.
- Bản chính thức cũ vẫn ở `APPROVED` và nằm trong lịch sử. Bản đang dùng là bản mà `current_version_id` trỏ tới.

## 3. Bước duyệt

```mermaid
stateDiagram-v2
    [*] --> PENDING: Nộp duyệt, bước đầu tiên
    [*] --> WAITING: Nộp duyệt, các bước sau
    WAITING --> PENDING: Bước trước được duyệt
    PENDING --> APPROVED: Approve
    PENDING --> REJECTED: Reject kèm lý do
    WAITING --> CANCELLED: Bước trước bị reject
```

Người duyệt được xác định khi bước chuyển sang `PENDING`:

```mermaid
flowchart TD
    A[Bước chuyển sang PENDING] --> B{approver_type}
    B -->|DEPARTMENT_LEAD| C{Phòng ban có lead đang hoạt động, khác người nộp?}
    C -->|Có| D[Giao đích danh cho lead]
    C -->|Không| F{Có HR đang hoạt động, khác người nộp?}
    B -->|ROLE_GROUP| E{Nhóm có người đang hoạt động, khác người nộp?}
    E -->|Có| G[Giao cho nhóm]
    E -->|Không| F
    F -->|Có| H[Giao cho nhóm HR]
    F -->|Không| I{Có ADMIN đang hoạt động, khác người nộp?}
    I -->|Có| J[Giao cho nhóm ADMIN]
    I -->|Không| K[Báo lỗi, hoàn tác thao tác]
```

- Việc giao cho nhóm thì người nào trong nhóm duyệt trước sẽ hoàn tất bước đó. Người nộp không thấy việc này trong danh sách của mình.
- Khi phòng ban đổi lead, hoặc người được giao bị khóa hay rời nhóm quyền, các bước `PENDING` liên quan được giao lại theo sơ đồ trên.
- Nộp lại sau khi bị reject thì tăng `submission_no` và tạo bộ bước mới từ cấp đầu, theo cấu hình tại lúc nộp lại.

## 4. Yêu cầu cập nhật

```mermaid
stateDiagram-v2
    [*] --> PENDING: HR tạo batch
    PENDING --> COMPLETED: Có bản tiếng Việt chính thức mới
    PENDING --> CANCELLED: HR hủy từng người hoặc cả batch
```

Sơ đồ trên là trạng thái từng nhân viên trong batch. Trạng thái của batch suy ra như sau:

- `OPEN` khi còn ít nhất một nhân viên ở `PENDING`.
- `COMPLETED` khi không còn ai ở `PENDING` và có ít nhất một người `COMPLETED`.
- `CANCELLED` khi tất cả đều `CANCELLED`.

Quá hạn là điều kiện tính tại lúc truy vấn: còn `PENDING` và ngày hiện tại lớn hơn `deadline`.

## 5. Tạo batch và gửi thông báo

```mermaid
sequenceDiagram
    actor HR
    participant API as UpdateRequestService
    participant DB as MariaDB
    participant L as Listener (thread pool riêng)
    participant M as SMTP
    HR->>API: POST /update-requests
    API->>DB: Lưu batch, đối tượng, CV rỗng, trạng thái CV
    API-->>HR: 201, chưa chờ gửi mail
    Note over API,L: Event phát sau khi commit
    L->>DB: Lưu notification, email_status PENDING
    L->>M: Gửi email từng người
    L->>DB: Ghi SENT hoặc FAILED
```

Listener dùng `@TransactionalEventListener(AFTER_COMMIT)` kèm `@Async`. Transaction tạo batch bị rollback thì không có email nào được gửi.

## 6. Nhắc deadline

Job chạy theo cron cấu hình, chọn các đối tượng thỏa mọi điều kiện:

- Trạng thái `PENDING` và `deadline` không quá N ngày tính từ hôm nay. Điều kiện này gồm cả yêu cầu đã quá hạn (NV10).
- `last_reminded_on` khác ngày hôm nay.
- Không có bản tiếng Việt `PENDING_APPROVAL` nộp sau khi yêu cầu được tạo (CH04).
- Tài khoản nhân viên đang hoạt động.

## 7. Đồng bộ mục giữa các ngôn ngữ

Các ngôn ngữ dùng chung `section_key`. API so sánh tập khóa trong bản chính thức của các ngôn ngữ và trả về các mục lệch, không lưu cờ riêng trong DB. Mục có ở một ngôn ngữ mà thiếu ở ngôn ngữ khác sẽ hiện ở trạng thái cần dịch.

Tiếng Việt xóa một mục mà tiếng Anh còn giữ thì bản tiếng Anh hiện mục đó là cần xử lý. Hệ thống không tự xóa, vì mỗi ngôn ngữ có lượt duyệt riêng.
