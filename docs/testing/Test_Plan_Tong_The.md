# KẾ HOẠCH KIỂM THỬ TỔNG THỂ (MASTER TEST PLAN)

**Dự án:** Hệ thống Quản lý Phòng Gym (`Gym-Management-Web-master`)  
**Phiên bản tài liệu:** `1.2` *(Đã duyệt Giai đoạn 1; cập nhật xác minh môi trường & quyết định quản trị ngày `20/12/2026`)*  
**Ngày lập:** `20/12/2026`  
**Cập nhật lần cuối:** `20/12/2026`  
**Người tổng hợp:** Thành viên 1 – Nhóm trưởng (QA Lead)  
**Phạm vi phối hợp:** Thành viên 1 (`TV1`), Thành viên 2 (`TV2`), Thành viên 3 (`TV3`)  
**Trạng thái hiện tại:** Đã duyệt hồ sơ Giai đoạn 1 (`145` TC: `P1: 24 | P2: 85 | P3: 29 | P4: 7`). Đang ở **Giai đoạn 2 – Kiểm tra an toàn môi trường** (toàn bộ `145` TC vẫn `Not Run`).

---

## 1. Mục tiêu kiểm thử

1. Xác minh toàn bộ các chức năng thực tế hiện có trong mã nguồn dự án hoạt động đúng yêu cầu nghiệp vụ trên cả 3 phân hệ: **Quản trị/RBAC/CSDL (TV1)**, **Client/Hội viên/Gói tập/Giỏ hàng/Đơn hàng/Thanh toán (TV2)** và **Lịch tập/Doanh thu/Báo cáo/Sản phẩm/Dịch vụ/Tích hợp (TV3)**.
2. Phát hiện sớm các lỗi logic nghiệp vụ, lỗ hổng phân quyền/bảo mật cơ bản, sai lệch tính toán tiền/tồn kho/doanh thu và lỗi toàn vẹn cơ sở dữ liệu (PK/FK/UNIQUE/ENUM/dữ liệu mồ côi).
3. Xây dựng bộ hồ sơ kiểm thử **thống nhất, truy xuất được 100%** giữa `Test Case` $\leftrightarrow$ `Mã nguồn kiểm thử tự động` $\leftrightarrow$ `Evidence` $\leftrightarrow$ `Defect`, đủ độ tin cậy để trình bày trước hội đồng.
4. Giữ nguyên tính trung thực trong báo cáo: **không suy đoán chức năng chưa có**, **không tự tạo kết quả Pass hoặc Evidence**, **không đánh đồng tỷ lệ Test Case Pass với Code Coverage**.

---

## 2. Phạm vi kiểm thử (In-Scope)

| Thành viên | Mã nhóm | Module / Chức năng thực tế trong mã nguồn | Số lượng TC |
|---|---|---|---:|
| **TV1 (Nhóm trưởng)** | `AUTH` | Đăng nhập, đăng xuất, khóa tài khoản, bảo vệ phiên & trang điều hướng Admin (`admin/login.php`, `admin/logout.php`, `includes/auth.php`, `admin/layout/header.php`) | 6 |
| **TV1** | `USER` | Quản lý tài khoản hệ thống (`admin/users.php`, `admin/process/user_management.php`) | 6 |
| **TV1** | `MEM` | Quản lý hội viên & module menu Hội viên (`admin/members.php`, `member-tiers.php`, `addresses.php`, `member-packages.php`, `process/member_package_*.php`) | 8 |
| **TV1** | `STAFF` | Quản lý nhân viên (`admin/staff.php`, `admin/process/staff_management.php`) | 6 |
| **TV1** | `TRN` | Quản lý huấn luyện viên (`admin/trainers.php`) | 5 |
| **TV1** | `RBAC` | Phân quyền vai trò & ma trận 4 action (`admin/roles.php`, `role_management.php`, `includes/auth_permission.php`, `_permission_guard.php`, `permissions.php`, `update_permission.php`) | 8 |
| **TV1** | `DB` | Cơ sở dữ liệu & toàn vẹn dữ liệu (`database/gym_management.sql` vs MariaDB local, PK/FK/UNIQUE/ENUM/seed/CRUD integrity) | 8 |
| **TV2** | `UI` | Giao diện Client, điều hướng, responsive, Global Search, FAQ Chatbot, badge (`client/layout/*`, `client/index.php`) | 3 |
| **TV2** | `REG` | Đăng ký hội viên (`client/register.php`, `client/ajax/register-process.php`) | 5 |
| **TV2** | `LOGIN` | Đăng nhập, đăng xuất, quên/đặt lại mật khẩu (`client/login.php`, `logout.php`, `forgot-password.php`, `reset-password.php`, `ajax/*`) | 6 |
| **TV2** | `PROF` | Hồ sơ hội viên, hạng/BMI, đổi mật khẩu, sổ địa chỉ (`client/profile.php`, `my-membership.php`, `addresses.php`, `ajax/*`) | 6 |
| **TV2** | `PKG` | Gói tập & gói tập của tôi (`client/packages.php`, `package-register.php`, `my-packages.php`) | 4 |
| **TV2** | `CART` | Giỏ hàng & mã khuyến mãi theo hạng (`client/cart.php`, `ajax/cart-*`, `ajax/apply-promotion.php`, `includes/discount_helper.php`) | 5 |
| **TV2** | `ORD` | Lịch sử, chi tiết, hóa đơn, hủy đơn & gửi đánh giá (`client/order-history.php`, `order-detail.php`, `invoice.php`, `ajax/order-cancel.php`) | 5 |
| **TV2** | `PAY` | Quy trình thanh toán `cash` & `bank_transfer` (`client/checkout.php`, `checkout-process.php`) | 10 |
| **TV3** | `SCH` | Quản lý lịch tập PT, lớp tập nhóm & đặt lịch PT Client (`admin/training-schedules.php`, `admin/classes.php`, `client/pt-booking.php`, `my-schedules.php`) | 12 |
| **TV3** | `REV` | Thống kê doanh thu Dashboard (`admin/dashboard.php`) | 6 |
| **TV3** | `RPT` | Báo cáo Top 5 khách hàng & kiểm tra tính năng xuất báo cáo (`admin/reports.php`) | 6 |
| **TV3** | `PRD` | Quản lý sản phẩm, danh mục, xóa mềm/cứng & nhập kho (`admin/products.php`, `product_edit.php`, `process/product_*.php`, `categories.php`, `import-slips.php`, `check-product-sold.php`) | 12 |
| **TV3** | `SRV` | Quản lý dịch vụ & dịch vụ hội viên (`admin/services.php`, `member_services.php`, `member-services.php`, `client/services.php`) | 8 |
| **TV3** | `INT` | Tích hợp liên module (lớp học, tồn kho, nâng hạng, phiếu xuất, đánh giá SP) & tích hợp AI điểm danh khuôn mặt (`api/face/*`, `admin/face-*.php`, `ai-face-service/*`) | 10 |
| **TỔNG** | **21 module** | **Toàn bộ phạm vi thực tế TV1 (`47`) + TV2 (`44`) + TV3 (`54`)** | **145** |

---

## 3. Ngoài phạm vi kiểm thử (Out-of-Scope)

1. **Giao dịch cổng thanh toán trực tuyến thật (VNPAY, MoMo, thẻ ngân hàng)**: Không có trong mã nguồn thực tế (chỉ tồn tại 2 phương thức `cash` và `bank_transfer`; được xác nhận tại `TC-M2-PAY-010`).
2. **Trang cấu hình hệ thống tổng quát / CRUD phòng ban (`departments`) / xuất báo cáo Excel/PDF tại `admin/reports.php`**: Chưa được triển khai trong mã nguồn (chỉ ghi nhận xác minh hiện trạng ở `TC-M1-AUTH-006` và `TC-M3-RPT-006`).
3. **Kiểm thử tải/hiệu năng quy mô lớn (Load/Stress Testing)** và **Penetration Testing chuyên sâu ngoài phạm vi OWASP cơ bản** (SQLi/XSS/IDOR/bỏ qua xác thực).
4. **Đánh giá độ chính xác mô hình AI nhận diện khuôn mặt (Accuracy/FAR/FRR)** và **Code Coverage (Line/Branch) của PHP** (chưa cài `Xdebug`/`PCOV`; người dùng đã chốt **tạm thời không cài** và ghi nhận `Blocked` do thiếu công cụ đo).
5. **Chỉnh sửa kiến trúc hệ thống hoặc tự sửa lỗi ứng dụng trong quá trình kiểm thử**.

---

## 4. Môi trường kiểm thử dự kiến (Kiểm chứng tại Giai đoạn 2)

| Thành phần | Hiện trạng đã khảo sát | Cấu hình kiểm thử dự kiến |
|---|---|---|
| **Hệ điều hành** | Windows 10 (`10.0.19045-SP0`) | Windows (XAMPP) |
| **Web Server** | **Apache (`:80`, PID `13160`, `httpd.exe`) đang chạy sẵn (`LISTENING`)** — phản hồi `HTTP 200` trên `http://localhost/Gym-Management-Web-master/` | Dùng PHP Built-in Server (`127.0.0.1`) chạy trên bản mirror tạm trỏ DB `gym_management_test` để không sửa mã nguồn gốc và không chạm DB thật |
| **Web Runtime** | PHP `8.2.12` (`mysqli`, `pdo_mysql`, `curl`, `mbstring`, `openssl`, `json`) | PHP `8.2.12` CLI + PHP Built-in Server (`127.0.0.1`) |
| **CSDL** | **MariaDB `10.4.32` (`:3306`, PID `4292`, `mysqld.exe`) đang chạy sẵn (`LISTENING`)**, DB gốc `gym_management` (`46` bảng InnoDB local / `45` bảng trong SQL dump; thiếu `face_profiles` trong SQL dump) | DB kiểm thử **cô lập hoàn toàn**: `gym_management_test` *(chưa tạo – chờ xác nhận GĐ2)*. **Tuyệt đối không ghi/sửa/xóa dữ liệu trên `gym_management`.** |
| **Trình duyệt UI** | Google Chrome `159.0.8154.110`; Microsoft Edge `159.0.4402.55` | Đã duyệt dùng **Chrome 159 & Edge 159** kiểm thử UI/responsive (ghi rõ phiên bản, viewport và Evidence) |
| **Công cụ Auto Test** | Không có `Composer`/`Node.js`. **Có `C:\xampp\php\phpunit.bat` nhưng là bản PEAR PHPUnit cũ (`2001–2013`)** | Dùng **PHP `8.2.12` CLI thuần + `PDO`/`mysqli` + `cURL`** (không phụ thuộc PHPUnit cũ) |
| **Python & AI Service (`:8000`)** | Python global `3.12.10` chưa cài thư viện AI/Excel; **nhưng `ai-face-service/.venv/Scripts/python.exe` đã cài sẵn `flask`, `cv2`, `mediapipe`, `mysql.connector`, `numpy`, `PIL`**. Cổng `8000` chưa chạy | **Chưa bật Flask ngay**; kiểm tra cấu hình/API/dữ liệu mẫu trước; nếu thiếu dữ liệu khuôn mặt mẫu được phép dùng thì ghi `Blocked` |
| **Extension Coverage** | **Không có `Xdebug` / `PCOV`** trong `php -m` | **Đã duyệt:** tạm thời không cài; ghi rõ `Code Coverage: Blocked (thiếu Xdebug/PCOV)`. Không ước lượng giả |

---

## 5. Công cụ & Phương pháp kiểm thử

### 5.1. Công cụ sử dụng
- **Quản lý hồ sơ, Test Case & Defect**: Microsoft Excel (`.xlsx`) và Markdown (`.md`) — gồm `TEST_CASE_TONG_HOP.xlsx`, `DEFECT_LIST.xlsx`, `DEFECT_STATUS_REPORT.md` và thư mục `DEFECT_EVIDENCE/`.
- **Kiểm thử tự động**: PHP `8.2` CLI thuần (PDO/mysqli assertions + cURL HTTP integration tests kèm cookie session thật), chạy lặp lại được (idempotent) và tự ghi log JSON/TXT làm Evidence. *(Do dự án không dùng Composer/Node.js, và `C:\xampp\php\phpunit.bat` là bản PEAR cũ `2001–2013`.)*
- **Kiểm tra CSDL**: `mysql.exe` / PDO truy vấn trực tiếp `INFORMATION_SCHEMA` và dữ liệu bảng trên `gym_management_test`.
- **Quản lý phiên bản**: Git (`cdcb66a`).

### 5.2. Phương pháp kiểm thử
1. **Kiểm thử chức năng (Functional Testing)**: Happy path & luồng thay thế cho từng CRUD/quy trình nghiệp vụ.
2. **Kiểm thử dữ liệu đầu vào & biên (Input Validation & Boundary Value Analysis)**: Bỏ trống, sai định dạng, giá/SL `<= 0`, độ dài tối thiểu/tối đa, ký tự đặc biệt (`'`, Unicode tiếng Việt), vượt tồn kho.
3. **Kiểm thử phân quyền & truy cập trái phép (RBAC & Access Control)**: Kiểm tra quyền Admin/Staff/HLV/Client, 4 hành động `view`/`add`/`edit`/`delete`, truy cập không session, IDOR chéo người dùng.
4. **Kiểm thử toàn vẹn cơ sở dữ liệu (Database Integrity)**: Cấu trúc bảng, PK/FK/UNIQUE/ENUM, dữ liệu mồ côi, transaction rollback, nhất quán sau Thêm/Sửa/Xóa.
5. **Kiểm thử tích hợp (Integration Testing)**: Liên thông giữa Client $\leftrightarrow$ Admin $\leftrightarrow$ DB (giỏ hàng, đơn hàng, tồn kho, doanh thu, hạng hội viên, lớp học, lịch tập, phiếu xuất, AI Face).
6. **Kiểm thử ngoại lệ (Negative & Exception Testing)**: Double submit, dữ liệu giả mạo, upload sai loại/kích thước file, dịch vụ phụ trợ ngoại tuyến.

---

## 6. Tiêu chí bắt đầu và kết thúc (Entry & Exit Criteria)

### 6.1. Entry Criteria (Bắt đầu Giai đoạn thực thi)
- [x] Hoàn tất khảo sát mã nguồn thực tế cho TV1, TV2, TV3.
- [x] Hoàn thiện Test Plan chính thức và bộ `145` Test Case (không trùng lặp, đã chuẩn hóa ID/Evidence).
- [ ] Giai đoạn 2 sẵn sàng: MariaDB hoạt động, DB cô lập `gym_management_test` được nạp thành công và xác minh không trỏ nhầm vào `gym_management`.
- [ ] Giai đoạn 3 sẵn sàng: Bộ script kiểm thử tự động chạy thử thành công và xuất được log Evidence.

### 6.2. Exit Criteria (Kết thúc kiểm thử)
- 100% Test Case trong danh sách `145` TC đều được gán trạng thái thực tế (`Pass` / `Fail` / `Blocked` kèm lý do cụ thể; không còn bỏ sót không giải thích).
- 100% Test Case `Fail` đều có **Defect ID** tương ứng, bước tái hiện, kết quả mong đợi/thực tế và **Evidence thực tế**.
- Đã kiểm tra và đối chiếu số liệu khớp 100% giữa: `02_Test_Cases_Tong_Hop.xlsx`, 3 file Test Case thành viên, `Test Execution Report`, `Test Coverage Report`, `Defect List`, `Defect Status Report` và `Final Test Summary Report`.
- Database gốc `gym_management` còn nguyên vẹn, không bị thay đổi dữ liệu.

---

## 7. Tiêu chí Pass / Fail / Blocked / Not Run

| Trạng thái | Định nghĩa áp dụng bắt buộc |
|---|---|
| **`Pass`** | Đã thực thi thực tế trên môi trường test; **toàn bộ** kết quả mong đợi (phản hồi HTTP/UI/JSON và trạng thái DB sau thao tác) khớp 100%; có Evidence lưu trữ. |
| **`Fail`** | Đã thực thi thực tế nhưng có ít nhất một điểm khác biệt so với kết quả mong đợi, gây lỗi chức năng, sai dữ liệu, hở quyền hoặc lỗi SQL/PHP Fatal. Bắt buộc lập **Defect** kèm Evidence. |
| **`Blocked`** | Không thể thực thi trọn vẹn do thiếu điều kiện môi trường/phụ thuộc ngoài/chức năng chưa được triển khai (ví dụ: AI service thiếu thư viện, không có cổng VNPAY/MoMo, tính năng xuất báo cáo chưa xây dựng). Ghi rõ nguyên nhân cụ thể. |
| **`Not Run`** | Chưa thực thi kiểm thử. (Trạng thái mặc định của toàn bộ `145` Test Case sau Giai đoạn 1.) |

---

## 8. Phân công trách nhiệm & Lịch sử rà soát trùng lặp

### 8.1. Phân công
- **TV1 (Nhóm trưởng)**: Quản lý tiến độ, chốt quy ước ID/Evidence, thiết kế & chạy kiểm thử `AUTH`, `USER`, `MEM`, `STAFF`, `TRN`, `RBAC`, `DB` (`47` TC), kiểm soát DB test và tổng hợp báo cáo chung toàn nhóm.
- **TV2**: Thiết kế & chạy kiểm thử `UI`, `REG`, `LOGIN`, `PROF`, `PKG`, `CART`, `ORD`, `PAY` (`44` TC), bàn giao `Client_Test_Cases.xlsx`, `Client_Automated_Tests`, báo cáo & `Client_Evidence`.
- **TV3**: Thiết kế & chạy kiểm thử `SCH`, `REV`, `RPT`, `PRD`, `SRV`, `INT` (`54` TC), bàn giao `Business_Test_Cases.xlsx`, `Business_Automated_Tests`, báo cáo & `Business_Evidence`.
- **Cả nhóm**: Phối hợp kiểm thử tích hợp luồng AI điểm danh khuôn mặt (`TC-M3-INT-008`..`010`) và rà soát các Defect liên module.

### 8.2. Kết quả rà soát trùng lặp, tính hợp lệ & hiệu chỉnh ở Giai đoạn 1
1. **Đính chính số lượng TC của TV2**: Bản nháp Prompt 2 ghi tiêu đề "48 Test Case" nhưng thực tế có **44 Test Case duy nhất**. Giai đoạn 1 giữ nguyên đầy đủ **44 TC** hợp lệ (`UI:3`, `REG:5`, `LOGIN:6`, `PROF:6`, `PKG:4`, `CART:5`, `ORD:5`, `PAY:10`) và chuẩn hóa số liệu đồng bộ toàn hồ sơ.
2. **Sửa tên bảng sai trong nháp TV3**: `TC-M3-INT-010` bản nháp ghi bảng `face_logs`, đã đối chiếu mã nguồn [admin/face-logs.php](file:///c:/xampp/htdocs/Gym-Management-Web-master/admin/face-logs.php#L49) và [gym_management.sql](file:///c:/xampp/htdocs/Gym-Management-Web-master/database/gym_management.sql#L388) để sửa thành **`face_checkin_logs`**.
3. **Tách ranh giới rõ cho 4 cặp TC có nguy cơ giao thoa**:
   - `TC-M2-PAY-009` (TV2: nhất quán **tổng tiền/giảm giá** giữa Giỏ – Checkout – Hóa đơn – Chi tiết đơn) vs `TC-M3-INT-003` (TV3: **trừ tồn kho 2 lần** Checkout → Admin delivered) vs `TC-M3-INT-006` (TV3: **đồng bộ phiếu xuất kho** Admin).
   - `TC-M2-ORD-005` (TV2: gửi & validate **đánh giá đơn `delivered`** ở `order-history.php`) vs `TC-M3-INT-007` (TV3: lưu & ghi đè **`products.rating`/`products.review`** hiển thị ở `product-detail.php`).
   - `TC-M1-RBAC-*` (TV1: **cơ chế RBAC lõi & khóa user**) vs `TC-M3-REV-006` (TV3: **quyền `VIEW_REPORTS` riêng của Dashboard**) vs `TC-M3-PRD-005` (TV3: **thiếu `auth.php` ở `product_edit.php`**).
   - `TC-M1-DB-001` (TV1: **kiểm toán schema 45 vs 46 bảng**) vs `TC-M3-INT-008` (TV3: **hợp đồng kết nối URL `localhost:8000` vs `127.0.0.1:8000` của AI Face**).
4. **Phân biệt rõ chức năng chưa triển khai**: Ghi chú rõ *"Chưa triển khai trong mã nguồn — kiểm chứng xác nhận hiện trạng"* ở `TC-M1-AUTH-006`, `TC-M2-PAY-010`, `TC-M3-RPT-006`.
5. **Làm rõ kết quả mong đợi**: Chuẩn hóa các bước/kết quả mong đợi mơ hồ (ví dụ `TC-M3-SCH-006` nêu rõ từng kịch bản tương lai/quá khứ & `pending`/`confirmed`).

---

## 9. Quy ước thống nhất Test Case ID, Defect ID và Evidence

### 9.1. Quy ước mã định danh
- **Test Case ID**: `TC-M<1|2|3>-<MODULE>-<NNN>` (3 chữ số, tăng dần không trùng lặp).
  - TV1: `AUTH`, `USER`, `MEM`, `STAFF`, `TRN`, `RBAC`, `DB`.
  - TV2: `UI`, `REG`, `LOGIN`, `PROF`, `PKG`, `CART`, `ORD`, `PAY`.
  - TV3: `SCH`, `REV`, `RPT`, `PRD`, `SRV`, `INT`.
- **Defect ID**: `DEF-M<1|2|3>-<NNN>` (ví dụ: `DEF-M1-001`, `DEF-M2-001`, `DEF-M3-001`). Mỗi Defect bắt buộc liên kết tới ít nhất 1 `Test Case ID` gây lỗi.

### 9.2. Phân loại Defect
- **Severity**: `Critical` (mất dữ liệu, hở xác thực/phân quyền nghiêm trọng, crash hệ thống), `High` (sai tiền/tồn kho/doanh thu, hỏng luồng chính), `Medium` (lỗi nghiệp vụ nhánh phụ, validate backend thiếu), `Low` (lỗi UI/chính tả/thông báo nhỏ).
- **Priority**: `P1 - Urgent`, `P2 - High`, `P3 - Medium`, `P4 - Low`.
- **Status**: `Open` $\rightarrow$ `Fixed` $\rightarrow$ `Retest` $\rightarrow$ `Closed` (hoặc `Rejected` nếu không phải lỗi phần mềm kèm giải thích). **Không được đánh dấu `Fixed` hoặc `Closed` khi chưa kiểm thử lại kèm Evidence.**

### 9.3. Cấu trúc thư mục & quy ước đặt tên Evidence
```text
docs/testing/
├── 01_Test_Plan_Tong_The.md
├── 02_Test_Cases_Tong_Hop.xlsx        # File tổng hợp 145 TC (6 sheets, công thức tự động)
├── TV1_Admin_DB_Test_Cases.xlsx       # File riêng TV1 (47 TC)
├── Client_Test_Cases.xlsx             # File riêng TV2 (44 TC)
├── Business_Test_Cases.xlsx           # File riêng TV3 (54 TC)
└── evidence/
    ├── README.md
    ├── Admin_Evidence/                # TV1: EV-M1-<MODULE>-<NNN>_<mô_tả>.<txt|json|log|png|sql>
    ├── Client_Evidence/               # TV2: EV-M2-<MODULE>-<NNN>_<mô_tả>.<txt|json|log|png|sql>
    └── Business_Evidence/             # TV3: EV-M3-<MODULE>-<NNN>_<mô_tả>.<txt|json|log|png|sql>
```

---

## 10. Rủi ro kiểm thử & Biện pháp kiểm soát

| Rủi ro | Mức độ | Biện pháp kiểm soát |
|---|---|---|
| Ghi nhầm dữ liệu test vào DB thật `gym_management` | Cao | Dùng DB test độc lập `gym_management_test`; kiểm tra xác nhận tên DB trước khi chạy mỗi suite; không chạy lệnh phá hủy lên DB gốc. |
| Phát hiện lỗi nghiêm trọng (`Critical`) khi đang thực thi | Cao | Dừng ngay phần kiểm thử có rủi ro lan rộng, lưu lại Evidence và báo cáo nhóm trưởng/người dùng. |
| Thiếu công cụ đo Code Coverage (`Xdebug`/`PCOV`) | Trung bình | Ghi nhận minh bạch trạng thái `Blocked - thiếu Xdebug/PCOV`, tách biệt rõ khỏi Test Case Coverage và Execution/Pass Rate. |
| Dịch vụ AI khuôn mặt (`:8000`) | Trung bình | Thư viện đã có trong `ai-face-service/.venv`, nhưng chưa có `.env` và chưa xác nhận quyền dùng 6 ảnh trong `storage/face_templates/`. Kiểm tra trước, không bật Flask khi chưa đủ điều kiện cô lập & dữ liệu hợp lệ; giữ `Blocked` nếu thiếu điều kiện. |

---

## Các cấp độ kiểm thử (Test Levels)

| Cấp độ | Áp dụng trong dự án | Phạm vi |
|---|---|---|
| **Component / Unit-level (Logic & DB)** | Hàm/helper PHP & ràng buộc CSDL | `discount_helper.php`, kiểm tra trùng lịch, validate đầu vào, PK/FK/UNIQUE/ENUM (`TC-M1-DB-*`) |
| **Integration Testing** | Liên thông giữa Client ↔ Admin ↔ DB ↔ AI | Đồng bộ khóa user, lớp học 4 bảng, đặt→giao tồn kho, nâng hạng, phiếu xuất, đánh giá SP, API `api/face/*` |
| **System Testing** | Toàn trình chức năng trên ứng dụng chạy qua mirror | Các luồng nghiệp vụ đăng ký/đăng nhập, CRUD quản trị, đặt gói, giỏ hàng, thanh toán, lịch tập, doanh thu/báo cáo |
| **Acceptance Readiness (UAT Checklist)** | Nghiệm thu nội bộ trước hội đồng | Đối chiếu tiêu chí hoàn tất, kiểm thử trực quan Chrome `159` & Edge `159`, báo cáo Defect & số liệu minh bạch |

## Tiêu chí Bắt đầu, Tạm dừng, Tiếp tục và Kết thúc

- **Entry Criteria (Bắt đầu):** Hồ sơ v1.2 được phê duyệt; DB test cô lập `gym_management_test` được tạo và xác minh qua `DbGuard`; bản backup chỉ-đọc `gym_management` sẵn sàng; script test chạy thử không chạm DB gốc.
- **Suspension Criteria (Tạm dừng):** (1) Phát hiện lỗi kết nối trỏ nhầm vào `gym_management`; (2) Xuất hiện lỗi **`Critical`** gây mất/hỏng dữ liệu hàng loạt hoặc crash toàn bộ môi trường test; (3) Hơn `30%` TC trong một module bị `Blocked` bởi cùng một nguyên nhân hạ tầng/môi trường.
- **Resumption Criteria (Tiếp tục):** Đã xác minh cô lập DB `gym_management_test`, khôi phục snapshot sạch, hoặc xử lý/ghi nhận chính thức nguyên nhân gốc rễ chặn kiểm thử.
- **Exit Criteria (Kết thúc):** `100%` (`145` TC) có trạng thái thực tế (`Pass`/`Fail`/`Blocked`); `100%` TC `Fail` có `Defect ID` + `Evidence`; số liệu khớp 100% giữa Excel, Markdown, DOCX; DB gốc `gym_management` nguyên vẹn.

## Tiến độ thực hiện dự kiến *(chỉ bắt đầu sau khi phê duyệt)*

| Giai đoạn | Hạng mục công việc | Thời lượng dự kiến | Phụ trách | Đầu ra kiểm tra (Gate) |
|---|---|---:|---|---|
| **GĐ1 (Hoàn tất)** | Khảo sát mã nguồn, Test Plan, 145 TC, rà soát nghiệm thu hồ sơ v1.2 | Đã hoàn thành | TV1, TV2, TV3 | Hồ sơ v1.2 được duyệt |
| **GĐ2 – Môi trường** | Backup chỉ-đọc `gym_management`, tạo `gym_management_test`, dựng mirror PHP Built-in Server + `DbGuard` | 0.5 ngày *(dự kiến)* | TV1 | Xác minh cô lập DB 100% |
| **GĐ3 – Automation** | Viết `tests/` (8 suites + helpers + fixtures + `run_all.php`), kiểm tra khả năng lặp lại | 1–2 ngày *(dự kiến)* | TV1, TV2, TV3 | Runner xuất log & Evidence mẫu |
| **GĐ4 – Thực thi** | Chạy lần lượt TV1 → TV2 → TV3 → AI check; kiểm tra UI Chrome `159` & Edge `159`; lập Defect | 1–2 ngày *(dự kiến)* | TV1, TV2, TV3 | 145/145 TC có trạng thái thực tế |
| **GĐ5 – Báo cáo cuối** | Cập nhật Excel, `Execution`, `Coverage`, `DEFECT_LIST.xlsx`, `DEFECT_STATUS_REPORT.md`, `Final Summary` | 0.5–1 ngày *(dự kiến)* | TV1 tổng hợp, TV2 & TV3 xác nhận | Số liệu khớp 100% giữa mọi tệp |

## Giả định và Phương án dự phòng (Assumptions & Contingency)

| Giả định | Rủi ro nếu không đúng | Phương án dự phòng |
|---|---|---|
| Dữ liệu seed trong `database/gym_management.sql` đại diện đủ kịch bản kiểm thử | Thiếu dữ liệu cho biên/nâng hạng/lớp đầy | `SeedFactory` tự bổ sung dữ liệu test tiền tố `qa_` trong `gym_management_test` rồi dọn sạch |
| Các file `config/db.php` và `includes/config.php` ghi cứng `'gym_management'` | Gọi qua Apache `:80` sẽ ghi vào DB thật | Dùng bản **mirror tạm + PHP Built-in Server (`127.0.0.1:8088`)** trỏ `gym_management_test` + `DbGuard` bắt buộc |
| Không cài thêm `Xdebug`/`PCOV` | Không có Line/Branch Code Coverage | Ghi nhận minh bạch `Code Coverage = Blocked (thiếu Xdebug/PCOV)` |
| 6 ảnh trong `storage/face_templates/` chưa xác minh quyền sử dụng | Vi phạm riêng tư / dữ liệu không hợp lệ | **Không mở, không dùng**; giữ `TC-M3-INT-010` ở `Blocked` cho đến khi có ảnh test tổng hợp/được phép |
| Không có Composer/PHPUnit hiện đại | `C:\xampp\php\phpunit.bat` (2013) lỗi trên PHP `8.2.12` | Sử dụng PHP `8.2.12` CLI test runner thuần (`PDO`/`mysqli`/`cURL`) |

---

## 11. Lịch sử thay đổi (Changelog)

| Phiên bản | Ngày | Người thực hiện | Nội dung thay đổi |
|---|---|---|---|
| `1.0` | `20/12/2026` | TV1 (Nhóm trưởng) | Khởi tạo Test Plan Giai đoạn 1 (145 TC: TV1 `47`, TV2 `44`, TV3 `54`, 100% `Not Run`). |
| `1.1` | `20/12/2026` | TV1 (Nhóm trưởng) | Cập nhật 3 thông tin môi trường xác minh thực tế: (1) Apache `:80` & MariaDB `:3306` đang chạy (`LISTENING`); (2) `ai-face-service/.venv` đã cài đủ thư viện AI (`flask`, `cv2`, `mediapipe`, `mysql.connector`, `numpy`, `PIL`); (3) `C:\xampp\php\phpunit.bat` là bản PEAR PHPUnit cũ (`2001–2013`). Ghi nhận quyết định đã duyệt: phân bổ Priority (`P1:24 | P2:85 | P3:29 | P4:7`), Code Coverage = `Blocked`, Defect tracking dùng `DEFECT_LIST.xlsx` + `DEFECT_STATUS_REPORT.md` + `DEFECT_EVIDENCE/`, UI dùng Chrome `159` & Edge `159`, chưa bật Flask AI ngay. |
| `1.2` | `20/12/2026` | TV1 (Nhóm trưởng) | Bổ sung Cấp độ kiểm thử, Tiêu chí Tạm dừng/Tiếp tục, Tiến độ dự kiến, Giả định/Phương án dự phòng; đồng bộ schema 17 cột (đủ 15 trường TC) & ghi nhận rủi ro `config/db.php` / `includes/config.php` ghi cứng `'gym_management'`, 6 ảnh cũ `storage/face_templates/`. |
