# Phân tích lỗi: chèn điểm dừng vào lộ trình

> `lo_trinh.py` đã được sửa: chỉ còn một phương thức `insert`, chèn đúng chiều, tự mở rộng khi đầy và xử lý chỉ số âm. Mục 1 chạy trên **mã cũ (legacy)** để thấy lỗi; các mục sau đối chiếu với bản đã sửa.

## 1. Chạy tay chèn "Chợ Lớn" (mã cũ)

Sau 3 lần `append`, trạng thái mảng: `size = 3`, `capacity = 4`.

```plaintext
chỉ số:     0             1            2          3
_data:  ['Đón khách', 'Bến Thành', 'Sân bay',   None]
```

Mã cũ chạy `for j in range(index, self._size)` với `index = 1` → `j = 1, 2` (đi từ trái sang phải):

| Vòng (j) | Lệnh gán | `_data` sau vòng |
|---|---|---|
| 1 | `data[2] = data[1]` | `['Đón khách', 'Bến Thành', 'Bến Thành', None]` |
| 2 | `data[3] = data[2]` | `['Đón khách', 'Bến Thành', 'Bến Thành', 'Bến Thành']` |
| — | `data[1] = 'Chợ Lớn'` | `['Đón khách', 'Chợ Lớn', 'Bến Thành', 'Bến Thành']` |

**Vòng làm mất "Sân bay": vòng `j = 1`.** Lệnh `data[2] = data[1]` chép "Bến Thành" vào ô 2 — đúng ô "Sân bay" đang nằm — trước khi "Sân bay" kịp được dời sang ô 3. Sang vòng `j = 2`, `data[2]` đã là bản sao "Bến Thành", nên chép tiếp vào ô 3 cũng là "Bến Thành": **"Sân bay" mất, "Bến Thành" bị nhân đôi**. `moves = 2` (đúng số lần dịch) nhưng nội dung sai.

## 2. Vòng dịch đúng chiều; chạy tay lại

Sửa thành duyệt **từ cuối về**:

```python
for j in range(self._size, index, -1):
    self._data[j] = self._data[j - 1]
    self.moves += 1
```

Với `size = 3`, `index = 1` → `j = 3, 2`:

| Vòng (j) | Lệnh gán | `_data` sau vòng |
|---|---|---|
| 3 | `data[3] = data[2]` | `['Đón khách', 'Bến Thành', 'Sân bay', 'Sân bay']` |
| 2 | `data[2] = data[1]` | `['Đón khách', 'Bến Thành', 'Bến Thành', 'Sân bay']` |
| — | `data[1] = 'Chợ Lớn'` | `['Đón khách', 'Chợ Lớn', 'Bến Thành', 'Sân bay']` |

Không ô nào bị ghi đè trước khi được dời: mỗi bước chỉ đọc ô `j - 1` (luôn là dữ liệu gốc). Số lần dịch = `size - index = 3 - 1 = 2`, khớp `moves = 2` trong kết quả chạy. Kết quả `['Đón khách', 'Chợ Lớn', 'Bến Thành', 'Sân bay']` — đủ 4 điểm.

## 3. Vì sao lần chèn thứ hai báo IndexError

Sau lần chèn thứ nhất (bản đã sửa): `size = 4`, `capacity = 4` → mảng **đầy**.

Mã cũ không kiểm tra đầy trước khi ghi. Gọi `insert(-1, "Quận 3")`, `index` vẫn là `-1` (chưa quy đổi), nên `range(-1, 4)` cho `j = -1, 0, 1, 2, 3`:

- `j = -1`: `data[0] = data[-1]` — Python hiểu `data[-1]` là **ô cuối**, dữ liệu bị xáo trộn ngay từ bước đầu.
- `j = 3`: `data[4] = data[3]` — ô 4 **nằm ngoài** mảng (chỉ số hợp lệ `0..3`, vì `capacity = 4`) → `IndexError: list assignment index out of range`.

Nói cách khác, lỗi này là tổng của hai thiếu sót: **không `_resize` khi `size == capacity`** và **không quy đổi chỉ số âm**. Chỉ cần `_resize(8)` trước khi dịch là đủ chỗ cho cả ô `size`.

## 4. Chỉ số âm

Mã cũ chỉ kẹp phía dương: `if index > self._size: index = self._size`, bỏ qua phía âm.

- `index = -1` (với `size = 4`): được dùng nguyên `-1`; `range(-1, 4)` chạy cả chỉ số âm, và `data[-1]` trỏ vào ô cuối thay vì "trước ô cuối". Theo đặc tả phải quy đổi thành `size - 1 = 3`.
- `index = -99` (với `size = 3`): `-99 + 3 = -96` → nhỏ hơn `-len`, phải kẹp về **0** (chèn đầu). Mã cũ để nguyên `-96`, vòng lặp và chỉ số đều vô nghĩa.

Bản sửa quy đổi rồi kẹp giống `list.insert`:

```python
if index < 0:
    index += self._size
if index < 0:
    index = 0
elif index > self._size:
    index = self._size
```

| `index` gọi vào | `size` | Sau quy đổi |
|---|---|---|
| `-1` | 4 | 3 (trước điểm cuối) |
| `-len` | 3 | 0 (đầu) |
| `-99` | 3 | 0 (đầu) |
| `99` | 7 | 7 (cuối) |

## 5. Số tham chiếu phải dịch; Big-O

Lộ trình 6 điểm (`size = 6`), chèn vào chỉ số `index` sau khi chuẩn hóa: số tham chiếu phải dịch = `size - index`.

| Chèn vào | Số tham chiếu dịch |
|---|---|
| 0 | 6 |
| 2 | 4 |
| len (6) | 0 |

Đã kiểm chứng bằng `moves`: `insert(0) → 6`, `insert(2) → 4`, `insert(6) → 0`.

- **Xấu nhất: O(n)** — chèn vào đầu, phải dịch toàn bộ `n` phần tử.
- **Tốt nhất: O(1)** — chèn vào cuối, không dịch (chưa tính lần mở rộng).
- **Mở rộng mảng: O(n)** cho mỗi lần `_resize` (chép `size` tham chiếu), nhưng nhân đôi dung lượng nên chi phí **khấu trừ trung bình của `append` là O(1)**.
- **Bộ nhớ:** O(n) cho `_data` (dung lượng tối đa gấp đôi số phần tử thật); thao tác chèn tại chỗ, không tốn thêm bộ nhớ phụ đáng kể.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Lộ trình rỗng, `insert(0, "A")` | `['A']` | Đúng |
| Lộ trình rỗng, `insert(-5, "Q")` | `['Q']` (kẹp về 0) | Đúng |
| Đầy: `['A','B','C','D']` (`size = capacity = 4`), `insert(0, "X")` | `['X','A','B','C','D']`, `size = 5`, `capacity = 8`, không mất điểm | Đúng |
| Chỉ số âm: `['A','B','C']`, `insert(-1, "X")` | `['A','B','X','C']` | Đúng |
| Chỉ số âm quá nhỏ: `['A','B','C']`, `insert(-99, "Y")` | `['Y','A','B','C']` | Đúng |
| Chỉ số vượt: `['A','B','C']`, `insert(99, "Z")` | `['A','B','C','Z']` | Đúng |

Kết quả chạy thật:

```plaintext
Chèn Chợ Lớn vào chỉ số 1: ['Đón khách', 'Chợ Lớn', 'Bến Thành', 'Sân bay'] | dịch: 2
Chèn Quận 3 trước điểm cuối: ['Đón khách', 'Chợ Lớn', 'Bến Thành', 'Quận 3', 'Sân bay']
Chèn Đổ xăng vào đầu: ['Đổ xăng', 'Đón khách', 'Chợ Lớn', 'Bến Thành', 'Quận 3', 'Sân bay']
Chèn cuối: ['Đổ xăng', 'Đón khách', 'Chợ Lớn', 'Bến Thành', 'Quận 3', 'Sân bay', 'Về nhà'] | số điểm: 7
```

Bốn test trong `test_lo_trinh.py` (`test_chen_giua_khong_mat_diem`, `test_chen_khi_day`, `test_chi_so_am_va_vuot`, `test_chen_cuoi_khong_dich_va_rong`) đều qua.
