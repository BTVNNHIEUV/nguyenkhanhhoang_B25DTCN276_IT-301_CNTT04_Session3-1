# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | không nhập, lấy danh sách orders ra xem | in từng đơn có số thứ tự rồi `Tổng: <n> đơn, thu hộ <tổng>` | danh sách rỗng: `Danh sách đơn đang trống.` |
| 2 | mã đơn, người nhận, quận (chữ), tiền thu hộ (chữ đổi ra số) | `Đã thêm đơn <MÃ>. Hiện có <n> đơn.` | `Lỗi: ...`: mã trống, mã đã tồn tại, người nhận trống, quận trống, tiền không phải số nguyên không âm |
| 3 | mã đơn (chữ) | `Tìm thấy: <đơn> (đã so sánh <k> mã).` | `Không tìm thấy đơn <MÃ> (đã so sánh <k> mã).` |
| 4 | tên quận (chữ) | `Quận <tên> có <k> đơn.` | nhập trống: `Lỗi: Quận không được để trống` |
| Menu | lựa chọn (chữ) | làm chức năng vừa chọn, chọn 5 in `Đã lưu ca làm việc. Tạm biệt!` rồi thoát | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi hỏi lại |

## 2. Luồng chương trình

- Tạo `orders = make_orders()`, rồi lặp: in menu, hỏi `Chọn chức năng (1-5):`.
- Bấm 1 -> `show_orders`, 2 -> `add_menu`, 3 -> `find_menu`, 4 -> `district_menu`; bấm 5 -> in `Đã lưu ca làm việc. Tạm biệt!` rồi dừng; bấm khác -> in `Lựa chọn không hợp lệ...` rồi hỏi lại.
- `show_orders`: rỗng thì in `Danh sách đơn đang trống.`, không thì in từng đơn kèm số thứ tự rồi in dòng tổng.
- `add_menu`: hỏi 4 thông tin, gọi `add_order`, in `Đã thêm...` hoặc `Lỗi: ...`.
- `find_menu`: hỏi mã, gọi `find_order`, in tìm thấy/không tìm thấy kèm số lần so sánh.
- `district_menu`: hỏi quận, trống thì báo lỗi, không thì in số đơn.

## 3. Số lần so sánh của tra cứu

| Trường hợp | 5 đơn mẫu | n đơn |
|---|---|---|
| Mã ở đầu | 1 | 1 |
| Mã ở cuối | 5 | n |
| Mã không có | 5 | n |

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem danh sách và tổng thu hộ | O(n) | đi hết danh sách để in và cộng tiền |
| 2. Thêm đơn mới | O(n) | đi hết danh sách để coi mã có trùng không |
| 3. Tra cứu theo mã | O(n), tốt nhất O(1) | tìm từ đầu, gặp là dừng, xấu nhất khi mã ở cuối hoặc không có |
| 4. Đếm đơn theo quận | O(n) | đi hết danh sách để đếm |
| Menu | O(1) | chỉ đọc lựa chọn rồi rẽ nhánh |
