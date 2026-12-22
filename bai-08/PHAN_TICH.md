# Phân tích lỗi: chọn cách xếp

## 1. Chạy tay count_out_of_order

| k | Cặp | Kết quả so sánh |
|---|---|---|
| 0 | 75, 99 | False |
| 1 | 99, 99 | True, count = 1 |
| 2 | 99, 129 | False |
| 3 | 129, 149 | False |
| 4 | 149, prices[5] | IndexError |

Lỗi xảy ra tại k = 4 vì phần tử có chỉ số 5 không tồn tại

## 2. Lỗi với giá bằng nhau

Nếu chỉ sửa phạm vi vòng lặp thì bad = 1 và nhận gợi ý `Gần xếp xong: Insertion sort`

Dòng 5 dùng >= nên tính cả hai giá bằng nhau, cần đổi thành >

## 3. Lỗi với list một phần tử

Sau khi sửa vòng lặp, bad = 0 và len(prices) - 1 = 0 nên nhánh xếp ngược được chọn trước

Chuyển điều kiện bad == 0 lên trước điều kiện xếp ngược

## 4. Danh sách lỗi và dữ liệu làm lộ

| Lỗi | Dòng | Dữ liệu làm lộ |
|---|---|---|
| Duyệt quá chỉ số | 4 | [120] |
| Tính cả giá bằng nhau | 5 | [5, 5] |
| Sai thứ tự điều kiện | 13–16 | [120] |

Có 3 lỗi, hai lỗi sau được xét khi đã sửa phạm vi vòng lặp

## 5. List xếp ngược

List giảm nghiêm ngặt có n - 1 cặp lệch với n >= 1

Đảo list tốn O(n), Bubble sort tốn O(n²), với n = 1000 cần 1000 × 999 / 2 = 499500 phép so sánh theo cách duyệt giảm dần số cặp mỗi lượt

## 6. Chi phí đo trước

Hàm đếm thực hiện max(0, n - 1) phép so sánh, thời gian O(n), bộ nhớ phụ O(1)

Insertion sort trên list gần xếp xong và ít nghịch thế cũng tốn khoảng O(n), đo trước có ích khi tránh xếp lại list đã xếp hoặc chọn đảo list, nhưng có thể tăng chi phí nếu vẫn phải xếp

## 7. Một cặp lệch mà vẫn tốn nhiều

Ví dụ [2, 3, 4, 5, 6, 1] chỉ có cặp 6 > 1 bị lệch

Insertion sort so sánh giá 4 lần ở 4 lượt đầu và 5 lần ở lượt cuối, tổng 9 phép so sánh giá với n = 6

Dạng này cần 2n - 3 phép so sánh giá và n - 1 lần dịch, vẫn là O(n) nhưng nhiều hơn list đã xếp

Một cặp lệch cũng có thể dẫn đến O(n²) nếu hai đoạn tăng dần có nhiều nghịch thế giữa chúng

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| [] | 0 – Đã xếp: không cần xếp | 0 – Đã xếp: không cần xếp |
| [120] | 0 – Đã xếp: không cần xếp | 0 – Đã xếp: không cần xếp |
| [20, 20] | 0 – Đã xếp: không cần xếp | 0 – Đã xếp: không cần xếp |
| [20, 10] | 1 – Xếp ngược: đảo list | 1 – Xếp ngược: đảo list |
| [75, 99, 99, 129, 149] | 0 – Đã xếp: không cần xếp | 0 – Đã xếp: không cần xếp |
| [9, 1, 8, 2, 7, 3] | 3 – Xáo trộn: sorted() | 3 – Xáo trộn: sorted() |
