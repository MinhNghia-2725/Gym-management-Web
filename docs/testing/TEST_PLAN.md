# TEST PLAN – KẾ HOẠCH KIỂM THỬ DỰ ÁN

**Dự án:** Hệ thống Quản lý Phòng Gym (`Gym-Management-Web-master`)  
**Phiên bản:** `1.2` *(Hoàn thiện sau rà soát 14/14 hạng mục Test Plan & 15/15 trường Test Case ngày 20/12/2026)*  
**Trạng thái:** **Chờ duyệt – CHƯA thực thi kiểm thử (145/145 Test Case ở trạng thái `Not Run`)**  
**Người biên soạn:** QA Lead / Thành viên 1 (Nhóm trưởng)  
**Cơ sở tài liệu:** [01_Test_Plan_Tong_The.md](01_Test_Plan_Tong_The.md), [02_Test_Cases_Tong_Hop.xlsx](02_Test_Cases_Tong_Hop.xlsx), kết quả khảo sát mã nguồn thực tế commit `cdcb66a`.

---

## 1. Mục tiêu & Mục đích kiểm thử

- Xác minh toàn bộ chức năng thực tế thuộc phạm vi phân công của 3 thành viên hoạt động đúng logic nghiệp vụ, an toàn phân quyền và toàn vẹn cơ sở dữ liệu.
- Xác định sớm các rủi ro logic, sai lệch schema, tính toán tiền/tồn kho/doanh thu và lỗi tích hợp liên module trước khi nghiệm thu sản phẩm đồ án.
- Chuẩn hóa hồ sơ đầu vào (`Test Case ID`, `Defect ID`, `Evidence`, tiêu chí đánh giá) để nhóm 3 người thực thi đồng bộ và tổng hợp báo cáo minh bạch.
- **Lưu ý:** Tài liệu này là **kế hoạch trước thực thi**; chưa có kết quả `Pass`/`Fail`, chưa có `Defect` thực thi và chưa có `Evidence`.

---

## 2. Phạm vi kiểm thử

### 2.1. Trong phạm vi (In-Scope)

| Thành viên | Mã module | Phạm vi chức năng thực tế | Số TC |
|---|---|---|---:|
| **TV1 (Nhóm trưởng)** | `AUTH` | Quản trị Admin: đăng nhập, đăng xuất, khóa tài khoản, bảo vệ phiên & xác minh mục cài đặt/hồ sơ Admin | 6 |
| **TV1** | `USER` | Quản lý tài khoản hệ thống (`users`) | 6 |
| **TV1** | `MEM` | Quản lý hội viên, hạng hội viên, địa chỉ, gói tập hội viên (`members`, `member-tiers`, `addresses`, `member-packages`) | 8 |
| **TV1** | `STAFF` | Quản lý nhân viên (`staff`) | 6 |
| **TV1** | `TRN` | Quản lý huấn luyện viên (`trainers`) | 5 |
| **TV1** | `RBAC` | Phân quyền hệ thống (`roles`, ma trận 4 action, guard quyền & file legacy) | 8 |
| **TV1** | `DB` | Cơ sở dữ liệu: cấu trúc bảng, PK/FK/UNIQUE/ENUM, toàn vẹn CRUD, dữ liệu seed bất thường & khôi phục DB test | 8 |
| **TV2** | `UI` | Giao diện Client, điều hướng, responsive, Global Search, badge, FAQ Chatbot | 3 |
| **TV2** | `REG` | Đăng ký hội viên | 5 |
| **TV2** | `LOGIN` | Đăng nhập, đăng xuất, quên/đặt lại mật khẩu | 6 |
| **TV2** | `PROF` | Hồ sơ hội viên, hạng/BMI, đổi mật khẩu, sổ địa chỉ | 6 |
| **TV2** | `PKG` | Gói tập & gói tập của tôi | 4 |
| **TV2** | `CART` | Giỏ hàng & mã khuyến mãi theo hạng | 5 |
| **TV2** | `ORD` | Đơn hàng: lịch sử, chi tiết, hóa đơn, hủy đơn, gửi đánh giá | 5 |
| **TV2** | `PAY` | Thanh toán (`cash` và `bank_transfer`; ghi nhận hiện trạng cổng online chưa triển khai) | 10 |
| **TV3** | `SCH` | Lịch tập PT, lớp tập nhóm & đặt lịch PT phía Client | 12 |
| **TV3** | `REV` | Thống kê doanh thu trên Dashboard | 6 |
| **TV3** | `RPT` | Báo cáo Top 5 khách hàng & xác minh hiện trạng xuất báo cáo | 6 |
| **TV3** | `PRD` | Quản lý sản phẩm, danh mục, xóa mềm/cứng & nhập kho | 12 |
| **TV3** | `SRV` | Quản lý dịch vụ & dịch vụ hội viên | 8 |
| **TV3 & Cả nhóm** | `INT` | Tích hợp website liên module (7 TC) & tích hợp AI điểm danh nhận diện khuôn mặt (3 TC: `TC-M3-INT-008..010`) | 10 |
| **Tổng cộng** | **21 module** | **TV1: 47 | TV2: 44 | TV3: 54** | **145** |

### 2.2. Ngoài phạm vi (Out-of-Scope)
- Cổng thanh toán trực tuyến thực tế (VNPAY/MoMo/thẻ ngân hàng) — **không tồn tại** trong mã nguồn (xác nhận hiện trạng ở `TC-M2-PAY-010`).
- Trang cấu hình hệ thống tổng quát / CRUD bảng `departments` / xuất file báo cáo Excel-PDF trong `admin/reports.php` — **chưa triển khai** trong mã nguồn (xác nhận hiện trạng ở `TC-M1-AUTH-006`, `TC-M3-RPT-006`).
- Kiểm thử hiệu năng/chịu tải quy mô lớn (Load/Stress/Soak Testing).
- Đánh giá độ chính xác mô hình nhận diện khuôn mặt (FAR/FRR/Accuracy trên tập ảnh lớn).
- Sửa đổi mã nguồn nghiệp vụ hoặc kiến trúc hệ thống trong lúc kiểm thử.

---

## 3. Môi trường & Công cụ kiểm thử

| Thành phần | Trạng thái xác minh thực tế | Ghi chú / Dự kiến khi thực thi |
|---|---|---|
| **Hệ điều hành** | **Đã xác minh:** Windows 10 (`10.0.19045-SP0`) | Chạy môi trường XAMPP local |
| **Ngôn ngữ & Backend** | **Đã xác minh:** PHP `8.2.12` (cli, ZTS x64); extensions: `curl`, `json`, `mbstring`, `mysqli`, `openssl`, `pdo_mysql` | **Không dùng framework PHP** (PHP thuần) |
| **Frontend Libraries** | **Đã xác minh từ mã nguồn:** AdminLTE, Bootstrap 4, jQuery, DataTables, Select2, Chart.js (khu Admin); HTML/CSS/JS/Bootstrap (khu Client) | Không có `Node.js` cài trên máy |
| **Cơ sở dữ liệu** | **Đã xác minh:** MariaDB `10.4.32` (`C:\xampp\mysql\bin\mysql.exe`), cổng `3306` đang `LISTENING`, `gym_management` có `46` bảng InnoDB (`1.97 MB`), `3` user mồ côi `role_id=3` | **`config/db.php` & `includes/config.php` ghi cứng `'gym_management'`.** Bắt buộc dùng mirror tạm + `DbGuard` trỏ `gym_management_test` (chưa tạo) |
| **Web Server** | **Đã xác minh:** Apache/httpd cổng `80` đang `LISTENING` | **Dự kiến:** có thể dùng PHP Built-in Server (`127.0.0.1`) với cấu hình tách biệt khi chạy automated test |
| **Trình duyệt đã cài** | **Đã xác minh:** Google Chrome `159.0.8154.110`, Microsoft Edge `159.0.4402.55` | Phục vụ kiểm thử UI/responsive thủ công (nếu được duyệt thực thi) |
| **Dịch vụ AI điểm danh** | **Đã xác minh:** `ai-face-service/.venv` có đủ thư viện AI; không có `.env`; cổng `8000` chưa chạy; `storage/face_templates/` có 6 ảnh cũ chưa rõ quyền dùng (`face_profiles` có `0` dòng) | **Chưa bật Flask.** Không dùng 6 ảnh cũ; `TC-M3-INT-010` giữ `Blocked` nếu chưa có ảnh mẫu được phép dùng |
| **Công cụ kiểm thử tự động** | **Đã xác minh:** Không có `Composer`/`Node.js`. Có `C:\xampp\php\phpunit.bat` nhưng là bản **PEAR PHPUnit cũ (2001–2013)** | **Dự kiến:** viết bộ test bằng **PHP 8.2 CLI thuần + PDO/mysqli + cURL** *(không phụ thuộc PHPUnit cũ dễ không tương thích PHP 8.2)* |
| **Công cụ đo Code Coverage** | **Đã xác minh:** Không có `Xdebug` và không có `PCOV` trong `php -m` | **Dự kiến:** không đo được Line/Branch Code Coverage; chỉ báo cáo Test Execution Rate, Test Pass Rate và Functional Coverage *(chờ xác nhận nếu muốn cài thêm Xdebug/PCOV)* |
| **Công cụ quản lý Defect** | **Đã duyệt:** [DEFECT_LIST.xlsx](DEFECT_LIST.xlsx), [DEFECT_STATUS_REPORT.md](DEFECT_STATUS_REPORT.md) và thư mục [DEFECT_EVIDENCE/](DEFECT_EVIDENCE/) | Hiện **`0` Open / `0` Fixed / `0` Retest / `0` Closed / `0` Rejected** |
| **Quản lý phiên bản** | **Đã xác minh:** Git `2.54.0.windows.1`, commit nền `cdcb66a` | Không thay đổi mã nguồn ứng dụng |

---

## 4. Phương pháp kiểm thử

| Phương pháp | Áp dụng cho module | Mục tiêu cụ thể |
|---|---|---|
| **Functional Testing** | Tất cả 21 module | Xác minh CRUD và luồng nghiệp vụ chính/phụ đúng yêu cầu |
| **Integration Testing** | `USER`, `MEM`, `TRN`, `CART`, `PAY`, `INT` | Đối chiếu đồng bộ giữa Client ↔ Admin ↔ DB ↔ dịch vụ AI |
| **Validation Testing** | `AUTH`, `USER`, `MEM`, `STAFF`, `REG`, `PROF`, `PRD`, `SRV`, `SCH`, `RPT` | Kiểm tra bắt buộc, định dạng email/SĐT/ngày, giá trị hợp lệ, upload file |
| **Negative Testing** | `AUTH`, `LOGIN`, `RBAC`, `ORD`, `PAY`, `PRD`, `SRV`, `INT` | Kiểm tra truy cập trái phép, ID sai, thiếu/sai biên lai, hủy sai trạng thái, AI tắt |
| **Boundary Value Analysis** | `REG`, `PROF`, `CART`, `SCH`, `PRD`, `RPT` | Độ dài password/username, height/weight (`0`/`300`/`301`), tồn kho (`N`/`N+1`), `0`/`-1`, `from > to` |
| **Equivalence Partitioning** | `USER`, `MEM`, `PKG`, `CART`, `ORD`, `PAY`, `REV`, `SRV` | Phân lớp trạng thái tài khoản, loại item (`product`/`package`/`service`/`class`), trạng thái đơn hàng, phương thức thanh toán |
| **Regression Testing (dự kiến)** | Toàn bộ luồng lõi sau khi sửa Defect | Chạy lại script tự động sau khi dev sửa lỗi trước khi chuyển `Retest` → `Closed` |
| **Automated Testing (dự kiến)** | Chi tiết tại [KE_HOACH_KIEM_THU_TU_DONG.md](KE_HOACH_KIEM_THU_TU_DONG.md) | Tự động hóa các luồng DB, RBAC, HTTP CRUD, tính tiền, tồn kho, doanh thu, tích hợp |

---

## 5. Tiêu chí Bắt đầu / Kết thúc & Đánh giá kết quả

### 5.1. Entry Criteria
- Test Plan, bộ `145` Test Case và phân công được nhóm trưởng/người dùng **duyệt**.
- Môi trường kiểm thử cô lập `gym_management_test` được khởi tạo thành công và xác minh không ghi nhầm vào `gym_management`.
- Bộ script kiểm thử tự động hoàn tất và kiểm tra chạy thử không làm bẩn dữ liệu gốc.

### 5.2. Exit Criteria
- `100%` Test Case (`145` TC) có trạng thái thực tế (`Pass`/`Fail`/`Blocked`) — không còn `Not Run` mà không có lý do được phê duyệt.
- `100%` Test Case `Fail` được lập `Defect ID` (`DEF-M<1|2|3>-<NNN>`) kèm bước tái hiện và `Evidence`.
- Mọi số liệu khớp 100% giữa `TEST_CASE_TONG_HOP.xlsx`, báo cáo thực thi, báo cáo độ phủ, danh sách Defect và báo cáo tổng kết.
- DB gốc `gym_management` được kiểm tra còn nguyên vẹn.

### 5.3. Quy tắc đánh giá trạng thái
- **`Pass`**: Thực thi thực tế; 100% kỳ vọng (HTTP/JSON/UI & DB) đều đạt; có Evidence.
- **`Fail`**: Thực thi thực tế; có sai lệch so với kỳ vọng (sai nghiệp vụ, sai tiền/tồn kho, hở quyền, Fatal/SQL error); bắt buộc lập Defect + Evidence.
- **`Blocked`**: Không thể thực thi trọn vẹn do thiếu điều kiện môi trường, phụ thuộc dịch vụ ngoài hoặc chức năng chưa triển khai; ghi rõ nguyên nhân.
- **`Not Run`**: Chưa thực thi.

### 5.4. Chỉ số báo cáo (phân tách bắt buộc)
- **Test Case Execution Rate** $= \frac{\text{Pass} + \text{Fail} + \text{Blocked}}{\text{Tổng số TC}} \times 100\%$ *(hoặc nêu kèm tỷ lệ không tính `Blocked` để minh bạch)*.
- **Test Pass Rate** $= \frac{\text{Số TC Pass}}{\text{Số TC đã thực thi}} \times 100\%$ *(và có thể báo cáo bổ sung $\frac{\text{Pass}}{\text{Pass} + \text{Fail}}$ để rõ ảnh hưởng của `Blocked`)*.
- **Code Coverage (Line/Branch/Function)**: **Không đồng nhất** với Test Pass Rate. Do PHP thiếu `Xdebug`/`PCOV`, chỉ số này hiện là **`Chưa đo được (Blocked – thiếu Xdebug/PCOV)`**.

---

## 6. Quy trình xử lý Defect & Mức độ phân loại

- **Severity:** `Critical` (mất dữ liệu, bỏ qua xác thực/phân quyền nghiêm trọng, crash hệ thống), `High` (sai tiền/tồn kho/doanh thu, hỏng luồng chính), `Medium` (lỗi nhánh phụ, thiếu validate backend), `Low` (lỗi UI/hiển thị/chính tả).
- **Priority:** `P1 - Urgent`, `P2 - High`, `P3 - Medium`, `P4 - Low`.
- **Vòng đời:** `Open` → `Fixed` (dev báo đã sửa) → `Retest` (QA chạy lại kèm Evidence) → `Closed` (đạt) hoặc mở lại `Open` (chưa đạt) / `Rejected` (không phải lỗi phần mềm kèm giải thích).
- **Cấm:** Không tự tạo Defect giả, không đánh dấu `Fixed`/`Closed` khi chưa có kiểm thử lại thực tế.

---

## 7. Quản lý rủi ro

| Rủi ro | Mức độ | Biện pháp giảm thiểu |
|---|---|---|
| Ghi nhầm dữ liệu kiểm thử vào `gym_management` | Cao | Dùng DB độc lập `gym_management_test` + kiểm tra guard tên DB trong script trước mọi thao tác ghi |
| Lỗi `Critical` ảnh hưởng dây chuyền khi thực thi | Cao | Dừng ngay phần test rủi ro, lưu Evidence và báo cáo ngay trước khi tiếp tục |
| Chênh lệch `45` bảng SQL dump vs `46` bảng local (`face_profiles`) | Trung bình | Ghi rõ trong `TC-M1-DB-001` và kiểm thử rõ kịch bản import sạch từ SQL dump |
| Cổng `8000` (AI Face) chưa bật / thiếu camera & ảnh mẫu | Trung bình | Xác nhận ở bước chuẩn bị môi trường; phần không đủ điều kiện đánh dấu `Blocked` |
| Không có `Xdebug`/`PCOV` để đo Code Coverage | Trung bình | Báo cáo rõ `Blocked` đối với Code Coverage; không giả lập phần trăm |
| Khác biệt hành vi giữa PHPUnit cũ (`2013`) và PHP `8.2.12` | Thấp | Dùng PHP 8.2 CLI test runner thuần không phụ thuộc thư viện cũ |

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

## Lịch sử thay đổi tài liệu (Changelog)

| Phiên bản | Ngày | Người thực hiện | Nội dung thay đổi |
|---|---|---|---|
| `1.0` | `20/12/2026` | TV1 (Nhóm trưởng) | Khởi tạo từ hồ sơ Giai đoạn 1 (`145` TC, `100% Not Run`). |
| `1.1` | `20/12/2026` | TV1 (Nhóm trưởng) | Bổ sung kết quả xác minh môi trường (`:80`/`:3306`, `.venv`, PEAR PHPUnit 2013). |
| `1.2` | `20/12/2026` | TV1 (Nhóm trưởng) | Hoàn thiện đủ 14/14 mục Test Plan (Cấp độ, Tạm dừng/Tiếp tục, Tiến độ, Giả định/Dự phòng, Changelog); cập nhật phát hiện kiểm tra an toàn GĐ2 (`config/*.php` ghi cứng DB, 6 ảnh cũ `storage/face_templates/`, bộ theo dõi Defect). |
