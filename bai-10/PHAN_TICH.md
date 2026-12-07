# Phân tích và thiết kế: hàng chờ đơn ở bếp trung tâm

## 1. Input / Output

| Thao tác | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `KitchenQueue(capacity)` | `capacity`: số nguyên (`int`) dương | Hàng rỗng có `capacity` ô cố định | `capacity` không phải `int` dương (0, âm, `2.5`, `"3"`, cả `True`): `ValueError("Sức chứa phải là số nguyên dương")` |
| `enqueue(code)` | `code`: mã đơn (chuỗi) | `True`; đơn nằm cuối hàng | Hàng đầy (bẫy 1): `False`, hàng giữ nguyên. Hàng đã có chỗ trống ở đầu vùng (bẫy 2): vẫn `True`, đơn mới ghi vào chỗ trống đó. Hàng 1 chỗ (bẫy 3): thêm, lấy xen kẽ vẫn đúng |
| `dequeue()` | Không | Mã đơn đứng đầu (chuỗi); đơn bị xóa khỏi hàng | Hàng rỗng (bẫy 1): `None`. Sau khi lấy, ô cũ đặt về `None` (bẫy 4: lấy hết thì mọi ô là `None`) |
| `peek()` | Không | Mã đơn đứng đầu, không xóa | Hàng rỗng: `None` |
| `size()` | Không | Số đơn đang chờ (`int`, từ 0 tới `capacity`) | Hàng rỗng: `0` |
| `is_full()` | Không | `True` nếu `size() == capacity`, ngược lại `False` | Hàng rỗng: `False` |
| `to_list()` | Không | List các đơn từ đầu hàng tới cuối hàng (đúng thứ tự dù đã quay vòng) | Hàng rỗng: `[]` |

Bẫy 5 (200.000 lượt thêm và lấy phải xong trong 1 giây) là yêu cầu về thời gian: mọi thao tác thêm và lấy là O(1) nên không có thao tác nào dồn phần tử.

## 2. Thông tin cần lưu thêm; vùng lưu trữ qua từng bước của bẫy 2

Ngoài `_data` (vùng lưu trữ cố định `capacity` ô), cần lưu thêm 3 thuộc tính:

- `_capacity`: số ô của vùng lưu trữ, dùng làm số chia khi quay vòng.
- `_head`: chỉ số ô của đơn đứng đầu hàng.
- `_size`: số đơn đang chờ.

Từ `_head` và `_size` biết được mọi thứ: đơn đầu ở ô `_head`; đơn mới phải ghi vào ô ngay sau đơn cuối (ô `(_head + _size) % _capacity`); hàng rỗng khi `_size == 0` và đầy khi `_size == _capacity`. Không cần thuộc tính "đuôi" riêng vì đuôi suy ra được.

Bẫy 2: hàng 3 chỗ đã đầy, lấy 2 đơn, thêm 2 đơn mới:

| Bước | _data | Đầu hàng | Số đơn |
|---|---|---|---|
| Khởi tạo | `[None, None, None]` | 0 | 0 |
| enqueue A (ghi ô (0+0)%3 = 0) | `[A, None, None]` | 0 | 1 |
| enqueue B (ghi ô (0+1)%3 = 1) | `[A, B, None]` | 0 | 2 |
| enqueue C (ghi ô (0+2)%3 = 2) | `[A, B, C]` | 0 | 3 (đầy) |
| dequeue → A (xóa ô 0, đầu hàng sang ô 1) | `[None, B, C]` | 1 | 2 |
| dequeue → B (xóa ô 1, đầu hàng sang ô 2) | `[None, None, C]` | 2 | 1 |
| enqueue D (ghi ô (2+1)%3 = 0, quay về đầu vùng) | `[D, None, C]` | 2 | 2 |
| enqueue E (ghi ô (2+2)%3 = 1) | `[D, E, C]` | 2 | 3 (đầy) |

`to_list()` đọc từ ô 2 (C), quay về ô 0 (D), ô 1 (E) nên trả `['C', 'D', 'E']`: đơn cũ trước, đơn mới sau, không dồn phần tử nào.

## 3. Công thức ô ghi và ô đầu hàng

- Ô ghi đơn mới: `tail = (head + size) % capacity`.
- Ô của đơn đứng đầu sau khi lấy: `head = (head + 1) % capacity` (đồng thời `size -= 1`).
- Ô của đơn thứ k (k = 0 là đầu hàng) trong `to_list()`: `(head + k) % capacity`.

Cách "quay về đầu vùng": phép chia lấy dư `% capacity` biến một chỉ số vượt quá ô cuối thành chỉ số bắt đầu lại từ 0. Ví dụ `capacity = 3`: chỉ số 3 trở thành 0, chỉ số 4 trở thành 1. Khi chạm ô cuối (chỉ số `capacity - 1`), ô kế tiếp là `capacity % capacity = 0`. Vùng lưu trữ coi như một vòng tròn, nên các ô trống ở đầu vùng (do lấy đơn) được dùng lại thay vì để phí.

## 4. So với list và pop(0)

Với `list.pop(0)` trên hàng có m phần tử, mỗi lần lấy dồn m - 1 tham chiếu lên một ô.

- Hàng 50 chỗ luôn đầy (trường hợp xấu nhất): mỗi lần lấy dịch 49 tham chiếu; lấy 200.000 đơn dịch 200.000 × 49 = **9.800.000** tham chiếu.
- Theo kịch bản chạy thử của đề (lấy khi hàng có 41 đơn, còn 40 đơn phải dồn): 199.960 lần lấy × 40 = **7.998.400** tham chiếu.
- Hàng chờ vòng: **0** tham chiếu bị dịch. Mỗi lần lấy chỉ đổi `head` và `size`, mỗi lần thêm chỉ ghi một ô, nên thời gian mỗi thao tác như nhau dù hàng đang có bao nhiêu đơn (đo thật: 200.000 lượt thêm kèm lấy trong 0,04 giây).

## 5. Bộ dữ liệu thử

Kết quả mong đợi được tính tay trước khi chạy; kết quả chạy thật lấy từ bài làm (khớp hoàn toàn):

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Sức chứa sai: `KitchenQueue(0)`, `(-3)`, `(2.5)`, `("3")` | Cả 4 lần `ValueError("Sức chứa phải là số nguyên dương")` | Cả 4 lần `ValueError("Sức chứa phải là số nguyên dương")` |
| Bẫy 1, đầy: hàng 2 chỗ, `enqueue` A, B, C | Kết quả `[True, True, False]`, hàng `['A', 'B']`, `is_full()` là `True` | `([True, True, False], ['A', 'B'], True)` |
| Bẫy 1, rỗng: hàng 2 chỗ mới tạo, `dequeue()`, `peek()` | `None`, `None`, `size()` = 0, `to_list()` = `[]` | `(None, None, 0, [])` |
| Bẫy 2: hàng 3 chỗ, thêm A, B, C; lấy 2; thêm D, E | `to_list()` = `['C', 'D', 'E']`, `_data` = `['D', 'E', 'C']`, đầy; lấy hết ra `['C', 'D', 'E']` | `(['C', 'D', 'E'], ['D', 'E', 'C'], True, ['C', 'D', 'E'])` |
| Bẫy 3: hàng 1 chỗ, lặp k = 0, 1, 2: `enqueue(k)`, `enqueue(99)`, `dequeue()` | Mỗi lượt `(True, False, k)` | `[(True, False, 0), (True, False, 1), (True, False, 2)]` |
| Bẫy 4: hàng 3 chỗ, thêm A, B, C rồi lấy hết | `_data` = `[None, None, None]`, `size()` = 0 | `([None, None, None], 0)` |
| Bẫy 5: hàng 50 chỗ, 200.000 lượt `enqueue` kèm `dequeue` khi hàng quá 40 đơn | Đơn đang chờ là `GF199960` tới `GF199999` đúng thứ tự, xong dưới 1 giây | Đúng thứ tự; 0,04 giây |
| Kịch bản chạy thử (`python hang_cho_vong.py`) | 5 dòng như mục 3 của đề | Khớp từng chữ; `pytest` xanh cả 8 test |

## 6. Độ phức tạp

Gọi n là số đơn đang chờ, c là `capacity`:

| Thao tác | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `KitchenQueue(capacity)` | O(c): cấp sẵn c ô một lần | O(c) cho vùng lưu trữ cố định (cấp một lần, không cấp thêm) |
| `enqueue` | O(1) | O(1) |
| `dequeue` | O(1) | O(1) |
| `peek` | O(1) | O(1) |
| `size`, `is_full` | O(1) | O(1) |
| `to_list` | O(n), n ≤ c | O(n) cho list kết quả |

Bộ nhớ của hàng là O(c) cố định; các thao tác thêm, lấy, xem đầu chỉ dùng O(1) biến phụ (`head`, `size`, một biến tạm), không mở rộng vùng lưu trữ.

## 7. Nếu sau này hàng tự mở rộng khi đầy

Khi hàng đầy mà đơn đầu hàng không nằm ở ô 0 (`head ≠ 0`), **không được** chép nguyên vùng cũ sang vùng mới theo cùng chỉ số: phần "đuôi" của hàng đang nằm ở đầu vùng, trước đơn đầu hàng, nên sau khi chép vùng mới sẽ có chỗ trống chen giữa và `(head + size) % capacity_mới` cho ô sai, làm đảo thứ tự đơn.

Cách đúng: chép theo thứ tự hàng, tức đi `k = 0 .. size - 1` và gán `new[k] = old[(head + k) % old_capacity]`, rồi đặt `head = 0`, `capacity = capacity_mới`. Ví dụ `_data = [D, E, C]`, `head = 2` mở rộng thành 6 ô: `new = [C, D, E, None, None, None]`, `head = 0`, đơn mới tiếp theo ghi vào ô `(0 + 3) % 6 = 3`. Thứ tự đơn giữ nguyên, chi phí chép là O(n) cho mỗi lần mở rộng (chia đều thành O(1) theo kiểu mảng động khi mở rộng gấp đôi).
