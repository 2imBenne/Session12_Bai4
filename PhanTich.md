# Phần 1: Phân tích

## 1. Spring Boot quản lý các cấu hình mặc định (Default Properties) như thế nào?

Spring Boot được thiết kế dựa trên nguyên lý **Convention over Configuration** (Ưu tiên quy ước hơn cấu hình). Nó cung cấp sẵn các giá trị mặc định có ý nghĩa ("sensible defaults") cho hầu hết mọi tính năng, giúp lập trình viên không phải tốn thời gian cấu hình từ đầu để chạy được ứng dụng.

Cụ thể, Spring Boot quản lý cấu hình theo các cách sau:
- **Auto-configuration:** Khi Spring Boot khởi động, nó tự động tải các lớp Auto-configuration. Các lớp này kiểm tra classpath, các bean đã tồn tại, và các properties (thuộc tính) để tự động cấu hình các thành phần như Tomcat nhúng, cơ sở dữ liệu, v.v.
- **@ConfigurationProperties:** Spring Boot map các cấu hình trong tệp `application.properties` hoặc `application.yml` vào các lớp Java được đánh dấu bằng `@ConfigurationProperties`. Ví dụ, các thuộc tính bắt đầu bằng `server.` (như `server.port`) được ánh xạ vào lớp `ServerProperties`.
- **Property Resolution Order:** Spring Boot có một thứ tự nạp thuộc tính rất rõ ràng (ví dụ: tham số dòng lệnh ưu tiên cao nhất, sau đó đến biến môi trường, rồi đến `application.properties` ở bên ngoài jar, và cuối cùng là `application.properties` bên trong jar).

## 2. Có thể tìm thấy danh sách các cấu hình này ở đâu?

Bạn có thể tìm thấy danh sách chi tiết các cấu hình mặc định ở các nguồn sau:

1. **Tài liệu chính thức của Spring Boot (Spring Boot Reference Documentation):**
   Phần **"Common Application Properties"** (Các thuộc tính ứng dụng chung) trong tài liệu của Spring Boot liệt kê tất cả các property hợp lệ, cùng với giá trị mặc định của chúng. Đây là nguồn tham khảo chính xác và cập nhật nhất.
   - *Tham khảo:* [Spring Boot Common Application Properties](https://docs.spring.io/spring-boot/docs/current/reference/html/application-properties.html)

2. **File spring-configuration-metadata.json:**
   Bên trong các thư viện của Spring Boot (đặc biệt là `spring-boot-autoconfigure`), có một file tên là `spring-configuration-metadata.json` nằm trong thư mục `META-INF`. File này chứa metadata mô tả toàn bộ các property, kiểu dữ liệu, và giá trị mặc định của chúng. Các IDE như IntelliJ IDEA, Eclipse, hay VS Code sử dụng file này để gợi ý (autocomplete) khi bạn gõ trong file `application.properties`.

3. **Mã nguồn Spring Boot (Các lớp @ConfigurationProperties):**
   Bạn có thể xem trực tiếp mã nguồn của các lớp cấu hình. Ví dụ: xem lớp `org.springframework.boot.autoconfigure.web.ServerProperties` để biết `server.port` mặc định bằng `8080`.
