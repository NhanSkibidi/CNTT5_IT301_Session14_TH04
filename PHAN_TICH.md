# Phân tích và thiết kế: soát vé Lotte Cinema

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Quét vé | Mã vé dạng chuỗi | Mời vào cùng ghế; thêm mã vào `scanned` | Vé trùng: `Vé <MÃ> đã quét, ghế <ghế>`; vé lạ/đã hoàn: `Vé không thuộc suất chiếu này: <MÃ>` |
| Hoàn vé | Mã vé dạng chuỗi | Trả ghế được mở lại; xóa vé khỏi dict | Vé đã quét: `Vé đã quét, không hoàn được`; vé lạ/đã hoàn: `Vé không thuộc suất chiếu này: <MÃ>` |
| Thống kê | Chọn 1 hoặc 2 | Dòng đã vào hoặc danh sách vé chưa vào theo thứ tự bán | Chọn sai: `Lựa chọn không hợp lệ.` |
| Thoát | Chọn 4 | In số khách đã vào và đóng cửa phòng chiếu | Chọn menu không hợp lệ: thông báo lỗi menu chính |

## 2. Luồng chương trình

### Quét vé
1. Chuẩn hóa mã bằng `strip().upper()`.
2. Nếu mã nằm trong `scanned`, báo vé đã quét kèm ghế.
3. Nếu không nằm trong `tickets`, báo vé không thuộc suất chiếu.
4. Nếu hợp lệ, thêm mã vào `scanned` và trả ghế.

### Hoàn vé
1. Chuẩn hóa mã.
2. Nếu mã nằm trong `scanned`, từ chối hoàn.
3. Nếu không nằm trong `tickets`, báo vé không thuộc suất chiếu.
4. Lấy ghế, xóa vé khỏi `tickets` và trả ghế.

### Thống kê
- Chọn 1: in `Đã vào k/n khách`.
- Chọn 2: duyệt `tickets` theo thứ tự chèn để lấy vé không nằm trong `scanned`.

### Menu
In menu, đọc lựa chọn, gọi hàm tương ứng, bắt `ValueError` và in `Lỗi: <thông báo>`, rồi in lại menu.

## 3. Sau từng thao tác

| Thao tác | scanned | Số vé của suất | Kết quả |
|---|---|---|---|
| Ban đầu | `{}` | 8 | Màn hình mẫu chưa quét vé |
| Quét LT1001 | `LT1001` | 8 | Số khách 1/8 |
| Quét LT1001 lần hai | `LT1001` | 8 | Báo vé đã quét |
| Quét LT2001 | `LT1001` | 8 | Báo vé không thuộc suất |
| Quét LT1003 | `LT1001, LT1003` | 8 | Số khách 2/8 |
| Hoàn LT1005 | `LT1001, LT1003` | 7 | Vé LT1005 bị xóa |
| Hoàn LT1003 đã quét | `LT1001, LT1003` | 7 | Từ chối hoàn |
| Thống kê sau hoàn | `LT1001, LT1003` | 7 | `Đã vào 2/7 khách`; chưa vào các vé còn lại |

## 4. Dict, set và Big-O

`tickets` là dict để ánh xạ mã vé tới ghế trong đúng thứ tự bán. `scanned` là set để kiểm tra vé đã quét gần như trung bình O(1). `scan` tra mã trong dict, sau đó xử lý set: O(1) trung bình, không duyệt danh sách vé. `refund` tra set/dict và xóa khỏi dict: O(1) trung bình. `not_arrived` phải duyệt dict để giữ thứ tự bán nên O(n). `arrived_line` chỉ lấy độ dài nên O(1).
