# QUY ƯỚC LƯU TRỮ EVIDENCE KIỂM THỬ

Thư mục này dùng để lưu **bằng chứng kiểm thử thực tế (Evidence)** sinh ra từ **Giai đoạn 4 (Thực thi kiểm thử)**.  
Ở **Giai đoạn 1**, các thư mục con chưa chứa file kết quả kiểm thử nào.

## Cấu trúc thư mục
- `Admin_Evidence/` — Bằng chứng kiểm thử của **Thành viên 1** (`TC-M1-*`)
- `Client_Evidence/` — Bằng chứng kiểm thử của **Thành viên 2** (`TC-M2-*`)
- `Business_Evidence/` — Bằng chứng kiểm thử của **Thành viên 3** (`TC-M3-*`)

## Quy ước đặt tên file
```text
EV-<M1|M2|M3>-<MODULE>-<NNN>_<mo_ta_ngan>.<log|txt|json|sql|png|html>
```
Ví dụ:
- `EV-M1-AUTH-001_admin_login_ok.json`
- `EV-M2-PAY-001_checkout_cod_db.txt`
- `EV-M3-INT-003_double_stock_deduct.json`

## Nguyên tắc bắt buộc
1. Chỉ lưu Evidence thu được từ **lần chạy thực tế**.
2. Mọi Test Case trạng thái `Pass` hoặc `Fail` phải trỏ tới ít nhất 1 file Evidence tồn tại thực tế.
3. Không lưu dữ liệu cá nhân/mật khẩu thật nhạy cảm (chỉ sử dụng dữ liệu test trên `gym_management_test`).
