# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Menu chính | `choice` (`str`, `"1"`–`"5"`) | Chạy chức năng tương ứng | Nhập ngoài `"1"`–`"5"` (vd `"x"`): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |
| 1. Xem danh sách đơn | Không có | Từng dòng `<i>. <mã> \| <trạng thái> \| <tiền>` và `Tổng: <n> đơn` | Danh sách rỗng: `Chưa có đơn nào.` |
| 2. Nhận đơn | `code` (`str`), `amount_text` (`str`) | `Đã nhận đơn <MÃ>.` (thêm cuối danh sách với trạng thái `"MOI"`) | Mã sai dạng (vd `"PC12"`): `Lỗi: Mã đơn phải có dạng PC và 4 chữ số`<br>Số tiền không phải số nguyên dương (vd `"0"`, `"-5"`, `"abc"`): `Lỗi: Số tiền phải là số nguyên dương` |
| 3. Hủy đơn | `code` (`str`) | `Đã hủy <k> đơn.` (chuyển mọi đơn mã đó đang `"MOI"` sang `"HUY"`) | Không có đơn đang `"MOI"` (không tồn tại hoặc đã `"HUY"`): `Lỗi: Không có đơn <MÃ> đang chờ` |
| 4. Dọn danh sách (menu phụ) | `sub_choice` (`str`, `"1"`–`"3"`) | 1: `Đã bỏ <k> đơn hủy. Còn <n> đơn.`<br>2: `Đã gộp <k> đơn trùng. Còn <n> đơn.`<br>3: `Đã đảo thứ tự danh sách.` | Nhập ngoài `"1"`–`"3"` (vd `"9"`): `Lựa chọn không hợp lệ.`<br>Danh sách rỗng / 1 đơn: vẫn chạy bình thường, không báo lỗi |
| 5. Thoát | Không có | `Đã chốt danh sách đơn. Tạm biệt!` và kết thúc | Không có |

## 2. Luồng chương trình

1. Khởi tạo danh sách đơn mẫu `orders = make_orders()` (9 đơn, có 2 đơn `"HUY"` và các đơn `PC1003`, `PC1005` trùng liền nhau).
2. Lặp vô hạn (`while True`):
   - In menu chính (`show_menu()`).
   - Đọc `choice = input("Chọn chức năng (1-5): ").strip()`.
   - Nếu `choice == "1"`: gọi `show_orders(orders)`.
   - Nếu `choice == "2"`: đọc `code` và `amount_text`, gọi `add_order(orders, code, amount_text)` trong `try ... except ValueError` để in kết quả hoặc `Lỗi: <thông báo>`.
   - Nếu `choice == "3"`: đọc `code`, gọi `cancel_order(orders, code)` trong `try ... except ValueError` để in `Đã hủy <k> đơn.` hoặc `Lỗi: <thông báo>`.
   - Nếu `choice == "4"`: gọi `clean_menu(orders)` để hiện menu phụ và thực hiện `drop_cancelled`, `merge_duplicates`, hoặc `reverse_in_place`.
   - Nếu `choice == "5"`: in `Đã chốt danh sách đơn. Tạm biệt!` rồi `break`.
   - Khác `"1"`–`"5"`: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Chạy tay compact

Chạy `compact(orders)` trên 9 đơn mẫu (`PC1001(MOI), PC1002(HUY), PC1003(MOI), PC1003(MOI), PC1004(HUY), PC1005(MOI), PC1005(MOI), PC1005(MOI), PC1006(MOI)`):

| Chỉ số đọc | Chỉ số ghi | Danh sách mã sau bước | Số lần gán |
|---|---|---|---|
| 0 (`PC1001`, MOI) | 0 -> 1 | `[PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006]` (`read == write`, không đổi chỗ) | 0 |
| 1 (`PC1002`, HUY) | 1 | `[PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006]` | 0 |
| 2 (`PC1003`, MOI) | 1 -> 2 | `[PC1001, PC1003, PC1002, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006]` (hoán đổi vị trí 1 và 2) | 2 |
| 3 (`PC1003`, MOI) | 2 -> 3 | `[PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006]` (hoán đổi vị trí 2 và 3) | 4 |
| 4 (`PC1004`, HUY) | 3 | `[PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006]` | 4 |
| 5 (`PC1005`, MOI) | 3 -> 4 | `[PC1001, PC1003, PC1003, PC1005, PC1004, PC1002, PC1005, PC1005, PC1006]` (hoán đổi vị trí 3 và 5) | 6 |
| 6 (`PC1005`, MOI) | 4 -> 5 | `[PC1001, PC1003, PC1003, PC1005, PC1005, PC1002, PC1004, PC1005, PC1006]` (hoán đổi vị trí 4 và 6) | 8 |
| 7 (`PC1005`, MOI) | 5 -> 6 | `[PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1004, PC1002, PC1006]` (hoán đổi vị trí 5 và 7) | 10 |
| 8 (`PC1006`, MOI) | 6 -> 7 | `[PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006, PC1002, PC1004]` (hoán đổi vị trí 6 và 8) | 12 |

Kết quả trả về: `(7, 12)` — 7 đơn `"MOI"` giữ nguyên thứ tự ở đầu danh sách, 2 đơn `"HUY"` dồn về cuối, tổng cộng `12` lần gán phần tử vào list.

## 4. remove trong vòng lặp và dồn tại chỗ

| Cách | Số phần tử bị dịch | Big-O |
|---|---|---|
| `remove` trong vòng lặp | Mỗi lần `remove(order)` phải tìm kiếm từ đầu và dịch toàn bộ các phần tử đứng sau sang trái 1 vị trí. Với `n = 200.000` đơn và `100.000` đơn hủy, tổng số phần tử bị dịch cỡ hàng tỷ ($\approx n^2 / 4$). | **O(n²)** |
| Dồn tại chỗ | Duyệt đúng 1 lượt bằng hai chỉ số `read_idx` và `write_idx`, mỗi đơn `"MOI"` chỉ dời tối đa 1 lần (tối đa `2n` phép gán). Với `200.000` đơn chỉ cần vài trăm nghìn thao tác. | **O(n)** |

- **Vì sao `del orders[k:]` ở cuối chỉ chạy một lần là chấp nhận được?**
  Vì phần cần xóa nằm ở **cuối** danh sách (từ chỉ số `k` đến hết), nên không có phần tử nào đứng sau cần phải dồn sang trái. Thao tác cắt phần đuôi một lần chỉ giải phóng các phần tử thừa ở cuối và cập nhật độ dài list (tốn O(n − k) hoặc O(1) cho tham chiếu, chỉ chạy đúng 1 lần sau vòng lặp), giữ cho tổng độ phức tạp của toàn bộ hàm `drop_cancelled` vẫn là **O(n)**.
