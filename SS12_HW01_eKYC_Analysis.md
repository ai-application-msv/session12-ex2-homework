# Tài liệu Đặc tả Yêu cầu Phần mềm (Software Requirements Specification - SRS)
## Hệ thống định danh khách hàng điện tử (eKYC System)

---

## Phần 1: Introduction (Giới thiệu)

### 1.1 Purpose (Mục đích)
Tài liệu này cung cấp đặc tả yêu cầu phần mềm chi tiết cho hệ thống định danh khách hàng điện tử (eKYC - Electronic Know Your Customer). Mục đích của tài liệu là định nghĩa rõ ràng các yêu cầu chức năng, phi chức năng, và cấu trúc dữ liệu của hệ thống, làm cơ sở cho quá trình thiết kế, phát triển và kiểm thử.

### 1.2 Scope (Phạm vi)
Hệ thống eKYC cho phép người dùng tự động đăng ký và xác thực tài khoản trực tuyến thông qua ứng dụng di động hoặc web. Hệ thống bao gồm các chức năng cốt lõi:
- Đăng ký tài khoản ban đầu.
- Tải lên và trích xuất thông tin từ giấy tờ tùy thân (Căn cước công dân - CCCD) thông qua công nghệ OCR (Optical Character Recognition).
- Xác thực thực thể sống (Liveness Detection) và đối chiếu khuôn mặt với ảnh trên CCCD.
- Tự động kích hoạt tài khoản sau khi quá trình xác thực hoàn tất hợp lệ.

### 1.3 Definitions & Acronyms (Định nghĩa và Viết tắt)
- **eKYC (Electronic Know Your Customer):** Quy trình nhận biết và xác minh danh tính khách hàng bằng phương thức điện tử.
- **OCR (Optical Character Recognition):** Công nghệ nhận dạng ký tự quang học, dùng để trích xuất văn bản từ hình ảnh.
- **Liveness Detection:** Công nghệ xác định người đang thao tác là thực thể sống (không phải ảnh chụp, video, hay mặt nạ).
- **CCCD (Căn cước công dân):** Thẻ căn cước công dân (hoặc CMND/Hộ chiếu).
- **Face Matching:** Công nghệ so sánh khuôn mặt giữa ảnh tự chụp và ảnh trên giấy tờ tùy thân.
- **SRS (Software Requirements Specification):** Tài liệu đặc tả yêu cầu phần mềm.

---

## Phần 2: Overall Description (Mô tả tổng quan)

### 2.1 Product Perspective (Góc nhìn sản phẩm)
Hệ thống eKYC được xây dựng như một dịch vụ độc lập (microservice) hoặc một module cốt lõi tích hợp vào hệ thống Core Banking / hệ thống quản lý người dùng hiện tại của tổ chức. Hệ thống sẽ giao tiếp với các dịch vụ OCR và Liveness AI (nội bộ hoặc bên thứ ba) thông qua API để xử lý ảnh và trích xuất dữ liệu.

### 2.2 User Classes (Các nhóm người dùng)
- **Khách hàng (Customer/End-user):** Người dùng cuối thao tác trên ứng dụng (Web/App) để thực hiện quá trình định danh và đăng ký tài khoản.
- **Quản trị viên (Admin/Operator):** Nhân viên vận hành có quyền truy cập hệ thống quản trị để xem lịch sử eKYC, xử lý các trường hợp cần duyệt thủ công (Manual Review) và quản lý tài khoản.
- **Hệ thống (System/Service):** Các hệ thống bên ngoài gọi API của hệ thống eKYC để kiểm tra trạng thái định danh của khách hàng.

### 2.3 Constraints (Các ràng buộc)
- Dữ liệu cá nhân và hình ảnh phải được mã hóa trước khi lưu trữ để tuân thủ luật bảo vệ dữ liệu cá nhân.
- Yêu cầu môi trường có kết nối mạng ổn định để truyền tải hình ảnh và video/luồng xử lý liveness.
- Các API bên thứ ba (nếu có) phải có thời gian phản hồi (latency) thấp để không làm gián đoạn trải nghiệm người dùng.

---

## Phần 3: Specific Functional Requirements (Yêu cầu chức năng chi tiết)

### 3.1 Module 1: Đăng ký (Registration)
- **Input:** 
  - Số điện thoại hoặc Email.
  - Mật khẩu đăng ký.
  - Mã OTP xác thực (gửi qua SMS/Email).
- **Processing:**
  - Hệ thống kiểm tra tính hợp lệ của Số điện thoại/Email (đúng định dạng, chưa từng được đăng ký).
  - Sinh mã OTP và gửi đến người dùng.
  - Xác thực mã OTP người dùng nhập vào.
  - Lưu thông tin khởi tạo tài khoản vào cơ sở dữ liệu với trạng thái `PENDING_KYC`.
- **Output:** 
  - Thông báo đăng ký cơ bản thành công.
  - Chuyển hướng người dùng sang bước eKYC (chụp ảnh giấy tờ).

### 3.2 Module 2: Upload & Đọc CCCD OCR (ID Card Upload & OCR Extraction)
- **Input:** 
  - Hình ảnh mặt trước của CCCD.
  - Hình ảnh mặt sau của CCCD.
- **Processing:**
  - Kiểm tra chất lượng ảnh (độ sáng, độ mờ, có bị lóa sáng, có bị cắt góc hay không).
  - Gửi hình ảnh qua OCR Engine để trích xuất dữ liệu.
  - Kiểm tra tính giả mạo của giấy tờ (Fake ID detection) - kiểm tra vi mạch (nếu là CCCD gắn chip), các dấu hiệu chỉnh sửa ảnh, photocopy.
  - Trích xuất các trường thông tin: Số CCCD, Họ tên, Ngày sinh, Giới tính, Quê quán, Nơi thường trú, Ngày hết hạn.
  - Lưu thông tin trích xuất tạm thời và ảnh vào kho lưu trữ an toàn.
- **Output:**
  - Trả về các thông tin text đã trích xuất lên màn hình để người dùng kiểm tra và xác nhận.
  - Thông báo lỗi nếu ảnh không đạt yêu cầu (mờ, lóa, giấy tờ không hợp lệ).

### 3.3 Module 3: Xác thực khuôn mặt Liveness (Face Liveness & Matching)
- **Input:** 
  - Hình ảnh chân dung tự chụp (Selfie) hoặc luồng Video/chuỗi ảnh từ camera trước của thiết bị.
  - Dữ liệu hình ảnh khuôn mặt được cắt ra từ thẻ CCCD (từ Module 2).
- **Processing:**
  - **Liveness Detection:** Phân tích hình ảnh/video để đảm bảo người thao tác là người thật (phát hiện mắt chớp, cử động đầu, hoặc sử dụng công nghệ 3D/AI phân tích kết cấu da, chống spoofing).
  - **Face Matching:** Trích xuất vector đặc trưng (face embeddings) của ảnh Selfie và ảnh trên CCCD.
  - Tính toán độ tương đồng (Similarity score) giữa hai khuôn mặt.
  - So sánh điểm số với ngưỡng chấp nhận (Threshold) cấu hình trước (ví dụ: > 85%).
- **Output:**
  - Kết quả xác thực (PASS / FAIL).
  - Thông báo hướng dẫn người dùng thử lại nếu Liveness thất bại hoặc Face Match thấp.

### 3.4 Module 4: Kích hoạt tài khoản (Account Activation)
- **Input:** 
  - Trạng thái tổng hợp của các bước: Xác thực OTP, OCR thành công, Liveness & Matching thành công.
  - Xác nhận điều khoản sử dụng của người dùng.
- **Processing:**
  - Hệ thống tổng hợp toàn bộ hồ sơ eKYC của khách hàng.
  - Cập nhật trạng thái người dùng từ `PENDING_KYC` sang `ACTIVE`.
  - Phân quyền (Role) tương ứng cho tài khoản đã xác thực.
  - Ghi log audit toàn bộ quá trình định danh.
- **Output:**
  - Thông báo tạo tài khoản và định danh thành công.
  - Mở khóa các tính năng của ứng dụng cho người dùng.

---

## Phần 4: Non-Functional Requirements (Yêu cầu phi chức năng)

### 4.1 Security (Bảo mật)
- **Mã hóa dữ liệu:** Toàn bộ dữ liệu nhạy cảm (thông tin cá nhân, ảnh CCCD, ảnh selfie) phải được mã hóa khi lưu trữ (Data at Rest) bằng AES-256 và khi truyền tải (Data in Transit) bằng TLS 1.2 trở lên.
- **Xác thực và Phân quyền:** Các API liên quan đến eKYC phải được bảo vệ bằng cơ chế xác thực mạnh (OAuth 2.0 / JWT). Chỉ người dùng sở hữu phiên (session) mới được quyền upload ảnh cho hồ sơ của mình.
- **Chống tấn công:** Hệ thống cần có cơ chế Rate Limiting để ngăn chặn các cuộc tấn công Brute-force vào API gửi OTP và API upload hình ảnh.
- **Audit Logging:** Mọi thao tác truy cập dữ liệu eKYC của người dùng hoặc Admin phải được ghi log (thời gian, IP, hành động, kết quả) không thể xóa để phục vụ thanh tra.

### 4.2 Performance (Hiệu năng)
- **Thời gian phản hồi (Response Time):** 
  - Quá trình xử lý OCR phải hoàn thành trong thời gian tối đa 3 giây/ảnh.
  - Quá trình Liveness và Face Matching phải hoàn thành trong thời gian tối đa 2 giây.
- **Khả năng mở rộng (Scalability):** Hệ thống phải có khả năng tự động mở rộng (Auto-scaling) để xử lý tối thiểu 1.000 yêu cầu eKYC đồng thời (Concurrent users) trong các khung giờ cao điểm.
- **Tối ưu băng thông:** Ứng dụng client (App/Web) tự động nén hình ảnh xuống dung lượng < 2MB trước khi gửi lên server mà không làm giảm đáng kể chất lượng nhận dạng.

### 4.3 Availability (Tính sẵn sàng)
- **Uptime:** Hệ thống phải đảm bảo thời gian hoạt động ổn định đạt 99.9% (Tối đa downtime ~43.2 phút/tháng).
- **Dự phòng (Redundancy):** Triển khai kiến trúc Multi-AZ (Nhiều vùng sẵn sàng) để tự động failover (chuyển đổi dự phòng) khi một node hoặc datacenter gặp sự cố.
- **Bảo trì:** Các bản cập nhật mô hình AI OCR hoặc Liveness phải được thực hiện theo phương pháp Zero-downtime deployment (ví dụ: Blue-Green Deployment).

---

## Phần 5: Visual Diagram (Biểu đồ trực quan)

### 5.1 Use Case Diagram (Biểu đồ Usecase)
Biểu đồ mô tả các tương tác của người dùng với hệ thống eKYC.

```mermaid
usecaseDiagram
    actor KhachHang as "Khách hàng"
    actor Admin as "Quản trị viên"
    actor SMS_Gateway as "SMS Gateway"

    package "eKYC System" {
        usecase UC1 as "Đăng ký tài khoản"
        usecase UC2 as "Thực hiện eKYC"
        usecase UC3 as "Upload CCCD"
        usecase UC4 as "Chụp ảnh Selfie (Liveness)"
        usecase UC5 as "Nhập mã OTP"
        usecase UC6 as "Kiểm duyệt thủ công (Manual Review)"
        usecase UC7 as "Xem lịch sử eKYC"
    }

    KhachHang --> UC1
    KhachHang --> UC2
    Admin --> UC6
    Admin --> UC7

    UC1 ..> UC5 : <<include>>
    UC2 ..> UC3 : <<include>>
    UC2 ..> UC4 : <<include>>
    
    UC6 ..> UC2 : <<extend>>
    
    UC5 -- SMS_Gateway
```

### 5.2 Entity Relationship Diagram (ERD)
Biểu đồ thể hiện cấu trúc cơ sở dữ liệu để lưu trữ thông tin người dùng và hồ sơ eKYC.

```mermaid
erDiagram
    USERS ||--o{ EKYC_RECORDS : "has"
    
    USERS {
        uuid id PK "Khóa chính, UUID"
        varchar phone_number "Số điện thoại, Unique"
        varchar email "Email, có thể null"
        varchar password_hash "Mật khẩu đã mã hóa"
        varchar status "PENDING, ACTIVE, LOCKED"
        boolean is_active "Trạng thái hoạt động, Soft delete"
        datetime created_at "Ngày tạo"
        datetime updated_at "Ngày cập nhật"
    }

    EKYC_RECORDS {
        uuid record_id PK "Khóa chính, UUID"
        uuid user_id FK "Khóa ngoại liên kết USERS"
        varchar id_card_number "Số CCCD"
        varchar full_name "Họ và tên"
        date date_of_birth "Ngày sinh"
        varchar gender "Giới tính"
        varchar address "Địa chỉ thường trú"
        varchar id_card_front_url "Link ảnh mặt trước"
        varchar id_card_back_url "Link ảnh mặt sau"
        varchar selfie_url "Link ảnh chân dung"
        decimal liveness_score "Điểm Liveness (0-100)"
        decimal face_match_score "Điểm Face Match (0-100)"
        varchar verification_status "APPROVED, REJECTED, MANUAL_REVIEW"
        text rejection_reason "Lý do từ chối (nếu có)"
        boolean is_deleted "Trạng thái xóa mềm"
        datetime created_at "Ngày thực hiện eKYC"
        datetime updated_at "Ngày cập nhật"
    }
```
