# Phản biện mã do AI viết: đếm đơn theo khung giờ

## 1. Bộ dữ liệu thử

Cho danh sách thời gian theo đề bài:

TIMES = ["07:05", "07:30", "08:45", "09:15", "10:40"]

Quy ước khung giờ [start, end) bao gồm giờ bắt đầu
và không bao gồm giờ kết thúc.

| STT | Dữ liệu | Kết quả đúng (dự đoán trước) | Kết quả mã AI | Lỗi nào lộ ra | Sau khi sửa |
|---|---|---|---|---|---|
| 1 | ["08:00"], 07:00 - 09:00 | 1 | 0 | Lỗi 1 | 1 |
| 2 | TIMES, 09:00 - 11:00 | 2 | 1 | Lỗi 1 | 2 |
| 3 | TIMES, 11:00 - 12:00 | 0 | 0 | Hai vị trí cùng sai nên hiệu vẫn đúng | 0 |
| 4 | ["08:00", "09:00"], 07:00 - 08:00 | 0 | 1 | Lỗi 2 | 0 |
| 5 | TIMES, 07:30 - 09:15 | 2 | 3 | Lỗi 2 | 2 |
| 6 | ["08:00", "09:00"], 09:00 - 07:00 | 0 | -1 | Lỗi 3 | 0 |
| 7 | [], 07:00 - 09:00 | 0 | 0 | Không phát sinh lỗi kết quả | 0 |
| 8 | TIMES, 09:15 - 09:15 | 0 | 1 | Lỗi 2 | 0 |
| 9 | TIMES, 07:00 - 09:15 | 3 | 4 | Lỗi 2 | 3 |
| 10 | TIMES, 09:15 - 11:00 | 2 | 1 | Lỗi 1 | 2 |
| 11 | ["08:00", "08:00", "09:00"], 08:00 - 09:00 | 2 | 2 | Hai lỗi che lấp nhau | 2 |

Cả hai hàm count_between và count_between_v2 sau khi
sửa đều cho kết quả giống cột "Sau khi sửa".

Kiểm tra hai khung giờ liền nhau:

- Khung [07:00, 09:15) có 3 đơn.
- Khung [09:15, 11:00) có 2 đơn.
- Tổng cộng có 5 đơn, bằng số phần tử trong TIMES.

Mã AI ban đầu trả về 4 và 1. Tổng vẫn bằng 5
nhưng số đơn của từng khung bị sai.

Điều này cho thấy chỉ kiểm tra tổng số đơn là chưa đủ,
cần kiểm tra kết quả của từng khung giờ.

### Kiểm tra với 1.000 bộ dữ liệu ngẫu nhiên

Sử dụng cách đếm trực tiếp để tạo kết quả đối chiếu:

```python
expected = sum(1 for t in times if start <= t < end)
```

Sử dụng random.Random(19), mỗi danh sách có từ 0 đến
100 phần tử, thời gian được tạo ngẫu nhiên và sắp xếp
tăng dần trước khi kiểm tra.

| Phiên bản | Số bộ dữ liệu | Số lần sai | Số lần đúng |
|---|---|---|---|
| Mã AI ban đầu | 1000 | 502 | 498 |
| count_between sau khi sửa | 1000 | 0 | 1000 |
| count_between_v2 | 1000 | 0 | 1000 |

Cách đếm trực tiếp chỉ được dùng để kiểm chứng kết quả,
không sử dụng trong hai hàm xử lý chính.

## 2. Phân tích từng lỗi

### Lỗi 1

Sai giá trị khởi tạo hi trong hai hàm lower và upper.

Dòng lệnh gây lỗi:

```python
hi = len(a) - 1
```

Nguyên nhân:

Thuật toán đang sử dụng đoạn tìm kiếm nửa mở [lo, hi)
với điều kiện lặp lo < hi.

Trong khi đó hi lại được khởi tạo bằng len(a) - 1,
làm cho phần tử cuối cùng không được xét đầy đủ.

Khi tất cả phần tử đều nhỏ hơn giá trị cần tìm,
kết quả đúng phải bằng len(a).

Mã ban đầu không thể trả về giá trị này đối với
danh sách không rỗng.

Ví dụ:

```python
a = ["08:00"]
x = "09:00"
```

Chạy tay hàm lower trước khi sửa:

| Bước | lo | hi | mid | Thao tác |
|---|---|---|---|---|
| Khởi tạo | 0 | 0 | - | hi = len(a) - 1 |
| Kiểm tra | 0 | 0 | - | 0 < 0 sai |
| Kết thúc | 0 | 0 | - | Trả về 0 |

Kết quả đúng phải là 1 vì có một phần tử nhỏ hơn 09:00.

Cách sửa:

```python
hi = len(a)
```

Chạy tay sau khi sửa:

| Bước | lo | hi | mid | Thao tác |
|---|---|---|---|---|
| Khởi tạo | 0 | 1 | - | hi = len(a) |
| 1 | 0 | 1 | 0 | "08:00" < "09:00", lo = 1 |
| Kết thúc | 1 | 1 | - | Trả về 1 |

Bất biến của hàm lower sau khi sửa:

- Các phần tử trước lo đều nhỏ hơn x.
- Các phần tử từ hi trở đi đều lớn hơn hoặc bằng x.
- Đoạn [lo, hi) là đoạn còn cần xét.

Bất biến của hàm upper sau khi sửa:

- Các phần tử trước lo đều nhỏ hơn hoặc bằng x.
- Các phần tử từ hi trở đi đều lớn hơn x.
- Đoạn [lo, hi) là đoạn còn cần xét.

Khi lo bằng hi, vị trí cần tìm được xác định.

### Lỗi 2

Sử dụng sai hàm tìm vị trí kết thúc.

Dòng lệnh gây lỗi:

```python
return upper(times, end) - lower(times, start)
```

Nguyên nhân:

Hàm upper(times, end) đếm số phần tử nhỏ hơn
hoặc bằng end.

Trong khi đó đề bài yêu cầu khung giờ [start, end)
không bao gồm thời điểm end.

Do đó những đơn có thời gian đúng bằng end
có thể bị tính thêm vào kết quả.

Ví dụ:

```python
times = ["08:00", "09:00"]
start = "07:00"
end = "08:00"
```

Kết quả đúng là 0 vì đơn lúc 08:00
không thuộc khung [07:00, 08:00).

Chạy tay mã ban đầu:

| Hàm | lo | hi | mid | Thao tác | Kết quả |
|---|---|---|---|---|---|
| upper(times, "08:00") | 0 | 1 | 0 | "08:00" <= "08:00", lo = 1 | 1 |
| lower(times, "07:00") | 0 | 1 | 0 | "08:00" < "07:00" sai, hi = 0 | 0 |

Kết quả của mã AI:

1 - 0 = 1.

Kết quả này sai vì đã tính cả đơn đúng giờ kết thúc.

Cách sửa:

```python
return lower(times, end) - lower(times, start)
```

Sau khi sửa:

- lower(times, "08:00") = 0.
- lower(times, "07:00") = 0.
- Số đơn = 0 - 0 = 0.

Công thức này lấy số đơn trước end trừ đi số đơn
trước start, nên giữ lại đúng các đơn thỏa mãn
start <= t < end.

### Lỗi 3

Không kiểm tra trường hợp khung giờ bị ngược.

Dòng lệnh gây lỗi:

```python
return upper(times, end) - lower(times, start)
```

Nguyên nhân:

Hàm thực hiện phép trừ trực tiếp mà chưa kiểm tra
start và end.

Khi start lớn hơn end, vị trí bắt đầu có thể
lớn hơn vị trí kết thúc, dẫn đến kết quả âm.

Ví dụ:

```python
times = ["08:00", "09:00"]
start = "09:00"
end = "07:00"
```

Chạy tay mã ban đầu:

| Hàm | lo | hi | mid | Thao tác | Kết quả |
|---|---|---|---|---|---|
| upper(times, "07:00") | 0 | 1 | 0 | "08:00" <= "07:00" sai, hi = 0 | 0 |
| lower(times, "09:00") | 0 | 1 | 0 | "08:00" < "09:00", lo = 1 | 1 |

Kết quả của mã AI:

0 - 1 = -1.

Số lượng đơn hàng không thể là số âm.

Cách sửa:

```python
if start >= end:
    return 0
```

Nếu giờ bắt đầu lớn hơn giờ kết thúc thì khung giờ
không hợp lệ.

Nếu giờ bắt đầu bằng giờ kết thúc thì khung giờ rỗng.

Cả hai trường hợp đều trả về 0 và không cần
thực hiện tìm kiếm nhị phân.

## 3. Đánh giá lời giải thích của AI

| Lời giải thích của AI | Đánh giá | Giải thích |
|---|---|---|
| Hai hàm lower, upper là tìm nhị phân chuẩn với lo < hi | Chưa chính xác | Điều kiện lặp phù hợp với đoạn nửa mở nhưng giá trị khởi tạo hi bị sai |
| Đã chạy đúng ở ba test | Đúng | Cả ba test đều cho kết quả đúng, nhưng chưa bao phủ các trường hợp đặc biệt |
| Số đơn trong khung bằng số đơn không quá end trừ số đơn trước start | Sai | Khung giờ không bao gồm end nên phải đếm số đơn nhỏ hơn end |
| Đơn ở biên được tính đủ | Sai | Đơn đúng giờ kết thúc có thể bị tính thừa và đơn cuối danh sách có thể bị bỏ sót |
| Khung ngược hiếm khi xảy ra nên không cần xử lý | Sai | Đề bài đã quy định khung ngược phải trả về 0 |

### Vì sao cả ba test đều xanh?

Ba test ban đầu gồm:

- Khung 07:00 - 09:00.
- Khung 08:00 - 10:00.
- Khung 06:00 - 07:00.

Cả ba trường hợp đều không có đơn đúng bằng giờ
kết thúc, không có khung giờ ngược và không yêu cầu
đếm đến hết phần tử cuối cùng của danh sách.

Vì vậy các lỗi trong mã ban đầu chưa được phát hiện.

Việc vượt qua ba test chỉ cho thấy chương trình đúng
với ba trường hợp đã kiểm tra.

## 4. Nhật ký giữ – sửa – loại bỏ

| Phần mã | Giữ / Sửa / Bỏ | Lý do |
|---|---|---|
| Tên hàm và tham số | Giữ | Đảm bảo tương thích với file test |
| lo = 0 | Giữ | Bắt đầu tìm kiếm từ đầu danh sách |
| hi = len(a) - 1 | Sửa | Đổi thành len(a) để phù hợp với đoạn nửa mở |
| while lo < hi | Giữ | Phù hợp với thuật toán tìm kiếm nhị phân nửa mở |
| mid = (lo + hi) // 2 | Giữ | Xác định vị trí giữa đoạn tìm kiếm |
| a[mid] < x trong lower | Giữ | Tìm vị trí đầu tiên lớn hơn hoặc bằng x |
| a[mid] <= x trong upper | Giữ | Tìm vị trí đầu tiên lớn hơn x |
| lo = mid + 1 | Giữ | Loại bỏ phần đã xác định bên trái |
| hi = mid | Giữ | Thu hẹp phạm vi tìm kiếm |
| return lo | Giữ | Trả về vị trí tìm được khi kết thúc |
| Hàm upper | Giữ | Đề bài yêu cầu sửa và giữ lại hàm |
| upper(times, end) trong count_between | Bỏ | Không được tính đơn đúng giờ kết thúc |
| Công thức tính số đơn | Sửa | Sử dụng lower ở cả hai đầu |
| Xử lý khung giờ ngược | Sửa | Bổ sung điều kiện start >= end |
| Đoạn chạy thử cuối file | Giữ | Dùng để đối chiếu kết quả trước và sau khi sửa |

## 5. Giải pháp thứ hai

Sử dụng hàm bisect_left trong module bisect của Python.

Hàm bisect_left trả về vị trí đầu tiên mà giá trị
trong danh sách lớn hơn hoặc bằng giá trị cần tìm.

Vị trí này cũng chính là số lượng phần tử nhỏ hơn
giá trị cần tìm.

Cài đặt:

```python
from bisect import bisect_left


def count_between_v2(times, start, end):
    if start >= end:
        return 0

    return bisect_left(times, end) - bisect_left(times, start)
```

Các bước thực hiện:

- B1: Kiểm tra start có lớn hơn hoặc bằng end không.
- B2: Nếu có thì trả về 0.
- B3: Tìm vị trí đầu tiên lớn hơn hoặc bằng start.
- B4: Tìm vị trí đầu tiên lớn hơn hoặc bằng end.
- B5: Lấy vị trí kết thúc trừ vị trí bắt đầu.

Ví dụ:

```python
times = ["07:05", "07:30", "08:45", "09:15", "10:40"]

start = "07:30"
end = "09:15"
```

Ta có:

- bisect_left(times, "07:30") = 1.
- bisect_left(times, "09:15") = 3.

Số đơn trong khung giờ là:

3 - 1 = 2 đơn.

Hai đơn được tính là 07:30 và 08:45.

Đơn lúc 09:15 không được tính vì bằng giờ kết thúc.

Giải pháp này sử dụng tìm kiếm nhị phân có sẵn
trong Python nên không cần duyệt từng đơn hàng.

## 6. So sánh hai giải pháp

Gọi n là số lượng đơn hàng trong danh sách đã sắp xếp
và m là số khung giờ cần báo cáo.

| Tiêu chí | Tìm nhị phân tự viết (đã sửa) | Giải pháp thứ hai |
|---|---|---|
| Thời gian (Big-O) | O(log n) mỗi khung, O(m log n) cho m khung | O(log n) mỗi khung, O(m log n) cho m khung |
| Bộ nhớ phụ | O(1) mỗi lần gọi | O(1) mỗi lần gọi |
| Đo 100.000 đơn, 10.000 khung | Khoảng 0,13693 giây | Khoảng 0,04033 giây |
| Dễ đọc, bảo trì | Nhiều dòng hơn, cần kiểm tra kỹ điều kiện tìm kiếm | Ngắn gọn, dễ đọc và ít lỗi hơn |
| Phù hợp bối cảnh | Phù hợp để học và hiểu thuật toán | Phù hợp cho hệ thống báo cáo bưu cục |

### Cách đo thời gian

Sử dụng module timeit của Python, chạy mỗi giải pháp
5 lần và lấy thời gian nhỏ nhất.

Cả hai giải pháp sử dụng cùng một danh sách 100000 đơn
đã sắp xếp và cùng 10000 khung giờ.

Không tính thời gian khởi tạo và sắp xếp dữ liệu.

```python
import random
import timeit
from dem_don_ai import count_between, count_between_v2

rng = random.Random(19)


def hour():
    m = rng.randrange(1440)
    return f"{m // 60:02d}:{m % 60:02d}"


times = sorted(hour() for _ in range(100000))

frames = [
    sorted((hour(), hour()))
    for _ in range(10000)
]

for func in [count_between, count_between_v2]:
    result = timeit.repeat(
        lambda: [func(times, start, end) for start, end in frames],
        number=1,
        repeat=5
    )

    print(func.__name__, min(result))
```

Kết quả đo có thể thay đổi tùy cấu hình máy tính
và các chương trình đang chạy.

Lựa chọn và lý do:

Chọn giải pháp thứ hai sử dụng bisect_left.

Cả hai giải pháp đều có độ phức tạp O(log n)
cho mỗi lần tìm kiếm và sử dụng O(1) bộ nhớ phụ.

Tuy nhiên, trong lần đo thực tế, giải pháp sử dụng
bisect_left nhanh hơn khoảng 3,4 lần.

Ngoài ra, mã nguồn ngắn gọn, dễ bảo trì và hạn chế
các lỗi liên quan đến việc xử lý chỉ số lo, hi, mid.

Giải pháp này phù hợp với hệ thống báo cáo của bưu cục
khi cần xử lý nhiều khung giờ trên số lượng đơn lớn.