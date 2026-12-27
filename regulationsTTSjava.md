## Sheet name: Nội dung cơ bản
Yêu cầu
"-  Là sinh viên năm cuối, có thể tham gia thực tập tối thiểu 6 buổi/tuần"
-  Có kiến thức cơ bản về lập trình.
-  Mục đích hệ thống lại kiến thức cho TTS

Nội dung chính,Chi tiết,Tự thực hành
Kiến thức chung
Tuần 1,"- Khái niệm mạng, internet, website, http, dns, domain
- Cách thức hoạt động của website, browser
- Vài trò của HTML, CSS, JavaScript đối với 1 website
- Lịch sử lĩnh vực web development, sự phát triển của kiến trúc web
- Mô hình OSI
- Các loại kiến trúc: monolithic, client-server, microservice,... Ưu nhược điểm của từng kiến trúc
- Restful API
- Tổng quan về nguy cơ bảo mật và các lỗi bảo mật thường gặp của website
- Các kỹ thuật tránh lỗi bảo mật (input validation, encryption, and access control)","Tham khảo 
- https://mona.media/domain-la-gi/
- https://viettelidc.com.vn/tin-tuc/dns-la-gi-nguyen-tac-va-cach-cau-hinh-dns
- https://techworks.vn/blog/html-css-javascript
- https://viblo.asia/p/osi-model-in-computer-network-mo-hinh-osi-trong-mang-may-tinh-Ny0VG7XEVPA
- https://viblo.asia/p/cac-kieu-tan-cong-mang-pho-bien-hien-nay-Do754z2QZM6"
1. Java core
Tuần 1,"Nhập môn Java 
   - JDK, JRE, JVM 
   - Biến 
   - Kiểu dữ liệu 
   - Toán tử 
   - Các loại từ khoá cần ghi nhớ trong Java 
Các câu lệnh điều khiển 
   - If else  
   - Switch 
   - Vòng Lặp for 
   - Vòng Lặp while 
   - Vòng Lặp do while 
   - Ngắt quãng break
   - Tiếp tục continue 
   - Chú thích trong java 
Nâng cao 
   - File và I/O trong java 
   - String trong java 
   - Cấu trúc dữ liệu trong Java 
   - Java collections 
   - Collections API 
   - Stream API  
   - Asynchronous 
   - Multi threading 
   - Generic 
   - Date & time 
   - Regular Expresssion 
   - Exception 
   - try-catch - throw - finally - try with resource 
Lập trình hướng đối tượng 
   - Class 
   - Constructor 
   - Tính chất hướng đối tượng: kế thừa, đa hình, trừu tượng, bao đóng 
   - Overloading, Overiding 
   - Từ khóa static, this, super, final 
   - Access modifier 
   - abstract và interface 
   - toán tử instanceof 
   - Static vs Dynamic binding - Inner, Nested and Anonymous Class 
Java 8 
   - Java 8 Features 
   - Lambda Expressions  
   - Method References 
   - Functional Interfaces 
   - Stream APIStream Filter 
   - Base64 Encode Decode 
   - Default Methods 
   - forEach() method 
   - Collectors class 
   - StringJoiner class 
   - Optional class 
   - JavaScript Nashorn 
   - Parallel Array Sort 
   - Type Inference 
   - Parameter Reflection 
   - Type Annotations",Làm bài tập trên Hackerank: https://www.hackerrank.com/domains/java
2. SQL
Tuần 1,"SQL cơ bản

SQL là gì?
SQL - RDBMS là gì?
SQL - Các hệ quản trị CSDL
SQL - Cú pháp
SQL - Kiểu dữ liệu
SQL - Toán tử
SQL - Biểu thức
SQL - Create Database
SQL - Drop Database
SQL - Select Database
SQL - Create Table
SQL - Drop Table
SQL - Câu lệnh Insert
SQL - Câu lệnh Select
SQL - Mệnh đề Where
SQL - Toán tử AND & OR
SQL - Câu lệnh Update
SQL - Câu lệnh Delete
SQL - Mệnh đề Like
SQL - Mệnh đề Top
SQL - Mệnh đề Order By
SQL - Mệnh đề Group By
SQL - Từ khóa Distinct",Tự thực hành trên https://www.sql-practice.com/
Tuần 1,"SQL nâng cao

SQL - Các ràng buộc
SQL - Mệnh đề JOIN
SQL - INNER JOIN
SQL - RIGHT JOIN
SQL - LEFT JOIN
SQL - FULL JOIN
SQL - SELF JOIN
SQL - Mệnh đề UNION
SQL - Giá trị NULL
SQL - Sử dụng Alias
SQL - Sử dụng Index
SQL - Lệnh Alter
SQL - Lệnh Truncate Table
SQL - Sử dụng View
SQL - Mệnh đề Having
SQL - Transaction
SQL - Ký tự đại diện
SQL - Các hàm xử lý Date
SQL - Bảng tạm thời
SQL - Clone Table
SQL - Sub Querie
SQL - Sequence
SQL - Xử lý Duplicate",Tự thực hành trên https://www.hackerrank.com/domains/sql
3. IDE và Các công cụ hỗ trợ
Tuần 2,"- Thiết kế DB: dbdiagram
- Tool DB: Dbeaver/HeidiSql/Datagrid
- IDE: IntelliJ
- Swagger (api document)
- Postman (test api)
- Lombok - viết code Java ngắn hơn
- GIT ","Cài đặt môi trường, làm quen công cụ hỗ trợ:
- Truy cập dbdiagram.io, thiết kế cơ sở dữ liệu cho project tuần 4 (Y/c có kiến thức về database)
- Tải và cài đặt Database: Mysql/MariaDB Server 10.x, DB tool:  DataGrid/Mysql Workbench/Dbeaver/HeidiSql, 
Tạo Schema, table test, chạy câu lệnh SQL trên tool DB
- Tải và cài đặt IntelliJ, Postman, Git
      Thực hành sử dụng post man:  https://www.tutorialspoint.com/postman/postman_introduction.htm
      Cần sử dụng git thành thạo, tham khảo
             https://learngitbranching.js.org/
             https://www.w3schools.com/git/git_exercises.asp"
4. Spring
Tuần 2,"- Spring Framework là gì? Có các module nào.
- Spring Boot là gì ? Tại sao sử dụng Spring boot, Cấu hình tự động của ứng dụng Spring Boot
- Mô hình MVC, mô hình 3 lớp trong Spring Boot
        - Lớp Controller
        - Lớp Service (Business Logic)
        - Lớp Repository (Persistence)
- Cấu trúc một dự án Spring Boot: thành phần cơ bản như Controller, Services, Repository... và cách tổ chức chúng trong source code
- Entity, DTO và Model: Ba đối tượng chứa dữ liệu chính và cách convert, mapping qua lại giữa chúng.
- IOC và DI, Bean, Scope, Factory trong Spring
- Dependency injection áp dụng vào Spring Boot như thế nào
- Bean và ApplicationContext là gì trong Spring Boot: Tìm hiểu cơ bản về Bean và ApplicationContext
- Vòng đời, các loại bean và cơ chế component scan: Tìm hiểu sâu hơn về cách các bean được định nghĩa và xử lý.
- Tạo dự án Spring Boot đầu tiên: Dùng Spring Initializr để generate code, chọn các dependency, chạy, debug","Tạo project: https://start.spring.io/
- Tạo cấu trúc thư mục thống nhất. Ví dụ
    src
         config                   -  chức file config: SecurityConfig, WebConfig, khai báo bean,....
         constant               -  chứa file hằng số dùng chung cho dự án, enum
         controller              -  là nơi nhận các request từ client gửi lên
         dto                        -  các class đóng gói data để chuyển giữa client - server hoặc 
                                      giữa các service trong microservice: dto ,request, response. Mục đích tạo ra DTO 
                                      là để giảm bớt lượng info không cần thiết phải chuyển đi, và cũng tăng cường độ bảo mật.
         entity                    -  entity đại diện cho data trong DB
         exception             -  là nơi tập trung các exception trong project
         model          
         repository             -   là nơi kết nối xuống DB, chỉ thực hiện các chức năng put và get dữ liệu, 
                                          ko thực hiện các business trong này
         service                 -   là nơi thực hiện các business
            impl    
                UserServiceImpl
            UserService
         utils                      -  là các phương thức hay được dùng đi dùng lại nhiều nơi ...
    resources                  -  nơi chứa các file *.properties

"
Tuần 3,"- Các anotation cơ bản
        - @SpringBootApplication
        - @Component
        - @Controller, @RestController, @ResponseBody
        - @Service
        - @Repository- @ComponentScan- @Configuration
        - @Bean
        - @Autowired
        - @Value
        - @Transactional, @Query, @Modifying
        - @RequestParam, @RequestBody, @PathVariable, @RequestHeader
        - @RequestMapping, @PostMapping, @GetMapping, @PutMapping, @DeleteMapping
        - @OneToMany, @ManyToOne, @OneToOne, @ManyToMany
        - Các annotation dùng để kiểm tra dữ liệu @Valid, @NotNull, @Nullable, @Length,…
- Cài đặt thư viện, xóa thư viện, chỉnh sửa thông tin project, các build-in tasks (Maven)
- Cấu hình biến môi trường, các thuộc tính trong ứng dụng Spring
        - application.properties
        - application.yml
Cấu hình profiles cho ứng dụng Spring Boot
        - Dev, Test, Prod
- Luồng đi trong Spring Boot: Tìm hiểu một service Spring Boot gồm những thành phần nào, và luồng đi của dữ liệu ra sao.
- Spring Boot xử lý request trong controller như thế nào: Cách controller hoạt động, các loại HTTP method và nhận dữ liệu từ request.
- Xử lý lỗi trong ứng dụng và cách trả lỗi về Client
        - Exception Handler
        - Trả về lỗi theo HttpStatus
        - Trả về lỗi theo Custom Status
- Validation dữ liệu request
- Hiểu về mapping entity với table trong cơ sở dữ liệu - Cách cấu hình database trong Spring Boot: Tạo DB, thêm các thông số kết nối và kết nối.
- Query creation: Tự động sinh câu query dựa trên tên method, hoặc custom nó bằng @Query (Sử dụng JPQL hoặc native query) hoặc Sử dụng Criteria API (Criteria và Query Builder)
- Spring Boot Persistence 
- ORM, Hibernate, JPA
- Phân trang, tìm kiếm, Sort nhiều điều kiện
-  Template engine (Optional)
        Template engine xử lý phần View trong ứng dụng MVC, trong Spring Boot thì chúng ta sử dụng template engine để pass dữ liệu vào View và trả về một trang HTML.
        Trả về trang HTML cơ bản trong Spring Boot
        Sử dụng Thymeleaf trong Spring Boot","- Viết API quản lý User (CRUD)
        + Thêm, sửa , xóa
        +  Lấy tất cả.
        +  Search (Phân trang) theo nhiều điều kiện
- Viết API quản lý sách, thể loại (Ví dụ Sách có các thông tin code, title, authors, publisher, pageCount, printType, language, description)
- Viết API quản lý bài viết, comment
- Sử dụng @OneToMany, @ManyToMany thể hiện mối quan hệ giữa các đối tượng sách, thể loại, bài viết, comment
-  Sử dụng debug trong IDE
-  Tạo file env lưu thông tin cấu hình của project

- Tạo bean RestTemplate có set connectionTimeOut và readTimeOut
- Sử dụng RestTemplate đồng bộ dữ liệu sách từ url https://www.googleapis.com/books/v1/volumes?q=java
(Lưu ý chỉ lấy các thông tin cần thiết: code (id), title, authors, publisher, pageCount, printType, language, description)"
Tuần 4-8,"- Tìm hiểu Spring Security, JWT
- Phân quyền chức năng với @PreAuthorize
- Xuất file Excel trong Spring Boot: Sử dụng Apache POI để tạo và xuất file Excel
- Thao tác với File, Multipart trong Spring Boot
- Design pattern: Singleton, Factory, …
- SOLID principle:  5 nguyên tắc quan trọng khi làm việc với lập trinh hướng đối tượng
- ACID in database: bốn thuộc tính quan trọng của một hệ quản trị cơ sở dữ liệu
- AOP
- Cách gửi mail trong Spring Boot
- Xử lý sự kiện và bất đồng bộ
        - EventListener
        - Async
- Chạy lịch schedule và khái niệm executor pool trong Spring
- Tìm hiểu Filter, Filterchain, CORS, Request, Response, Session, CSRF
- Sử dụng RestTemplate để tạo http request.
- Agile/Scrum: Hiểu biết cơ bản về các phương pháp Agile và Scrum để làm việc trong môi trường phát triển phần mềm linh hoạt.

Docker
- Tổng quan về Virtual Machine, Container
- So sánh giữa Virtualization và Containerization
- Docker Command cơ bản
- Docker Run, Docker build, Docker Image và Docker compose
- Network và storage trong Docker

-  Tích hợp MinIO để lưu trữ file
-  Tích hợp redis để cache 
-  Tích hợp Kafka để xử lý bất đồng bộ giữa các service","Hoàn thiện project.  
Công nghệ: MariaDB, Java, Spring boot, JPA
Chi tiết :  ==>  https://www.dropbox.com/scl/fi/fp885q914r6m2p256ml2y/PROJECT-TH-C-T-P.docx?rlkey=gmptg3db8hf4akx68ubuvdp6y&st=hyvth6ll&dl=0
Xây dựng project
- Xác thực và phân quyền với spring security + jwt
- Swagger
- login, logout
- Log ứng dụng với logback: console, file hoặc logstash
1. Quản lý người dùng
        - Đăng nhập
        - Đăng kí
        - username, password, fullname, phone_number, identity_number, age, birthday, address
2. Quản lý nhóm quyền (role_group) (ví dụ Admin, Manager, Librarian, User)
        - 1 nhóm quyền có thể có nhiều người dùng và chức năng
        - role_group_code, role_group_name, description
3. Quản lý chức năng
        - Ví dụ ROLE_BOOK_CREATE, ROLE_BOOK_VIEW,…
        - function_code, function_name, description
4. Quản lý sách
        - title, author.
5. Quản lý thể loại
        - category_code, category_name
        - 1 thể loại có thể bao gồm nhiều sách, 1 sách thuộc nhiều thể loại
6. Quản lý mượn trả sách
        - 1 người có thể mượn nhiều sách, 1 sách được nhiều ng mượn dựa theo số lượng
7. Quản lý bài viết về sách- cho phép người dùng comment, yêu thích
        - 1 bài viết có nhiều comment, 1 comment do 1 người viết và thuộc 1 bài viết
8. Biểu đồ hình cột thống kê số lượng sách theo thể loại
9. Biểu đồ top 5 bài viết được yêu thích nhất
10. Phân quyền chức năng, phân quyền dữ liệu
        - Phân quyền chức năng, cấu hình theo file role.properties
        - người dùng chỉ được sử, xóa bài viết, comment do mình tạo

- Cài đặt và thực hành triển khai Docker locally, đóng gói ứng dụng Java Spring"
-

## Sheet name: Mini Project
TTS chọn trong số các đề tài sau làm mini project nộp lại trước khi kết thúc thực tâp. (Bài làm có giao diện web Đầy đủ BE+FE là 1 điểm cộng)

STT,Tên đề tài,Mô tả đề tài,Yêu cầu đầu ra,Tài liệu tham khảo
1,Hệ thống quản lý giao hàng,"Xây dựng ứng dụng web quản lý giao hàng với các chức năng
1. Quản lý người dùng và đăng nhập
2. Quản lý shipper
3. Quản lý đơn hàng
4. Điều phối phân công vân chuyển
5. Thanh toán online
6. Tracking theo dõi 
7. Tính phí & voucher
8. Thông báo
9. Thanh toán
10. Dashboard & thống kê
Có tính năng phân quyền theo từng role","Yêu cầu đầu ra:
- Tài liệu kỹ thuật ngắn gọn
- Ứng dụng cần đáp ứng:
+ Đóng gói được và triển khai bằng Docker ( Dockerfile / Docker compose) - bao gồm cả cơ sơ dữ liệu lẫn ứng dụng
+ Đầy đủ chức năng yêu cầu
+ Demo một quy trình đơn giản trên hệ thống."
2,Hệ thống quản lý Tài sản,"Xây dựng một ứng dụng web quản lý tài sản có các chức năng
1.  Quản lý Danh mục & Vòng đời Tài sản:  Mỗi loại tài sản (Laptop, Server, Bàn ghế, Xe cộ,...) có các thuộc tính khác nhau. Lưu ý có tài sản cá biệt quản lý theo serial, có tài sản quản lý theo số lượng
2. Quản lý Vòng đời & Trạng thái: Quản lý các trạng thái nghiêm ngặt: Sẵn sàng -> Đang cấp phát -> Bảo trì -> Thu hồi -> Thanh lý. Việc chuyển trạng thái phải đi kèm điều kiện (Ví dụ: Không thể thanh lý tài sản đang trong trạng thái Đang cấp phát)
3. Hệ thống Quy trình Phê duyệt Động (Dynamic Workflow Engine)
Thay vì hard-code luồng duyệt, hệ thống cho phép tự cấu hình.

Cấu hình luồng phê duyệt (Approval Workflow): Khi nhân viên đề xuất cấp phát/mượn tài sản, quy trình duyệt sẽ linh hoạt dựa trên giá trị tài sản hoặc cấp bậc nhân sự.

Ví dụ: Tài sản dưới 5 triệu -> Trưởng phòng duyệt. Trên 5 triệu -> Trưởng phòng duyệt -> Giám đốc duyệt.

Xử lý trạng thái song song/tuần tự: Hỗ trợ duyệt tuần tự (Sequential) hoặc duyệt đồng thời (Parallel - Ví dụ: Cần cả bên Hành chính và Kế toán cùng bấm duyệt)
4. Có chức năng thông báo khi yêu cầu/được phê duyệt, từ chối
5. Phân quyền chi tiết (RBAC & ABAC): Kết hợp phân quyền theo vai trò (Role-based) và phân quyền theo thuộc tính (Attribute-based).

Ví dụ: Nhân viên phòng ban/chi nhánh A chỉ được xem tài sản thuộc phòng ban/chi nhánh A; Quản lý tài sản chỉ được sửa thông tin kỹ thuật chứ không được xem giá trị tài chính/khấu hao của tài sản đó.","Yêu cầu đầu ra:
- Tài liệu kỹ thuật ngắn gọn
- Ứng dụng cần đáp ứng:
+ Đóng gói được và triển khai bằng Docker ( Dockerfile / Docker compose) - bao gồm cả cơ sơ dữ liệu lẫn ứng dụng
+ Đầy đủ chức năng yêu cầu
+ Demo một quy trình đơn giản trên hệ thống.
- Điểm cộng:
+ Có API document bằng Swagger/OpenAPI
+ Có cơ chế lưu log hệ thống, tra cứu lịch sử tác động
+ Có dashboard thống kê tài sản: ví dụ số lượng tồn kho theo loại, nhà cung cấp, .....
+ Có tiến trình cảnh báo tài sản sắp đến hạn thu hồi"
3,Hê thống quản lý CV của nhân viên trong công ty,"Xây dựng ứng dụng mini quản lý CV có các chức năng
- Cho phép người dùng Thêm, sửa, xóa, tìm kiếm CV nhân sự
- Cho phép người dùng Thêm, Hủy yêu cầu cập nhật  thông tin CV  nhân viên trong công ty
- Khi có 1 yêu cầu cập nhật CV hãy gửi thông báo đến nhân viên được nhận yêu cầu 
- CV sẽ có trạng thái ""Đã cập nhật"", ""Chưa cập nhật"", ""Hủy yêu cầu"". Sau khi CV được tạo;sửa auto sửa trạng thái thành ""Đã cập nhật""
- Nếu có một yêu cầu cập CV được tạo, trạng thái của CV sẽ thành ""Chưa cập nhật""

Lưu ý:
-  Nhân viên thuộc các phòng ban khác nhau, *Phòng ban ví dụ: Bao gồm: P.KTCN; các khối BU1,2,3,4,5,....; P.Quản lý chất lượng, ....
- Phân quyền xem, sửa CV

2. Quy trình Yêu cầu Cập nhật & Kiểm duyệt (Update Request Workflow)

Trigger Yêu cầu từ HR (Batch Request): HR có thể gửi yêu cầu cập nhật CV đến một nhóm nhân viên (Ví dụ: Toàn bộ Dev thuộc dự án A cần update CV trước ngày mai để gửi khách hàng). Hệ thống phải xử lý gửi Email/Notification hàng loạt bất đồng bộ (Async).

Không gian nháp (Draft Space): Khi nhân viên nhận yêu cầu và cập nhật CV, dữ liệu mới sẽ nằm ở trạng thái Draft (Nháp) hoặc Pending Approval (Chờ duyệt). Nhân viên vẫn dùng CV cũ để làm việc, CV mới chưa được áp dụng chính thức.

Luồng Phê duyệt (Approval Matrix): CV sau khi sửa sẽ được gửi qua các cấp duyệt ví dụ: Nhân viên -> Tech Lead (Duyệt chuyên môn) -> HR (Duyệt format, chính tả) -> Chính thức. Trưởng phòng/HR có quyền Approve (Duyệt) hoặc Reject (Từ chối kèm lý do vào từng dòng lỗi).

Nhắc nhở tự động (Auto Remind Cronjob): Hệ thống tự động quét và gửi thông báo (Slack/Teams/Email) nhắc nhở hàng ngày cho những nhân viên chưa hoàn thành cập nhật CV khi sắp đến Deadline.","Yêu cầu đầu ra:
- Tài liệu kỹ thuật ngắn gọn
- Ứng dụng cần đáp ứng:
+ Đóng gói được và triển khai bằng Docker ( Dockerfile / Docker compose) - bao gồm cả cơ sơ dữ liệu lẫn ứng dụng
+ Đầy đủ chức năng yêu cầu
+ Demo một quy trình đơn giản trên hệ thống.
- Điểm cộng: 
Tính năng nâng cao
+ Version Control cho CV (Quản lý phiên bản):  Khi nhân viên cập nhật CV, hệ thống không ghi đè dữ liệu cũ mà tạo ra một Version 2.0. Hệ thống phải cho phép so sánh (Diff) giữa 2 phiên bản (giống như Git Diff) để HR biết nhân viên đã sửa đổi, thêm bớt những gì.

+ Đa ngôn ngữ (Localization): Một nhân viên có thể có nhiều phiên bản ngôn ngữ của CV (Tiếng Anh, Tiếng Nhật, Tiếng Việt). Hệ thống phải đồng bộ cấu trúc giữa các ngôn ngữ này."
4,Hệ thống đặt phòng khách sạn trực tuyến,"Xây dưng ứng dụng web:
-  Phân hệ Quản lý Tài nguyên (Inventory Management): Quản lý chuỗi khách sạn, danh mục loại phòng (Room Types) gắn liền với các tiện ích động, và các thực thể phòng vật lý cụ thể (Room Instances) gắn liền với trạng thái vận hành thực tế (Sẵn sàng, đang có khách, đang dọn dẹp, bảo trì).

-  Phân hệ Ma trận Phòng trống (Availability Matrix): Thiết kế giải pháp lưu trữ và truy vấn số lượng phòng trống độc lập theo từng ngày trong năm. Hệ thống phải tính toán chính xác khả năng đáp ứng của loại phòng khi người dùng tìm kiếm theo một khoảng ngày (Date Range).

-  Phân hệ Tính Giá Động (Dynamic Pricing Engine): Tự động cấu hình và áp dụng biểu phí phòng linh hoạt dựa trên lịch (ngày thường, cuối tuần, ngày lễ), phụ thu theo số lượng người phát sinh, và tự động áp dụng các chính sách giảm giá lũy tiến (đặt dài ngày).

-  Phân hệ Xử lý Giao dịch & Giữ phòng (Booking & Locking Mechanism): Triển khai cơ chế khóa phòng ảo (Temporary Lock) trong vòng 10 phút khi người dùng tiến hành thanh toán để đảm bảo giữ chỗ cho khách hàng, tự động hoàn lại kho nếu hết phiên (Session Timeout). Áp dụng các giải pháp khóa dữ liệu (Data Locking) để ngăn chặn Race Condition khi có nhiều người cùng đặt một phòng cuối cùng tại một thời điểm.

-  Phân hệ Quản trị trực quan (Admin Dashboard View): Cung cấp giao diện ma trận lịch (Timeline View) giúp điều hành viên có cái nhìn toàn cục về trạng thái của từng phòng theo thời gian thực và thực hiện đặt phòng trực tiếp tại quầy cho khách vãng lai.
- Có tính năng phân quyền view theo user","Yêu cầu đầu ra:
- Tài liệu kỹ thuật ngắn gọn
- Ứng dụng cần đáp ứng:
+ Đóng gói được và triển khai bằng Docker ( Dockerfile / Docker compose) - bao gồm cả cơ sơ dữ liệu lẫn ứng dụng
+ Đầy đủ chức năng yêu cầu
+ Demo một quy trình đơn giản trên hệ thống.
- Điểm cộng:
+ Có chức năng order thêm đồ ăn, đồ uống cộng vào hóa đơn
+ Báo cáo tỷ lệ lấp đầy (Occupancy Rate Analytics): Thống kê và vẽ biểu đồ tỷ lệ lấp đầy phòng của khách sạn theo tháng/quý/năm để giúp quản lý đưa ra chiến lược giá phù hợp."

## Sheet name: Convention Java BE
STT,Quy định,Mô tả,Lý do áp dụng
1,Sử dụng MariaDB,Toàn bộ hệ thống sử dụng MariaDB làm hệ quản trị cơ sở dữ liệu.,"Đảm bảo thống nhất môi trường phát triển, dễ bảo trì, tránh phát sinh lỗi do khác biệt giữa các loại DBMS."
2,Sử dụng Enum cho các giá trị cố định,"Các trạng thái, loại dữ liệu, option cố định phải được khai báo bằng enum thay vì hard-code String hoặc Integer.","Tăng tính an toàn khi lập trình, tránh nhập sai giá trị, dễ quản lý và mở rộng."
3,Xử lý Exception tập trung,Sử dụng @ControllerAdvice và @ExceptionHandler để xử lý lỗi tập trung.,"Tránh lặp code xử lý lỗi ở nhiều controller, đảm bảo format trả về thống nhất."
4,Format Response thống nhất,"Tất cả API trả về cùng một cấu trúc response. Ví dụ: code, message, data. Controller sử dụng ResponseEntity.","Giúp frontend dễ xử lý dữ liệu, đảm bảo tính nhất quán và hỗ trợ trả về đúng HTTP Status (200, 400, 401, 403, 500...).
Ví dụ format response
{
  ""code"": ""success"",
  ""message"": ""Success"",
  ""data"": {
    ""id"": 1,
    ""name"": ""Nguyen Van A""
  }
}"
5,Sử dụng Lombok,"Sử dụng các annotation như @Getter, @Setter, @Builder, @RequiredArgsConstructor...","Giảm boilerplate code, tăng khả năng đọc hiểu và bảo trì source code."
6,"Nắm vững Bean, IoC và Dependency Injection",Các component được quản lý bởi Spring Container và inject thông qua DI.,"Giảm sự phụ thuộc giữa các lớp, tăng khả năng mở rộng, kiểm thử và tái sử dụng code."
7,Mã lỗi chuẩn hóa và hỗ trợ i18n,"Lỗi trả về theo mã định danh (ví dụ: error.user.notFound), message lấy từ file ngôn ngữ theo header lang.","Hỗ trợ đa ngôn ngữ, dễ bảo trì và đồng bộ giữa backend với frontend."
8,Không hard-code thông tin nhạy cảm,"Password, Secret Key, Token... phải lấy từ biến môi trường hoặc file cấu hình riêng không commit lên Git.",Đảm bảo an toàn thông tin và tuân thủ nguyên tắc bảo mật.
9,Không hard-code giá trị cố định,Các giá trị dùng nhiều lần phải khai báo dưới dạng hằng số (constant).,"Dễ thay đổi, tránh lỗi do sử dụng sai hoặc không đồng nhất."
10,Sử dụng Liquibase quản lý DB,Tất cả thay đổi cấu trúc dữ liệu phải được quản lý bằng Liquibase.,"Kiểm soát version database, dễ rollback và đồng bộ môi trường Dev/UAT/Production."
11,Document API bằng Swagger/OpenAPI,"Controller cần khai báo @Tag, @Operation hoặc @Summary.","Giúp tự động sinh tài liệu API, hỗ trợ frontend và tester dễ dàng tra cứu."
12,Sử dụng BaseEntity,"Các entity kế thừa BaseEntity chứa các trường dùng chung: id, createdDate, createdBy, updatedDate, updatedBy, isDeleted.","Tránh lặp code, chuẩn hóa dữ liệu audit và hỗ trợ xóa mềm."
13,Cấu hình Auditor tự động,"Tự động ghi nhận người tạo, người sửa và thời gian thao tác.",Hỗ trợ truy vết dữ liệu và kiểm toán hệ thống.
14,Sử dụng file .env và biến môi trường để cấu hình hệ thống,"Các thông tin cấu hình như URL kết nối DB, tài khoản truy cập, mật khẩu, Secret Key, API Key, cấu hình dịch vụ bên ngoài... phải được đọc từ biến môi trường hoặc file .env. Không lưu trực tiếp trong source code và không commit file chứa thông tin nhạy cảm lên Git.","Tăng tính bảo mật, dễ dàng thay đổi cấu hình giữa các môi trường (Dev/UAT/Prod) mà không cần sửa mã nguồn. Đồng thời tuân thủ nguyên tắc Twelve-Factor App trong phát triển ứng dụng hiện đại."
15,Sử dụng Context Path có version,"API phải có tiền tố version, ví dụ: /api/v1.",Hỗ trợ quản lý phiên bản API và đảm bảo khả năng tương thích ngược khi nâng cấp.
16,Validate dữ liệu đầu vào,"Sử dụng Bean Validation (@NotNull, @NotBlank, @Size, @Email...) cho request DTO.","Phát hiện dữ liệu không hợp lệ sớm, giảm lỗi nghiệp vụ và tăng độ ổn định hệ thống."
17,Quản lý file upload thông qua Object Storage (MinIO),"Các file upload (ảnh, tài liệu, video...) không lưu trực tiếp trong database hoặc thư mục local của ứng dụng. File phải được upload lên MinIO trước, hệ thống chỉ lưu metadata như tên file, đường dẫn (object key), kích thước, loại file và URL truy cập.
- Lưu trữ theo dạng phân cấp folder (ví dụ <feature>/yyyy/MM/file.jpg) không lưu file mà không nhóm folder
- Request thêm/sửa có thể dùng 2 list riêng biệt để dễ xử lý (1 list chứa file thêm, 1 list chứa file remove)","Giảm dung lượng database, hỗ trợ scale hệ thống theo chiều ngang, tránh mất dữ liệu khi deploy lại server và dễ dàng tích hợp với các giải pháp lưu trữ khác như S3, OSS hoặc Cloud Storage trong tương lai."
18,Sử dụng 100% JPQL/HQL,"Tất cả truy vấn phải sử dụng JPQL/HQL hoặc Spring Data JPA. Chỉ sử dụng Native Query khi có lý do đặc biệt và được review chấp thuận. 
- Khi phải lấy ra object phức tạp sử dụng Interface Projection/DTO Projection","Giảm phụ thuộc vào DB cụ thể, tăng khả năng bảo trì và tận dụng được cơ chế mapping của Hibernate."
19,"Xử lý Search/Filter request bằng Object (Cần khi payload lớn, nhiều field tìm kiếm) chú ý hay gặp 1 field nhưng tìm kiếm theo nhiều giá trị","Các API tìm kiếm có nhiều điều kiện và nhiều dữ liệu phải được xây dựng trong một class riêng (ví dụ: UserSearchRequest, ProjectSearchRequest, AssetSearchRequest). ","Dễ quản lý, mở rộng và bảo trì khi số lượng điều kiện tìm kiếm tăng lên.(Sử dụng RequestParam nhưng url vượt quá độ dài cho phép)"
20,Sử dụng Dynamic Query cho Search API,"Các điều kiện tìm kiếm phải được thêm động theo dữ liệu request, tránh tạo nhiều method Repository như findByA,....","Giảm số lượng method, dễ mở rộng khi phát sinh điều kiện mới."
21,Tách DTO Search Request,Mỗi màn hình tìm kiếm cần có một DTO riêng chứa toàn bộ điều kiện filter.,"Dễ validate, dễ mở rộng và rõ ràng khi truyền dữ liệu từ frontend."
22,Khi trả về enum trong DTO nếu entity dùng enum,Trả thêm description/message của enum 

Mapping Entity - DTO
22,Tách riêng package Mapper,Toàn bộ logic chuyển đổi giữa Entity và DTO phải đặt trong package mapper.,"Tách biệt trách nhiệm, tránh làm Service và Controller phình to."
23,Không mapping trong Controller,Controller không được tự tạo DTO từ Entity hoặc ngược lại.,Controller chỉ nhận request và trả response.
24,Không mapping trong Repository,Repository chỉ chịu trách nhiệm truy cập dữ liệu.,Đảm bảo đúng kiến trúc phân tầng.
25,Service chỉ gọi Mapper,Service sử dụng Mapper để chuyển đổi dữ liệu thay vì tự set từng field.,Giảm lặp code và dễ bảo trì.
26,Ưu tiên MapStruct,Khuyến khích sử dụng MapStruct thay vì viết thủ công hoặc dùng Reflection-based mapper.,Hiệu năng tốt hơn và dễ kiểm soát mapping.
27,Tách Request DTO và Response DTO,Không dùng chung DTO cho cả request và response.,Tránh lộ dữ liệu không mong muốn và dễ mở rộng.

Hiệu năng (Performance)
28,Tránh N+1 Query,Hiểu và kiểm soát Lazy/Eager Loading. Sử dụng join fetch khi cần.,Tránh phát sinh hàng trăm query không cần thiết gây chậm hệ thống.
29,Không query trong vòng lặp,Không gọi repository/database bên trong for-loop nếu có thể lấy dữ liệu một lần.,Giảm số lượng truy vấn DB.
30,Phân trang dữ liệu,Danh sách dữ liệu phải hỗ trợ phân trang.,Tránh load toàn bộ dữ liệu gây tốn RAM và chậm response.
31,Chỉ select các trường cần thiết,Với màn hình danh sách nên sử dụng DTO Projection thay vì lấy toàn bộ Entity.,Giảm dữ liệu truyền tải và tăng tốc truy vấn.

Clean Code
32,Đặt tên rõ nghĩa,"Tên class, method, biến phải thể hiện đúng nghiệp vụ.",Dễ đọc và bảo trì.
33,Một method chỉ làm một việc,Method không nên xử lý quá nhiều nghiệp vụ.,Dễ test và tái sử dụng.
34,Method không quá dài,Khuyến nghị dưới 50 dòng.,Dễ đọc và review code.
35,Class không quá lớn,Một class chỉ nên chịu một trách nhiệm chính (SRP).,Dễ mở rộng và bảo trì.
36,Không lặp code (DRY),Logic dùng chung phải tách thành method/service riêng.,Giảm lỗi khi sửa đổi.
37,Không sử dụng magic number/string,Đưa vào Constant hoặc Enum.,Dễ hiểu ý nghĩa và thay đổi.
38,Hạn chế else lồng nhiều tầng,Ưu tiên early return.,Code dễ đọc hơn.
39,Không comment giải thích code xấu,Nếu cần comment quá nhiều thì nên refactor lại code.,Tăng tính tự mô tả của code.
40,Không để code chết (dead code),Xóa code không sử dụng.,Giảm độ phức tạp của hệ thống.
41,Không bắt Exception chung chung,Hạn chế catch(Exception e).,Dễ xác định nguyên nhân lỗi.
42,Sử dụng Optional đúng cách,Tránh NullPointerException.,Code an toàn hơn.
43,Không trả Entity trực tiếp cho API,Luôn sử dụng DTO.,Tránh lộ dữ liệu và giảm phụ thuộc tầng dữ liệu.
44,Sử dụng Constructor Injection,Không dùng Field Injection (@Autowired trực tiếp).,Dễ test và tuân thủ best practice Spring.
45,Không viết Business Logic trong Controller,Controller chỉ nhận request và trả response.,Đúng phân tầng kiến trúc.
46,Không viết Business Logic trong Repository,Repository chỉ xử lý truy cập dữ liệu.,Dễ bảo trì và kiểm thử.

## Sheet name: Yêu cầu đầu ra
Yêu cầu đầu ra đối với TTS Java Backend

Nhóm kỹ năng,Yêu cầu chi tiết,Mức độ
Java Core,"Nắm vững OOP (Encapsulation, Inheritance, Polymorphism, Abstraction)",Bắt buộc
Java Core,"Sử dụng thành thạo Interface, Abstract Class",Bắt buộc
Java Core,"Hiểu và sử dụng Collections (List, Set, Map)",Bắt buộc
Java Core,Sử dụng Exception Handling và Custom Exception,Bắt buộc
Java Core,"Sử dụng Lambda, Stream API, Optional",Bắt buộc
Java Core,"Sử dụng BigDecimal, LocalDate, LocalDateTime",Bắt buộc
Spring Boot,Xây dựng REST API CRUD hoàn chỉnh,Bắt buộc
Spring Boot,"Hiểu IoC, Dependency Injection",Bắt buộc
Spring Boot,"Sử dụng Bean Validation (@Valid, @NotNull, ...)",Bắt buộc
Spring Boot,Xử lý exception tập trung bằng @RestControllerAdvice,Bắt buộc
Spring Boot,"Sử dụng Logging (Slf4j, Logback)",Bắt buộc
Database,Sử dụng MariaDB,Bắt buộc
Database,"Thiết kế bảng, khóa chính, khóa ngoại",Bắt buộc
Database,"Thành thạo SELECT, INSERT, UPDATE, DELETE",Bắt buộc
Database,"Thành thạo JOIN, GROUP BY, ORDER BY",Bắt buộc
Database,Hiểu Index và tối ưu truy vấn cơ bản,Bắt buộc
JPA/Hibernate,Mapping Entity chuẩn,Bắt buộc
JPA/Hibernate,Sử dụng Transaction,Bắt buộc
JPA/Hibernate,Query dữ liệu bằng JPQL/HQL,Bắt buộc
JPA/Hibernate,Toàn bộ query động (search/filter nhiều điều kiện) phải được tổ chức trong một lớp riêng (Custom Repository/Specification),Bắt buộc
API Design,Thiết kế API theo chuẩn RESTful,Bắt buộc
API Design,Hiểu HTTP Method và Status Code,Bắt buộc
API Design,Hỗ trợ phân trang (Pagination),Bắt buộc
API Design,"Hỗ trợ Search, Filter nhiều điều kiện",Bắt buộc
Configuration,Sử dụng file .env hoặc cơ chế cấu hình tách biệt theo môi trường,Bắt buộc
Configuration,Không hardcode thông tin cấu hình,Bắt buộc
Upload File,Upload file bằng MultipartFile,Bắt buộc
Upload File,Nếu sử dụng Object Storage phải upload lên MinIO trước khi lưu thông tin vào DB,Bắt buộc
Coding Convention,"Đặt tên class, method, variable rõ ràng",Bắt buộc
Coding Convention,Tuân thủ Clean Code,Bắt buộc
Coding Convention,Không viết method quá dài hoặc nhiều trách nhiệm,Bắt buộc
Coding Convention,"Sử dụng Enum cho các giá trị cố định (trạng thái, loại dữ liệu, ...)",Bắt buộc
Coding Convention,"Tái sử dụng code, hạn chế duplicate code",Bắt buộc
Hiệu năng,Tránh query N+1,Bắt buộc
Hiệu năng,Chỉ select các trường cần thiết,Bắt buộc
Hiệu năng,Có phân trang đối với dữ liệu lớn,Bắt buộc
Hiệu năng,Không thực hiện xử lý nặng trong vòng lặp nếu có thể tối ưu,Bắt buộc
Git,"Sử dụng thành thạo Clone, Pull, Commit, Push",Bắt buộc
Git,Làm việc với Branch và Pull Request,Bắt buộc
Testing,Viết Unit Test cơ bản bằng JUnit/Mockito,Ưu tiên
Documentation,Sử dụng Swagger/OpenAPI,Ưu tiên
Design Pattern,"Hiểu khái niệm Strategy, Factory, Builder",Ưu tiên
Docker,Biết cách build và chạy ứng dụng bằng Docker,Ưu tiên

"Yêu cầu về sản phẩm hoàn chỉnh

Một lập trình viên Java Backend Junior cần có khả năng tự triển khai độc lập một module bao gồm:

Thiết kế Database.
Thiết kế REST API.
Xây dựng CRUD API, Xử lý đc task Import, Export Excel
Validation dữ liệu đầu vào.
Xử lý Exception tập trung.
Search, Filter, Pagination.
Upload file lên MinIO (nếu có).
Cấu hình bằng .env.
Viết query bằng JPQL/HQL.
Tuân thủ Coding Convention và Clean Code.
Quản lý source code bằng Git."