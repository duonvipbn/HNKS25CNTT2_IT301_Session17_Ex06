# Phân tích lỗi: dải Giá tốt

## 1. Chạy tay k = 3

| Lượt | min_index | List sau lượt |
|---|---|---|
| 0 | 7 (giá 75) | `[75, 99, 149, 389, 129, 99, 459, 259, 199]` |
| 1 | 5 (giá 99) | `[75, 99, 149, 389, 129, 99, 459, 259, 199]` |
| 2 | 5 (giá 99) | `[75, 99, 99, 389, 129, 149, 459, 259, 199]` |

## 2. Lỗi đổi list gốc

Sau ba lượt, chỉ ba phần tử đầu của bản danh sách `work` là `[75, 99, 99]`, đúng yêu cầu. Nhưng mã legacy hoán đổi trực tiếp trên `prices` trong dòng `prices[i], prices[min_index] = prices[min_index], prices[i]`, nên list truyền vào bị đổi thứ tự. Cần chép `work = prices[:]`, chạy Selection sort trên `work`, rồi trả `work[:limit]`.

## 3. Lỗi với k âm

Với `k = -2`, vòng `range(-2)` chạy 0 lượt, nhưng `return prices[:-2]` vẫn là lát cắt bỏ hai phần tử cuối của 9 phần tử, tức list 7 phần tử. Với `k = 0`, `range(0)` không hoán đổi và `prices[:0]` đúng trả `[]`, nên kết quả đúng là tình cờ. Sau sửa, `k <= 0` được trả về `[]` ngay.

## 4. Lỗi khi k lớn hơn số món

Với list 4 món và `k = 10`, vòng hiện tại thử 10 lượt. Sau lượt i = 3 đã xếp 4 phần tử. Ở lượt i = 4, `j` bắt đầu từ 5 nhưng không có chỉ số nào trong `range(5, 4)`, nên `min_index = 4`; dòng hoán đổi `work[i]` hoặc `prices[i]` truy cập vị trí 4/5 không tồn tại, gây `IndexError`. Sau sửa giới hạn là `limit = min(k, len(work))`, nên chỉ chạy tối đa 4 lượt.

## 5. Số phép so sánh của k lượt

Sau k lượt, tổng phép so sánh:

`(n-1)+(n-2)+...+(n-k) = k(2n-k-1)/2`.

Với n = 2.000, k = 5: `5*(4000-5-1)/2 = 9.985` phép so sánh. Xếp Selection đầy đủ:

`2000*1999/2 = 1.999.000` phép so sánh. Chỉ lấy 5 phần tử ít hơn khoảng `200.1` lần.

## 6. Khi nào chạy k lượt

Chạy k lượt khi k nhỏ và chỉ cần k giá thấp nhất, vì chi phí tăng theo k·n thay vì xếp toàn bộ. Không nên xếp riêng vì bộ nhớ/chất lượng trang nếu k ≈ n. Hai cách tốn như nhau khi k = n (hoặc k = n - 1 với luồng Selection không cần lượt cuối) về số phép so sánh O(n²); thực tế k gần n cũng không còn lợi ích rõ rệt.

## 7. Bộ nhớ phụ

Cách sửa dùng `work = prices[:]` nên bộ nhớ phụ O(n) cho bản chép. Cách giữ list gốc mà không chép cả list là tạo list kết quả riêng từ các phần tử được chọn, nhưng vẫn cần dùng heap kích thước k (O(k), không trả về n phần tử) hoặc thao tác trên bản sao từng phần; không hoán đổi trực tiếp list gốc.

## 8. Bộ dữ liệu thử

Đã tự chạy `gia_tot.py`, `test_gia_tot.py` và các input dưới đây.

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `[]`, k = 3 | `[]` | `[]` |
| `[3, 1, 2]`, k = 0 | `[]` | `[]` |
| `[3, 1, 2]`, k = -2 | `[]` | `[]` |
| `[120, 80, 95, 60]`, k = 10 | `[60, 80, 95, 120]` | `[60, 80, 95, 120]` |
| `[99, 75, 99, 75]`, k = 3 | `[75, 75, 99]` | `[75, 75, 99]` |
