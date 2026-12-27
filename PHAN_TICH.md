# PHÂN TÍCH LỖI find_route

list dùng để chạy tay: `routes = ["BT-02", "Q1-01", "Q1-07", "Q3-02", "TD-05", "TD-11"]` (vị trí 0 đến 5).

## 1. Chạy tay find_route(routes, "TD-11") với mã hiện tại (5 vòng)

| Vòng | lo | hi | mid | routes[mid] | Quyết định | Độ dài đoạn (trước -> sau) |
|---|---|---|---|---|---|---|
| 1 | 0 | 5 | 2 | Q1-07 | Q1-07 < TD-11 nên lo = mid = 2 | 6 -> 4 |
| 2 | 2 | 5 | 3 | Q3-02 | Q3-02 < TD-11 nên lo = mid = 3 | 4 -> 3 |
| 3 | 3 | 5 | 4 | TD-05 | TD-05 < TD-11 nên lo = mid = 4 | 3 -> 2 |
| 4 | 4 | 5 | 4 | TD-05 | TD-05 < TD-11 nên lo = mid = 4 | 2 -> 2 |
| 5 | 4 | 5 | 4 | TD-05 | TD-05 < TD-11 nên lo = mid = 4 | 2 -> 2 |

Từ vòng 4 trở đi lo, hi, mid đứng yên nên vòng lặp không bao giờ dừng.

## 2. Câu hỏi soát lỗi nào trả lời "không"?

Câu hỏi 3: "đoạn có ngắn đi ít nhất một phần tử sau mỗi vòng không?" trả lời **không**, bắt đầu từ **vòng 4** (đoạn 2 phần tử, mid == lo).

Dòng gây ra: `lo = mid` trong nhánh `elif routes[mid] < route`. routes[mid] đã xét và nhỏ hơn route nên phải bỏ luôn mid: `lo = mid + 1`.

## 3. Chỉ sửa dòng ở câu 2, chạy tay find_route(routes, "AA-00")

Mã lúc này: `lo = mid + 1` (đã sửa), `hi = mid` (chưa sửa).

| Vòng | lo | hi | mid | routes[mid] | Quyết định | Độ dài đoạn (trước -> sau) |
|---|---|---|---|---|---|---|
| 1 | 0 | 5 | 2 | Q1-07 | Q1-07 > AA-00 nên hi = mid = 2 | 6 -> 3 |
| 2 | 0 | 2 | 1 | Q1-01 | Q1-01 > AA-00 nên hi = mid = 1 | 3 -> 2 |
| 3 | 0 | 1 | 0 | BT-02 | BT-02 > AA-00 nên hi = mid = 0 | 2 -> 1 |
| 4 | 0 | 0 | 0 | BT-02 | BT-02 > AA-00 nên hi = mid = 0 | 1 -> 1 |

Hàm **không dừng**: từ vòng 4 đoạn chỉ còn một phần tử (mid == lo == hi) và không ngắn đi nữa.

Dòng lỗi thứ hai: `hi = mid` trong nhánh `else`, phải sửa thành `hi = mid - 1`.

## 4. Vì sao tra Q1-07, BT-02, Q1-01 không bị treo dù mã có cả hai lỗi?

Hai lỗi chỉ làm đoạn không ngắn đi khi đoạn còn một hoặc hai phần tử mà mid chưa phải mã cần tìm. Ba mã này luôn được tìm thấy (return mid) trước khi đoạn thu hẹp tới mức đó:

- Q1-07: vòng 1 có mid = 2, routes[2] == Q1-07 nên trả 2 ngay.
- BT-02: vòng 1 mid = 2, hi = 2; vòng 2 mid = 1, hi = 1; vòng 3 mid = 0, tìm thấy nên trả 0.
- Q1-01: vòng 1 mid = 2, hi = 2; vòng 2 mid = 1, tìm thấy nên trả 1.

Còn TD-11 (đi sang phải) và AA-00 (không có, đi sang trái) phải thu hẹp đến đoạn một hoặc hai phần tử nên mới lộ lỗi. Vì vậy đợt kiểm thử chỉ dùng Q1-07 báo đạt là chưa đủ.

## 5. Chứng minh hàm luôn dừng sau khi sửa

Mã sau khi sửa: nhánh `<` đặt `lo = mid + 1`, nhánh còn lại đặt `hi = mid - 1`. Gọi độ dài đoạn là `hi - lo + 1`.

- Nhánh `lo = mid + 1`: vì mid >= lo nên lo mới >= lo cũ + 1, hi giữ nguyên, độ dài mới <= độ dài cũ - 1.
- Nhánh `hi = mid - 1`: vì mid <= hi nên hi mới <= hi cũ - 1, lo giữ nguyên, độ dài mới <= độ dài cũ - 1.

Mỗi vòng chưa tìm thấy, độ dài là số nguyên giảm ít nhất 1. Số nguyên không thể giảm mãi mà vẫn còn lo <= hi (độ dài >= 1), nên sau hữu hạn vòng sẽ có lo > hi và hàm trả None. Nếu gặp routes[mid] == route thì trả luôn. Vậy hàm luôn dừng.

## 6. List 500 tuyến, sau khi sửa cần nhiều nhất bao nhiêu vòng?

Mỗi vòng chưa tìm thấy, đoạn còn tối đa nửa độ dài cũ (làm tròn xuống). Với độ dài ban đầu 500, độ dài đoạn qua các vòng lớn nhất là: 500, 250, 125, 62, 31, 15, 7, 3, 1, rồi 0.

Có 9 vòng xét đoạn không rỗng, vòng thứ 10 chỉ là kiểm tra lo > hi để thoát. Công thức: `floor(log2(500)) + 1 = 8 + 1 = 9`. Nhiều nhất **9 vòng** so sánh (vì 2^8 = 256 < 500 < 512 = 2^9).

## 7. Độ phức tạp

- Thời gian: O(log n) trong trường hợp xấu nhất (mỗi vòng giảm một nửa đoạn); tốt nhất O(1) khi mã nằm đúng giữa.
- Bộ nhớ phụ: O(1), chỉ dùng ba biến lo, hi, mid, không tạo list mới.

## 8. Sáu bộ dữ liệu thử

Kết quả thật là kết quả chạy `find_route` đã sửa.

| STT | Bộ dữ liệu | Mã tìm | Mong đợi | Kết quả thật |
|---|---|---|---|---|
| 1 | list rỗng `[]` | Q1-01 | None | None |
| 2 | một tuyến `["Q1-05"]` | Q1-01 (nhỏ hơn) | None | None |
| 3 | một tuyến `["Q1-05"]` | Q1-09 (lớn hơn) | None | None |
| 4 | hai tuyến `["BT-02", "Q1-01"]` | BT-02 | 0 | 0 |
| 5 | hai tuyến `["BT-02", "Q1-01"]` | Q1-01 | 1 | 1 |
| 6 | list 6 tuyến, tuyến đầu | BT-02 | 0 | 0 |
| 7 | list 6 tuyến, tuyến cuối | TD-11 | 5 | 5 |
| 8 | list 6 tuyến, mã không có | Q2-04 | None | None |

Chạy `python gom_tuyen.py` sau khi sửa:

```
Tuyến Q1-07 -> 2
Tuyến BT-02 -> 0
Tuyến Q1-01 -> 1
Tuyến TD-11 -> 5
Tuyến Q2-04 -> None
Tuyến AA-00 -> None
```
