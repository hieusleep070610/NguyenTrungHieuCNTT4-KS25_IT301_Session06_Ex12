# Phân tích và thiết kế: dọn danh sách đơn tại chỗ

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `remove_cancelled` | List order | Xoá các đơn có status là Cancelled | List rỗng, đơn huỷ đứng liền kề |
| `keep_last` | List order | Giữ k đơn ở cuối | k >= số đơn |
| `cleanup_message` | 2 hàm trên | Hiển thị thông báo | Đã xóa ... đơn hủy, bỏ...đơn cũ, còn...đơn. \| đơn đầu: |

## 2. Bản cũ: vì sao bỏ sót, số tham chiếu phải dịch

Vấn đề xảy ra:

Khi xóa GF2, các phần tử phía sau dịch sang trái.

- GF3 từ vị trí 2 chuyển về vị trí 1.
- Nhưng vòng lặp chuyển sang vị trí tiếp theo.
- Vì vậy GF3 bị bỏ qua, không được kiểm tra.

Kết quả sai: GF3 vẫn còn trong danh sách dù đã bị hủy.

*Số tham chiếu phải dịch khi dùng remove*

Mỗi lần gọi `remove()`:

- Python phải tìm phần tử cần xóa.
- Các phần tử phía sau phải dịch sang trái.
- Nếu xóa nhiều phần tử, việc tìm kiếm và dịch chuyển phải lặp lại nhiều lần.

## 3. Cách dọn một lượt; chạy tay ví dụ

| Bước | Chỉ số đọc | Chỉ số ghi | List |
|---|---|---|---|
| 1 | 0 | 1 | GF1, GF2, GF3, GF4, GF5, GF6, GF7 |
| 2 | 1 | 1 | GF1, GF2, GF3, GF4, GF5, GF6, GF7 |
| 3 | 2 | 1 | GF1, GF2, GF3, GF4, GF5, GF6, GF7 |
| 4 | 3 | 2 | GF1, GF4, GF3, GF4, GF5, GF6, GF7 |
| 5 | 4 | 3 | GF1, GF4, GF5, GF4, GF5, GF6, GF7 |
| 6 | 5 | 3 | GF1, GF4, GF5, GF4, GF5, GF6, GF7 |
| 7 | 6 | 4 | GF1, GF4, GF5, GF7, GF5, GF6, GF7 |

## 4. keep_last có ghi đè không

Hàm keep_last() sửa tại chỗ, giữ đúng thứ tự các đơn cuối và không làm mất dữ liệu chưa được sao chép.

Vì Dữ liệu dữ ở cuối list.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| GF1 DONE, GF2 CANCELLED, GF3 CANCELLED, GF4 DONE | Xóa 2 đơn hủy, còn GF1, GF4 | ('GF1', 'DONE'), ('GF4', 'DONE') |
| GF1 DONE, GF2 DONE, GF3 PENDING | Xóa 0 đơn, giữ nguyên list | Xóa đơn hủy: 0 \| [('GF1', 'DONE'), ('GF4', 'DONE'), ('GF5', 'PENDING'), ('GF7', 'DONE')] |
| GF1 CANCELLED, GF2 CANCELLED | Xóa 2 đơn, list rỗng | [] |

## 6. Độ phức tạp

| Cách | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Bản cũ | O(n²) | O(1) |
| remove_cancelled | O(n) | O(1) |
| keep_last | O(n) | O(1) |
