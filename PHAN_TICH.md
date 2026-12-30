# Phân tích lỗi: bộ đối chiếu của tính năng ghép hai dịch vụ

## 1. brute với bộ 2

Với bộ 2 (`prices = [480]`, `budget = 960`), chạy tay `brute` hiện tại:
- Vòng ngoài: `i = 0` (`range(1)`).
- Vòng trong: `j = 0` (vì dòng 23 viết `for j in range(i, len(prices)):` bắt đầu từ `i` thay vì `i + 1`).
- Kiểm tra: `prices[0] + prices[0] == 480 + 480 == 960` -> **Đúng**, nên `brute` trả về **`(0, 0)`** (ghép một dịch vụ với chính nó, sai đặc tả; đáp án đúng phải là `None`).
- **Dòng sai**: dòng 23 (`for j in range(i, len(prices)):`), cần sửa thành `for j in range(i + 1, len(prices)):`.
- **Vì sao bản đối chiếu sai nguy hiểm hơn hàm cần kiểm tra sai?**
  Vì bản đối chiếu được dùng làm "thước đo chuẩn" để đánh giá mọi thuật toán tối ưu. Khi thước đo bị sai, hàm đúng (như `find_hash`) bị loại oan và hàm sai có thể bị cho qua, khiến cả quy trình kiểm thử mất độ tin cậy và dẫn đội kỹ thuật đi sửa sai chỗ.

## 2. Bộ 5: hai cặp đúng

Với bộ 5 (`prices = [400, 100, 500, 200]`, `budget = 600`):
- `brute` (sau khi sửa `i + 1`) duyệt `i = 0` trước nên trả **`(0, 3)`** (`400 + 200 = 600`).
- `find_hash` duyệt từ trái sang phải theo `j`: khi `j = 2` (`500`), `need = 100` đã có trong `seen` ở vị trí `1` nên trả **`(1, 2)`** (`100 + 500 = 600`).
- **Cả hai cặp đều đúng** vì đều thỏa `0 <= i < j < 4` và có tổng bằng `600`.
- **Dòng gây lỗi trong `is_valid`**: dòng 31 (`return result == brute(prices, budget)`) so sánh trực tiếp bằng `==` với duy nhất cặp đầu tiên do `brute` trả về, nên loại nhầm đáp án hợp lệ khác `(1, 2)` của `find_hash`.

## 3. Ba điều kiện của một cặp hợp lệ

Khi bài toán có tồn tại đáp án (`brute(prices, budget) is not None`), một kết quả `result = (i, j)` (tuple 2 số nguyên) là hợp lệ khi thỏa đủ 3 điều kiện:

| Điều kiện | Kết quả sai bị loại (ví dụ) |
|---|---|
| 1. Hai chỉ số nằm trong phạm vi list: `0 <= i` và `j < len(prices)` | Vị trí âm `(-1, 1)` trên `[300, 300]`, hoặc vượt biên `(1, 4)` trên list 4 phần tử `[400, 100, 500, 200]` |
| 2. Vị trí đầu nhỏ hơn hẳn vị trí sau: `i < j` | Ghép một dịch vụ với chính nó `(0, 0)` trên `[480]`, hoặc trả ngược thứ tự `(3, 0)` trên `[400, 100, 500, 200]` |
| 3. Tổng hai giá đúng bằng ngân sách: `prices[i] + prices[j] == budget` | Cặp có tổng sai `(0, 1)` trên `[400, 100, 500, 200]` với `budget = 600` (`400 + 100 = 500 != 600`) |

## 4. Trường hợp không có cặp

- **Vì sao khi không có cặp nào, `is_valid` vẫn phải gọi `brute`?**
  Vì nếu hàm cần kiểm tra trả `None`, bản thân giá trị `None` không tự chứng minh được rằng thực sự không có cặp nào — có thể hàm cần kiểm tra bỏ sót đáp án (như `adjacent_only` ở bộ 6). Chỉ khi `brute(prices, budget)` cũng trả `None`, ta mới khẳng định được bài toán vô nghiệm và `None` là đáp án đúng duy nhất.
- **Nếu hàm cần kiểm tra trả `(0, 1)` cho list rỗng `[]`**: bị bắt ngay ở **nhánh đầu tiên** `if brute(prices, budget) is None: return result is None` — vì `brute([], 500)` là `None` nên nhánh này trả về `((0, 1) is None)` tức `False` (không cần truy cập `prices[i]` nên cũng tránh được `IndexError`).

## 5. adjacent_only sau khi sửa

- **Vì sao `adjacent_only` qua được bộ 4 và bộ 5?**
  - Bộ 4 (`[150, 320, 480, 250, 600, 410]`, `budget = 730`): có cặp đúng `(2, 3)` (`480 + 250 = 730`) đứng **kề nhau**, nên `adjacent_only` tìm ra `(2, 3)` và hợp lệ.
  - Bộ 5 (`[400, 100, 500, 200]`, `budget = 600`): có cặp đúng `(1, 2)` (`100 + 500 = 600`) đứng **kề nhau**, nên `adjacent_only` tìm ra `(1, 2)` và hợp lệ.
- **Nếu bỏ bộ 6 khỏi danh sách**: `adjacent_only` sẽ đạt toàn bộ 5 bộ còn lại (`adjacent_only: đạt mọi bộ`), khiến bộ đối chiếu **không phát hiện ra** hàm `adjacent_only` bị sai (bỏ sót các cặp không kề nhau).

## 6. Hai bộ dữ liệu bổ sung

1. **Bắt hàm trả vị trí theo thứ tự ngược `(j, i)`**: `([100, 400], 500)` — nếu hàm sai trả `(1, 0)` thay vì `(0, 1)`, điều kiện `0 <= i < j < len(prices)` sẽ bắt ngay vì `1 < 0` là Sai.
2. **Bắt hàm ghép một giá với chính nó `(i, i)`**: `([250, 100, 300], 500)` (chỉ có một số `250`, không có hai số khác nhau nào cộng lại bằng `500`) — đáp án đúng là `None`; nếu hàm sai trả `(0, 0)`, bộ đối chiếu bắt ngay.

## 7. Chi phí của bộ đối chiếu

- Với mỗi bộ gồm `n` giá, `brute` chạy hai vòng lặp lồng nhau tốn **$O(n^2)$** thời gian (tối đa $\frac{n(n - 1)}{2}$ phép cộng/so sánh).
- Với `m` bộ dữ liệu (mỗi bộ `n` giá), `cross_check` tốn **$O(m \cdot n^2)$** thời gian (cộng chi phí chạy `func`).
- **Vì sao bộ đối chiếu chỉ dùng dữ liệu nhỏ?** Vì `brute` có độ phức tạp $O(n^2)$ rất chậm nếu `n` lớn; mục tiêu của bộ đối chiếu là kiểm tra **tính đúng đắn** (kể cả các trường hợp biên, nhiều đáp án, vô nghiệm) trên nhiều bộ nhỏ trước khi đo hiệu năng trên dữ liệu lớn.

## 8. Kết quả cross_check sau khi sửa

| Hàm | Các bộ sai (trên `CASES` 6 bộ của đề) |
|---|---|
| `find_hash` | `[]` (`find_hash: đạt mọi bộ`) |
| `adjacent_only` | `[6]` (`adjacent_only: sai ở bộ 6`) |
| `lambda prices, budget: None` (luôn trả `None`) | `[3, 4, 5, 6]` (đúng ở bộ 1, 2 vì vô nghiệm; sai ở bộ 3, 4, 5, 6 vì có cặp hợp lệ) |
