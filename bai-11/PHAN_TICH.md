# Phân tích và thiết kế: cước theo vùng và khối lượng

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `table_error` | limits: list[int], fees: list[int] | None | Chuỗi thông báo khi sai số mức cước, ngưỡng không dương, trùng hoặc giảm |
| `quote` | zone: str, weight: int, tables: dict | Số tiền cước kiểu int | Chuỗi thông báo khi vùng không hợp lệ, khối lượng không dương hoặc bảng cước lỗi |
| `quote_many` | orders: list[tuple[str, str, int]], tables: dict | Danh sách các dòng cước và dòng tổng kiểu list[str] | Đơn lỗi được ghi thông báo và không cộng vào tổng. Danh sách rỗng trả về ["Tổng cước: 0"] |

## 2. Chọn bisect_left hay bisect_right

Bảng cước vùng liên tỉnh có:

- limits = [500, 1000, 2000, 3000, 5000]
- fees = [32000, 37000, 45000, 52000, 68000, 90000]

| Gam (liên tỉnh) | bisect_left | bisect_right | Cước đúng |
|---|---|---|---|
| 500 | 0 | 1 | 32000 |
| 501 | 1 | 1 | 37000 |
| 3000 | 3 | 4 | 52000 |
| 3001 | 4 | 4 | 68000 |

Chọn bisect_left vì đề bài quy định khối lượng đúng bằng
ngưỡng vẫn được tính theo mức cước của ngưỡng đó.

bisect_left trả về vị trí đầu tiên có giá trị lớn hơn
hoặc bằng khối lượng cần tìm.

bisect_right trả về vị trí đầu tiên có giá trị lớn hơn
khối lượng cần tìm.

Ví dụ với kiện hàng 500 gam:

- bisect_left trả về 0 nên fees[0] = 32000.
- bisect_right trả về 1 nên fees[1] = 37000.

Nếu sử dụng bisect_right thì kiện hàng đúng ngưỡng
sẽ bị tính sang mức cước tiếp theo.

## 3. Bảng lỗi [500, 500, 2000]

Cho bảng cước:

- limits = [500, 500, 2000]
- fees = [22000, 27000, 33000, 45000]

### Trường hợp 1: Khối lượng 500 gam

| Bước | lo | hi | mid | limits[mid] | Kết quả |
|---|---|---|---|---|---|
| 1 | 0 | 3 | 1 | 500 | hi = 1 |
| 2 | 0 | 1 | 0 | 500 | hi = 0 |

Kết thúc khi lo = hi = 0.

bisect_left trả về 0.

Cước tra được là fees[0] = 22000.

### Trường hợp 2: Khối lượng 700 gam

| Bước | lo | hi | mid | limits[mid] | Kết quả |
|---|---|---|---|---|---|
| 1 | 0 | 3 | 1 | 500 | lo = 2 |
| 2 | 2 | 3 | 2 | 2000 | hi = 2 |

Kết thúc khi lo = hi = 2.

bisect_left trả về 2.

Cước tra được là fees[2] = 33000.

### Nhận xét

Hai ngưỡng 500 bị trùng nhau làm cho mức cước 27000
không có khoảng khối lượng nào để áp dụng.

Hàm bisect_left vẫn trả về vị trí vì danh sách vẫn
được sắp xếp không giảm.

Tuy nhiên, hàm không kiểm tra tính hợp lệ của bảng
cước theo yêu cầu nghiệp vụ.

Vì vậy cần kiểm tra bảng bằng table_error trước khi
thực hiện tìm kiếm nhị phân.

## 4. Thiết kế quote và lưu đồ

### Các bước thực hiện

- B1: Nhận zone, weight và tables.
- B2: Chuẩn hóa tên vùng bằng normalize.
- B3: Kiểm tra vùng có tồn tại trong tables không.
  Nếu không tồn tại thì trả về thông báo lỗi vùng.
- B4: Kiểm tra khối lượng.
  Nếu weight <= 0 thì trả về thông báo lỗi khối lượng.
- B5: Lấy limits và fees của vùng tương ứng.
- B6: Gọi table_error để kiểm tra bảng cước.
  Nếu bảng lỗi thì trả về thông báo lỗi bảng cước.
- B7: Sử dụng bisect_left để tìm vị trí mức cước.
- B8: Trả về fees[index].

### Lưu đồ

```mermaid
flowchart TD
    A([Bắt đầu]) --> B[Nhận zone, weight, tables]
    B --> C[Chuẩn hóa tên vùng]
    C --> D{Vùng hợp lệ?}
    D -- Không --> E[Trả lỗi vùng]
    D -- Có --> F{Khối lượng lớn hơn 0?}
    F -- Không --> G[Trả lỗi khối lượng]
    F -- Có --> H[Lấy limits và fees]
    H --> I[Kiểm tra bằng table_error]
    I --> J{Bảng hợp lệ?}
    J -- Không --> K[Trả lỗi bảng cước]
    J -- Có --> L[Tìm index bằng bisect_left]
    L --> M[Trả về mức cước]
    E --> N([Kết thúc])
    G --> N
    K --> N
    M --> N
```

## 5. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| quote("nội thành", 500, TABLES) | 22000 | 22000 |
| quote("liên tỉnh", 500, TABLES) | 32000 | 32000 |
| quote("liên tỉnh", 501, TABLES) | 37000 | 37000 |
| quote("liên tỉnh", 3000, TABLES) | 52000 | 52000 |
| quote("liên tỉnh", 3001, TABLES) | 68000 | 68000 |
| quote(" ngoại thành ", 3000, TABLES) | 42000 | 42000 |
| quote("LIÊN TỈNH", 120, TABLES) | 32000 | 32000 |
| quote("hải đảo", 800, TABLES) | Vùng không hợp lệ: hải đảo | Vùng không hợp lệ: hải đảo |
| quote("nội thành", 0, TABLES) | Khối lượng không hợp lệ: 0 | Khối lượng không hợp lệ: 0 |
| table_error([500, 500], [1, 2, 3]) | ngưỡng phải dương và tăng dần | ngưỡng phải dương và tăng dần |
| table_error([0, 500], [1, 2, 3]) | ngưỡng phải dương và tăng dần | ngưỡng phải dương và tăng dần |
| table_error([500, 1000], [1, 2]) | số mức cước phải nhiều hơn số ngưỡng một | số mức cước phải nhiều hơn số ngưỡng một |
| table_error([], [9]) | None | None |
| quote_many([], TABLES) | ["Tổng cước: 0"] | ["Tổng cước: 0"] |
| 100000 đơn ngẫu nhiên, seed 19 | Đúng tổng cước và dưới 2 giây | Đạt |

Kết quả kiểm thử bằng pytest:

- test_kich_ban_cua_de: PASSED
- test_dung_nguong_moi_vung: PASSED
- test_bang_loi: PASSED
- test_rong_va_khong_sua_bang: PASSED
- test_100000_don_trong_2_giay: PASSED

Tổng cộng 5/5 test thành công.

## 6. Độ phức tạp và kiểm tra bảng một lần

Gọi:

- m là số lượng đơn hàng.
- k là số ngưỡng trong một bảng cước.
- r là số vùng.

Giả sử độ dài tên vùng và mã đơn được giới hạn.

| Hàm | Độ phức tạp thời gian | Bộ nhớ phụ |
|---|---|---|
| normalize | O(1) | O(1) |
| table_error | O(k) | O(1) |
| bisect_left | O(log k) | O(1) |
| quote | O(k + log k) = O(k) | O(1) |
| quote_many | O(m × k) | O(m) tính cả danh sách kết quả |

### Kiểm tra bảng trong mỗi lần quote có làm chậm không?

Có. Mỗi lần gọi quote đều phải duyệt các ngưỡng
để kiểm tra bảng cước.

Nếu có 100000 đơn hàng thì bảng cước có thể bị
kiểm tra lại 100000 lần dù chỉ có 3 vùng.

Với số lượng ngưỡng nhỏ thì chương trình vẫn đáp ứng
yêu cầu thời gian. Khi số ngưỡng tăng lên, việc kiểm tra
lặp lại sẽ làm chương trình chậm hơn.

### Đề xuất kiểm tra mỗi bảng một lần

Trước khi duyệt danh sách đơn hàng, tạo một dictionary
để lưu kết quả kiểm tra của từng vùng.

Ví dụ:

```python
errors = {}

for zone, (limits, fees) in tables.items():
    errors[zone] = table_error(limits, fees)
```

Khi xử lý từng đơn hàng, kiểm tra vùng và khối lượng
trước. Sau đó sử dụng kết quả đã lưu trong errors
thay vì gọi lại table_error.

Nếu bảng hợp lệ thì sử dụng bisect_left để tìm mức cước.

Kết quả kiểm tra chỉ được sử dụng trong một lần xử lý
danh sách đơn hàng khi bảng cước không thay đổi.

Độ phức tạp sau khi tối ưu:

- Kiểm tra tất cả bảng cước: O(r × k).
- Tra cước cho m đơn hàng: O(m × log k).
- Tổng thời gian: O(r × k + m × log k).
- Bộ nhớ lưu kết quả kiểm tra: O(r).
- Bộ nhớ tính cả danh sách kết quả: O(m + r).