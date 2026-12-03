# Phân tích và thiết kế: J&T Waybill Check CLI

## 1. Chức năng và dữ liệu vào/ra

| Chức năng | Dữ liệu vào | Kết quả |
|---|---|---|
| Kiểm tra một mã | Mã vận đơn | Bỏ dấu cách và dấu gạch ngang, đổi chữ thành hoa rồi kiểm tra định dạng và checksum. In `Mã <mã> hợp lệ.` hoặc `Mã <mã> sai chữ số kiểm tra.` |
| Tính chữ số kiểm tra | 9 chữ số đầu | In `Mã đầy đủ: JT<9 chữ số><check digit>`. Nếu không có đúng 9 chữ số, in `Lỗi: Cần đúng 9 chữ số`. |
| Nhận đơn | Mã và tên người nhận | Kiểm tra định dạng, checksum, mã trùng và tên. Nếu hợp lệ, thêm đơn vào cuối danh sách. |
| Kiểm tra lô | Các mã phân cách bằng dấu phẩy | In `Hợp lệ <a>/<n> mã.`; nếu có mã sai, in thêm `Mã sai: ...` theo thứ tự nhập. Lô rỗng cho kết quả `Hợp lệ 0/0 mã.` và không có dòng `Mã sai`. |
| Xem đơn | Không cần nhập | In các đơn đã nhận theo thứ tự trong danh sách. |
| Thoát | Chọn `5` | In `Đã đóng ca nhận hàng. Tạm biệt!` rồi kết thúc chương trình. |

### Các trường hợp biên

- Mã `jt 8402-1937-52` được làm sạch thành `JT8402193752`. Hàm `clean` chỉ bỏ dấu cách và dấu gạch ngang, không dùng `replace`.
- Mã thiếu hoặc thừa ký tự, không bắt đầu bằng `JT`, hoặc có ký tự không phải chữ số trong phần số sẽ báo `Mã vận đơn phải gồm JT và 10 chữ số`.
- Nếu mã đúng định dạng nhưng sai checksum, chức năng kiểm tra mã in `Mã <mã> sai chữ số kiểm tra.`; chức năng nhận đơn báo `Mã vận đơn sai chữ số kiểm tra`.
- Nhận mã đã có trong danh sách báo `Mã <MÃ> đã được nhận`. Tên rỗng hoặc chỉ có dấu cách báo `Người nhận không được để trống`. Các lỗi này không làm thay đổi danh sách đơn.
- Trong lô mã, mã sai định dạng cũng được xem là mã sai. Kết quả giữ nguyên nội dung mã đã nhập, ngoại trừ khoảng trắng ở hai đầu.
- Lựa chọn sai ở menu phụ in `Lựa chọn không hợp lệ.`. Ở menu chính, thông báo là `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 2. Luồng chương trình

```text
Khởi tạo danh sách đơn bằng make_parcels()
Lặp menu chính:
  1: mở menu phụ
     1: làm sạch mã, kiểm tra định dạng và Luhn, in kết quả hoặc lỗi
     2: kiểm tra 9 chữ số đầu, tính check digit, in mã hoàn chỉnh
  2: nhận mã và tên, gọi receive, in đơn mới hoặc lỗi
  3: tách lô theo dấu phẩy, gọi invalid_codes, in số mã hợp lệ
     và danh sách mã sai nếu có
  4: in danh sách đơn đã nhận
  5: in thông báo kết thúc và thoát
  lựa chọn khác: báo lỗi rồi hiện lại menu
```

Các hàm nghiệp vụ chỉ xử lý dữ liệu, trả kết quả hoặc báo `ValueError`. Việc nhập và in thông tin được thực hiện trong `main.py`.

## 3. Các hàm đệ quy

### `clean(text)`

- Trường hợp dừng: chuỗi rỗng trả về `""`.
- Mỗi bước xử lý ký tự đầu. Nếu đó là dấu cách hoặc `-`, ký tự bị bỏ; nếu không, ký tự được đổi thành chữ hoa. Sau đó hàm gọi lại chính nó với `text[1:]`.
- Mỗi lời gọi làm chuỗi ngắn đi một ký tự, nên cuối cùng sẽ đến trường hợp dừng.
- Với chuỗi dài `n`, các lát cắt lần lượt sao chép `n-1`, `n-2`, ..., `1` ký tự, tổng cộng `n(n-1)/2`. Vì vậy tổng thời gian sao chép là **O(n²)**; ngăn xếp đệ quy dùng **O(n)** bộ nhớ.

### `luhn_sum(digits, double)`

- Trường hợp dừng: chuỗi rỗng trả về `0`.
- Mỗi bước lấy chữ số cuối. Nếu `double` là `True`, nhân đôi chữ số và trừ 9 nếu kết quả lớn hơn 9. Cộng giá trị đó với kết quả đệ quy trên phần chuỗi còn lại, đồng thời đảo cờ `double`.
- Mỗi lần gọi bỏ đi một chữ số, nên quá trình dừng khi chuỗi rỗng.
- Việc tính tổng các chữ số cần **O(n)** phép xử lý. Tuy nhiên, do mỗi lần gọi cắt chuỗi, tổng chi phí sao chép là **O(n²)**; ngăn xếp dùng **O(n)** bộ nhớ.

Chạy tay `luhn_sum("8402193752", False)`, bắt đầu từ chữ số cuối:

| Chuỗi khi bắt đầu gọi | Chữ số cuối | Gấp đôi? | Giá trị cộng |
|---|---:|---|---:|
| `8402193752` | 2 | Không | 2 |
| `840219375` | 5 | Có: 10, trừ 9 | 1 |
| `84021937` | 7 | Không | 7 |
| `8402193` | 3 | Có: 6 | 6 |
| `840219` | 9 | Không | 9 |
| `84021` | 1 | Có: 2 | 2 |
| `8402` | 2 | Không | 2 |
| `840` | 0 | Có: 0 | 0 |
| `84` | 4 | Không | 4 |
| `8` | 8 | Có: 16, trừ 9 | 7 |
| `""` | — | — | 0 |

Tổng là `2 + 1 + 7 + 6 + 9 + 2 + 2 + 0 + 4 + 7 = 40`. Vì 40 chia hết cho 10 nên mã hợp lệ.

### `invalid_codes(codes)`

- Trường hợp dừng: danh sách rỗng trả về `[]`.
- Mỗi bước kiểm tra mã đầu tiên rồi gọi lại hàm với phần danh sách còn lại. Nếu mã đầu sai, hàm ghép mã đó vào kết quả đệ quy.
- Mỗi lần gọi xử lý ít hơn một mã, nên cuối cùng danh sách rỗng và đệ quy dừng. Cách ghép kết quả giữ nguyên thứ tự ban đầu.
- Do dùng lát cắt `codes[1:]`, tổng chi phí sao chép danh sách là **O(n²)**; độ sâu ngăn xếp là **O(n)**. Hàm không dùng vòng lặp.

## 4. Kiểm thử

Chạy `python "kiem_tra (1).py"` trong thư mục bài; cả **7/7 mục** đều đạt. Trên Windows, đặt `PYTHONIOENCODING=utf-8` để terminal hiển thị được kết quả tiếng Việt của checker.
