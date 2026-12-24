# KẾ HOẠCH KIỂM THỬ TỰ ĐỘNG (AUTOMATED TEST PLAN)

**Dự án:** Hệ thống Quản lý Phòng Gym (`Gym-Management-Web-master`)  
**Phiên bản:** `1.2` *(Giai đoạn trước thực thi – CHƯA viết và CHƯA chạy mã nguồn test)*  
**Trạng thái hiện tại:** **Chỉ lập kế hoạch thiết kế.** Toàn bộ script trong tài liệu này là **dự kiến**, chưa tồn tại trong repository và chưa từng được thực thi.

---

## 1. Mục tiêu tự động hóa

1. Tự động kiểm chứng các luồng nghiệp vụ quan trọng, dễ sai lệch khi thao tác tay: **phân quyền (RBAC), ràng buộc CSDL, tính tiền/giảm giá/tồn kho, thống kê doanh thu/báo cáo, đồng bộ đơn hàng–lớp học–lịch tập**.
2. Đảm bảo tính **lặp lại (idempotent)**: chạy lại được nhiều lần sau mỗi đợt sửa lỗi (Regression Testing) mà không làm bẩn database gốc `gym_management`.
3. Tự động xuất kết quả thực thi và **Evidence** truy xuất trực tiếp về từng `Test Case ID` (`TC-M<1|2|3>-<MODULE>-<NNN>`).

---

## 2. Công cụ & Công nghệ dự kiến

| Thành phần | Công cụ đã xác minh sẵn có | Vai trò dự kiến |
|---|---|---|
| **Ngôn ngữ viết test** | PHP `8.2.12` CLI (`mysqli`, `pdo_mysql`, `curl`, `mbstring`, `openssl`, `json`) | Viết suite kiểm thử cùng ngôn ngữ với dự án, không cần cài thêm framework |
| **Gửi yêu cầu HTTP / Session** | PHP `cURL` extension (kèm cookie jar tách riêng Client/Admin) | Kiểm thử luồng request thực tế tới `admin/*.php`, `admin/process/*.php`, `client/*.php`, `client/ajax/*.php`, `api/face/*.php` |
| **Kiểm tra dữ liệu CSDL** | PHP `PDO` kết nối riêng tới `gym_management_test` | Kiểm chứng trạng thái bảng trước/sau thao tác, PK/FK/UNIQUE/ENUM, rollback giao dịch |
| **Web Server cô lập** | Apache `:80` (đang chạy) **hoặc** PHP Built-in Server (`127.0.0.1:<port>`) *(dự kiến, cần chốt ở GĐ2)* | Ưu tiên PHP Built-in Server kèm config wrapper trỏ DB `gym_management_test` để không sửa file `config/db.php` / `includes/config.php` gốc |
| **AI Service (tùy chọn)** | `ai-face-service/.venv/Scripts/python.exe` (đã xác minh có `flask`, `cv2`, `mediapipe`, `mysql.connector`, `numpy`, `PIL`) | Chỉ dùng nếu nhóm duyệt bật Flask `:8000` ở Giai đoạn 2–4 và có ảnh khuôn mặt test hợp lệ |
| **PHPUnit** | *Lưu ý kỹ thuật:* `C:\xampp\php\phpunit.bat` là bản PEAR cũ (`2001–2013`), máy không có `Composer` | **Không khuyến nghị dùng** PHPUnit cũ trên PHP `8.2.12`; dùng test runner PHP CLI thuần tự chủ |
| **Code Coverage** | Không có `Xdebug` / `PCOV` | **Không đo được Line/Branch Code Coverage** nếu không cài thêm extension |

---

## 3. Phân nhóm chức năng dự kiến tự động hóa

| Nhóm suite (dự kiến) | Thành viên | Mã TC dự kiến bao phủ | Mức độ tự động hóa dự kiến | Ghi chú |
|---|---|---|---:|---|
| `M1_AuthAndRbacTest.php` | TV1 | `TC-M1-AUTH-001..006`, `TC-M1-RBAC-001..008` | 14/14 TC | `AUTH-006` kiểm tra cấu trúc HTML/file xác nhận hiện trạng chưa triển khai |
| `M1_UserMemberStaffTrainerTest.php` | TV1 | `TC-M1-USER-001..006`, `TC-M1-MEM-001..008`, `TC-M1-STAFF-001..006`, `TC-M1-TRN-001..005` | 25/25 TC | Có reset dữ liệu test sau mỗi nhóm |
| `M1_DatabaseIntegrityTest.php` | TV1 | `TC-M1-DB-001..008` | 8/8 TC | `DB-001` đối chiếu chỉ-đọc `INFORMATION_SCHEMA` + `gym_management.sql` |
| `M2_ClientUiAuthProfileTest.php` | TV2 | `TC-M2-UI-001..003`, `TC-M2-REG-001..005`, `TC-M2-LOGIN-001..006`, `TC-M2-PROF-001..006` | 20/20 TC *(bán tự động UI-001/002)* | Kiểm tra HTTP/DOM/AJAX tự động; phần bố cục responsive `375px`/`768px` kiểm tra bổ sung bằng Chrome/Edge |
| `M2_PackageCartOrderPayTest.php` | TV2 | `TC-M2-PKG-001..004`, `TC-M2-CART-001..005`, `TC-M2-ORD-001..005`, `TC-M2-PAY-001..010` | 24/24 TC | `PAY-010` chỉ xác minh không có VNPAY/MoMo trong HTML checkout |
| `M3_ScheduleRevenueReportTest.php` | TV3 | `TC-M3-SCH-001..012`, `TC-M3-REV-001..006`, `TC-M3-RPT-001..006` | 24/24 TC | `RPT-006` kiểm tra không có nút/endpoint xuất báo cáo |
| `M3_ProductServiceIntegrationTest.php` | TV3 | `TC-M3-PRD-001..012`, `TC-M3-SRV-001..008`, `TC-M3-INT-001..007` | 27/27 TC | Trọng tâm: trừ tồn kho 2 lần, giá bán locked, xóa mềm/cứng, nâng hạng, phiếu xuất |
| `M3_AiFaceIntegrationTest.php` | Cả nhóm | `TC-M3-INT-008..010` | 2 tự động + 1 phụ thuộc môi trường | `INT-008` kiểm tra URL/config; `INT-009` kiểm tra validation & AI tắt; `INT-010` chạy nếu Flask `:8000` & ảnh mẫu sẵn sàng, nếu không ghi `Blocked` |

**Tổng cộng dự kiến:** `145` Test Case đều có kịch bản ánh xạ sang bộ test tự động (trừ phần kiểm tra hiển thị trực quan viewport của `TC-M2-UI-001`/`002` và inference camera/khuôn mặt thật của `TC-M3-INT-010` nếu chưa có điều kiện phần cứng/dữ liệu mẫu).

---

## 4. Cấu trúc thư mục mã nguồn kiểm thử dự kiến

*(Lưu ý: Thư mục `tests/` **chưa được tạo** ở thời điểm lập báo cáo này.)*

```text
tests/
├── config/
│   └── test_env.php                  # Cấu hình DB gym_management_test, base URL, guard chống ghi nhầm gym_management
├── helpers/
│   ├── Assert.php                    # Assertion cơ bản (equals, contains, sqlCount, statusCode...)
│   ├── DbGuard.php                   # Kiểm tra bắt buộc DATABASE() === 'gym_management_test' trước mọi lệnh ghi
│   ├── HttpClient.php                # cURL wrapper hỗ trợ cookie jar tách biệt (admin / client / anonymous)
│   ├── SeedFactory.php               # Tạo dữ liệu test độc lập (tiền tố qa_*) và dọn dẹp sạch sau khi chạy
│   └── EvidenceLogger.php            # Ghi log JSON/TXT kèm timestamp, request/response, snapshot DB trước/sau
├── suites/
│   ├── M1_AuthAndRbacTest.php
│   ├── M1_UserMemberStaffTrainerTest.php
│   ├── M1_DatabaseIntegrityTest.php
│   ├── M2_ClientUiAuthProfileTest.php
│   ├── M2_PackageCartOrderPayTest.php
│   ├── M3_ScheduleRevenueReportTest.php
│   ├── M3_ProductServiceIntegrationTest.php
│   └── M3_AiFaceIntegrationTest.php
├── fixtures/                         # File ảnh giả lập / ảnh PNG hợp lệ kích thước nhỏ, file .txt lỗi phục vụ test upload
└── run_all.php                       # Runner tổng: hỗ trợ chạy toàn bộ hoặc lọc theo thành viên (--member=TV1|TV2|TV3)
```

---

## 5. Quy trình thực thi dự kiến (Chỉ chạy sau khi được duyệt)

1. **Khởi tạo DB test cô lập**: Nạp `database/gym_management.sql` vào `gym_management_test` (chỉ đọc đối chiếu `gym_management` gốc).
2. **Kích hoạt DbGuard**: Trước mỗi suite, `DbGuard::verify()` truy vấn `SELECT DATABASE()` — nếu khác `'gym_management_test'` thì dừng ngay với exit code khác `0`.
3. **Chạy theo từng nhóm thành viên** *(dự kiến lệnh CLI)*:
   ```powershell
   php tests/run_all.php --member=TV1
   php tests/run_all.php --member=TV2
   php tests/run_all.php --member=TV3
   php tests/run_all.php
   ```
4. **Dọn dẹp / Khôi phục**: Mọi dữ liệu test dùng tiền tố `qa_` hoặc đặt trong transaction/reset snapshot `gym_management_test` để có thể chạy lại nhiều lần với cùng kết quả nền.
5. **Đối soát DB gốc**: Sau khi kết thúc, kiểm tra lại DB gốc `gym_management` không bị thay đổi.

---

## 6. Cơ chế ghi log và lưu trữ Evidence

### 6.1. Định dạng log dự kiến
Mỗi Test Case sau khi thực thi xuất:
- **File kết quả chi tiết từng TC** (JSON/TXT) gồm: `tc_id`, `member`, `module`, `timestamp`, `status` (`Pass`/`Fail`/`Blocked`), `expected_summary`, `actual_summary`, `assertions[]`, `http_status`, `db_before`, `db_after`, `error_message` (nếu có).
- **File tổng hợp từng đợt chạy**: `run_summary_<member>_<YYYYMMDD_HHMMSS>.json` và `.log` (tuyệt đối không lưu mật khẩu thật hoặc dữ liệu cá nhân nhạy cảm).

### 6.2. Nơi lưu Evidence (thư mục đã khởi tạo sẵn, hiện đang rỗng)
- **TV1:** `docs/testing/evidence/Admin_Evidence/EV-M1-<MODULE>-<NNN>_<mo_ta>.<ext>`
- **TV2:** `docs/testing/evidence/Client_Evidence/EV-M2-<MODULE>-<NNN>_<mo_ta>.<ext>`
- **TV3:** `docs/testing/evidence/Business_Evidence/EV-M3-<MODULE>-<NNN>_<mo_ta>.<ext>`

### 6.3. Quy tắc kiểm soát
- Nếu một suite phát hiện lỗi **`Critical`** có nguy cơ mất toàn vẹn dữ liệu hoặc bỏ qua xác thực nghiêm trọng, **dừng ngay nhánh kiểm thử rủi ro**, ghi nhận Evidence và báo cáo nhóm trưởng/người duyệt.
- Không tự chỉnh sửa mã nguồn hệ thống để biến `Fail` thành `Pass` trong khi thực thi kiểm thử.

---

## 7. Phân loại chi tiết 145 Test Case theo hình thức thực thi (`v1.2`)

| Phân loại | Số TC | Tỷ lệ | Phạm vi Test Case | Điều kiện / Công cụ |
|---|---:|---:|---|---|
| **Tự động hóa được** | **139** | 95.9% | `AUTH-001..005`, `USER`, `MEM`, `STAFF`, `TRN`, `RBAC`, `DB`, `UI-003`, `REG`, `LOGIN`, `PROF`, `PKG`, `CART`, `ORD`, `PAY-001..009`, `SCH`, `REV`, `RPT-001..005`, `PRD`, `SRV`, `INT-001..009` | PHP `8.2.12` CLI + `PDO`/`mysqli` + `cURL` trên **bản mirror tạm trỏ `gym_management_test`** + `DbGuard` |
| **Bán tự động (HTTP + Thủ công UI)** | **2** | 1.4% | `TC-M2-UI-001`, `TC-M2-UI-002` | Script kiểm tra HTML/DOM/route + kiểm tra trực quan viewport trên **Chrome 159 & Edge 159** |
| **Môi trường / Dữ liệu đặc biệt** | **1** | 0.7% | `TC-M3-INT-010` | Flask `:8000` (`.venv`, `DB_NAME=gym_management_test`) + ảnh khuôn mặt mẫu được phép dùng *(**không dùng 6 ảnh cũ** ở `storage/face_templates/`)* |
| **Chưa triển khai (`Blocked` khi chạy)** | **3** | 2.1% | `TC-M1-AUTH-006`, `TC-M2-PAY-010`, `TC-M3-RPT-006` | Tính năng chưa tồn tại trong mã nguồn – chỉ xác minh hiện trạng |
| **Tổng cộng** | **145** | **100.0%** | **Toàn bộ 21 module** | **Code Coverage: `Blocked` (thiếu `Xdebug`/`PCOV`)** |

## 8. Lịch sử thay đổi (Changelog)
| Phiên bản | Ngày | Nội dung |
|---|---|---|
| `1.0` | `20/12/2026` | Khởi tạo kiến trúc kiểm thử tự động dự kiến (`tests/`). |
| `1.2` | `20/12/2026` | Bổ sung bảng phân loại đủ 145 TC (`139 / 2 / 1 / 3`), lưu ý cô lập bản mirror do `config/*.php` ghi cứng `'gym_management'`, cấm dùng 6 ảnh cũ `storage/face_templates/`. |
