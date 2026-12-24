# PHÂN CÔNG THỰC HIỆN KIỂM THỬ (TEST ASSIGNMENT MATRIX)

**Dự án:** Hệ thống Quản lý Phòng Gym (`Gym-Management-Web-master`)  
**Phiên bản:** `1.2` *(Giai đoạn trước thực thi – chờ duyệt trước khi giao thực thi)*  
**Tổng số Test Case phân bổ:** **`145` Test Case** (TV1: `47` | TV2: `44` | TV3: `54` — không trùng lặp).

---

## 1. Bảng phân công trách nhiệm chi tiết

| Thành viên | Vai trò | Phạm vi module & mã TC phụ trách | Số TC | Trách nhiệm chính |
|---|---|---|---:|---|
| **Thành viên 1** | **Nhóm trưởng / QA Lead** | - `AUTH`: Quản trị Admin (`TC-M1-AUTH-001..006`)<br>- `USER`: Tài khoản (`TC-M1-USER-001..006`)<br>- `MEM`: Hội viên & module mở rộng (`TC-M1-MEM-001..008`)<br>- `STAFF`: Nhân viên (`TC-M1-STAFF-001..006`)<br>- `TRN`: Huấn luyện viên (`TC-M1-TRN-001..005`)<br>- `RBAC`: Phân quyền (`TC-M1-RBAC-001..008`)<br>- `DB`: Cơ sở dữ liệu (`TC-M1-DB-001..008`) | **47** | - Quản lý tiến độ, chốt quy ước ID/Defect/Evidence.<br>- Quản lý môi trường DB test cô lập `gym_management_test` (bảo vệ `gym_management`).<br>- Viết/chạy test TV1 và thu thập `Admin_Evidence`.<br>- Tiếp nhận, chuẩn hóa và tổng hợp báo cáo cuối cùng của cả 3 thành viên. |
| **Thành viên 2** | **QA Client & Payment** | - `UI`: Giao diện Client (`TC-M2-UI-001..003`)<br>- `REG`: Đăng ký (`TC-M2-REG-001..005`)<br>- `LOGIN`: Đăng nhập/Logout/Reset (`TC-M2-LOGIN-001..006`)<br>- `PROF`: Hồ sơ, BMI, sổ địa chỉ (`TC-M2-PROF-001..006`)<br>- `PKG`: Gói tập (`TC-M2-PKG-001..004`)<br>- `CART`: Giỏ hàng & khuyến mãi (`TC-M2-CART-001..005`)<br>- `ORD`: Đơn hàng & hóa đơn (`TC-M2-ORD-001..005`)<br>- `PAY`: Thanh toán `cash`/`bank_transfer` (`TC-M2-PAY-001..010`) | **44** | - Viết/chạy test luồng Client & thanh toán trên DB test.<br>- Thực hiện kiểm tra trực quan giao diện responsive Chrome/Edge (`375px`, `768px`, `>= 1200px`).<br>- Thu thập `Client_Evidence` và báo cáo Defect thuộc luồng Client/Thanh toán.<br>- Bàn giao lỗi liên quan Admin/DB cho TV1, lỗi liên quan SP/DV/Lớp/Báo cáo cho TV3. |
| **Thành viên 3** | **QA Business & Integration** | - `SCH`: Lịch tập PT & lớp tập (`TC-M3-SCH-001..012`)<br>- `REV`: Thống kê doanh thu (`TC-M3-REV-001..006`)<br>- `RPT`: Báo cáo Top 5 KH & xuất file (`TC-M3-RPT-001..006`)<br>- `PRD`: Sản phẩm, danh mục & nhập kho (`TC-M3-PRD-001..012`)<br>- `SRV`: Dịch vụ & DV hội viên (`TC-M3-SRV-001..008`)<br>- `INT`: Tích hợp liên module (`TC-M3-INT-001..007`) & AI Face (`TC-M3-INT-008..010`) | **54** | - Viết/chạy test nghiệp vụ lõi và tính chính xác số liệu doanh thu/tồn kho.<br>- Kiểm chứng tích hợp giữa Client ↔ Admin ↔ DB.<br>- Thu thập `Business_Evidence` và lập Defect List TV3.<br>- Chủ trì phối hợp TV1 & TV2 khi chạy `TC-M3-INT-001..010`. |
| **Cả nhóm (TV1 + TV2 + TV3)** | **Tích hợp AI & Tổng hợp** | - `TC-M3-INT-008`: Cấu hình URL & hợp đồng kết nối AI Face<br>- `TC-M3-INT-009`: Validation & xử lý lỗi API khi AI tắt<br>- `TC-M3-INT-010`: Luồng End-to-End Enroll → Verify → `face_checkin_logs` | *(nằm trong 54 TC TV3)* | - TV1 xác nhận schema `face_profiles` vs `database/gym_management.sql` (`TC-M1-DB-001`).<br>- TV2 kiểm chứng điều hướng/liên kết phía hội viên nếu có phát sinh.<br>- TV3 điều phối gọi API `api/face/*.php` và chạy thử dịch vụ `ai-face-service` (nếu môi trường được duyệt bật).<br>- Cả nhóm đối soát Defect liên module và ký xác nhận báo cáo cuối. |

---

## 2. Danh sách sản phẩm bàn giao bắt buộc của từng thành viên

| Thành viên | Sản phẩm bàn giao (sau khi thực thi GĐ 3–5) | Trách nhiệm lưu trữ Evidence |
|---|---|---|
| **TV1 (Nhóm trưởng)** | 1. `TV1_Admin_DB_Test_Cases.xlsx` (đã cập nhật kết quả thực tế)<br>2. Mã nguồn `tests/suites/M1_*.php` & `tests/run_all.php`<br>3. `Admin_Test_Execution_Report.md`, `Admin_Test_Coverage_Report.md`, `Admin_Defect_List.md`<br>4. Bộ tổng hợp nhóm: `02_Test_Cases_Tong_Hop.xlsx` / `TEST_CASE_TONG_HOP.xlsx`, `03_Automated_Tests_Inventory.md`, `04_Test_Coverage_Report.md`, `05_Defect_List_Tong_Hop.md`, `06_Defect_Status_Report.md`, `07_Final_Test_Summary_Report.md` | Thư mục `docs/testing/evidence/Admin_Evidence/`<br>Định dạng: `EV-M1-<MODULE>-<NNN>_<mo_ta>.<ext>`<br>Bắt buộc lưu log HTTP/session, kết quả SQL `INFORMATION_SCHEMA` và snapshot DB trước/sau CRUD |
| **TV2** | 1. `Client_Test_Cases.xlsx` (đã cập nhật kết quả thực tế)<br>2. Mã nguồn `tests/suites/M2_*.php`<br>3. `Client_Test_Execution_Report.md`<br>4. `Client_Test_Coverage_Report.md`<br>5. `Client_Defect_List.md` | Thư mục `docs/testing/evidence/Client_Evidence/`<br>Định dạng: `EV-M2-<MODULE>-<NNN>_<mo_ta>.<ext>`<br>Bắt buộc lưu ảnh chụp màn hình responsive (`UI-001`, `UI-002`), log JSON AJAX, đối chiếu số tiền giỏ/checkout/hóa đơn & trạng thái đơn DB |
| **TV3** | 1. `Business_Test_Cases.xlsx` (đã cập nhật kết quả thực tế)<br>2. Mã nguồn `tests/suites/M3_*.php`<br>3. `Business_Test_Execution_Report.md`<br>4. `Business_Test_Coverage_Report.md`<br>5. `Business_Defect_List.md` | Thư mục `docs/testing/evidence/Business_Evidence/`<br>Định dạng: `EV-M3-<MODULE>-<NNN>_<mo_ta>.<ext>`<br>Bắt buộc lưu đối chiếu SQL doanh thu/báo cáo, tồn kho trước/sau đặt–giao–hủy đơn, log API `face/*.php` |

---

## 3. Ma trận phối hợp xử lý các điểm giao thoa (không kiểm thử trùng)

| Điểm giao thoa | TC chủ trì | Thành viên phối hợp | Ranh giới kiểm tra |
|---|---|---|---|
| **Giảm giá hạng & tính tổng đơn hàng** | `TC-M2-PAY-009` (TV2) | TV1, TV3 | TV2 kiểm tra nhất quán tiền ở `cart` → `checkout` → `order-detail` → `invoice` |
| **Trừ tồn kho 2 lần (`checkout` → `delivered`)** | `TC-M3-INT-003` (TV3) | TV2 | TV3 kiểm tra tồn kho DB qua toàn chu trình Client đặt + Admin giao |
| **Đồng bộ chi tiêu `total_spent` & nâng hạng** | `TC-M1-MEM-007` (TV1) & `TC-M3-INT-005` (TV3) | TV2 | TV1 kiểm tra công thức trên `admin/members.php`; TV3 kiểm tra luồng chuyển đơn `delivered` → phản ánh % giảm ở `product-detail.php` |
| **Đánh giá sản phẩm sau mua** | `TC-M2-ORD-005` (TV2) | TV3 | TV2 kiểm tra form & validate ở `order-history.php`; TV3 (`TC-M3-INT-007`) kiểm tra lưu & ghi đè ở `products.rating`/`review` |
| **Phân quyền & lỗ hổng bảo vệ route** | `TC-M1-RBAC-*` (TV1) | TV3 | TV1 kiểm tra cơ chế RBAC lõi & `_permission_guard.php`; TV3 kiểm tra quyền `VIEW_REPORTS` (`REV-006`) và thiếu `auth.php` ở `product_edit.php` (`PRD-005`) |
| **AI điểm danh khuôn mặt** | `TC-M3-INT-008..010` (TV3) | TV1, TV2 | TV1 kiểm tra chênh lệch schema `face_profiles` (`DB-001`); TV3 & cả nhóm kiểm tra URL, API fallback và luồng End-to-End |

---

## 4. Lộ trình thực thi dự kiến *(chỉ bắt đầu sau khi duyệt báo cáo)*

| Giai đoạn | Công việc | Phụ trách | Điều kiện hoàn thành (Gate) |
|---|---|---|---|
| **Giai đoạn 2 – Môi trường** | Kiểm tra `gym_management` (chỉ đọc), tạo DB test `gym_management_test`, xác minh `DbGuard` & khả năng khôi phục, chốt phương án AI Flask `:8000` | TV1 chủ trì | DB test sạch, DB gốc nguyên vẹn |
| **Giai đoạn 3 – Automation** | Xây dựng `tests/` (config, helpers, 8 suites, fixtures, `run_all.php`), chạy thử cơ chế log & reset dữ liệu | TV1, TV2, TV3 | Code test chạy lặp lại được, có log Evidence |
| **Giai đoạn 4 – Thực thi** | Thực thi lần lượt `TV1` → `TV2` → `TV3` → `Tích hợp AI`, lưu Evidence thực tế, ghi nhận Defect | TV1, TV2, TV3 | 100% TC có trạng thái `Pass`/`Fail`/`Blocked` (0 bị bỏ sót) |
| **Giai đoạn 5 – Báo cáo cuối** | Hợp nhất Excel kết quả, Execution/Coverage/Defect Status/Final Summary Report, kiểm soát chéo số liệu | TV1 tổng hợp, TV2 & TV3 xác nhận | Số liệu khớp 100% giữa mọi tài liệu |

---

## 5. Quy tắc UI Browser & Dữ liệu AI đã phê duyệt
- **UI Testing (TV2):** Thực hiện trên **Google Chrome `159.0.8154.110`** và **Microsoft Edge `159.0.4402.55`**; ghi rõ phiên bản trình duyệt, viewport (`>=1200px`, `768px`, `375px`) và ảnh chụp Evidence.
- **AI Face Testing (Cả nhóm):** Chưa bật Flask; **không sử dụng 6 ảnh cũ** trong `storage/face_templates/`.
- **Defect Tracking (Cả nhóm):** Cập nhật duy nhất vào [DEFECT_LIST.xlsx](DEFECT_LIST.xlsx), đồng bộ [DEFECT_STATUS_REPORT.md](DEFECT_STATUS_REPORT.md) và lưu bằng chứng lỗi tại [DEFECT_EVIDENCE/](DEFECT_EVIDENCE/).

## 6. Lịch sử thay đổi (Changelog)
| Phiên bản | Ngày | Nội dung |
|---|---|---|
| `1.0` | `20/12/2026` | Khởi tạo ma trận phân công 145 TC & sản phẩm bàn giao. |
| `1.2` | `20/12/2026` | Đồng bộ bộ theo dõi Defect đã duyệt, trình duyệt Chrome/Edge `159`, quy tắc không dùng 6 ảnh AI cũ. |
