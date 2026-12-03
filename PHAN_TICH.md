# Phân tích lỗi: số cách đi trò chơi "Lì xì"

## 1. Liệt kê tay; giá trị đúng của cơ sở

| Số ô | Các cách đi | Số cách |
|---|---|---|
| 2 | `1-1`, `2` | 2 |
| 3 | `1-1-1`, `1-2`, `2-1` | 3 |
| 4 | `1-1-1-1`, `1-1-2`, `1-2-1`, `2-1-1`, `2-2` | 5 |

Cơ sở đúng:
- `route_count(0) = 1`: khi bản đồ có `0` ô, người chơi đã đứng ngay tại đích nên có đúng **1** cách (không đi lượt nào) — đồng thời khớp với công thức truy hồi `route_count(2) = route_count(1) + route_count(0) = 1 + 1 = 2`.
- `route_count(1) = 1`: khi bản đồ có `1` ô, người chơi chỉ có **1** cách duy nhất là tiến `1` ô.
- **Trường hợp cơ sở `if cells <= 1: return cells` sai ở hai chỗ:**
  1. Với `cells == 0`, hàm trả về `0` thay vì `1`, làm sai toàn bộ chuỗi kết quả phía sau (`route_count(2) = 1 + 0 = 1`, `route_count(3) = 2`, `route_count(4) = 3`, `route_count(5) = 5`...).
  2. Với `cells < 0`, hàm trả về chính số âm `cells` (ví dụ `cells = -3` trả về `-3`) thay vì `0`.

## 2. Ba câu hỏi kiểm tra (mã hiện tại); cells âm

1. **Trường hợp cơ sở trả đúng chưa?** -> **Chưa đúng.** Chỉ đúng duy nhất khi `cells == 1` (trả về `1`), còn `cells == 0` trả sai thành `0` (đáng ra là `1`) và `cells < 0` trả sai thành số âm `cells` (đáng ra là `0`).
2. **Từ kết quả của bài toán nhỏ hơn, phần ghép ra kết quả lớn đúng chưa?** -> **Đúng.** Bước đầu tiến 1 ô còn `cells - 1` ô, tiến 2 ô còn `cells - 2` ô; hai nhánh này không giao nhau nên tổng `route_count(cells - 1) + route_count(cells - 2)` là chính xác.
3. **Mỗi lần gọi có tiến về trường hợp cơ sở không?** -> **Có.** Với mọi `cells > 1`, cả `cells - 1` và `cells - 2` đều giảm chặt và tiến về vùng `cells <= 1` nên hàm luôn dừng (không gây `RecursionError`).

- **Với `cells` âm:** mã hiện tại lọt vào nhánh `if cells <= 1: return cells` nên trả về chính số âm `cells` (ví dụ `route_count(-3)` trả về `-3` thay vì `0`).

## 3. Cây lời gọi route_count(5)

```text
                        route_count(5)
                       /              \
            route_count(4)          route_count(3)
             /          \            /          \
    route_count(3)  route_count(2) route_count(2) route_count(1)
      /        \        /      \       /      \
rc(2)        rc(1)   rc(1)   rc(0)  rc(1)   rc(0)
 /   \
rc(1) rc(0)

## 4. Số lời gọi đo được

| n | Số lời gọi |
|---|---|
| 10 | 177 |
| 20 | 21.891 |
| 25 | 242.785 |

Vì sao bản đồ 40 ô đứng yên:
Vì hai nhánh đệ quy route_count(cells - 1) và route_count(cells - 2) chồng lấn nhau rất nhiều nên cùng một giá trị con bị tính đi tính lại theo cấp số nhân $O(\varphi^n)$ ($\varphi \approx 1.618$, chặn trên $O(2^n)$). Với n = 40, hàm phải thực hiện tới 331.160.281 (hơn 331 triệu) lời gọi đệ quy trong Python, tốn hàng chục giây nên màn hình bị treo/đứng yên (và với n = 80 thì số lời gọi lên tới hàng chục triệu tỷ, không thể chạy xong).

## 5. Cách cải thiện đã chọn; số lần tính với 80 ô; Big-O

Cách cải thiện đã chọn: Dùng ghi nhớ kết quả (Memoization) bằng @lru_cache(maxsize=None) từ module functools kết hợp sửa đúng hai trường hợp cơ sở (cells < 0 trả 0; cells == 0 hoặc cells == 1 trả 1).Số lần tính thật sự với route_count(80): Đúng 81 lần (mỗi giá trị nguyên từ 0 đến 80 chỉ được tính một lần duy nhất rồi lưu vào cache; các lần gọi trùng lặp sau đó lấy ngay kết quả từ bộ nhớ trong $O(1)$).Big-O thời gian: $O(n)$ (tuyến tính theo số ô n; bộ nhớ phụ cũng là $O(n)$ để lưu bảng cache và ngăn xếp đệ quy).

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| route_count(0) | 1 | 1 |
| route_count(4) | 5 | 5 |
| route_count(-3) | 0 | 0 |
| route_count(80) | 37889062373143906 | 37889062373143906 |
