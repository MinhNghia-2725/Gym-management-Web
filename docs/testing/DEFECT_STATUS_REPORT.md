# BÁO CÁO TRẠNG THÁI LỖI (DEFECT STATUS REPORT)

**Dự án:** Hệ thống Quản lý Phòng Gym (`Gym-Management-Web-master`)  
**Ngày cập nhật:** `24/12/2026`  
**Giai đoạn:** Đã hoàn tất thực thi kiểm thử cả 3 thành viên — TV1 (`47/47` TC), TV2 (`44/44` TC) và TV3 (`54/54` TC); chờ sửa lỗi và bước `Retest`  
**Nguồn dữ liệu chuẩn:** [DEFECT_LIST.xlsx](DEFECT_LIST.xlsx) | Thư mục bằng chứng: [DEFECT_EVIDENCE/](DEFECT_EVIDENCE/)

> **Lưu ý kiểm soát:** Toàn bộ **`38` Defect** hiện ở trạng thái **`Open`** (không tự sửa mã nguồn và không tự chuyển sang `Fixed`/`Closed` khi chưa có kiểm thử lại thực tế). Số liệu bên dưới được tổng hợp trực tiếp từ `38` bản ghi trong sheet `Defect_List` của `DEFECT_LIST.xlsx` (`11` TV1 + `10` TV2 + `17` TV3).

---

## 1. Thống kê tổng quan theo trạng thái

| Trạng thái | Số lượng | Tỷ lệ |
|---|---:|---:|
| `Open` | 38 | 100.0% |
| `Fixed` | 0 | 0.0% |
| `Retest` | 0 | 0.0% |
| `Closed` | 0 | 0.0% |
| `Rejected` | 0 | 0.0% |
| **Tổng cộng** | **38** | **100.0%** |

## 2. Thống kê theo mức độ nghiêm trọng (Severity) & Ưu tiên (Priority)

| Severity | P1 - Urgent | P2 - High | P3 - Medium | P4 - Low | Tổng |
|---|---:|---:|---:|---:|---:|
| `Critical` | 5 | 0 | 0 | 0 | 5 |
| `High` | 6 | 9 | 0 | 0 | 15 |
| `Medium` | 0 | 10 | 2 | 0 | 12 |
| `Low` | 0 | 0 | 5 | 1 | 6 |
| **Tổng** | **11** | **19** | **7** | **1** | **38** |

## 3. Thống kê theo thành viên phụ trách

| Thành viên | Open | Fixed | Retest | Closed | Rejected | Tổng |
|---|---:|---:|---:|---:|---:|---:|
| TV1 – Admin, RBAC & DB (`DEF-M1-001..011`) | 11 | 0 | 0 | 0 | 0 | 11 |
| TV2 – Client & Thanh toán (`DEF-M2-001..010`) | 10 | 0 | 0 | 0 | 0 | 10 |
| TV3 – Lịch tập, DT, BC, SP, DV, Tích hợp (`DEF-M3-001..017`) | 17 | 0 | 0 | 0 | 0 | 17 |
| **Tổng** | **38** | **0** | **0** | **0** | **0** | **38** |

### Phân bổ theo Severity của từng thành viên

| Thành viên | Critical | High | Medium | Low | Tổng |
|---|---:|---:|---:|---:|---:|
| TV1 | 2 | 5 | 3 | 1 | 11 |
| TV2 | 1 | 3 | 3 | 3 | 10 |
| TV3 | 2 | 7 | 6 | 2 | 17 |
| **Tổng** | **5** | **15** | **12** | **6** | **38** |

## 4. Nhóm Defect ưu tiên xử lý khẩn (`Critical` & `High / P1 - Urgent`)

| Defect ID | Thành viên | Module | Test Case | Severity | Priority | Tóm tắt |
|---|---|---|---|---|---|---|
| `DEF-M1-001` | TV1 | AUTH | `TC-M1-AUTH-004` | Critical | P1 - Urgent | `admin/login.php` cho phép tài khoản role Hội viên (`role_id=6`) đăng nhập khu vực Admin và xem Dashboard |
| `DEF-M1-007` | TV1 | RBAC | `TC-M1-RBAC-006` | Critical | P1 - Urgent | `admin/process/_permission_guard.php` không tái kiểm tra `users.status='active'`, cho phép tài khoản bị khóa tiếp tục ghi DB |
| `DEF-M2-009` | TV2 | PAY | `TC-M2-PAY-005` | Critical | P1 - Urgent | Upload biên lai chuyển khoản chấp nhận file `.php` giả mạo MIME `image/png` |
| `DEF-M3-011` | TV3 | PRD | `TC-M3-PRD-010` | Critical | P1 - Urgent | `product_delete.php` ghép trực tiếp `$_GET['id']` vào SQL (SQLi + Fatal error) |
| `DEF-M3-014` | TV3 | INT | `TC-M3-INT-003` | Critical | P1 - Urgent | Trừ tồn kho sản phẩm 2 lần (`checkout` → `delivered`: `10 → 8 → 6`) |
| `DEF-M1-009` | TV1 | DB | `TC-M1-DB-001` | High | P1 - Urgent | Sai lệch schema: `database/gym_management.sql` (45 bảng) thiếu `face_profiles` (46 bảng local) và các bảng/cột mã nguồn tham chiếu |
| `DEF-M1-010` | TV1 | DB | `TC-M1-DB-003` | High | P1 - Urgent | Seed SQL có 3 bản ghi `users` mồ côi (`id=1,2,3`) mang `role_id=3` không tồn tại trong `roles` (vi phạm FK `users_ibfk_1`) |
| `DEF-M2-007` | TV2 | CART/PAY | `TC-M2-CART-005`, `TC-M2-PAY-009` | High | P1 - Urgent | Trừ `base_discount` 2 lần tại giỏ hàng, checkout và hóa đơn |
| `DEF-M3-001` | TV3 | SCH | `TC-M3-SCH-004` | High | P1 - Urgent | `training-schedules.php` kiểm tra trùng lịch khi sửa trước khi gán `$member_id`/`$trainer_id` |
| `DEF-M3-010` | TV3 | PRD | `TC-M3-PRD-005` | High | P1 - Urgent | `admin/product_edit.php` thiếu `auth.php` và kiểm tra quyền `MANAGE_SALES` |
| `DEF-M3-015` | TV3 | INT | `TC-M3-INT-004` | High | P1 - Urgent | Hủy đơn không thu hồi gói/dịch vụ (Client & Admin) và Admin hủy không hoàn kho |

## 5. Quy tắc cập nhật tiếp theo
1. Mọi Defect chỉ được chuyển từ `Open` → `Fixed` khi lập trình viên xác nhận đã sửa.
2. QA chỉ chuyển `Fixed` → `Retest` → `Closed` sau khi thực thi kiểm thử lại thực tế trên DB test cô lập kèm Evidence mới.
3. Không ghi đè hoặc xóa Defect của TV1, TV2 hoặc TV3; luôn đồng bộ 100% giữa `DEFECT_LIST.xlsx` và báo cáo này.
