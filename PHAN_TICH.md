
# Phân tích và thiết kế: lượt dùng mã khuyến mãi

## 1. Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `normalize` | text: chuỗi str | Chuỗi đã bỏ khoảng trắng hai đầu và chuyển thành chữ hoa | Chuẩn hóa cả mã khách và mã khuyến mãi |
| `add_code` | code: str, max_uses: int | Chuỗi thông báo thêm mã thành công | Mã trùng: "Mã đã tồn tại: XANH50"; số lượt nhỏ hơn 1: "Số lượt không hợp lệ: 0" |
| `use` | customer: str, code: str | Chuỗi thông báo áp dụng thành công và số lượt còn lại | Mã không tồn tại; khách đã dùng mã; mã hết lượt |
| `remaining` | code: str | Số lượt còn lại kiểu int | Mã không tồn tại trả về -1 |

Các thông báo của use:

- Thành công: `Áp dụng XANH50 cho KH001 (còn 1 lượt)`
- Mã không tồn tại: `Mã không tồn tại: TET2026`
- Khách đã dùng: `KH001 đã dùng mã XANH50`
- Hết lượt: `Mã XANH50 đã hết lượt`

## 2. Chạy tay use của kịch bản

Ban đầu XANH50 có 2 lượt.

Lưu ý: Kịch bản chạy thử trong file có 5 lệnh use, không phải 6 lệnh.

| Lệnh | Lượt còn lại XANH50 | Các cặp (khách, mã) đã dùng | Thông báo |
|---|---|---|---|
| KH001 dùng XANH50 | 1 | (KH001, XANH50) | Áp dụng XANH50 cho KH001 (còn 1 lượt) |
| KH001 dùng lại XANH50 | 1 | (KH001, XANH50) | KH001 đã dùng mã XANH50 |
| KH002 dùng XANH50 | 0 | (KH001, XANH50), (KH002, XANH50) | Áp dụng XANH50 cho KH002 (còn 0 lượt) |
| KH003 dùng XANH50 | 0 | (KH001, XANH50), (KH002, XANH50) | Mã XANH50 đã hết lượt |
| KH003 dùng TET2026 | 0 | (KH001, XANH50), (KH002, XANH50) | Mã không tồn tại: TET2026 |

Các yêu cầu thất bại không làm thay đổi số lượt hoặc tập khách đã sử dụng.

## 3. Thiết kế dữ liệu, khóa tuple

Sử dụng hai cấu trúc dữ liệu:

1. Dict `self.codes`:
   - Key: mã khuyến mãi.
   - Value: số lượt còn lại.
   - Dùng để kiểm tra mã và lấy số lượt trong O(1) trung bình.

2. Set `self.used`:
   - Lưu các cặp `(customer, code)` đã sử dụng.
   - Dùng để kiểm tra khách đã sử dụng mã trong O(1) trung bình.

Ví dụ:

```python
self.codes = {
    "XANH50": 2,
    "SANBAY": 5
}

self.used = {
    ("KH001", "XANH50"),
    ("KH002", "XANH50")
}
```

Dùng tuple vì:
- Tuple chứa đồng thời mã khách và mã khuyến mãi.
- Tuple không thể thay đổi sau khi tạo.
- Tuple có thể sử dụng làm phần tử của set.
- Hai khách khác nhau dùng cùng mã sẽ có hai tuple khác nhau.
- Một khách có thể dùng mã khác vì cặp tuple sẽ khác.

Nếu chỉ lưu mã khách, chương trình sẽ chặn khách sử dụng tất cả mã khác. Nếu chỉ lưu mã khuyến mãi, chương trình không phân biệt được từng khách.

## 4. Thứ tự kiểm tra

Trong phương thức `use`, thứ tự kiểm tra:

1. Kiểm tra mã có tồn tại không.
2. Kiểm tra khách đã dùng mã này chưa.
3. Kiểm tra mã còn lượt không.
4. Nếu hợp lệ thì trừ lượt và thêm tuple vào set.

Thứ tự này ảnh hưởng trực tiếp đến thông báo.

Ví dụ:
- Mã A có 1 lượt.
- KH001 đã sử dụng mã A thành công.
- Lượt còn lại bằng 0.
- KH001 tiếp tục sử dụng mã A.

Nếu kiểm tra khách đã dùng trước, kết quả là:

`KH001 đã dùng mã A`

Nếu kiểm tra hết lượt trước, kết quả là:

`Mã A đã hết lượt`

Theo đặc tả, phải thông báo khách đã dùng mã trước vì kiểm tra trùng được ưu tiên hơn kiểm tra hết lượt.

Chỉ cập nhật dữ liệu sau khi tất cả điều kiện đều hợp lệ để tránh trừ lượt sai hoặc ghi nhận khách sai.

## 5. Chi phí nếu dùng list

Nếu sử dụng list để lưu khách đã dùng, thao tác kiểm tra `customer in used_list` phải duyệt lần lượt các phần tử.

Với 100.000 yêu cầu:
- 60.000 khách đầu tiên được sử dụng thành công.
- 20.000 khách tiếp theo chưa sử dụng mã nhưng mã đã hết lượt.
- 20.000 yêu cầu cuối là khách đã sử dụng trước đó.

Nếu kiểm tra khách trước khi kiểm tra hết lượt, số phép so sánh trong trường hợp danh sách được lưu theo thứ tự thêm vào là:

- 60.000 khách thành công: 1 + 2 + ... + 60.000 = 1.800.030.000.
- 20.000 khách mới khi mã hết lượt: 20.000 x 60.000 = 1.200.000.000.
- 20.000 khách dùng lại: 1 + 2 + ... + 20.000 = 200.010.000.

Tổng cộng khoảng 3.400.040.000 phép so sánh.

Vì vậy dùng list không phù hợp với lượng yêu cầu lớn.

Dùng set giúp kiểm tra thành viên trong O(1) trung bình, phù hợp hơn với bài toán.

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Thêm XANH50 với 2 lượt, sau đó thêm lại xanh50 với 5 lượt | Thêm thành công; báo mã đã tồn tại; lượt vẫn là 2 | Đối chiếu khi chạy |
| Thêm SANBAY với 0 lượt | Số lượt không hợp lệ: 0; remaining trả -1 | Đối chiếu khi chạy |
| KH001 dùng XANH50, sau đó kh001 dùng xanh50 | Lần đầu thành công; lần hai báo KH001 đã dùng mã XANH50; không trừ thêm lượt | Đối chiếu khi chạy |
| XANH50 có 1 lượt, KH001 dùng rồi KH002 dùng | KH001 thành công; KH002 báo mã đã hết lượt; remaining bằng 0 | Đối chiếu khi chạy |
| KH001 dùng mã A, sau đó dùng mã B | Cả hai lần đều thành công nếu hai mã còn lượt | Đối chiếu khi chạy |
| KH001 dùng A có 1 lượt, sau đó dùng lại A | Báo KH001 đã dùng mã A, không báo hết lượt | Đối chiếu khi chạy |
| 100.000 yêu cầu, 80.000 khách, mã TET có 60.000 lượt | Có đúng 60.000 lần thành công, còn 0 lượt, hoàn thành trong 2 giây | Đối chiếu khi chạy |

## Kịch bản riêng: Ba khách cùng dùng mã 2 lượt

Tạo mã KHUYENMAI có 2 lượt.

Thực hiện lần lượt:

1. KH001 dùng KHUYENMAI: thành công, còn 1 lượt.
2. KH002 dùng KHUYENMAI: thành công, còn 0 lượt.
3. KH001 dùng lại KHUYENMAI: báo đã dùng mã.
4. KH003 dùng KHUYENMAI: báo hết lượt.

Code kiểm tra:

```python
book = PromoBook()
print(book.add_code("KHUYENMAI", 2))
print(book.use("KH001", "KHUYENMAI"))
print(book.use("KH002", "KHUYENMAI"))
print(book.use("KH001", "KHUYENMAI"))
print(book.use("KH003", "KHUYENMAI"))
print("Còn lại:", book.remaining("KHUYENMAI"))
```

Kết quả dự kiến:

```text
Đã thêm mã KHUYENMAI (2 lượt)
Áp dụng KHUYENMAI cho KH001 (còn 1 lượt)
Áp dụng KHUYENMAI cho KH002 (còn 0 lượt)
KH001 đã dùng mã KHUYENMAI
Mã KHUYENMAI đã hết lượt
Còn lại: 0
```

## 7. Độ phức tạp

Gọi:
- n là số mã khuyến mãi.
- u là số cặp khách và mã đã sử dụng.
- L là độ dài chuỗi đầu vào.

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `normalize` | O(L) | O(L) cho chuỗi kết quả |
| `__init__` | O(1) | O(1) ban đầu |
| `add_code` | O(L) trung bình | O(1) cho mỗi mã mới |
| `use` | O(L) trung bình | O(1) cho mỗi lần sử dụng thành công |
| `remaining` | O(L) trung bình | O(L) cho chuỗi chuẩn hóa |

Giải thích:

- `dict` kiểm tra và truy xuất mã trong O(1) trung bình.
- `set` kiểm tra cặp `(customer, code)` trong O(1) trung bình.
- Thêm phần tử vào set có độ phức tạp O(1) trung bình.
- Không cần duyệt toàn bộ danh sách khách hàng.
- Bộ nhớ tổng thể tăng theo số mã và số cặp khách đã sử dụng: O(n + u).

Vì vậy giải pháp sử dụng dict và set phù hợp với yêu cầu xử lý 100.000 lượt trong thời gian ngắn.
