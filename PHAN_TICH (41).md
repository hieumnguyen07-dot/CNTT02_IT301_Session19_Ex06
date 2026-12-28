# Phân tích lỗi: báo cáo số đơn theo khung giờ

## 1. List gộp của mã hiện tại

load_times(kho_a, kho_b) hiện trả về kho_a + kho_b: \['07:05', '07:40', '08:00', '09:15', '10:00', '07:30', '08:00', '08:45', '10:00', '11:20'\]

Cặp phần tử liền kề đầu tiên vi phạm thứ tự tăng dần là tại chỉ số 4 và 5: "10:00" và "07:30" ("10:00" > "07:30").

## 2. Vị trí chèn trên list chưa xếp

* Trên list chưa xếp (kho_a + kho_b, độ dài 10): tìm kiếm nhị phân của bisect_left kiểm tra phần tử giữa trước (mid = 5, giá trị "07:30" < "08:00" -> lo = 6), sau đó thu hẹp về 6, nên bisect_left(times, "08:00") = 6.
* Trên list đã xếp đúng (\['07:05', '07:30', '07:40', '08:00', '08:00', '08:45', '09:15', '10:00', '10:00', '11:20'\]): bisect_left(times, "08:00") = 3.
* Vì sao sai: bisect_left giả định bất biến sắp xếp tăng dần để loại bỏ nửa mảng mỗi bước. Khi mảng không tăng dần, nửa mảng bị loại có thể chứa phần tử nhỏ hơn x (như "07:30" ở cuối) hoặc lớn hơn x, nên chỉ số trả về không còn tương ứng với số phần tử < x.

## 3. Ngày chỉ có một kho

Khi chỉ có một kho gửi đơn, đầu vào đã được sắp xếp tăng dần sẵn nên phép nối list giữ nguyên thứ tự tăng dần; mọi giả định của tìm kiếm nhị phân trong bisect đều thỏa mãn.

## 4. Lỗi đếm trùng ở biên

Sau khi sửa load_times, dòng gây lỗi là: return bisect_right(times, end) - bisect_left(times, start) vì dùng bisect_right(times, end) sẽ đếm cả các đơn có giờ bằng đúng end, làm trùng ở các khung liền nhau (08:00 bị đếm ở cả \[07:00, 08:00) và \[08:00, 10:00), 10:00 bị đếm ở cả \[08:00, 10:00) và \[10:00, 12:00) -> tổng 5 + 6 + 3 = 14 / 10).

| Giờ | bisect_left | bisect_right |
| --- | ---: | ---: |
| "08:00" | 3 | 5 |
| "10:00" | 7 | 9 |
| "12:00" | 10 | 10 |

## 5. Quy ước \[start, end) và hàm bisect

* Quy ước nửa mở \[start, end) cần bisect_left(times, end) - bisect_left(times, start) (dùng bisect_left cho cả hai biên) vì bisect_left(a, x) trả về số phần tử < x, nên hiệu này đếm đúng các phần tử thỏa start <= t < end.
* Nếu đổi thành đoạn đóng \[start, end\], dùng bisect_right(times, end) - bisect_left(times, start) vì bisect_right(a, end) đếm cả phần tử <= end.

## 6. Gộp bằng sorted hay merge

* sorted(kho_a + kho_b): thời gian O((n+m)log(n+m)), bộ nhớ phụ O(n+m) (bỏ qua lợi thế hai list đã xếp).
* Trộn hai con trỏ (merge): thời gian O(n+m) (tốt hơn khi n, m lớn), bộ nhớ phụ O(n+m) cho list kết quả mới.

## 7. Độ phức tạp

* count_in_window: thời gian O(log n) (hai lần tìm kiếm nhị phân trên list độ dài n), bộ nhớ phụ O(1).

## 8. Bộ dữ liệu thử

Dùng times = \['07:05', '07:30', '07:40', '08:00', '08:00', '08:45', '09:15', '10:00', '10:00', '11:20'\] cho các khung:

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
| --- | --- | --- |
| Khung rỗng \[08:00, 08:00) | 0 | 0 |
| Khung sai \[10:00, 08:00) | "Khung giờ không hợp lệ: 10:00 - 08:00" | "Khung giờ không hợp lệ: 10:00 - 08:00" |
| List rỗng \[\] với \[07:00, 12:00) | 0 | 0 |
| Hai khung liền nhau \[07:00, 09:00) + \[09:00, 12:00) | 10 (bằng len(times)) | 10 |
| Giờ trùng đúng biên \[08:00, 10:00) trên times | 4 | 4 |
