# THƯ MỤC BẰNG CHỨNG LỖI (DEFECT EVIDENCE)

Thư mục này lưu **bằng chứng thực tế** của từng Defect đã được tái hiện khi thực thi kiểm thử (Giai đoạn 4).  
Hiện tại thư mục đang **trống** (chưa thực thi kiểm thử, `0` Defect).

## Quy ước đặt tên
```text
DEF-M<1|2|3>-<NNN>_<mo_ta_ngan>.<log|txt|json|sql|png|html>
```
Ví dụ:
- `DEF-M1-001_admin_member_role_bypass.json`
- `DEF-M3-001_double_stock_deduction.txt`

## Nguyên tắc
1. Không tạo bằng chứng giả hoặc bằng chứng từ suy đoán tĩnh.
2. Mọi Defect trong `DEFECT_LIST.xlsx` phải tham chiếu tới ít nhất 1 file tồn tại trong thư mục này.
3. Khi kiểm thử lại (`Retest`), lưu thêm file bằng chứng hậu tố `_retest` (không ghi đè bằng chứng lỗi ban đầu).
