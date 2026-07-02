# SOFTWARE REQUIREMENTS SPECIFICATION (SRS)
## Hệ thống Smart E-Shop (Shop AI) - Công ty TechNova

**Phiên bản:** 1.0
**Ngày:** 01/07/2026
**Đơn vị phát triển:** Phòng Công nghệ TechNova
**Chuẩn tài liệu:** IEEE 830-1998

---

## 1. Introduction

### 1.1 Purpose
Tài liệu này mô tả chi tiết các yêu cầu chức năng và phi chức năng cho hệ thống **Smart E-Shop (Shop AI)** của Công ty Bán lẻ thiết bị điện tử TechNova. Mục đích của hệ thống là số hóa toàn bộ quy trình bán hàng, bao gồm quản lý sản phẩm, đơn hàng, khách hàng và phân quyền nhân viên.

Tài liệu này dành cho các bên liên quan: đội ngũ phát triển, quản lý dự án, nhân viên QA/QC, và khách hàng (TechNova).

### 1.2 Scope
Hệ thống **Smart E-Shop (Shop AI)** là một nền tảng thương mại điện tử dạng web service (API) với các module chính:

- **Module Xác thực & Phân quyền (Authentication & Authorization):** Đăng ký, đăng nhập, JWT token, RBAC (Role-Based Access Control).
- **Module Quản lý Sản phẩm (Product Management):** CRUD sản phẩm, phân loại theo danh mục.
- **Module Quản lý Đơn hàng (Order Management):** Tạo đơn hàng, theo dõi trạng thái, xem lịch sử.
- **Module Báo cáo Doanh thu (Revenue Report):** Thống kê doanh thu theo ngày/tháng.
- **Module Quản lý Người dùng (User Management):** Quản lý tài khoản, phân quyền nhân viên.

Hệ thống được xây dựng dưới dạng RESTful API sử dụng Spring Boot 3.x, cơ sở dữ liệu MySQL, bảo mật bằng Spring Security 6 và JWT.

### 1.3 Definitions, Acronyms, Abbreviations

| Thuật ngữ | Ý nghĩa |
|-----------|---------|
| SRS | Software Requirements Specification |
| API | Application Programming Interface |
| JWT | JSON Web Token |
| RBAC | Role-Based Access Control |
| CRUD | Create, Read, Update, Delete |
| ERD | Entity-Relationship Diagram |
| FR | Functional Requirement |
| NFR | Non-Functional Requirement |
| STAFF | Nhân viên kho - được quyền quản lý sản phẩm |
| MANAGER | Quản lý - được quyền xem thống kê, phân quyền |
| CUSTOMER | Khách hàng - được mua sắm trên hệ thống |

### 1.4 References
- IEEE Std 830-1998: IEEE Recommended Practice for Software Requirements Specifications
- Spring Boot 3.x Documentation
- Spring Security 6 Reference
- JPA/Hibernate Documentation

### 1.5 Overview
Tài liệu này được tổ chức như sau:
- **Phần 2:** Mô tả tổng quan về hệ thống (Overall Description)
- **Phần 3:** Các yêu cầu cụ thể (Specific Requirements)
- **Phần 4:** Phụ lục bao gồm sơ đồ Use Case và ERD

---

## 2. Overall Description

### 2.1 Product Perspective
Hệ thống Smart E-Shop là một sản phẩm mới, thay thế hoàn toàn quy trình quản lý bằng sổ sách và Excel hiện tại của TechNova. Hệ thống hoạt động dưới dạng RESTful API, phục vụ cho cả frontend web và mobile application trong tương lai.

### 2.2 Product Functions
Hệ thống cung cấp các chức năng chính sau:

1. **Quản lý tài khoản (Authentication)**
   - Đăng ký tài khoản khách hàng
   - Đăng nhập với JWT token
   - Làm mới token

2. **Quản lý sản phẩm (Products)**
   - Xem danh sách sản phẩm (có phân trang, tìm kiếm)
   - Xem chi tiết sản phẩm
   - Thêm, sửa, xóa sản phẩm (dành cho nhân viên)

3. **Quản lý đơn hàng (Orders)**
   - Tạo đơn hàng mới
   - Xem đơn hàng của tôi
   - Xem tất cả đơn hàng (nhân viên)
   - Cập nhật trạng thái đơn hàng (nhân viên)

4. **Quản lý người dùng (Users)**
   - Xem danh sách người dùng (quản lý)
   - Phân quyền cho nhân viên (quản lý)

5. **Thống kê doanh thu (Revenue)**
   - Xem doanh thu theo ngày
   - Xem doanh thu theo tháng

### 2.3 User Characteristics

| Actor | Mô tả | Đặc điểm |
|-------|-------|----------|
| **Customer (Khách hàng)** | Người mua hàng trên hệ thống | Có thể xem sản phẩm mà không cần đăng nhập. Cần đăng ký/đăng nhập để đặt hàng. |
| **Staff (Nhân viên kho)** | Nhân viên quản lý kho hàng | Được thêm, sửa, xóa sản phẩm. Không được xem thống kê hay phân quyền. |
| **Manager (Quản lý)** | Quản lý cửa hàng | Được quyền cao nhất: xem thống kê, phân quyền cho nhân viên, quản lý sản phẩm. |

### 2.4 Assumptions and Dependencies

- Hệ thống sử dụng cơ sở dữ liệu MySQL 8.x
- Hệ thống sử dụng Java 17+
- Mật khẩu được mã hóa bằng BCrypt
- JWT token được sử dụng cho xác thực stateful session
- API trả về dữ liệu dạng JSON
- Hệ thống phải hỗ trợ ít nhất 10,000 request đồng thời

---

## 3. Specific Requirements

### 3.1 External Interface Requirements

#### 3.1.1 User Interfaces
Hệ thống là RESTful API, các giao diện người dùng sẽ được phát triển riêng (Web Frontend/Mobile App). API endpoints được thiết kế theo chuẩn REST.

#### 3.1.2 Hardware Interfaces
- Server: Máy chủ có cấu hình tối thiểu 4GB RAM, 2 CPU cores
- Cơ sở dữ liệu: MySQL 8.x trên server riêng hoặc cloud

#### 3.1.3 Software Interfaces
- Hệ điều hành: Linux/Windows Server
- Java Runtime: JDK 17+
- Database: MySQL 8.x
- Build tool: Maven 3.x

### 3.2 Functional Requirements

#### 3.2.1 Module Xác thực (Authentication)

| Mã | Yêu cầu | Actors |
|----|---------|--------|
| FR-01 | Hệ thống cho phép khách hàng đăng ký tài khoản với thông tin: username, email, password, fullName, phone, address | Customer |
| FR-02 | Hệ thống cho phép người dùng đăng nhập với username và password, trả về JWT token | Customer, Staff, Manager |
| FR-03 | Hệ thống kiểm tra tính hợp lệ của JWT token trước khi cho phép truy cập API | Customer, Staff, Manager |

#### 3.2.2 Module Sản phẩm (Products)

| Mã | Yêu cầu | Actors |
|----|---------|--------|
| FR-04 | Hệ thống cho phép xem danh sách sản phẩm (phân trang, tìm kiếm theo tên, lọc theo danh mục) | Tất cả (không cần đăng nhập) |
| FR-05 | Hệ thống cho phép xem chi tiết sản phẩm | Tất cả (không cần đăng nhập) |
| FR-06 | Hệ thống cho phép nhân viên (STAFF/MANAGER) thêm sản phẩm mới | Staff, Manager |
| FR-07 | Hệ thống cho phép nhân viên (STAFF/MANAGER) cập nhật thông tin sản phẩm | Staff, Manager |
| FR-08 | Hệ thống cho phép nhân viên (STAFF/MANAGER) xóa sản phẩm | Staff, Manager |

#### 3.2.3 Module Đơn hàng (Orders)

| Mã | Yêu cầu | Actors |
|----|---------|--------|
| FR-09 | Hệ thống cho phép khách hàng (CUSTOMER) tạo đơn hàng mới | Customer |
| FR-10 | Hệ thống cho phép khách hàng xem danh sách đơn hàng của chính họ | Customer |
| FR-11 | Hệ thống cho phép nhân viên (STAFF/MANAGER) xem tất cả đơn hàng | Staff, Manager |
| FR-12 | Hệ thống cho phép nhân viên (STAFF/MANAGER) cập nhật trạng thái đơn hàng | Staff, Manager |
| FR-13 | Mỗi đơn hàng có thể chứa nhiều sản phẩm (Order Items) | - |

#### 3.2.4 Module Người dùng (Users)

| Mã | Yêu cầu | Actors |
|----|---------|--------|
| FR-14 | Hệ thống cho phép MANAGER xem danh sách tất cả người dùng | Manager |
| FR-15 | Hệ thống cho phép MANAGER xem chi tiết thông tin người dùng | Manager |
| FR-16 | Hệ thống cho phép MANAGER cập nhật vai trò (role) cho nhân viên | Manager |

#### 3.2.5 Module Báo cáo (Revenue)

| Mã | Yêu cầu | Actors |
|----|---------|--------|
| FR-17 | Hệ thống cho phép MANAGER xem thống kê doanh thu theo ngày | Manager |
| FR-18 | Hệ thống cho phép MANAGER xem thống kê doanh thu theo tháng | Manager |

### 3.3 Non-Functional Requirements

| Mã | Yêu cầu | Mô tả |
|----|---------|-------|
| NFR-01 | Hiệu năng (Performance) | API phải đáp ứng được 10,000 request đồng thời với thời gian phản hồi trung bình < 500ms |
| NFR-02 | Bảo mật (Security) | Mật khẩu phải được mã hóa BCrypt. JWT token phải có thời gian sống giới hạn (24h). API Admin phải được bảo vệ bởi RBAC |
| NFR-03 | Toàn vẹn dữ liệu (Integrity) | Số lượng tồn kho không được âm. Giá tiền phải > 0. Số lượng mua phải > 0 |
| NFR-04 | Scalability | Database thiết kế chuẩn hóa, tránh N+1 Query. Có thể mở rộng bằng cách thêm read replicas |
| NFR-05 | Availability | Hệ thống hoạt động 24/7, downtime tối đa 1 giờ/tháng |
| NFR-06 | Maintainability | Source code tuân thủ Clean Code, Layered Architecture (Controller - Service - Repository) |
| NFR-07 | Error Handling | Lỗi phải được trả về dưới dạng JSON cấu trúc { status, error, message, timestamp } |

### 3.4 API Endpoints Summary

#### Public Endpoints (không cần xác thực)

| Method | Endpoint | Mô tả |
|--------|----------|-------|
| POST | /api/v1/auth/signup | Đăng ký tài khoản |
| POST | /api/v1/auth/login | Đăng nhập |
| GET | /api/v1/public/products | Danh sách sản phẩm |
| GET | /api/v1/public/products/{id} | Chi tiết sản phẩm |
| GET | /api/v1/public/products/category/{category} | Sản phẩm theo danh mục |

#### Admin Endpoints (yêu cầu xác thực + phân quyền)

| Method | Endpoint | Role | Mô tả |
|--------|----------|------|-------|
| POST | /api/v1/admin/products | STAFF/MANAGER | Thêm sản phẩm |
| PUT | /api/v1/admin/products/{id} | STAFF/MANAGER | Sửa sản phẩm |
| DELETE | /api/v1/admin/products/{id} | STAFF/MANAGER | Xóa sản phẩm |
| GET | /api/v1/admin/users | MANAGER | Danh sách user |
| GET | /api/v1/admin/users/{id} | MANAGER | Chi tiết user |
| PUT | /api/v1/admin/users/{id}/roles | MANAGER | Phân quyền |
| GET | /api/v1/admin/revenue/daily | MANAGER | Doanh thu ngày |
| GET | /api/v1/admin/revenue/monthly | MANAGER | Doanh thu tháng |

#### Order Endpoints (yêu cầu xác thực)

| Method | Endpoint | Role | Mô tả |
|--------|----------|------|-------|
| POST | /api/v1/orders | CUSTOMER | Tạo đơn hàng |
| GET | /api/v1/orders/my-orders | CUSTOMER | Đơn hàng của tôi |
| GET | /api/v1/orders/{id} | CUSTOMER/STAFF/MANAGER | Chi tiết đơn hàng |
| GET | /api/v1/orders/admin/all | STAFF/MANAGER | Tất cả đơn hàng |
| PUT | /api/v1/orders/admin/{id}/status | STAFF/MANAGER | Cập nhật trạng thái |

### 3.5 Database Design

#### Entity Relationship Diagram (Mermaid)

```mermaid
erDiagram
    USERS ||--o{ ORDERS : "có nhiều"
    USERS }o--|| USER_ROLES : "có"
    ROLES ||--o{ USER_ROLES : "gán cho"
    ORDERS ||--|{ ORDER_ITEMS : "chứa"
    PRODUCTS ||--o{ ORDER_ITEMS : "được mua trong"

    USERS {
        bigint id PK
        varchar username UK
        varchar email UK
        varchar password
        varchar full_name
        varchar phone
        varchar address
        boolean active
        timestamp created_at
        timestamp updated_at
    }

    ROLES {
        int id PK
        varchar name UK
    }

    USER_ROLES {
        bigint user_id FK
        int role_id FK
    }

    PRODUCTS {
        bigint id PK
        varchar name
        text description
        decimal price
        int stock_quantity
        varchar category
        varchar image_url
        timestamp created_at
        timestamp updated_at
    }

    ORDERS {
        bigint id PK
        bigint user_id FK
        timestamp order_date
        decimal total_amount
        varchar status
    }

    ORDER_ITEMS {
        bigint id PK
        bigint order_id FK
        bigint product_id FK
        int quantity
        decimal unit_price
        decimal subtotal
    }
```

#### Use Case Diagram (Mermaid)

```mermaid
graph TD
    subgraph Actors
        C[Customer]
        S[Staff]
        M[Manager]
    end

    subgraph "Hệ thống TechNova Shop"
        UC1[Đăng ký tài khoản]
        UC2[Đăng nhập]
        UC3[Xem sản phẩm]
        UC4[Thêm vào giỏ hàng]
        UC5[Thanh toán/Đặt hàng]
        UC6[Quản lý sản phẩm - CRUD]
        UC7[Xem thống kê doanh thu]
        UC8[Phân quyền nhân viên]
        UC9[Xem đơn hàng]
        UC10[Cập nhật trạng thái đơn hàng]
    end

    C --> UC1
    C --> UC2
    C --> UC3
    C --> UC4
    C --> UC5
    C --> UC9

    S --> UC2
    S --> UC6
    S --> UC9
    S --> UC10

    M --> UC2
    M --> UC6
    M --> UC7
    M --> UC8
    M --> UC9
    M --> UC10
```

---

## 4. Appendices

### 4.1 Vấn đề N+1 Query và Giải pháp

#### Mô tả vấn đề:
Khi truy vấn danh sách đơn hàng (Order), mỗi đơn hàng có nhiều OrderItem và thuộc về một User. Nếu dùng FetchType.LAZY và truy cập items hoặc user trong vòng lặp, sẽ phát sinh N+1 câu truy vấn (1 câu cho Order, N câu cho Items).

#### Giải pháp:
Sử dụng `@EntityGraph` trong Repository để chỉ định rõ các quan hệ cần fetch trong cùng một câu truy vấn JOIN:

```java
@Repository
public interface OrderRepository extends JpaRepository<Order, Long> {
    
    @EntityGraph(attributePaths = {"items", "items.product", "user"})
    List<Order> findAll();
    
    @EntityGraph(attributePaths = {"items", "items.product", "user"})
    Optional<Order> findById(Long id);
    
    @EntityGraph(attributePaths = {"items", "items.product"})
    List<Order> findByUserId(Long userId);
}
```

### 4.2 Kiến trúc Hệ thống (Layered Architecture)

```
[Controller Layer] --> [DTO] --> [Service Layer] --> [Repository Layer] --> [Database]
                                  |
                                  v
                            [Exception Handler]
```

### 4.3 Mô hình Bảo mật

```
Client Request
    |
    v
[JwtAuthFilter] --> Kiểm tra JWT token
    |
    +-- Không có token --> 401 Unauthorized (JSON)
    |
    +-- Token hết hạn --> 401 Unauthorized (JSON)
    |
    +-- Token hợp lệ --> Set SecurityContext
            |
            v
    [SecurityConfig] --> Kiểm tra Role
            |
            +-- Không đủ quyền --> 403 Forbidden (JSON)
            |
            +-- Đủ quyền --> Cho phép truy cập API
```

### 4.4 Request/Response Examples

**Đăng ký thành công:**
```json
POST /api/v1/auth/signup
{
    "username": "nguyenvana",
    "email": "nguyenvana@email.com",
    "password": "password123",
    "fullName": "Nguyễn Văn A",
    "phone": "0912345678",
    "address": "Hà Nội"
}
Response 200:
{
    "message": "User registered successfully"
}
```

**Lỗi 401 - Unauthorized:**
```json
{
    "status": 401,
    "error": "Unauthorized",
    "message": "Full authentication is required to access this resource",
    "timestamp": "2024-01-01T12:00:00"
}
```

**Lỗi 403 - Forbidden:**
```json
{
    "status": 403,
    "error": "Forbidden",
    "message": "Access Denied: You don't have permission to access this resource",
    "timestamp": "2024-01-01T12:00:00"
}
```

---

*Tài liệu SRS này được tạo với sự hỗ trợ của AI (Prompt Engineering) và hoàn thiện bởi đội ngũ phát triển.*
