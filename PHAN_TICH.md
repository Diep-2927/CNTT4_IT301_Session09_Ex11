# Phân tích và thiết kế: hàng chờ ưu tiên khách TikiNOW

## 1. Input / Output

| Hàm / phương thức         | Đầu vào                                                                                | Trả về khi hợp lệ                                                                                  | Trả về trong các bẫy                                                                                                                                                                                                                                                                                                              |
| ------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `add(code, is_vip=False)` | `code`: `str` (hoặc kiểu hashable, mã khách hàng); `is_vip`: `bool` (mặc định `False`) | `True` (thêm khách vào cuối hàng tương ứng và ghi nhận mã vào tập `seen`)                          | **Bẫy 4 (Mã trùng):** Trả `False` nếu `code` đã có trong hàng chờ (kể cả khi truyền `is_vip` khác loại), hàng giữ nguyên                                                                                                                                                                                                          |
| `serve()`                 | Không có (ngoài `self`)                                                                | `code` của khách được phục vụ tiếp theo theo quy tắc ưu tiên (gỡ khỏi hàng và xóa khỏi tập `seen`) | **Bẫy 1:** Chỉ có VIP thì phục vụ VIP liên tục; chỉ có thường thì phục vụ thường theo thứ tự.**Bẫy 2:** Phục vụ khách thường thì reset số VIP liên tiếp về `0`.**Bẫy 3:** Đã đủ `VIP_STREAK` VIP mà khách thường vừa vào thì phục vụ khách thường ngay.**Bẫy 5:** Cả hai hàng rỗng trả `None`, không làm sai bộ đếm VIP liên tiếp |
| `waiting()`               | Không có (ngoài `self`)                                                                | Bộ `(số khách VIP đang chờ, số khách thường đang chờ)` kiểu `tuple[int, int]`                      | **Bẫy 5:** Khi cả hai hàng rỗng trả `(0, 0)`                                                                                                                                                                                                                                                                                      |
| `serve_all(desk)`         | `desk`: đối tượng `PriorityDesk`                                                       | `list` các mã khách theo đúng thứ tự được phục vụ cho tới khi hết cả hai hàng                      | **Bẫy 1:** Trả list theo đúng thứ tự FIFO của hàng duy nhất có khách.**Bẫy 5:** Khi hàng rỗng trả `[]`                                                                                                                                                                                                                            |

## 2. Thông tin lưu thêm; bảng điều kiện chọn hàng

Ngoài hai hàng đợi `self.vip` và `self.normal` (`deque`), cần lưu thêm:

- `self.vip_streak` (`int`, khởi tạo `0`): đếm số khách VIP đã được phục vụ liên tiếp gần nhất.
- `self.waiting_codes` (`set`, khởi tạo rỗng): lưu tập hợp các mã khách đang nằm trong cả hai hàng để kiểm tra trùng lặp trong thời gian $O(1)$ thay vì duyệt toàn bộ hai hàng đợi $O(v + t)$.

| VIP đang chờ | Thường đang chờ | Số VIP liên tiếp               | Phục vụ                                     |
| ------------ | --------------- | ------------------------------ | ------------------------------------------- |
| Rỗng         | Rỗng            | Bất kỳ                         | Trả `None` (giữ nguyên `vip_streak`)        |
| Rỗng         | Không rỗng      | Bất kỳ                         | Lấy đầu hàng `normal`, đặt `vip_streak = 0` |
| Không rỗng   | Rỗng            | Bất kỳ                         | Lấy đầu hàng `vip`, tăng `vip_streak += 1`  |
| Không rỗng   | Không rỗng      | `>= VIP_STREAK` (từ 3 trở lên) | Lấy đầu hàng `normal`, đặt `vip_streak = 0` |
| Không rỗng   | Không rỗng      | `< VIP_STREAK` (0, 1, 2)       | Lấy đầu hàng `vip`, tăng `vip_streak += 1`  |

_Lưu ý khi đổi quy tắc thành "5 VIP rồi 2 khách thường":_

- Nếu sửa trên thiết kế hiện tại: phải đổi `VIP_STREAK = 5`, đồng thời thêm biến đếm `normal_streak` (và hằng số `NORMAL_STREAK = 2`) trong hàm `serve()` để sau khi phục vụ khách thường thì không reset về VIP ngay mà chờ phục vụ đủ 2 khách thường mới reset `vip_streak = 0`.
- Cách viết tổng quát để đổi con số mà không phải sửa logic: khai báo hai hằng số `VIP_LIMIT` và `NORMAL_LIMIT`, dùng hai biến đếm `vip_served` và `normal_served` (hoặc trạng thái `current_phase`) để chuyển pha giữa VIP và thường khi đủ định mức và hàng bên kia còn khách.

## 3. Chạy tay ví dụ và bẫy 3

**Ví dụ mục 2.4:** Hàng VIP ban đầu `[V1, V2, V3, V4, V5]`, Hàng thường `[T1, T2]`, `vip_streak = 0`.

| Lượt         | Hàng VIP               | Hàng thường | Số VIP liên tiếp | Phục vụ                         |
| ------------ | ---------------------- | ----------- | ---------------- | ------------------------------- |
| Trước lượt 1 | `[V1, V2, V3, V4, V5]` | `[T1, T2]`  | `0`              | —                               |
| 1            | `[V2, V3, V4, V5]`     | `[T1, T2]`  | `1`              | `V1`                            |
| 2            | `[V3, V4, V5]`         | `[T1, T2]`  | `2`              | `V2`                            |
| 3            | `[V4, V5]`             | `[T1, T2]`  | `3`              | `V3`                            |
| 4            | `[V4, V5]`             | `[T2]`      | `0`              | `T1` (đã đủ 3 VIP và có thường) |
| 5            | `[V5]`                 | `[T2]`      | `1`              | `V4`                            |
| 6            | `[]`                   | `[T2]`      | `2`              | `V5`                            |
| 7            | `[]`                   | `[]`        | `0`              | `T2` (hàng VIP rỗng)            |

**Bẫy 3 (Khách thường đến muộn sau chuỗi 3 VIP):** Ban đầu có `V1, V2, V3, V4` (không có khách thường).

| Lượt        | Hàng VIP       | Hàng thường | Số VIP liên tiếp | Phục vụ                               |
| ----------- | -------------- | ----------- | ---------------- | ------------------------------------- |
| 1           | `[V2, V3, V4]` | `[]`        | `1`              | `V1`                                  |
| 2           | `[V3, V4]`     | `[]`        | `2`              | `V2`                                  |
| 3           | `[V4]`         | `[]`        | `3`              | `V3`                                  |
| (Thêm `T1`) | `[V4]`         | `[T1]`      | `3`              | —                                     |
| 4           | `[V4]`         | `[]`        | `0`              | `T1` (`vip_streak >= 3` và có thường) |
| 5           | `[]`           | `[]`        | `1`              | `V4`                                  |

## 4. Vì sao dùng deque

Trong Python, `list` lưu các phần tử trên một vùng nhớ liên tục; khi gọi `pop(0)` để lấy khách ở đầu hàng, toàn bộ $n - 1$ phần tử còn lại phải dịch sang trái, tốn thời gian **$O(n)$**. Với 8.000 khách, tổng chi phí có thể lên tới hàng chục triệu phép dịch phần tử.

Ngược lại, `collections.deque` (hàng đợi hai đầu) được cài đặt dạng danh sách liên kết các khối (doubly linked list of blocks). Cả hai thao tác `append()` (thêm vào cuối) và `popleft()` (lấy ở đầu) đều có độ phức tạp **$O(1)$**, giúp hệ thống xử lý 8.000 khách rất nhanh (dưới 1 giây).

## 5. Bộ dữ liệu thử

| Dữ liệu                                                                                                                                              | Kết quả mong đợi                                                      | Kết quả chạy thật                            |
| ---------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- | -------------------------------------------- |
| **Bẫy 1a (Chỉ có VIP):** Thêm `V0..V4` (VIP), gọi `serve_all`                                                                                        | `['V0', 'V1', 'V2', 'V3', 'V4']`                                      | `['V0', 'V1', 'V2', 'V3', 'V4']`             |
| **Bẫy 1b (Chỉ có thường):** Thêm `T1, T2, T3` (thường), gọi `serve_all`                                                                              | `['T1', 'T2', 'T3']`                                                  | `['T1', 'T2', 'T3']`                         |
| **Bẫy 2 (Đếm lại sau khách thường):** Thêm `V1..V5` (VIP), `T1, T2` (thường), gọi `serve_all`                                                        | `['V1', 'V2', 'V3', 'T1', 'V4', 'V5', 'T2']`                          | `['V1', 'V2', 'V3', 'T1', 'V4', 'V5', 'T2']` |
| **Bẫy 3 (Khách thường đến muộn):** Thêm `V1..V4` (VIP), `serve()` 3 lần, thêm `T1` (thường), gọi `serve()`                                           | Lần lượt `V1, V2, V3`, rồi sau khi thêm `T1` trả `T1`, cuối cùng `V4` | `V1, V2, V3, T1, V4`                         |
| **Bẫy 4 (Mã trùng, kể cả đổi loại):** Thêm `V2` (VIP), gọi `add('V2', True)` và `add('V2', False)`                                                   | Cả hai trả `False`, `waiting()` giữ nguyên `(5, 2)`                   | `False`, `False`, `waiting() = (5, 2)`       |
| **Bẫy 5 (Hàng rỗng & thêm lại / 8.000 khách):** Gọi `serve()` trên hàng rỗng, sau đó thêm `V1`, `serve()` tiếp; kiểm thử thêm và phục vụ 8.000 khách | `None`, sau đó `V1`; 8.000 khách xong dưới 1 giây                     | `None`, sau đó `V1`; chạy xong trong vài ms  |

## 6. Độ phức tạp

Gọi $v$ là số khách VIP đang chờ, $t$ là số khách thường đang chờ.

- `add(code, is_vip=False)`: **$O(1)$** trung bình (kiểm tra trùng và thêm vào `set` tốn $O(1)$ trung bình; `deque.append()` tốn $O(1)$).
- `serve()`: **$O(1)$** trung bình (`len()` trên `deque` là $O(1)$, `popleft()` là $O(1)$, `set.remove()` tốn $O(1)$ trung bình).
- `waiting()`: **$O(1)$** (trả về bộ `(len(self.vip), len(self.normal))`).
- `serve_all(desk)`: **$O(v + t)$** (gọi `serve()` đúng $v + t$ lần, mỗi lần $O(1)$).
