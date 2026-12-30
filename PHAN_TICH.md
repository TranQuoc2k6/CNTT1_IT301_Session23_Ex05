# Phân tích lỗi: đối soát hai khoản đặt cọc

## 1. Chạy tay mã hiện tại (khoản chuyển 700)

Với `amounts = [900, 350, 1250, 600, 350, 800]` và `transfer = 700`, mã cũ gọi `seen.append(amounts[j])` **trước** khi kiểm tra `if need in seen:`:

| j | `amounts[j]` | `seen` lúc tra | `need` | Có trong `seen`? |
|---|---|---|---|---|
| 0 | 900 | `[900]` | `700 - 900 = -200` | Không |
| 1 | 350 | `[900, 350]` | `700 - 350 = 350` | **Có** (tại chỉ số `1` — chính đơn đang xét) → trả `((1, 1), 2)` |

## 2. Lỗi ghép một đơn với chính nó

- **Dòng gây lỗi:** dòng `seen.append(amounts[j])` đặt **trước** dòng `if need in seen:`.
- **Trái với bước nào của giải thuật:** trái với thứ tự **B4 → B5** của giải thuật đặc tả (B4 phải tra `need` trong `seen` trước; chỉ khi chưa có mới ghi `amounts[j]` vào `seen` ở B5). Khi ghi trước rồi mới tra, `seen` đã chứa chính khoản đang xét ở vị trí `j`, nên bất cứ khi nào `need == amounts[j]` (tức `transfer == 2 * amounts[j]`), phần tử đó tự khớp với chính nó và trả `(j, j)`.
- **Vì sao khoản 1500 và 1600 không lộ ra lỗi này:**
  - Lỗi tự ghép chỉ lộ ra nếu tồn tại đơn có giá trị đúng bằng `transfer / 2` được duyệt tới trước khi tìm thấy cặp thật.
  - Khoản `1500`: `1500 / 2 = 750`, trong sổ không có đơn nào giá `750`.
  - Khoản `1600`: `1600 / 2 = 800`, tuy có đơn `800` ở vị trí `j = 5` nhưng hàm đã tìm ra cặp đúng `(1, 2)` (`350 + 1250`) và dừng sớm ở `j = 2` trước khi xét tới `j = 5`.

## 3. Vì sao một vòng lặp mà vẫn $O(n^2)$

- Với sổ `n = 60.000` đơn và không có cặp nào khớp, ở vòng lặp thứ `j` (`0 <= j < n`), mã hiện tại đã thêm `amounts[j]` vào `seen` nên `seen` có `j + 1` phần tử. Phép kiểm tra `need in seen` trên `list` phải duyệt tuần tự qua toàn bộ `j + 1` phần tử để xác nhận không có.
- Tổng số phép so sánh trong tất cả các lần `need in seen` là:
  $$1 + 2 + 3 + \dots + n = \frac{n(n + 1)}{2}$$
  Với $n = 60.000$: $\frac{60.000 \times 60.001}{2} = \mathbf{1.800.030.000} \approx \mathbf{1{,}8 \times 10^9}$ phép so sánh *(kể cả khi sửa thứ tự tra trước ghi sau nhưng vẫn giữ `seen` là `list`, tổng vẫn là $\frac{n(n - 1)}{2} \approx 1{,}8 \times 10^9$ phép so sánh)*.
- **Kết luận:** dù mã chỉ viết một vòng `for`, thao tác `need in seen` trên `list` bên trong vòng lặp ngầm chứa một vòng duyệt tuyến tính $O(j)$, khiến tổng độ phức tạp là **$O(n^2)$**.

## 4. Ghi gì vào từ điển

Phải ghi `seen[amounts[j]] = j` (ánh xạ **số tiền → vị trí trong sổ**) chứ không chỉ lưu số tiền (như dùng `set`), vì:
- Kế toán cần biết **đúng chỉ số `(i, j)`** của hai đơn trong sổ gốc để đánh dấu đã thu tiền.
- Nếu chỉ lưu số tiền vào `set`, khi thấy `need in seen` ta chỉ biết có tồn tại đơn khớp nhưng không biết nó nằm ở vị trí `i` nào; nếu phải gọi `amounts.index(need)` để tìm lại vị trí thì lại tốn thêm $O(n)$. Lưu sẵn `seen[amounts[j]] = j` cho phép lấy ngay chỉ số `i = seen[need]` trong $O(1)$ trung bình.

## 5. Chạy tay sau khi sửa (khoản chuyển 700)

Với `amounts = [900, 350, 1250, 600, 350, 800]` và `transfer = 700` (tra `need in seen` trước, ghi `seen[amounts[j]] = j` sau):

| j | `amounts[j]` | `need` | `seen` lúc tra | Có trong `seen`? | Hành động |
|---|---|---|---|---|---|
| 0 | 900 | -200 | `{}` | Không | Ghi `seen[900] = 0` |
| 1 | 350 | 350 | `{900: 0}` | Không | Ghi `seen[350] = 1` |
| 2 | 1250 | -550 | `{900: 0, 350: 1}` | Không | Ghi `seen[1250] = 2` |
| 3 | 600 | 100 | `{900: 0, 350: 1, 1250: 2}` | Không | Ghi `seen[600] = 3` |
| 4 | 350 | 350 | `{900: 0, 350: 1, 1250: 2, 600: 3}` | **Có** (`seen[350] = 1`) | Dừng, trả `((1, 4), 5)` |

- Hàm dừng ở **`j = 4`** và trả về **`((1, 4), 5)`** (đơn `1` và `4`, `350 + 350 = 700`, xét `5` khoản).

## 6. Sổ có nhiều đơn cùng số tiền

- Với hai đơn cùng `350` ở vị trí `1` và `4`: khi xét `j = 4` (tại thời điểm tra `need in seen`), **`seen[350]` đang là `1`** (được ghi khi duyệt qua `j = 1`). Nhờ tra trước ghi sau, hàm ghép `seen[350] = 1` với `j = 4` được cặp hợp lệ `(1, 4)`.
- Nếu sổ có **ba** đơn cùng `350` (ví dụ ở vị trí `1`, `4` và `7`) với khoản chuyển `700`: ngay khi tới đơn `350` thứ hai (`j = 4`), `need = 350` đã khớp với `seen[350] = 1` nên hàm dừng ngay và trả về **cặp hai đơn đầu tiên `(1, 4)`**, không cần duyệt tới đơn thứ ba.

## 7. Độ phức tạp, so với hai con trỏ

- **Sau khi sửa (bảng băm `dict` một lượt):**
  - **Thời gian:** **$O(n)$ trung bình** — duyệt tối đa $n$ phần tử, mỗi lần tra `need in seen`, lấy `seen[need]` và gán `seen[amounts[j]] = j` tốn $O(1)$ trung bình (thực nghiệm trên `60.000` đơn không khớp chỉ mất `0.0064s`).
  - **Bộ nhớ phụ:** **$O(n)$** — lưu tối đa $n$ cặp `số_tiền: vị_trí` trong `seen`.
- **So với cách xếp sổ rồi dùng hai con trỏ:**
  - Sắp xếp lại list `amounts` làm **mất vị trí gốc** của các đơn trong sổ kế toán (muốn giữ vị trí phải tạo danh sách mới chứa các cặp `(số_tiền, vị_trí)` rồi mới xếp, vẫn tốn $O(n)$ bộ nhớ phụ).
  - Hơn nữa bước sắp xếp tốn **$O(n \log n)$** thời gian, chậm hơn mức **$O(n)$** trung bình của bảng băm một lượt mà không hề tiết kiệm bộ nhớ hơn khi cần trả vị trí gốc.

## 8. Bộ dữ liệu thử

| Trường hợp / Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Sổ rỗng: `find_two_deposits([], 1500)` | `(None, 0)` | `(None, 0)` |
| Một đơn: `find_two_deposits([900], 1800)` | `(None, 1)` | `(None, 1)` |
| Hai đơn cùng số tiền: `find_two_deposits([900, 350, 1250, 600, 350, 800], 700)` | `((1, 4), 5)` | `((1, 4), 5)` |
| Khoản chuyển bằng 2 lần một đơn duy nhất: `find_two_deposits([900, 350, 1250, 600, 350, 800], 1800)` | `(None, 6)` | `(None, 6)` |
| Không có cặp khớp: `find_two_deposits([900, 350, 1250], 500)` | `(None, 3)` | `(None, 3)` |
| Dữ liệu lớn: `find_two_deposits(list(range(1, 60001)), 10**9)` | `(None, 60000)` trong $< 2\text{s}$ | `(None, 60000)` trong `0.0064s` |
