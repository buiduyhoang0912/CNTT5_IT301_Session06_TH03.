# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh sách đơn | Chọn `"1"` (`str`), đầu vào hàm là `orders` (`list`) | Từng dòng `"<i>. <mã> \| <trạng thái> \| <tiền>"`, cuối cùng `"Tổng: <n> đơn"` | Bẫy 3 (danh sách rỗng): `"Chưa có đơn nào."` |
| 2. Nhận đơn | Chọn `"2"`, `code` (`str`, chuẩn hóa `strip().upper()`), `amount_text` (`str` số nguyên dương) | Thêm `[code, "MOI", amount]` vào cuối `orders`, in `"Đã nhận đơn <MÃ> (<tiền>)."` | Bẫy 5 (sai mã dạng `PC` + 4 chữ số): `"Lỗi: Mã đơn phải có dạng PC và 4 chữ số"`; (tiền `<= 0` hoặc không phải số nguyên): `"Lỗi: Số tiền phải là số nguyên dương"` |
| 3. Hủy đơn | Chọn `"3"`, `code` (`str`, chuẩn hóa `strip().upper()`) | Chuyển mọi đơn cùng mã đang `"MOI"` sang `"HUY"`, in `"Đã hủy <k> đơn."` | Bẫy 5 (mã không tồn tại hoặc toàn bộ đã `"HUY"`): `"Lỗi: Không có đơn <MÃ> đang chờ"` |
| 4.1. Bỏ đơn hủy | Chọn `"4"` rồi `"1"`, đầu vào hàm là `orders` (`list`) | Dồn tại chỗ, cắt đuôi 1 lần; in `"Đã bỏ <k> đơn hủy. Còn <n> đơn."` | Bẫy 1: giữ nguyên thứ tự các đơn `"MOI"`. Bẫy 3 (rỗng): `"Đã bỏ 0 đơn hủy. Còn 0 đơn."`. Bẫy 4 (200.000 đơn, bỏ 100.000 đơn): chạy trong `< 2` giây (`O(n)`) |
| 4.2. Gộp đơn trùng liền nhau | Chọn `"4"` rồi `"2"`, đầu vào hàm là `orders` (`list`) | Giữ đơn đầu mỗi nhóm trùng mã liền nhau, cắt đuôi 1 lần; in `"Đã gộp <k> đơn trùng. Còn <n> đơn."` | Bẫy 2 (`A, B, A`): không gộp, `k = 0`. Bẫy 3 (rỗng hoặc 1 đơn): `k = 0`, không lỗi |
| 4.3. Đảo thứ tự | Chọn `"4"` rồi `"3"`, đầu vào hàm là `orders` (`list`) | Đổi chỗ đối xứng bằng hai chỉ số `left_idx`, `right_idx`; in `"Đã đảo thứ tự danh sách."` | Bẫy 3 (rỗng hoặc 1 đơn): giữ nguyên danh sách, không lỗi |
| 5. Thoát / Nhập sai menu | Chọn `"5"` hoặc chuỗi bất kỳ ở menu chính / menu phụ | Chọn `"5"`: `"Đã chốt danh sách đơn. Tạm biệt!"` và kết thúc | Bẫy 5 (sai menu chính): `"Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."`; (sai menu phụ): `"Lựa chọn không hợp lệ."` |

## 2. Luồng chương trình

1. Khởi tạo `orders = make_orders()` (9 đơn mẫu).
2. Lặp vô hạn hiển thị `show_menu()` và đọc `choice = input("Chọn chức năng (1-5): ").strip()`:
   - `"1"`: gọi `show_orders(orders)` (nếu rỗng in `"Chưa có đơn nào."`, ngược lại duyệt in từng dòng kèm `money(amount)` và tổng số đơn).
   - `"2"`: đọc `code`, `amount_text`; gọi `add_order(orders, code, amount_text)` trong `try ... except ValueError`, nếu lỗi in `"Lỗi: <error>"` và quay lại menu.
   - `"3"`: đọc `code`; gọi `cancel_order(orders, code)` trong `try ... except ValueError`, nếu lỗi in `"Lỗi: <error>"` và quay lại menu.
   - `"4"`: gọi `clean_menu(orders)` in menu phụ `1/2/3`, đọc `sub_choice`:
     - `"1"` -> `drop_cancelled(orders)` (gọi `compact(orders)` rồi `del orders[kept_count:]` một lần).
     - `"2"` -> `merge_duplicates(orders)` (hai chỉ số `write_idx`, `read_idx` giữ phần tử đầu mỗi nhóm mã khác phần tử trước đó rồi `del orders[write_idx:]`).
     - `"3"` -> `reverse_in_place(orders)` (đổi chỗ `orders[left_idx]`, `orders[right_idx]` trong khi `left_idx < right_idx`).
     - khác -> in `"Lựa chọn không hợp lệ."`.
   - `"5"`: in `"Đã chốt danh sách đơn. Tạm biệt!"` và `break`.
   - khác: in `"Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."`.

## 3. Chạy tay compact

Danh sách mẫu ban đầu (9 đơn):
`['PC1001'(MOI), 'PC1002'(HUY), 'PC1003'(MOI), 'PC1003'(MOI), 'PC1004'(HUY), 'PC1005'(MOI), 'PC1005'(MOI), 'PC1005'(MOI), 'PC1006'(MOI)]`

Ban đầu: `write_idx = 0`, `assigns = 0`. Nếu `orders[read_idx][1] == "MOI"`: khi `read_idx != write_idx` thì hoán đổi `orders[write_idx], orders[read_idx]` (`assigns += 2`), sau đó tăng `write_idx += 1`.

| Chỉ số đọc | Chỉ số ghi (sau bước) | Danh sách mã sau bước | Số lần gán |
|---|---|---|---|
| `0` (`PC1001`, MOI) | `1` | `['PC1001', 'PC1002', 'PC1003', 'PC1003', 'PC1004', 'PC1005', 'PC1005', 'PC1005', 'PC1006']` | `0` |
| `1` (`PC1002`, HUY) | `1` | `['PC1001', 'PC1002', 'PC1003', 'PC1003', 'PC1004', 'PC1005', 'PC1005', 'PC1005', 'PC1006']` | `0` |
| `2` (`PC1003`, MOI) | `2` | `['PC1001', 'PC1003', 'PC1002', 'PC1003', 'PC1004', 'PC1005', 'PC1005', 'PC1005', 'PC1006']` | `2` |
| `3` (`PC1003`, MOI) | `3` | `['PC1001', 'PC1003', 'PC1003', 'PC1002', 'PC1004', 'PC1005', 'PC1005', 'PC1005', 'PC1006']` | `4` |
| `4` (`PC1004`, HUY) | `3` | `['PC1001', 'PC1003', 'PC1003', 'PC1002', 'PC1004', 'PC1005', 'PC1005', 'PC1005', 'PC1006']` | `4` |
| `5` (`PC1005`, MOI) | `4` | `['PC1001', 'PC1003', 'PC1003', 'PC1005', 'PC1004', 'PC1002', 'PC1005', 'PC1005', 'PC1006']` | `6` |
| `6` (`PC1005`, MOI) | `5` | `['PC1001', 'PC1003', 'PC1003', 'PC1005', 'PC1005', 'PC1002', 'PC1004', 'PC1005', 'PC1006']` | `8` |
| `7` (`PC1005`, MOI) | `6` | `['PC1001', 'PC1003', 'PC1003', 'PC1005', 'PC1005', 'PC1005', 'PC1004', 'PC1002', 'PC1006']` | `10` |
| `8` (`PC1006`, MOI) | `7` | `['PC1001', 'PC1003', 'PC1003', 'PC1005', 'PC1005', 'PC1005', 'PC1006', 'PC1002', 'PC1004']` | `12` |

Kết thúc vòng duyệt: `compact` trả về `(7, 12)` — 7 đơn `"MOI"` giữ nguyên thứ tự ở đầu (`[:7]`), 2 đơn `"HUY"` (`PC1002`, `PC1004`) dồn về cuối (`[7:]`), tổng cộng `12` lần gán phần tử vào list.

## 4. remove trong vòng lặp và dồn tại chỗ

| Cách | Số phần tử bị dịch | Big-O |
|---|---|---|
| `remove` trong vòng lặp | Mỗi lần xóa 1 đơn `"HUY"` phải tìm từ đầu rồi dịch toàn bộ phần tử đứng sau sang trái 1 ô; với `n` đơn có `k` đơn hủy (ví dụ `k = n/2`), tổng số lần dịch cỡ `n² / 4` (tới hàng tỷ phép dịch với `n = 200.000`) | Thời gian **`O(n²)`**, bộ nhớ phụ `O(1)` |
| Dồn tại chỗ | Chỉ duyệt 1 lượt (`n` bước), mỗi đơn `"MOI"` sai vị trí chỉ hoán đổi/ghi tối đa 1 lần (tối đa `2n` lần gán với hoán đổi hoặc `n` lần gán nếu ghi đè) | Thời gian **`O(n)`**, bộ nhớ phụ **`O(1)`** |

**Vì sao `del orders[k:]` ở cuối chỉ chạy một lần là chấp nhận được:**
- Khi mọi đơn `"HUY"` đã được dồn hết về cuối mảng (`orders[k:]`), lệnh `del orders[k:]` chỉ thực hiện **một lần duy nhất** để giải phóng phần đuôi liên tiếp dài `n - k` mà không hề dịch bất kỳ phần tử nào còn giữ lại ở `orders[:k]`.
- Chi phí cắt đuôi một lần tối đa là `O(n - k)` (cộng với vòng dồn `O(n)` vẫn cho tổng thời gian **`O(n)`**), thay vì `O(n)` cho *mỗi* phần tử bị xóa như `pop`/`remove` trong vòng lặp.
