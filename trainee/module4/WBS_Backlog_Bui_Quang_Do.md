# 📋 HỆ THỐNG COFFEE GO - BACKLOG CONFIGURATION & TICKETS SETUP

* **Dự án:** COFFEE GO (Hệ thống đặt chỗ & gọi món online)
* **Đường dẫn lưu trữ nộp bài:** trainee/module4/WBS_Backlog_Bui_Quang_Do.md
* **Mô hình phát triển:** V-Model (Waterfall)
* **Vai trò thực hiện:** Bridge Software Engineer (BrSE)

---

## PHẦN I: KHỞI TẠO DANH SÁCH MÀN HÌNH
SCREEN-LIST.md*

### 1. Quy chuẩn cấu trúc:
* **Màn hình Khách hàng (User screen):** Sử dụng Unique ID định dạng U[NN].
* **Màn hình Quản lý (Admin/Store Manager screen):** Sử dụng Unique ID định dạng A[NN].
* **Định dạng tên Node thiết kế trong file Pencil (.pen):** [MODULE]_[SCREEN_ID]_[SCREEN_NAME].

### 2. Bảng đăng ký màn hình hệ thống:

| STT | Module | Screen ID | Tên màn hình (Screen Name) | Phân quyền truy cập | Tên Node tương ứng trong file (.pen) |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **1** | **AUTH** | AUTH_U01 | Màn hình Nhập Số Điện Thoại | Khách hàng (Customer) | [AUTH]_[AUTH_U01]_[LoginPhone] |
| **2** | **AUTH** | AUTH_U02 | Màn hình Xác Thực Mã OTP | Khách hàng (Customer) | [AUTH]_[AUTH_U02]_[OTPVerification] |
| **3** | **AUTH** | AUTH_A01 | Màn hình Đăng Nhập Hệ Thống Quản Lý | Quản lý (Store Manager) | [AUTH]_[AUTH_A01]_[AdminLogin] |
| **4** | **BOOK** | BOOK_U03 | Màn hình Sơ Đồ Bàn & Khung Giờ | Khách hàng (Customer) | [BOOK]_[BOOK_U03]_[SeatSelection] |
| **5** | **BOOK** | BOOK_U04 | Màn hình Xác Nhận Thông Tin Đặt Bàn | Khách hàng (Customer) | [BOOK]_[BOOK_U04]_[BookingConfirmation] |
| **6** | **MENU** | MENU_U05 | Màn hình Thực Đơn & Bộ Lọc Danh Mục | Khách hàng (Customer) | [MENU]_[MENU_U05]_[MenuDashboard] |
| **7** | **MENU** | MENU_U06 | Màn hình Tùy Chọn Thêm (Đá/Đường/Ghi chú) | Khách hàng (Customer) | [MENU]_[MENU_U06]_[ItemCustomization] |
| **8** | **CART** | CART_U07 | Màn hình Chi Tiết Giỏ Hàng | Khách hàng (Customer) | [CART]_[CART_U07]_[CartDetail] |
| **9** | **PAY** | PAY_U08 | Màn hình Kiểm Tra & Lựa Chọn Cổng Thanh Toán | Khách hàng (Customer) | [PAY]_[PAY_U08]_[CheckoutPayment] |
| **10**| **PAY** | PAY_U09 | Màn hình Hiển Thị Biên Lai Điện Tử | Khách hàng (Customer) | [PAY]_[PAY_U09]_[DigitalReceipt] |
| **11**| **DASH** | DASH_A02 | Màn hình Dashboard Quản Lý Đơn Đặt (Real-time) | Quản lý (Store Manager) | [DASH]_[DASH_A02]_[OrderDashboard] |
| **12**| **DASH** | DASH_A03 | Màn hình Chi Tiết & Chuyển Trạng Thái Đơn Hàng | Quản lý (Store Manager) | [DASH]_[DASH_A03]_[OrderDetail] |

---

## PHẦN II: CHI TIẾT TICKET BACKLOG FEATURE

### [PARENT TICKET] GTask-002: Chức năng Tìm kiếm & Đặt bàn (Seat Booking)
* **Module:** Booking
* **Priority:** MUST HAVE
* **Sprint:** Sprint 2
* **Status:** To Do
* **Story Point:** 5
* **Screen ID:** BOOK_U03, BOOK_U04

#### 1. USER STORY:
> "As a Coffee Go Customer, I want to view a real-time visual seat map and choose my preferred table and time slot online, so that I can secure my favorite spot without waiting at the cafe."

#### 2. TỔNG HỢP OUTPUT PATHS CHÍNH XÁC (GIT REPOSITORY):
* **BA:** docs/specs/BA-Spec-SeatBooking.md
* **Design:** Node BOOK_U03_SeatSelection & BOOK_U04_BookingConfirmation tại docs/design/index.pen
* **FE:** Thư mục src/frontend/pages/booking/
* **BE:** File docs/arch/API-Spec.md#SeatBooking, file docs/arch/DB-Schema.sql và thư mục src/backend/controllers/booking/
* **Test:** File docs/test/TestPlan-SeatBooking.md

---

### [CHILD TASK 1] GTask-002_BA: Viết tài liệu nghiệp vụ Tìm kiếm & Đặt bàn
* **Loại:** BA Task
* **Assignee:** Business Analyst (BA)
* **Đầu ra mong muốn (Output Path):** docs/specs/BA-Spec-SeatBooking.md

#### TIÊU CHÍ NGHIỆM THU:
* [ ] Có đầy đủ cấu trúc User Story và mô tả chi tiết tất cả các luồng nghiệp vụ: Luồng chuẩn (Happy path), Luồng thay thế (Alternative path), Luồng ngoại lệ (Exception path).
* [ ] Quy định cụ thể logic khóa giữ bàn tạm thời (Locking time) trong vòng 10 phút kể từ lúc khách bấm chọn.
* [ ] Quy định cụ thể điều kiện và cơ chế tự động giải phóng bàn, hủy đơn đặt nếu khách hàng quá hạn thanh toán.
* [ ] Tài liệu được lưu trữ đúng cấu trúc thư mục quy định và được Product Owner phê duyệt thông qua Git Pull Request.

---

### [CHILD TASK 2] GTask-002_Design: Thiết kế UI Sơ đồ bàn & Xác nhận đặt bàn
* **Loại:** Design Task
* **Assignee:** UI/UX Designer
* **Đầu ra mong muốn (Output Path):** Cập nhật cấu trúc các Node liên quan tại tệp tin docs/design/index.pen

#### TIÊU CHÍ NGHIỆM THU:
* [ ] Thiết kế trực quan toàn bộ giao diện dựa trên file cấu trúc Pencil (.pen), tuyệt đối không chèn liên kết Figma ngoài hệ thống.
* [ ] Đặt tên Node khớp chính xác mã định danh màn hình đã đăng ký: [BOOK]_[BOOK_U03]_[SeatSelection] và [BOOK]_[BOOK_U04]_[BookingConfirmation].
* [ ] Thể hiện rõ ràng quy chuẩn phối màu trạng thái bàn: Bàn trống (Màu xanh), Bàn đã được đặt (Màu đỏ), Bàn đang được người dùng click chọn (Màu vàng).
* [ ] Đảm bảo thiết kế giao diện hỗ trợ khả năng hiển thị tương thích tốt (Responsive) cho cả Web và Mobile.

---

### [CHILD TASK 3] GTask-002_FE: Phát triển giao diện Chọn bàn & Xác nhận đặt chỗ
* **Loại:** FE Task
* **Assignee:** Frontend Developer (FE Dev)
* **Đầu ra mong muốn (Output Path):** Thư mục mã nguồn src/frontend/pages/booking/

#### TIÊU CHÍ NGHIỆM THU:
* [ ] Xây dựng mã nguồn giao diện hiển thị chính xác theo đúng thiết kế UI trong file docs/design/index.pen.
* [ ] Tích hợp thành công API lấy thông tin danh sách sơ đồ trạng thái bàn thời gian thực và API gửi yêu cầu đặt chỗ thành công.
* [ ] Xử lý mượt mà các hiệu ứng đồ họa (Animation) khi người dùng click tương tác chọn bàn.
* [ ] Phát triển bộ đếm ngược thời gian giữ chỗ (10 phút) hiển thị trực quan phía giao diện người dùng.

---

### [CHILD TASK 4] GTask-002_BE: Phát triển API trạng thái bàn & Giữ chỗ tạm thời
* **Loại:** BE Task
* **Assignee:** Backend Developer (BE Dev)
* **Đầu ra mong muốn (Output Path):**
  * **Tài liệu API:** docs/arch/API-Spec.md#SeatBooking
  * **Mã nguồn Backend:** Thư mục src/backend/controllers/booking/
  * **Cơ sở dữ liệu:** Cập nhật script khởi tạo bảng dữ liệu tables, bookings tại file docs/arch/DB-Schema.sql

#### TIÊU CHÍ NGHIỆM THU:
* [ ] Lập trình hoàn chỉnh các API Endpoints theo đúng đặc tả, cập nhật thông số vào file docs/arch/API-Spec.md.
* [ ] Giải quyết triệt để bài toán tranh chấp dữ liệu đồng thời (Concurrency Control) bằng cơ chế Locking phù hợp khi có nhiều khách hàng cùng thao tác đặt chung một mã bàn tại một thời điểm.
* [ ] Ứng dụng Redis cache để quản lý cơ chế thiết lập thời hạn khóa giữ bàn tạm thời (TTL) trong vòng 10 phút.
* [ ] Thiết lập thành công hệ thống tác vụ chạy ngầm (Cron Job) tự động kiểm tra và chuyển đổi trạng thái bàn về "Trống" nếu quá thời gian giữ bàn quy định mà giao dịch chưa hoàn tất.

---

### [CHILD TASK 5] GTask-002_Test: Lập kịch bản & Kiểm thử tính năng Đặt bàn
* **Loại:** Test Task
* **Assignee:** Quality Control / Tester (QC)
* **Đầu ra mong muốn (Output Path):** File tài liệu kịch bản docs/test/TestPlan-SeatBooking.md

#### TIÊU CHÍ NGHIỆM THU:
* [ ] Xây dựng hoàn chỉnh file tài liệu kế hoạch và danh sách kịch bản kiểm thử, bao phủ tối thiểu ít nhất 20 Test Cases chi tiết.
* [ ] Bộ kịch bản test phải bao quát toàn diện các mảng kiểm thử giao diện hiển thị (UI), kiểm thử luồng chức năng nghiệp vụ (Functional) và kiểm thử tải nhẹ xử lý đồng thời (Concurrency).
* [ ] Thực hiện chạy thử nghiệm hệ thống, ghi nhận mã lỗi và phối hợp sửa lỗi với Dev đảm bảo tỷ lệ Pass đạt mức tối thiểu > 95%.
* [ ] Đóng ticket khi hệ thống hoàn toàn sạch bóng các lỗi nghiêm trọng, không còn tồn đọng bất kỳ Bug nào ở mức độ nguy hiểm cao (Blocker hoặc Critical).