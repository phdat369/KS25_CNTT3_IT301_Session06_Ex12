# Phân tích và thiết kế: dọn danh sách đơn tại chỗ

## 1. Input / Output

| Hàm                 | Đầu vào (kiểu dữ liệu)                              | Trả về khi hợp lệ                  | Trả về trong các bẫy                                                                               |
| -------------------- | --------------------------------------------------------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `remove_cancelled` | `orders`: list các tuple `(mã đơn, trạng thái)` | Số đơn đã hủy và bị xóa (int) | Không có đơn hủy: trả về 0; toàn bộ đơn hủy: trả về số đơn ban đầu, list thành []  |
| `keep_last`        | `orders`: list; `k`: int                              | Số đơn đã bỏ (int)               | `k >= len(orders)`: trả về 0; `k <= 0`: xóa hết, trả về số đơn ban đầu                  |
| `cleanup_message`  | `orders`: list; `k`: int                              | Chuỗi thông báo kết quả (str)     | Vẫn xử lý đúng khi không có đơn hủy, toàn bộ đơn bị hủy hoặc k nằm ngoài giới hạn |

## 2. Bản cũ: vì sao bỏ sót, số tham chiếu phải dịch



Khi xóa GF2 tại index 1:

- GF3 đang ở index 2 được dịch về index 1
- Nhưng vòng lặp chuyển sang index tiếp theo là index 2
- Do đó GF3 bị bỏ qua mà chưa được kiểm tra
  Đây là lỗi khi vừa duyệt vừa thay đổi cấu trúc list

Số tham chiếu phải dịch:

- Xóa GF2 ở index 1: phải dịch 5 tham chiếu.
- Xóa GF6 ở index 4 trong danh sách lúc đó: phải dịch 1 tham chiếu

## 3. Cách dọn một lượt; chạy tay ví dụ



| Bước | Chỉ số đọc | Chỉ số ghi | List                           |
| ------ | -------------- | ------------ | ------------------------------ |
| 1      | 0              | 0            | GF1 hợp lệ, giữ GF1         |
| 2      | 1              | 1            | GF2 bị hủy, bỏ qua          |
| 3      | 2              | 1            | GF3 bị hủy, bỏ qua          |
| 4      | 3              | 1            | GF4 hợp lệ, ghi vào index 1 |
| 5      | 4              | 2            | GF5 hợp lệ, ghi vào index 2 |
| 6      | 5              | 3            | GF6 bị hủy, bỏ qua          |
| 7      | 6              | 3            | GF7 hợp lệ, ghi vào index 3 |

## 4. keep_last có ghi đè không

Không làm mất đơn chưa kịp dời vì:

- Các phần tử nguồn nằm ở vị trí start + i
- Các phần tử đích nằm ở vị trí i
- Vì start = n - k luôn lớn hơn 0 khi 0 < k < n, vị trí đích luôn nhỏ hơn vị trí nguồn
- Ta duyệt từ trái sang phải nên chưa ghi đè lên phần tử nguồn của vòng tiếp theo

## 5. Bộ dữ liệu thử

| Dữ liệu                                                | Kết quả mong đợi                                       | Kết quả chạy thật |
| -------------------------------------------------------- | ---------------------------------------------------------- | --------------------- |
| 7 đơn, GF2, GF3, GF6 bị hủy; giữ 3 đơn cuối      | Sau xóa hủy: GF1, GF4, GF5, GF7. Sau giữ: GF4, GF5, GF7 | Chưa chạy           |
| Không có đơn hủy: GF1 DONE, GF2 PENDING             | Trả về 0, giữ nguyên 2 đơn                           | Chưa chạy           |
| Toàn bộ bị hủy: GF1 CANCELLED, GF2 cancelled         | Trả về 2, list thành []                                 | Chưa chạy           |
| 3 đơn hợp lệ,k=5                                     | Trả về 0, giữ nguyên 3 đơn                           | Chưa chạy           |
| 3 đơn hợp lệ,k=0                                     | Trả về 3, list thành []                                 | Chưa chạy           |
| 3 đơn hợp lệ,k=-1                                    | Trả về 3, list thành []                                 | Chưa chạy           |
| 5 đơn hợp lệk=2                                      | Giữ đúng 2 đơn cuối, trả về 3                      | Chưa chạy           |
| 200.000 đơn, 66.667 đơn hủy, giữ 1.000 đơn cuối | Trả thông báo                                           | Chưa chạy           |

## 6. Độ phức tạp

| Cách            | Thời gian | Bộ nhớ phụ |
| ---------------- | ---------- | ------------- |
| Bản cũ         | O(n^2)     | O(1)          |
| remove_cancelled | O(n)       | O(1)          |
| keep_last        | O(n)       | O(1)          |
