# Phân tích lỗi - Bài 6: Lỗi biểu đồ trung bình trượt lượt tìm kiếm khách sạn trên iVIVU

## 1. Chạy tay mã hiện tại với `k = 3`
Dữ liệu: `counts = [40, 55, 70, 120, 90, 60, 30, 85]`  
Trước vòng lặp: `total = sum(counts[:3]) = 40 + 55 + 70 = 165`.

| Vòng lặp (`i`) | `counts[i]` (Giờ mới) | `total` sau vòng (Mã lỗi) | Cửa sổ đúng (3 giờ) | Tổng đúng |
| :---: | :---: | :---: | :---: | :---: |
| Trước lặp | - | 165 | `[40, 55, 70]` | 165 |
| `3` | `120` | `165 + 120 = 285` | `[55, 70, 120]` | 245 |
| `4` | `90` | `285 + 90 = 375` | `[70, 120, 90]` | 280 |
| `5` | `60` | `375 + 60 = 435` | `[120, 90, 60]` | 270 |
| `6` | `30` | `435 + 30 = 465` | `[90, 60, 30]` | 180 |
| `7` | `85` | `465 + 85 = 550` | `[60, 30, 85]` | 175 |

## 2. Dòng gây lỗi, bước bị vi phạm và phần tử bị thiếu
- **Dòng gây lỗi:** `total += counts[i]` (bên trong vòng lặp `for`).
- **Trái với bước nào:** Trái với **Bước 3 (B3)** của giải thuật (*"còn giờ kế tiếp thì cộng giờ mới và trừ giờ vừa ra khỏi cửa sổ"*).
- **Giờ đáng lẽ phải trừ ở vòng `i = 3`:** `counts[i - k] = counts[3 - 3] = counts[0]` (tức là giá trị `40`).

## 3. Vì sao `k = 8` vẫn cho kết quả đúng?
- Với `len(counts) = 8` và `k = 8`, vòng lặp `for i in range(8, 8):` **không chạy lần nào** (range rỗng). Hàm chỉ trả về `[total]` là tổng ban đầu `sum(counts[:8]) = 550`, chia 8 được `68.75` (làm tròn `68.8`).
- **Bài học về kiểm thử:** Chọn dữ liệu thử chỉ có 1 cửa sổ (`k = n`) không đi vào bên trong vòng lặp, nên không phát hiện được lỗi logic ở phần cập nhật khi trượt cửa sổ.

## 4. Phân tích trường hợp `k = 9`
- **Mã hiện tại trả về:** `[550]` (dẫn đến trung bình `550 / 9 = 61.1`). Vì hàm không kiểm tra `k > len(counts)`, lệnh `counts[:9]` trong Python tự động lấy toàn bộ 8 phần tử có sẵn để tính tổng, rồi vòng lặp `range(9, 8)` không chạy.
- **Theo đặc tả phải trả về:** `[]` (danh sách rỗng).
- **Vì sao `[]` hợp lý hơn báo lỗi:** Về mặt nghiệp vụ, việc người dùng chọn khung thời gian rộng hơn dữ liệu đang có (ví dụ xem TB 9 giờ trong ngày mới có 8 giờ dữ liệu) là tình huống thiếu dữ liệu bình thường, không phải lỗi cú pháp hay hệ thống. Trả về `[]` giúp hàm hiển thị (`average_line`) xử lý nhẹ nhàng thành `"(không đủ dữ liệu)"` thay vì làm sập ứng dụng.

## 5. Phân tích trường hợp `k = 0`
- **Lỗi `ZeroDivisionError` phát sinh ở hàm:** `moving_average` (tại dòng `total / k`).
- **Vì sao nên báo `ValueError` ngay trong `window_sums`:** `window_sums` là nơi trực tiếp sử dụng `k` làm kích thước cửa sổ; về mặt toán học/nghiệp vụ, cửa sổ có kích thước `<= 0` là vô nghĩa. Chặn ngay tại `window_sums` giúp phát hiện đầu vào sai từ gốc (fail-fast) và cung cấp thông báo rõ nghĩa (`"k phải lớn hơn 0"`) thay vì để lỗi lan sang hàm khác gây ra lỗi chia cho 0 khó hiểu.

## 6. Chạy tay lại `k = 3` sau khi sửa
- Cửa sổ 1 (giờ 0, 1, 2): `40 + 55 + 70 = 165` (TB: `55.0`)
- Cửa sổ 2 (giờ 1, 2, 3): `165 + 120 - 40 = 245` (TB: `81.7`)
- Cửa sổ 3 (giờ 2, 3, 4): `245 + 90 - 55 = 280` (TB: `93.3`)
- Cửa sổ 4 (giờ 3, 4, 5): `280 + 60 - 70 = 270` (TB: `90.0`)
- Cửa sổ 5 (giờ 4, 5, 6): `270 + 30 - 120 = 180` (TB: `60.0`)
- Cửa sổ 6 (giờ 5, 6, 7): `180 + 85 - 90 = 175` (TB: `58.3`)
- **Trung bình cao nhất:** **`93.3`** lượt/giờ, ở ba giờ có lượng tìm kiếm **`[70, 120, 90]`** (tức các giờ có chỉ số **2, 3, 4**).

## 7. So sánh hiệu năng với `n = 200.000`, `k = 50.000`
- Số cửa sổ cần tính: `n - k + 1 = 200.000 - 50.000 + 1 = 150.001` cửa sổ.
- **Cách tính lại từ đầu (`sum` mỗi cửa sổ):** Mỗi cửa sổ cần `k - 1 ≈ 50.000` phép cộng. Tổng số phép toán khoảng `150.001 × 50.000 ≈ 7,5 tỷ` phép cộng. Độ phức tạp: **`O(n * k)`**.
- **Cách cửa sổ trượt:** Cửa sổ đầu cần `k - 1 ≈ 50.000` phép cộng; mỗi lần trượt sau đó (150.000 lần) chỉ cần 1 phép cộng và 1 phép trừ (2 phép tính). Tổng cộng khoảng `50.000 + 150.000 × 2 ≈ 350.000` phép cộng/trừ. Độ phức tạp: **`O(n)`**.

## 8. Bảng 5 bộ dữ liệu thử

| Bộ dữ liệu thử (`counts`, `k`) | Kết quả mong đợi (`window_sums`) | Kết quả chạy thật sau khi sửa |
| :--- | :--- | :--- |
| `[40, 55, 70, 120, 90, 60, 30, 85]`, `k = 1` | `[40, 55, 70, 120, 90, 60, 30, 85]` | `[40, 55, 70, 120, 90, 60, 30, 85]` |
| `[40, 55, 70, 120, 90, 60, 30, 85]`, `k = 8` | `[550]` | `[550]` |
| `[40, 55, 70, 120, 90, 60, 30, 85]`, `k = 9` | `[]` | `[]` |
| `[]`, `k = 3` (dãy rỗng) | `[]` | `[]` |
| `[40, 55, 70, 120, 90, 60, 30, 85]`, `k = 0` | `ValueError: k phải lớn hơn 0` | `ValueError: k phải lớn hơn 0` |