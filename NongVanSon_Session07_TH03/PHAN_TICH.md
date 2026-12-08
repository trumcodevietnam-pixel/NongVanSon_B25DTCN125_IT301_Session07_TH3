# PHÂN TÍCH - PHARMACITY ORDER CLEANUP CLI

## 1. Input và output

| Chức năng | Input | Output / trường hợp lỗi |
|---|---|---|
| 1. Xem danh sách | Danh sách `orders` hiện tại | In từng đơn theo thứ tự hiện tại, số thứ tự, mã, trạng thái, số tiền và tổng số đơn. Nếu rỗng: `Chưa có đơn nào.` và `Tổng: 0 đơn`. |
| 2. Nhận đơn | Mã đơn, số tiền | Chuẩn hóa mã bằng cách bỏ khoảng trắng đầu/cuối và chuyển thành chữ hoa. Mã hợp lệ có dạng `PC` + 4 chữ số. Số tiền phải là số nguyên dương. Thành công: thêm [mã, "MOI", số tiền] vào cuối. Sai mã: `Mã đơn phải có dạng PC và 4 chữ số`. Sai tiền: `Số tiền phải là số nguyên dương`. |
| 3. Hủy đơn | Mã đơn | Chuyển tất cả đơn cùng mã đang `MOI` thành `HUY`, trả về số đơn đổi trạng thái. Nếu không có đơn chờ: `Không có đơn <MÃ> đang chờ`. |
| 4.1 Bỏ đơn hủy | Danh sách `orders` | Xóa các đơn `HUY` tại chỗ; in `Đã bỏ <k> đơn hủy. Còn <n> đơn.` Danh sách rỗng hoặc không có đơn hủy vẫn xử lý bình thường. |
| 4.2 Gộp đơn trùng | Danh sách `orders` | Chỉ giữ đơn đầu tiên trong mỗi nhóm mã trùng liền nhau; in `Đã gộp <k> đơn trùng. Còn <n> đơn.` Hai mã giống nhau nhưng bị ngăn bởi mã khác không được gộp. |
| 4.3 Đảo thứ tự | Danh sách `orders` | Đảo tại chỗ bằng hai chỉ số; in `Đã đảo thứ tự danh sách.` Danh sách rỗng hoặc một đơn không lỗi. |
| 5. Thoát | Lựa chọn `5` | In `Đã chốt danh sách đơn. Tạm biệt!` và kết thúc vòng lặp. |

Menu chính không phải số từ 1 đến 5: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` Menu phụ không phải 1, 2, 3: `Lựa chọn không hợp lệ.` Lỗi nghiệp vụ được in theo dạng `Lỗi: <thông báo>`; chương trình tiếp tục hiển thị menu.

## 2. Luồng chương trình

1. Tạo dữ liệu bằng `make_orders()`.
2. Lặp menu chính cho đến khi chọn 5.
3. Chọn 1 thì gọi `show_orders`; chọn 2 thì nhập mã và tiền, gọi `add_order`; chọn 3 thì nhập mã, gọi `cancel_order`.
4. Chọn 4 thì mở menu phụ. Tùy lựa chọn, gọi `drop_cancelled`, `merge_duplicates` hoặc `reverse_in_place`.
5. Các hàm nghiệp vụ chỉ xử lý dữ liệu và trả kết quả hoặc phát sinh `ValueError`; phần menu chịu trách nhiệm nhập và in thông báo.

## 3. Chạy tay compact trên 9 đơn mẫu

Quy ước: chỉ số bắt đầu từ 0; R là chỉ số đọc, W là vị trí đầu tiên dành cho đơn MOI; mỗi lần đổi hai phần tử trong list tính 2 lần gán. Không tính biến tạm và phép gán biến đếm. Nếu R == W, không cần gán.

Danh sách ban đầu:
`[1001-MOI, 1002-HUY, 1003-MOI, 1003-MOI, 1004-HUY, 1005-MOI, 1005-MOI, 1005-MOI, 1006-MOI]`

| Bước | R | W trước | Thao tác | List sau bước | Gán cộng dồn |
|---:|---:|---:|---|---|---:|
| 1 | 0 | 0 | MOI, đã đúng vị trí | [1001M,1002H,1003M,1003M,1004H,1005M,1005M,1005M,1006M] | 0 |
| 2 | 1 | 1 | HUY, bỏ qua | [1001M,1002H,1003M,1003M,1004H,1005M,1005M,1005M,1006M] | 0 |
| 3 | 2 | 1 | Đổi vị trí 1 và 2 | [1001M,1003M,1002H,1003M,1004H,1005M,1005M,1005M,1006M] | 2 |
| 4 | 3 | 2 | Đổi vị trí 2 và 3 | [1001M,1003M,1003M,1002H,1004H,1005M,1005M,1005M,1006M] | 4 |
| 5 | 4 | 3 | HUY, bỏ qua | [1001M,1003M,1003M,1002H,1004H,1005M,1005M,1005M,1006M] | 4 |
| 6 | 5 | 3 | Đổi vị trí 3 và 5 | [1001M,1003M,1003M,1005M,1004H,1002H,1005M,1005M,1006M] | 6 |
| 7 | 6 | 4 | Đổi vị trí 4 và 6 | [1001M,1003M,1003M,1005M,1005M,1002H,1004H,1005M,1006M] | 8 |
| 8 | 7 | 5 | Đổi vị trí 5 và 7 | [1001M,1003M,1003M,1005M,1005M,1005M,1004H,1002H,1006M] | 10 |
| 9 | 8 | 6 | Đổi vị trí 6 và 8 | [1001M,1003M,1003M,1005M,1005M,1005M,1006M,1002H,1004H] | 12 |

Kết quả: W = 7, có 7 đơn MOI, 2 đơn HUY ở cuối và **12 lần gán phần tử vào list**. Thứ tự các đơn MOI được giữ nguyên. Thứ tự các đơn HUY không cần giữ.

## 4. So sánh remove và dồn tại chỗ

- Cách remove trong vòng lặp: mỗi lần xóa một đơn ở giữa list, Python phải dịch các phần tử phía sau sang trái. Nếu xóa nhiều phần tử, tổng số lần dịch có thể là O(n²); vừa tốn thời gian vừa dễ bỏ sót phần tử khi duyệt.
- Cách dồn tại chỗ: duyệt list một lượt, dùng read_index đọc và write_index ghi. Mỗi đơn được xét tối đa một lần, mỗi phần tử được đổi chỗ tối đa một lần trong lượt duyệt. Thời gian O(n), bộ nhớ phụ O(1).
- Sau khi dồn, `del orders[kept:]` chỉ cắt một đoạn liên tiếp ở cuối list đúng một lần. Python không phải dịch các phần tử phía sau đoạn bị xóa vì không còn phần tử nào phía sau. Chi phí cắt phần đuôi là tuyến tính theo số phần tử bị bỏ, không tạo vòng lặp xóa từng phần tử; vì vậy cách này phù hợp yêu cầu.

Với 200.000 đơn, cách dồn chỉ duyệt 200.000 phần tử rồi cắt 100.000 phần tử ở cuối. Không thực hiện 100.000 lần xóa giữa list.

## 5. Edge cases

- Giữ thứ tự các đơn MOI sau khi compact và giữ thứ tự danh sách còn lại sau khi bỏ đơn hủy.
- A, B, A không gộp vì hai đơn A không liền nhau.
- Danh sách rỗng và danh sách một phần tử vẫn chạy được khi gộp, bỏ đơn hủy hoặc đảo thứ tự.
- Dữ liệu 200.000 đơn được xử lý bằng các lượt duyệt tuyến tính, không gọi pop, remove, insert.
- Mã nhận đơn được chuẩn hóa chữ hoa và bỏ khoảng trắng; mã sai dạng và tiền không phải số nguyên dương đều báo đúng ValueError.
- Hủy mã không có đơn MOI, nhập sai menu chính hoặc menu phụ không làm chương trình dừng.
