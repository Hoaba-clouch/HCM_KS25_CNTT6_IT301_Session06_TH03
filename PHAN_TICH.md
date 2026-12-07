# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (Xem danh sách đơn) | Không cần nhập thêm (dùng `orders: list`) | In từng dòng `<i>. <mã> \| <trạng thái> \| <tiền>` và `Tổng: <n> đơn` (**Bẫy 1:** giữ đúng thứ tự sau khi dọn) | Danh sách rỗng (`[]`): in `Chưa có đơn nào.` |
| 2 (Nhận đơn) | `code` (`str`, dạng `PC` + 4 chữ số), `amount_text` (`str`, nguyên dương) | Thêm `[<MÃ>, "MOI", <tiền>]` vào cuối và in `Đã nhận đơn <MÃ> (<tiền>). Hiện có <n> đơn.` | **Bẫy 5:** mã sai dạng in `Lỗi: Mã đơn phải có dạng PC và 4 chữ số`; tiền `<= 0` hoặc không nguyên in `Lỗi: Số tiền phải là số nguyên dương`. |
| 3 (Hủy đơn) | `code` (`str`) | Chuyển mọi đơn mã đó đang `"MOI"` sang `"HUY"` và in `Đã hủy <k> đơn.` | **Bẫy 5 (không có hoặc đã hủy hết):** in `Lỗi: Không có đơn <MÃ> đang chờ`. |
| 4 (Dọn danh sách, 3 thao tác) | Menu phụ `choice` (`str`: `"1"` bỏ hủy, `"2"` gộp trùng liền nhau, `"3"` đảo thứ tự) | Chọn `1`: in `Đã bỏ <k> đơn hủy. Còn <n> đơn.` (**Bẫy 4:** 200.000 đơn chạy < 2 giây). Chọn `2`: in `Đã gộp <k> đơn trùng. Còn <n> đơn.` (**Bẫy 2:** chỉ gộp trùng liền nhau, `A, B, A` giữ nguyên). Chọn `3`: in `Đã đảo thứ tự danh sách.` (**Bẫy 3:** rỗng hoặc 1 đơn giữ nguyên không lỗi). | **Bẫy 5 (menu phụ sai):** in `Lựa chọn không hợp lệ.` |
| 5 & Menu chính | `choice` (`str`: `"1"`–`"5"`) | Gọi chức năng 1–4; chọn `"5"` in `Đã chốt danh sách đơn. Tạm biệt!` và thoát | **Bẫy 5 (menu chính sai):** in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại. |

## 2. Luồng chương trình

```text
Khởi tạo orders = make_orders()
Lặp vô hạn:
    In menu chính (1..5)
    Đọc choice = input("Chọn chức năng (1-5): ").strip()
    Nếu choice == "1":
        Nếu orders rỗng -> in "Chưa có đơn nào."; ngược lại in từng đơn và "Tổng: <n> đơn"
    Ngược lại nếu choice == "2":
        Đọc code, amount_text -> thử add_order(...) -> in kết quả hoặc "Lỗi: <thông báo>"
    Ngược lại nếu choice == "3":
        Đọc code -> thử cancel_order(...) -> in "Đã hủy <k> đơn." hoặc "Lỗi: <thông báo>"
    Ngược lại nếu choice == "4":
        In menu phụ (1: bỏ đơn hủy, 2: gộp đơn trùng, 3: đảo thứ tự)
        Đọc lựa chọn phụ -> gọi drop_cancelled / merge_duplicates / reverse_in_place hoặc in "Lựa chọn không hợp lệ."
    Ngược lại nếu choice == "5":
        In "Đã chốt danh sách đơn. Tạm biệt!" và thoát vòng lặp
    Ngược lại:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Chạy tay compact

Với 9 đơn mẫu (`PC1001(MOI), PC1002(HUY), PC1003(MOI), PC1003(MOI), PC1004(HUY), PC1005(MOI), PC1005(MOI), PC1005(MOI), PC1006(MOI)`), khởi tạo `write = 0`, `assigns = 0` (hoán đổi `orders[write], orders[read]` khi `write != read`, mỗi lần hoán đổi tính `2` phép gán):

| Chỉ số đọc | Chỉ số ghi | Danh sách mã sau bước | Số lần gán |
|---|---|---|---|
| `0` (`PC1001`, `MOI`) | `1` | `['PC1001', 'PC1002', 'PC1003', 'PC1003', 'PC1004', 'PC1005', 'PC1005', 'PC1005', 'PC1006']` | `0` |
| `1` (`PC1002`, `HUY`) | `1` | `['PC1001', 'PC1002', 'PC1003', 'PC1003', 'PC1004', 'PC1005', 'PC1005', 'PC1005', 'PC1006']` | `0` |
| `2` (`PC1003`, `MOI`) | `2` | `['PC1001', 'PC1003', 'PC1002', 'PC1003', 'PC1004', 'PC1005', 'PC1005', 'PC1005', 'PC1006']` | `2` |
| `3` (`PC1003`, `MOI`) | `3` | `['PC1001', 'PC1003', 'PC1003', 'PC1002', 'PC1004', 'PC1005', 'PC1005', 'PC1005', 'PC1006']` | `4` |
| `4` (`PC1004`, `HUY`) | `3` | `['PC1001', 'PC1003', 'PC1003', 'PC1002', 'PC1004', 'PC1005', 'PC1005', 'PC1005', 'PC1006']` | `4` |
| `5` (`PC1005`, `MOI`) | `4` | `['PC1001', 'PC1003', 'PC1003', 'PC1005', 'PC1004', 'PC1002', 'PC1005', 'PC1005', 'PC1006']` | `6` |
| `6` (`PC1005`, `MOI`) | `5` | `['PC1001', 'PC1003', 'PC1003', 'PC1005', 'PC1005', 'PC1002', 'PC1004', 'PC1005', 'PC1006']` | `8` |
| `7` (`PC1005`, `MOI`) | `6` | `['PC1001', 'PC1003', 'PC1003', 'PC1005', 'PC1005', 'PC1005', 'PC1004', 'PC1002', 'PC1006']` | `10` |
| `8` (`PC1006`, `MOI`) | `7` | `['PC1001', 'PC1003', 'PC1003', 'PC1005', 'PC1005', 'PC1005', 'PC1006', 'PC1002', 'PC1004']` | `12` |

Kết thúc: giữ được `7` đơn `"MOI"` đúng thứ tự ở đầu, `2` đơn `"HUY"` ở cuối, tổng số lần gán là `12`.

## 4. remove trong vòng lặp và dồn tại chỗ

| Cách | Số phần tử bị dịch | Big-O |
|---|---|---|
| `remove` trong vòng lặp | Mỗi lần xóa 1 đơn ở vị trí `i`, phải dịch trái toàn bộ `n - 1 - i` phần tử phía sau. Với `k` đơn hủy xen kẽ (ví dụ `k = n/2 = 100.000` trong `200.000` đơn), tổng số lượt dịch cỡ `(n/2)^2 / 2 ≈ n^2 / 8` (hàng tỷ phép dịch). | `O(n^2)` |
| Dồn tại chỗ (hai chỉ số) | Chỉ đọc mỗi phần tử 1 lần và ghi trực tiếp vào vị trí `write`; mỗi đơn giữ lại được gán tối đa `1` lần (`<= n` phép gán, không dịch dãy sau mỗi đơn hủy). | `O(n)` |

- **Vì sao `del orders[k:]` ở cuối chỉ chạy một lần là chấp nhận được:** Việc cắt bỏ phần đuôi `[k:]` chỉ xóa đoạn liên tiếp ở cuối danh sách (không có phần tử nào nằm sau đoạn bị xóa nên không phải dồn dịch phần tử còn lại; Python chỉ giải phóng tham chiếu phần đuôi trong `O(n - k) <= O(n)`). Vì lệnh này chỉ chạy **đúng một lần** sau khi vòng lặp kết thúc, tổng thời gian toàn hàm vẫn giữ nguyên ở mức tuyến tính **`O(n)`**.
