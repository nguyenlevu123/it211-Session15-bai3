Phần 1. Phân tích logic
Tại sao /products truy cập được mà không cần login?

Hiện tại project chỉ có:

@RestController
public class ProductController {
}

và chưa thêm dependency:

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>

Khi request:

GET /products

luồng xử lý:

Client
↓
DispatcherServlet
↓
ProductController
↓
getAllProducts()
↓
Response

Không có Security Filter nào đứng giữa.

Nói cách khác:

Request
↓
Controller luôn

thay vì:

Request
↓
Spring Security Filter Chain
↓
Authentication
↓
Authorization
↓
Controller

Do đó:

Ai có URL
↓
Đều xem được dữ liệu

Đây chính là nguyên nhân gốc rễ.