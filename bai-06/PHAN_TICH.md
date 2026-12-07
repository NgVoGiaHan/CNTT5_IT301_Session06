# Phân tích lỗi: chèn điểm dừng vào lộ trình

## 1. Chạy tay chèn "Chợ Lớn" (mã hiện tại)

Trước khi chèn: lộ trình 3 điểm "Đón khách", "Bến Thành", "Sân bay" (viết tắt Đ, BT, SB). Sau 3 lần `append`: `_capacity = 4`, `_size = 3`, `_data = [Đ, BT, SB, None]`. Chèn `index = 1`, `value = "Chợ Lớn"` (CL). Mã hiện tại cho `j` đi từ `index` tới `size - 1`, tức đi **từ đầu tới**, và gán `data[j + 1] = data[j]`:

| Vòng (j) | Lệnh gán | _data sau vòng |
|---|---|---|
| (trước khi dịch) | | `[Đ, BT, SB, None]` |
| j = 1 | `data[2] = data[1]` | `[Đ, BT, BT, None]` |
| j = 2 | `data[3] = data[2]` | `[Đ, BT, BT, BT]` |
| sau vòng | `data[1] = "Chợ Lớn"`, `size = 4` | `[Đ, CL, BT, BT]` |

Vòng làm mất "Sân bay": **vòng j = 1**. Phép gán `data[2] = data[1]` ghi đè ô 2, đang chứa "Sân bay" mà chưa kịp được dịch sang ô 3. Từ đó "Sân bay" không còn ở đâu trong `_data`; vòng j = 2 chỉ chép tiếp bản "Bến Thành" vừa ghi sang ô 3, nên sau khi ghi "Chợ Lớn" vào ô 1, "Bến Thành" nằm ở hai ô 2 và 3: `['Đón khách', 'Chợ Lớn', 'Bến Thành', 'Bến Thành']`, đúng như Console. Nguyên nhân: dịch **sai chiều**, mỗi bước ghi đè phần tử chưa kịp dịch.

## 2. Vòng dịch đúng chiều; chạy tay lại

Vòng dịch phải đi **từ cuối về**, `j` từ `size` xuống `index + 1`, gán `data[j] = data[j - 1]`:

```python
for j in range(self._size, index, -1):
    self._data[j] = self._data[j - 1]
    self.moves += 1
```

Chạy tay lại với cùng dữ liệu (`size = 3`, `index = 1`):

| Vòng (j) | Lệnh gán | _data sau vòng |
|---|---|---|
| (trước khi dịch) | | `[Đ, BT, SB, None]` |
| j = 3 | `data[3] = data[2]` | `[Đ, BT, SB, SB]` |
| j = 2 | `data[2] = data[1]` | `[Đ, BT, BT, SB]` |
| sau vòng | `data[1] = "Chợ Lớn"`, `size = 4` | `[Đ, CL, BT, SB]` |

Số lần dịch: **2** (`j = 3` và `j = 2`) = `size - index` = 3 - 1, đúng với "dịch: 2" của kịch bản. Mỗi phép gán chỉ ghi đè ô mà nội dung của nó đã được chép sang ô bên phải trước đó nên không mất điểm nào. Thêm hai điều cần sửa cùng lúc: chuẩn hóa `index` âm/quá lớn (mục 4) và mở rộng vùng lưu trữ khi đầy trước khi ghi vào ô `size` (mục 3).

## 3. Vì sao lần chèn thứ hai báo IndexError

Sau lần chèn đầu: `_capacity = 4`, `_size = 4`, vùng lưu trữ **đã đầy** (4 ô, 4 điểm). Mã hiện tại không kiểm tra đầy nên không gọi `_resize`. Lần chèn thứ hai (`insert(-1, "Quận 3")`) có vòng dịch `j` chạy tới `size - 1 = 3`, và phép gán `self._data[j + 1] = self._data[j]` tại `j = 3` ghi vào `self._data[4]`, trong khi `_data` chỉ có ô 0 tới 3 nên báo `IndexError: list assignment index out of range`.

Quy tắc: trước khi ghi vào ô `size`, nếu `size == capacity` thì phải `_resize(2 * capacity)`. Bản sửa làm bước này ngay sau khi chuẩn hóa `index` và trước vòng dịch: ở lần chèn thứ hai vùng lưu trữ mở rộng từ 4 lên 8 ô (chép 4 tham chiếu), rồi mới dịch 1 điểm ("Sân bay") sang ô 4.

## 4. Chỉ số âm

Mã hiện tại chỉ chặn `index > size`, không xử lý chỉ số âm nên `-1` được dùng thẳng như chỉ số của Python (tính từ cuối của `_data`, kể cả các ô `None` chưa dùng):

- `index = -1`: vòng `range(-1, size)` có `j = -1` nên `data[0] = data[-1]`, ghi đè ô đầu bằng ô cuối của `_data` (với `_data = [A, B, C, None]` thì là `None`), rồi các vòng sau dịch "rác" đi tiếp. Ví dụ trên 3 điểm A, B, C cho `_data = [None, None, None, X]`, mất cả ba điểm. Theo đặc tả, `-1` phải thành chỉ số **`size - 1`** (chèn trước điểm cuối).
- `index = -99` (nhỏ hơn `-len`): mã hiện tại cho `j = -99` nên `data[-98]` báo `IndexError: list index out of range`. Theo đặc tả phải thành chỉ số **0** (chèn đầu).

Cách chuẩn hóa trong bản sửa:

```python
if index < 0:
    index += self._size      # -1 thành size - 1
    if index < 0:            # nhỏ hơn -len thì chèn đầu
        index = 0
if index > self._size:       # lớn hơn len thì chèn cuối
    index = self._size
```

## 5. Số tham chiếu phải dịch; Big-O

Chèn vào chỉ số `i` của lộ trình `n` điểm dịch `n - i` tham chiếu. Với lộ trình 6 điểm (`n = 6`):

| Chèn vào | Số tham chiếu dịch |
|---|---|
| 0 | 6 (= 6 - 0) |
| 2 | 4 (= 6 - 2) |
| len (= 6) | 0 (= 6 - 6) |

Big-O của `insert`:
- **Trường hợp xấu nhất: O(n)**, khi chèn vào đầu (`index = 0`) phải dịch cả n tham chiếu. Nếu vùng lưu trữ đầy thì còn thêm n lần chép khi `_resize`, vẫn là O(n).
- **Trường hợp tốt nhất: O(1)**, khi chèn vào cuối (`index = len`) và vùng lưu trữ còn chỗ: không dịch tham chiếu nào, chỉ ghi một ô.

## 6. Bộ dữ liệu thử

Cột "Sau khi sửa" là kết quả chạy thật của bản đã sửa:

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Lộ trình rỗng: `Route().insert(0, "A")` | `["A"]`, dịch 0 | `['A']`, dịch 0 |
| Chèn khi đầy: lộ trình `["A", "B"]` (`capacity = 2`, đầy), `insert(0, "X")` | Mở rộng 2 lên 4 ô trước khi chèn; `["X", "A", "B"]`, dịch 2 | `['X', 'A', 'B']`, dịch 2, `_capacity = 4` |
| Chỉ số âm: `["A", "B", "C"]`, `insert(-1, "X")` | Chèn trước điểm cuối: `["A", "B", "X", "C"]`, dịch 1 | `['A', 'B', 'X', 'C']`, dịch 1 |
| Chỉ số âm nhỏ hơn `-len`: `["A", "B", "C"]`, `insert(-99, "Y")` | Chèn đầu: `["Y", "A", "B", "C"]`, dịch 3 | `['Y', 'A', 'B', 'C']`, dịch 3 |
| Chỉ số vượt: `["A", "B", "C"]`, `insert(99, "Z")` | Chèn cuối: `["A", "B", "C", "Z"]`, dịch 0 | `['A', 'B', 'C', 'Z']`, dịch 0 |
| Kịch bản của đề (`python lo_trinh.py`) | 4 dòng như mục 1 của đề | Khớp từng chữ; `pytest` xanh cả 4 test |
