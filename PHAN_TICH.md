# Phân tích lỗi: gộp lịch nhiều bến

## 1. Chạy tay mã hiện tại với ba bến

Dữ liệu ban đầu:
- mien_dong = ['05:30', '09:15', '22:00'] (chỉ số 0)
- mien_tay = ['06:00', '13:00'] (chỉ số 1)
- an_suong = ['07:00', '10:30', '23:00'] (chỉ số 2)

Khởi tạo: result = schedules[0] = ['05:30', '09:15', '22:00']
Vòng lặp: range(1, 3 - 1) = range(1, 2) chỉ chạy với k = 1.

| k | Hai list đem trộn | result sau vòng |
|---|---|---|
| 1 | ['05:30', '09:15', '22:00'] và ['06:00', '13:00'] | ['05:30', '06:00', '09:15', '13:00', '22:00'] |

- Bến không bao giờ được trộn là bến cuối cùng (an_suong, chỉ số 2), vì range(1, len(schedules) - 1) dừng trước chỉ số len(schedules) - 1.

## 2. Các giá trị k theo số bến
- 1 bến (len = 1): range(1, 0) -> rỗng (không có k nào)
- 2 bến (len = 2): range(1, 1) -> rỗng (không có k nào)
- 3 bến (len = 3): range(1, 2) -> k = 1
- 4 bến (len = 4): range(1, 3) -> k = 1, 2

## 3. Lỗi làm đổi lịch gốc
- Khi chỉ có một bến, lệnh result = schedules[0] chỉ gán thêm một biến tham chiếu cùng trỏ tới list gốc only, không tạo bản sao mới. Vòng lặp for chạy 0 lần nên hàm trả về chính list gốc only. Khi bảng điện tử gọi board.append('21:00'), list gốc only cũng bị thêm '21:00'.
- Khi có từ hai bến trở lên (và sau khi sửa vòng lặp), hàm merge() tạo ra một list result mới hoàn toàn rồi gán lại cho result, nên không còn tham chiếu tới list gốc của bến nào nữa.

## 4. Lỗi ngày nghỉ lễ và giá trị khởi đầu đúng
- Dòng gây IndexError ngày nghỉ lễ: result = schedules[0] (vì schedules rỗng, không có phần tử chỉ số 0).
- Giá trị khởi đầu đúng cho result là list rỗng result = [], kết hợp duyệt toàn bộ các bến: for schedule in schedules: result = merge(result, schedule).
- Cách này xóa cùng lúc cả 3 lỗi:
  - Không bao giờ bị sót bến cuối.
  - Khi schedules rỗng, vòng lặp không chạy và trả về list rỗng [].
  - Khi chỉ có 1 bến, merge([], only) trả về một list mới chứa các phần tử của only, không làm đổi lịch gốc khi thêm chuyến.

## 5. Các lần gọi merge sau khi sửa
Với result = [] và ba bến của kịch bản:
- Lần 1: merge([], ['05:30', '09:15', '22:00']) -> 0 phép so sánh (do một list rỗng, vòng while không chạy). Kết quả: ['05:30', '09:15', '22:00'].
- Lần 2: merge(['05:30', '09:15', '22:00'], ['06:00', '13:00']) -> 4 phép so sánh ('05:30'<='06:00', '09:15'<='06:00', '09:15'<='13:00', '22:00'<='13:00'). Kết quả: ['05:30', '06:00', '09:15', '13:00', '22:00'].
- Lần 3: merge(['05:30', '06:00', '09:15', '13:00', '22:00'], ['07:00', '10:30', '23:00']) -> 7 phép so sánh ('05:30'<='07:00', '06:00'<='07:00', '09:15'<='07:00', '09:15'<='10:30', '13:00'<='10:30', '13:00'<='23:00', '22:00'<='23:00'). Kết quả: ['05:30', '06:00', '07:00', '09:15', '10:30', '13:00', '22:00', '23:00'].

## 6. Số phép so sánh của trộn lần lượt
- Với k bến, mỗi bến m chuyến, khi trộn lần lượt từ trái sang phải, số phép so sánh nhiều nhất ở lần trộn bến thứ i (từ 2 đến k) là i * m - 1.
- Tổng số phép so sánh tối đa: m * (k * (k + 1) / 2 - 1) - (k - 1).
- Với k = 3, m = 50: (99 + 149) = 248 phép so sánh.
- Với k = 30, m = 50: 50 * (30 * 31 / 2 - 1) - 29 = 50 * 464 - 29 = 23.171 phép so sánh.

## 7. So với nối rồi Merge sort
- Nếu nối mọi list thành một list chung dài N = k * m rồi gọi Merge sort, độ phức tạp là O(N log N) = O(k * m * log(k * m)).
- Trộn lần lượt có độ phức tạp O(k^2 * m).
- Khi số bến k lớn (k > log(k * m)), nối rồi dùng Merge sort (hoặc trộn theo cặp theo kiểu chia để trị / k-way merge) sẽ nhanh hơn rất nhiều so với trộn lần lượt từng bến.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| merge_all([]) | [] | [] |
| merge_all([['08:00', '20:00']]) | ['08:00', '20:00'] (list mới, sửa kết quả không đổi gốc) | ['08:00', '20:00'] (list mới, sửa kết quả không đổi gốc) |
| merge_all([['06:00'], ['05:00']]) | ['05:00', '06:00'] | ['05:00', '06:00'] |
| merge_all([[], ['06:00'], []]) | ['06:00'] | ['06:00'] |