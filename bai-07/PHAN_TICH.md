# Phân tích lỗi - Bài 7: Lỗi bộ đối chiếu loại nhầm hàm đúng của tính năng ghép dịch vụ trên iVIVU

## 1. Phân tích `brute` với bộ 2 (`prices = [480], budget = 960`)
- **`brute` hiện tại trả về:** `(0, 0)`.
- **Chạy tay hai vòng lặp:**
  - Vòng ngoài: `len(prices) = 1`, nên `i = 0`.
  - Vòng trong: `for j in range(0, 1):` nên `j = 0`.
  - Kiểm tra: `prices[0] + prices[0] == 480 + 480 == 960` → Điều kiện đúng, hàm trả về `(0, 0)`.
- **Dòng sai:** `for j in range(i, len(prices)):` (phải bắt đầu từ `i + 1` thay vì `i` để đảm bảo `i < j`, không tự ghép một phần tử với chính nó).
- **Vì sao bản đối chiếu sai nguy hiểm hơn hàm cần kiểm tra sai:** Bản đối chiếu (`brute`) là "nguồn sự thật" để chấm điểm mọi hàm mới. Nếu nó sai, toàn bộ quy trình kiểm thử sẽ bị lệch: nó có thể **loại nhầm hàm đúng** (như `find_hash`), đồng thời **cho qua hàm sai** (ví dụ một hàm mắc đúng lỗi tự ghép phần tử với chính nó).

## 2. Phân tích `is_valid` với bộ 5 (`prices = [400, 100, 500, 200], budget = 600`)
- **`brute` trả cặp:** `(0, 3)` (tương ứng `400 + 200 = 600`, vì `i = 0` được xét trước).
- **`find_hash` trả cặp:** `(1, 2)` (tương ứng `100 + 500 = 600`, vì khi duyệt đến `j = 2` giá trị `500`, `need = 100` đã có ở vị trí `1` trong từ điển `seen`).
- **Cả hai có đúng không?** **Cả hai đều đúng**, vì đề bài chỉ yêu cầu tìm một cặp `(i, j)` hợp lệ có tổng bằng `budget`.
- **Dòng nào của `is_valid` làm `find_hash` bị báo sai:** `return result == brute(prices, budget)`. Việc so sánh bằng (`==`) ép hàm cần kiểm tra phải trả về *đúng cùng một cặp* với `brute` thay vì kiểm tra tính hợp lệ của cặp đó.

## 3. Ba điều kiện để một cặp `(i, j)` là đáp án hợp lệ
1. **Chỉ số nằm trong phạm vi mảng:** `0 <= i < len(prices)` và `0 <= j < len(prices)`.
   - *Loại kết quả sai:* Ví dụ trả về `(0, 4)` hoặc `(-1, 2)` trên mảng có 4 phần tử.
2. **Hai chỉ số phân biệt và đúng thứ tự (`i < j`):** Đảm bảo không ghép một dịch vụ với chính nó và không đảo ngược thứ tự vị trí.
   - *Loại kết quả sai:* Ví dụ trả về `(0, 0)` (ghép phần tử với chính nó) hoặc `(3, 0)` (trả thứ tự ngược `j, i`).
3. **Tổng giá đúng bằng voucher:** `prices[i] + prices[j] == budget`.
   - *Loại kết quả sai:* Ví dụ trả về `(0, 1)` trên bộ `[400, 100, 500, 200]` với `budget = 600` (tổng là `500 != 600`).

*(Lưu ý thêm khi cài đặt: cần kiểm tra `result` là tuple/list gồm đúng 2 phần tử trước khi giải nén `i, j = result` để tránh lỗi nếu hàm trả về `None` hoặc sai kiểu dữ liệu).*

## 4. Khi không có cặp nào, vì sao `is_valid` vẫn phải gọi `brute`?
- Vì nếu hàm cần kiểm tra trả về `None`, `is_valid` cần biết thực sự là **không tồn tại cặp nào** (trả `True`) hay hàm đó **bỏ sót đáp án** khi thực tế có cặp hợp lệ (trả `False`). Cách duy nhất để biết chắc chắn trong bộ đối chiếu là kiểm tra `brute(prices, budget) is None`.
- **Hàm trả `(0, 1)` cho list rỗng bị bắt ở nhánh nào:** Bị bắt ở nhánh kiểm tra trường hợp không có đáp án (`if brute(prices, budget) is None: return result is None`). Vì `brute([], 500)` là `None`, mà `result = (0, 1)` không phải `None`, nên hàm trả `False` ngay lập tức.

## 5. Vì sao `adjacent_only` qua được bộ 4 và bộ 5?
- Ở **bộ 4** (`[150, 320, 480, 250, 600, 410], budget = 730`): Có cặp đúng nằm kề nhau là `(2, 3)` (`480 + 250 = 730`).
- Ở **bộ 5** (`[400, 100, 500, 200], budget = 600`): Có cặp đúng nằm kề nhau là `(1, 2)` (`100 + 500 = 600`).
- **Nếu bỏ bộ 6 khỏi danh sách:** `adjacent_only` sẽ báo **"đạt mọi bộ"** dù thuật toán của nó sai hoàn toàn về mặt logic. Điều này cho thấy bộ dữ liệu nhỏ bắt buộc phải có trường hợp hai phần tử đúng **không đứng cạnh nhau** để tránh lọt lưới lỗi.

## 6. Đề xuất thêm hai bộ dữ liệu nhỏ
- **Bắt hàm trả vị trí ngược `(j, i)`:** `([100, 200, 400], 500)` → Đáp án đúng là `(0, 2)`. Nếu hàm trả `(2, 0)` sẽ vi phạm `i < j`.
- **Bắt hàm ghép một giá với chính nó `(i, i)`:** `([250, 100, 300], 500)` → Không có cặp nào (`None`), vì chỉ có một giá `250`. Nếu hàm tự ghép `250 + 250 = 500` trả về `(0, 0)` sẽ bị bắt ngay.

## 7. Chi phí của `cross_check` và lý do chỉ dùng dữ liệu nhỏ
- Với `m` bộ dữ liệu, mỗi bộ có `n` giá: Hàm `brute` có 2 vòng lặp lồng nhau tốn **`O(n²)`**. Nếu mỗi bộ gọi `brute` để kiểm chứng thì tổng chi phí của riêng bộ đối chiếu là **`O(m * n²)`** (chưa kể thời gian chạy của `func`).
- **Lý do chỉ dùng dữ liệu nhỏ:** Vì `brute` chạy theo độ phức tạp bậc hai `O(n²)`, nếu đưa dữ liệu lớn (ví dụ `n = 100.000`) thì bộ đối chiếu sẽ chạy rất chậm hoặc treo máy. Dữ liệu nhỏ đủ để kiểm tra toàn bộ các nhánh biên và logic sai của thuật toán trong thời gian ngắn.

## 8. Kết quả `cross_check` sau khi sửa
- **`find_hash`:** `[]` (`find_hash: đạt mọi bộ`)
- **`adjacent_only`:** `[6]` (`adjacent_only: sai ở bộ 6`)
- **Hàm luôn trả `None`:** `[3, 4, 5, 6]` (vì bộ 1 và bộ 2 thực sự không có đáp án nên `None` là đúng; bộ 3, 4, 5, 6 đều có ít nhất một cặp hợp lệ nên trả `None` bị báo sai).