# Phân tích lỗi: dải Giá tốt

## 1. Chạy tay `k = 3`

Danh sách ban đầu: `[259, 99, 149, 389, 129, 99, 459, 75, 199]`.

| Lượt (i) | min_index | List sau lượt |
|---|---|---|
| 0 | 7 (giá 75) | [75, 99, 149, 389, 129, 99, 459, 259, 199] |
| 1 | 1 (giá 99) | [75, 99, 149, 389, 129, 99, 459, 259, 199] |
| 2 | 5 (giá 99) | [75, 99, 99, 389, 129, 149, 459, 259, 199] |

Kết quả trả về [75, 99, 99] đúng, nhưng trang shop vẫn bị lỗi vì prices gốc bị hoán đổi vị trí tại chỗ (75 nhảy lên đầu, 259 bị đẩy xuống cuối), làm mất thứ tự đăng bán ban đầu của shop.

## 2. Lỗi đổi list gốc

- **Dòng gây lỗi:** prices[i], prices[min_index] = prices[min_index], prices[i] hoán đổi trực tiếp trên tham số prices truyền vào.
- **Cách sửa:** Sao chép sang list tạm work = prices[:] ở đầu hàm và chạy Selection sort trên work thay vì prices.

## 3. Lỗi với `k` âm

- Với k = -2, range(-2) rỗng nên vòng for chạy **0 lượt**.
- Tuy nhiên, dòng return prices[:k] trở thành return prices[:-2], cắt bỏ 2 phần tử cuối và trả về 7 phần tử đầu ([75, 99, 99, 389, 129, 149, 459]) thay vì [].
- Với k = 0, range(0) cũng chạy 0 lượt và prices[:0] trả về [], nên tình cờ cho kết quả đúng.
- **Cách sửa:** Thêm kiểm tra if k <= 0 or not prices: return [] ngay đầu hàm.

## 4. Lỗi khi k lớn hơn số món

- Với list 4 món (len(prices) == 4) và k = 10:
  - Các lượt i = 0, 1, 2, 3 chạy bình thường.
  - Sang **lượt i = 4**, min_index = 4, vòng for j in range(5, 4) không chạy, đến dòng prices[i], prices[min_index] = prices[min_index], prices[i] truy cập prices[4] (vượt quá chỉ số 0..3) nên báo **IndexError: list index out of range**.
- **Cách sửa:** Giới hạn số lượt lặp bằng limit = min(k, len(work)) và trả về work[:limit].

## 5. Số phép so sánh của `k` lượt

- Chạy `k` lượt Selection sort trên `n` món ($k \le n$) tốn:
  $$(n - 1) + (n - 2) + \dots + (n - k) = \frac{k(2n - k - 1)}{2} \text{ phép so sánh}$$
- Với $n = 2.000$, $k = 5$:
  - `5` lượt Selection sort tốn: `1999 + 1998 + 1997 + 1996 + 1995 = 9.985` phép so sánh.
  - Xếp cả list bằng Selection sort ($1.999$ lượt) tốn: $\frac{2000 \times 1999}{2} = 1.999.000$ phép so sánh (nhiều gấp ~`200` lần).

## 6. Khi nào chạy `k` lượt

- Nên chạy `k` lượt Selection sort khi $k$ nhỏ so với $n$ (ví dụ $k = 3..6$ trên shop $n = 2.000$ món, chỉ tốn $O(kn)$ thay vì $O(n \log n)$ hay $O(n^2)$).
- Hai cách Selection sort (chạy `k` lượt vs xếp cả list) tốn như nhau khi **$k \ge n - 1$**, vì lúc đó thuật toán đều chạy đủ $n - 1$ lượt để xếp toàn bộ list ($O(n^2)$).

## 7. Bộ nhớ phụ

- Sau khi sửa, hàm tốn bộ nhớ phụ **$O(n)$** do `work = prices[:]` sao chép toàn bộ danh sách `n` phần tử.
- **Ý tưởng giữ list gốc mà không chép cả list:** Duyệt tìm giá nhỏ nhất `k` lần trên `prices` (không hoán đổi), dùng một `set` lưu chỉ số các phần tử đã chọn để bỏ qua ở các lượt sau và đưa giá tìm được vào list kết quả — khi đó bộ nhớ phụ chỉ còn **$O(k)$**.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| List rỗng: cheapest_k([], 3) | [] | [] |
| k = 0: cheapest_k([3, 1, 2], 0) | [] | [] |
| k âm: cheapest_k([3, 1, 2], -2) | [] | [] |
| k lớn hơn số món: cheapest_k([120, 80, 95, 60], 10)` | [60, 80, 95, 120] | [60, 80, 95, 120] |
| Giá trùng nhau: cheapest_k([259, 99, 149, 99, 75], 3)` | [75, 99, 99] | [75, 99, 99] |
