# Phân tích lỗi: đối soát hai khoản đặt cọc

## 1. Chạy tay mã hiện tại (khoản chuyển 700)

| j | amounts[j] | seen lúc tra | need | Có trong seen? |
|---|---|---|---|---|
| 0 | 900 | `[900]` | -200 | Không |
| 1 | 350 | `[900, 350]` | 350 | Có -> trả `(1, 1)`, 2 khoản |

## 2. Lỗi ghép một đơn với chính nó

- Dòng `seen.append(amounts[j])` đặt **trước** `if need in seen:`, trái với bước **tra trước, ghi sau** (B4 trước B5).
- Khi `amounts[j] == transfer - amounts[j]` (ví dụ `350` với `700`, hoặc `900` với `1800`), phần tử hiện tại tự khớp với chính nó.
- Khoản `1500` (`900 + 600`) và `1600` (`350 + 1250`) không lộ lỗi vì hai số hạng khác nhau, nên `need` chưa từng xuất hiện trước khi phần tử thứ hai được thêm vào `seen`.

## 3. Vì sao một vòng lặp mà vẫn O(n²)

- Mã cũ dùng `seen` là `list` và kiểm tra `need in seen`. Mỗi lần tra quét tuyến tính tối đa `j + 1` phần tử, tổng cộng $\sum_{j=0}^{n-1} (j + 1) = \frac{n(n+1)}{2} = O(n^2)$ phép so sánh.
- Với $n = 60.000$ không khớp, số phép so sánh tối đa khoảng $1,8 \times 10^9$ lần.

## 4. Ghi gì vào từ điển

- Phải lưu `seen[amounts[j]] = j` (số tiền -> vị trí) vì kế toán cần **chỉ số `i` gốc** của đơn đã gặp để trả `(seen[need], j)` và in đúng dòng đối soát; lưu mỗi số tiền thì không truy ngược được vị trí.

## 5. Chạy tay sau khi sửa (khoản chuyển 700)

- `j = 0` (`900`): `need = -200` (không có) -> `seen = {900: 0}`.
- `j = 1` (`350`): `need = 350` (không có) -> `seen = {900: 0, 350: 1}`.
- `j = 2` (`1250`): `need = -550` -> `seen[1250] = 2`.
- `j = 3` (`600`): `need = 100` -> `seen[600] = 3`.
- `j = 4` (`350`): `need = 350` (có trong `seen`, giá trị `1`) -> dừng, trả `((1, 4), 5)`.

## 6. Sổ có nhiều đơn cùng số tiền

- Với `amounts = [900, 350, 1250, 600, 350, 800]`, khi `j = 4`, `seen[350]` là `1`.
- Nếu có ba đơn `350` (ví dụ `[350, 350, 350]`, `transfer = 700`), hàm trả cặp đầu tiên phát hiện khớp là `(0, 1)` (với `steps = 2`).

## 7. Độ phức tạp, so với hai con trỏ

- **Thời gian:** $O(n)$ trung bình (mỗi phần tử xét một lần, tra/ghi `dict` trung bình $O(1)$).
- **Bộ nhớ phụ:** $O(n)$ cho từ điển `seen`.
- **So với hai con trỏ:** sắp xếp lại sổ làm mất chỉ số gốc `i, j` (trừ khi mang theo cặp `(giá trị, chỉ số gốc)`), đồng thời tốn $O(n \log n)$ thời gian.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `[], 1500` | `(None, 0)` | `(None, 0)` |
| `[900], 1800` | `(None, 1)` | `(None, 1)` |
| `[350, 350], 700` | `((0, 1), 2)` | `((0, 1), 2)` |
| `[900, 350, 1250, 600, 350, 800], 9999` | `(None, 6)` | `(None, 6)` |
| `[350, 350, 350], 700` | `((0, 1), 2)` | `((0, 1), 2)` |
