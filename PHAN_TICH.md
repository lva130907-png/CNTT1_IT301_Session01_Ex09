# Phân tích và thiết kế: khung giờ cao điểm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Giá trị trả về |
|---|---|---|
| `parse_hour(text)` | Chuỗi thời gian dạng HH:MM (`str`) | Trả về giờ dạng số nguyên từ 0 đến 23 nếu hợp lệ; trả về `None` nếu sai định dạng, giờ ngoài 0–23 hoặc phút ngoài 0–59. Khoảng trắng ở hai đầu được loại bỏ trước khi kiểm tra. |
| `count_by_hour(times)` | Danh sách các chuỗi thời gian (`list[str]`) | Trả về một bộ gồm list có đúng 24 số nguyên và số dòng không hợp lệ. Chuỗi lỗi được bỏ qua và tính vào biến invalid. |
| `peak_hour_message(times)` | Danh sách các chuỗi thời gian (`list[str]`) | Trả về chuỗi thông báo giờ có nhiều đơn nhất, số đơn và số dòng lỗi. Nếu không có đơn hợp lệ thì trả về thông báo chưa có đơn hàng hợp lệ. |

Các trường hợp đặc biệt:
- Chuỗi có khoảng trắng như `" 09:05 "` vẫn hợp lệ.
- Chuỗi `"24:10"`, `"07:60"`, `"9:05"`, `"ab:cd"` và `""` không hợp lệ
- Nếu nhiều giờ có số đơn bằng nhau, chọn giờ nhỏ hơn
- Khi hiển thị, giờ có một chữ số được thêm số 0 phía trước
- Nếu danh sách rỗng hoặc toàn dữ liệu lỗi, thông báo số dòng lỗi và không có đơn hợp lệ

## 2. Vì sao 24 ô đếm là đủ; các ô khác 0 sau kịch bản chạy thử

Trong một ngày chỉ có 24 khung giờ, từ 0 đến 23. Vì vậy chỉ cần một list gồm 24 phần tử, mỗi phần tử lưu số đơn của một giờ tương ứng.

Khi duyệt từng thời điểm:
- Nếu hợp lệ, tăng ô đếm tương ứng với giờ
- Nếu không hợp lệ, tăng biến đếm dòng lỗi
- Không cần lưu lại từng đơn hàng

Sau khi xử lý danh sách trong kịch bản chạy thử, các ô khác 0 là:

| Giờ | Số đơn |
|---|---|
| 9 | 1 |
| 13 | 2 |
| 20 | 3 |
| 21 | 2 |

Có đúng 3 dòng lỗi: `"24:10"`, `"07:60"` và `"9:05"`

24 ô đếm luôn có kích thước cố định, không phụ thuộc số lượng đơn hàng nên bộ nhớ phụ là O(1)

## 3. Các bước kiểm tra trong parse_hour

Thứ tự kiểm tra:

1. Dùng `strip()` để xóa khoảng trắng ở hai đầu chuỗi
2. Kiểm tra chuỗi có đúng 5 ký tự hay không
3. Kiểm tra ký tự thứ ba có phải dấu `:` hay không
4. Kiểm tra hai ký tự giờ và hai ký tự phút đều là chữ số
5. Dùng `int()` chuyển phần giờ và phút sang số nguyên
6. Kiểm tra giờ nằm trong khoảng 0 đến 23
7. Kiểm tra phút nằm trong khoảng 0 đến 59
8. Nếu tất cả điều kiện đều đúng thì trả về giờ, ngược lại trả về `None`

Phải kiểm tra độ dài, dấu `:` và chữ số trước khi gọi `int()` vì dữ liệu có thể sai định dạng. Nếu chuyển trực tiếp chuỗi lỗi như `"ab:cd"` hoặc chuỗi rỗng sang số nguyên, chương trình có thể phát sinh lỗi và dừng chạy

## 4. Mã giả của peak_hour_message

```text
Nhận danh sách times
Gọi count_by_hour(times)
Nhận counts và invalid

Tính tổng số đơn hợp lệ

Nếu tổng số đơn bằng 0:
    Trả về thông báo chưa có đơn hợp lệ và số dòng lỗi

Gán peak_hour = 0
Gán max_count = counts[0]

Duyệt hour từ 1 đến 23:
    Nếu counts[hour] > max_count:
        Cập nhật max_count
        Cập nhật peak_hour

Tạo và trả về thông báo giờ cao điểm,
số đơn và số dòng lỗi
```

Việc duyệt giờ từ 0 đến 23 và chỉ cập nhật khi số đơn mới lớn hơn `max_count` giúp giữ lại giờ nhỏ hơn nếu có nhiều giờ bằng nhau

## 5. Độ phức tạp

Gọi n là số dòng thời điểm đặt hàng.

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `parse_hour` | O(1) | O(1) |
| `count_by_hour` | O(n) | O(1) |
| `peak_hour_message` | O(n) | O(1) |

Giải thích:
- `parse_hour` chỉ kiểm tra một chuỗi có độ dài cố định nên thời gian và bộ nhớ đều O(1)
- `count_by_hour` duyệt danh sách n dòng đúng một lần. List đếm luôn có 24 phần tử nên bộ nhớ phụ O(1)
- `peak_hour_message` gọi hàm đếm O(n), sau đó duyệt tối đa 24 ô để tìm giờ cao điểm. Vì 24 là hằng số nên thời gian tổng thể là O(n), bộ nhớ phụ O(1)

So với cách lưu tất cả các giờ vào một list rồi sắp xếp:
- Cách sắp xếp cần O(n log n) thời gian và O(n) bộ nhớ phụ
- Cách 24 ô đếm chỉ cần O(n) thời gian và O(1) bộ nhớ phụ
- Cách 24 ô đếm phù hợp hơn với dữ liệu hàng trăm nghìn đơn vì không cần lưu từng thời điểm

## 6. Thêm khung giờ vắng nhất

Có thể bổ sung chức năng tìm giờ vắng nhất bằng cách duyệt 24 ô đếm sau khi đã đếm xong

Chỉ xét những giờ có số đơn lớn hơn 0, bỏ qua các giờ không có đơn. Khởi tạo giờ vắng nhất từ giờ hợp lệ đầu tiên, sau đó cập nhật khi gặp giờ có số đơn nhỏ hơn

Nếu có nhiều giờ cùng số đơn ít nhất thì có thể tiếp tục giữ giờ nhỏ hơn bằng cách chỉ cập nhật khi số đơn mới nhỏ hơn

Độ phức tạp không thay đổi:
- Thời gian vẫn là O(n), vì chỉ thêm tối đa 24 bước duyệt
- Bộ nhớ phụ vẫn là O(1), vì vẫn sử dụng 24 ô đếm cố định
