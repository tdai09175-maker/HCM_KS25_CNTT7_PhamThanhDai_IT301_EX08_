# Phân tích lỗi: chèn đơn vào lịch lấy hàng

## 1. Chạy tay upper_position(times, "09:00"), mã hiện tại

`times = ["08:00", "08:30", "09:00", "09:00", "10:30"]`.
Ban đầu `lo = 0`, `hi = 4`, `ket_qua = 5`.

| Vòng | lo | hi | mid | times[mid] | ket_qua | Quyết định |
|---|---:|---:|---:|---|---:|---|
| 1 | 0 | 4 | 2 | `"09:00"` | 2 | `times[mid] == t`, rồi `times[mid] < t` là sai nên `lo = mid - 1 = 1` |
| 2 | 1 | 4 | 2 | `"09:00"` | 2 | Lại bằng `t`, nên `lo = 1` |

Từ vòng 2 trở đi, `lo`, `hi`, `mid` không đổi: `lo = 1`, `hi = 4`,
`mid = 2`. Vì vậy chương trình lặp vô hạn và không trả về `ket_qua`.

Đáng chú ý, ngay cả khi bỏ qua việc lặp vô hạn, dòng
`ket_qua = mid` khi bằng `t` cũng không đúng với ý nghĩa
"chỉ số nhỏ nhất có giá trị lớn hơn `t`".

## 2. Lỗi làm đơn mới chen lên trước

Đối với `t = "09:00"`, upper bound phải trả về vị trí sau cả hai
phần tử `"09:00"`, tức là `4`. Nếu `ket_qua` được đặt bằng `mid`
khi gặp phần tử bằng `t`, kết quả sẽ là `2` hoặc `3`, không phải `4`.

Khi `book` dùng kết quả đó để chèn:

```python
slots.insert(i, ("09:00", "GH106"))
```

đơn mới sẽ được đặt trước ít nhất một đơn `"09:00"` hiện có.
Ví dụ, nếu kết quả là `2`, danh sách trở thành:

```text
08:00, 08:30, GH106, GH103, GH104, 10:30
```

Do đó GH106 đứng trước GH103 và GH104, trái với quy định
"đơn đặt sau đứng sau".

## 3. Lỗi thứ hai (chỉ sửa dấu so sánh, đặt GH106)

Giả sử chỉ sửa chiều cập nhật của tìm kiếm nhưng vẫn giữ
`ket_qua = mid` khi bằng `t`:

```python
if times[mid] == t:
    ket_qua = mid
if times[mid] <= t:
    lo = mid + 1
else:
    hi = mid - 1
```

Với `t = "09:00"`:

| Vòng | lo | hi | mid | times[mid] | ket_qua | Quyết định |
|---|---:|---:|---:|---|---:|---|
| 1 | 0 | 4 | 2 | `"09:00"` | 2 | `<= t`, nên `lo = 3` |
| 2 | 3 | 4 | 3 | `"09:00"` | 3 | `<= t`, nên `lo = 4` |
| 3 | 4 | 4 | 4 | `"10:30"` | 3 | `> t`, nên `hi = 3` |

Khi vòng lặp dừng, `ket_qua` vẫn là `3`, nên GH106 được chèn tại
vị trí `3`. Đơn mới vẫn đứng trước GH104:

```text
08:00, 08:30, GH103, GH106, GH104, 10:30
```

Vì vậy chỉ sửa dấu so sánh/chiều cập nhật chưa đủ. Cần bỏ
`ket_qua = mid` và tiếp tục tìm sang phải cho đến khi vượt qua
tất cả phần tử bằng `t`.

## 4. Vì sao đơn 07:30 vẫn đúng

Nếu nói "đơn 07:30 vẫn đúng" trong mã hiện tại thì không chính xác:
mã hiện tại cũng không dừng khi tìm `"07:30"`. Với `t = "07:30"`,
mọi phần tử đều lớn hơn `t`, nhưng mã lại dùng `lo = mid - 1`
cho nhánh `else`; `lo` giảm và không thể hội tụ.

Sau khi sửa thành upper bound, `"07:30"` đúng là vị trí `0`:
`"07:30"` nhỏ hơn phần tử đầu tiên `"08:00"`, nên tất cả phần tử
đều lớn hơn `t`. Vì vậy GH107 được chèn trước GH101.

## 5. Chạy tay bản đã sửa (t = "10:30")

Đây là bản upper bound dùng đoạn `[lo, hi)`:

```python
lo = 0
hi = len(times)
while lo < hi:
    mid = (lo + hi) // 2
    if times[mid] <= t:
        lo = mid + 1
    else:
        hi = mid
return lo
```

Với `times = ["08:00", "08:30", "09:00", "09:00", "10:30"]`
và `t = "10:30"`:

| Vòng | lo | hi | mid | times[mid] | Quyết định |
|---|---:|---:|---:|---|---|
| 1 | 0 | 5 | 2 | `"09:00"` | `<= t`, nên `lo = 3` |
| 2 | 3 | 5 | 4 | `"10:30"` | `<= t`, nên `lo = 5` |

Sau vòng 2, `lo == hi == 5`, nên hàm trả về `5`. Đây là vị trí
ngay sau `"10:30"` hiện có, vì vậy đơn mới cùng giờ được chèn sau
đơn cũ.

## 6. Độ phức tạp của book

`book` thực hiện ba công việc chính:

1. Tạo `times` bằng cách duyệt toàn bộ `slots`: `O(n)`.
2. Tìm vị trí bằng tìm kiếm nhị phân: `O(log n)`.
3. Chèn vào danh sách Python bằng `slots.insert(i, ...)`: `O(n)`
   vì các phần tử sau `i` phải dịch sang phải.

Vì vậy tổng thời gian của `book` là `O(n)`, không phải `O(log n)`.
Bộ nhớ phụ để tạo `times` là `O(n)`. Nếu sử dụng `bisect_right`
trên danh sách giờ đã có, bước tạo `times` vẫn cần `O(n)` trong
đoạn code hiện tại.

## 7. Nếu đổi quy định

Nếu đổi quy định để đơn đặt sau đứng **trước** các đơn cùng giờ,
cần dùng lower bound, tức tìm chỉ số nhỏ nhất có `times[i] >= t`,
rồi chèn tại đó.

Nếu không cho phép hai đơn cùng giờ, `book` cần kiểm tra xem `t`
đã tồn tại hay chưa và trả lỗi hoặc cập nhật đơn cũ thay vì chèn.

Nếu chỉ cần danh sách không giảm nhưng không quan tâm thứ tự giữa
các đơn cùng giờ, có thể dùng upper bound hoặc lower bound đều
chấp nhận được.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `times = []`, `t = "09:00"` | `0` | `0` |
| `times = ["08:00", "08:30"]`, `t = "07:30"` | `0` | `0` |
| `times = ["08:00", "08:30"]`, `t = "11:00"` | `2` | `2` |
| `times = ["08:00", "09:00", "09:00", "10:30"]`, `t = "09:00"` | `3` | `3` |
| `times = ["08:00", "09:00", "10:30"]`, `t = "09:00"` | `2` | `2` |

Với bốn lần gọi `book` trong chương trình hiện tại:

| Đơn | Vị trí mong đợi | Kết quả sau khi sửa |
|---|---:|---:|
| GH106 lúc `"09:00"` | 4 | 4 |
| GH107 lúc `"07:30"` | 0 | 0 |
| GH108 lúc `"11:00"` | 7 | 7 |
| GH109 lúc `"10:30"` | 7 | 7 |

Thứ tự cuối cùng mong đợi là:

```text
GH107, GH101, GH102, GH103, GH104, GH106, GH105, GH109, GH108
```
