# Phân tích quầy thuốc Long Châu

## Input và output

| Chức năng | Input | Kết quả thường | Trường hợp sai |
|---|---|---|---|
| Xem quầy | Không có | In từng thuốc theo thứ tự, sau đó in size, capacity và copies | Chỉ in size thuốc, không in các ô None |
| Nhập thuốc | Mã, tên, số hộp | Mã mới thì thêm cuối quầy. Mã cũ thì cộng số hộp, không đổi tên | Mã sai: `Mã thuốc phải có dạng LC và 3 chữ số`. Số hộp sai: `Số hộp phải là số nguyên dương`. Tên trống với mã mới: `Tên thuốc không được để trống`. Không đổi quầy |
| Tra cứu | Mã thuốc | In vị trí, tên, số hộp và số lần so sánh | Không thấy thì in `Không có thuốc này (so sánh <k> mã).` |
| Bán | Mã, số hộp | Trừ số lượng và báo số còn lại | Không có mã: `Không có thuốc <MÃ>`. Số lượng sai: `Số hộp phải là số nguyên dương`. Bán quá số lượng: `Không đủ hàng: còn <n> hộp`. Quầy không bị đổi nếu lỗi |
| Thoát | Chọn 5 | In lời chào rồi kết thúc | Chọn khác 1-5 thì báo `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi hiện menu lại |

Mã được bỏ khoảng trắng ngoài và đổi thành chữ hoa. Số hộp phải là số nguyên dương. Khi nhập mã đã có thì tên mới không cần nhập.

## Luồng chương trình

1. Tạo quầy mẫu, sau đó hiện menu
2. Xem thì duyệt `items()` rồi in thống kê
3. Nhập thì kiểm tra mã và số hộp, tìm mã. Có rồi thì cộng, chưa có thì kiểm tra tên và thêm thuốc
4. Tra cứu thì tìm tuần tự và in vị trí hoặc báo không thấy
5. Bán thì tìm thuốc, kiểm tra tồn trước khi trừ
6. Lỗi dữ liệu chỉ in thông báo, vòng lặp menu vẫn chạy

## Mảng động

Mảng bắt đầu rỗng, capacity là 1. Khi thêm mà hết chỗ thì tạo mảng gấp đôi và chép các phần tử đang dùng.

| Lần thêm | size | capacity | copies |
|---:|---:|---:|---:|
| 1 | 1 | 1 | 0 |
| 2 | 2 | 2 | 1 |
| 3 | 3 | 4 | 3 |
| 4 | 4 | 4 | 3 |
| 5 | 5 | 8 | 7 |
| 6 | 6 | 8 | 7 |
| 7 | 7 | 8 | 7 |
| 8 | 8 | 8 | 7 |
| 9 | 9 | 16 | 15 |

Khi thêm n thuốc, tổng số phần tử được chép nhỏ hơn khoảng 2n. Các lần gấp đôi cách nhau xa dần, nên tổng công việc thêm n thuốc là O(n), trung bình một lần thêm là O(1). Một lần thêm đúng lúc đầy thì vẫn cần O(n).

## Tìm kiếm và Big-O

- Mã ở đầu: 1 lần so sánh
- Mã ở cuối: size lần so sánh
- Không có mã: size lần so sánh

| Thao tác | Độ phức tạp | Ghi chú |
|---|---|---|
| `append`, còn chỗ | O(1) | Gán vào ô kế tiếp |
| `append`, cần gấp đôi | O(n) | Chép các phần tử đang có |
| `find` | O(n) | Tìm tuần tự |
| `items` | O(n) | Tạo danh sách mới từ các ô đang dùng |
