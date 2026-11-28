1:
7//3 = 2 dư 1
công thức
(số đơn hàng + số mỗi trang có bao nhiêu đơn hàng - 1) // số đơn hàng mỗi trang có bao nhiêu
( 6 + 3 - 1) // 3 = 2
( 7 + 3 - 1) // 3 = 3
( 0 + 3 - 1) // 3 = 0
2:
với trang 1 thì start hiện 3 trong khi đơn mới nhất trong newest_first ở chỉ số 0
công thức: (page - 1 ) * size
3:
Trang 0 có start = 0 nên lấy ba đơn đầu tiên. Cần trả về [] nếu page <= 0 or page > total_pages(n, size).
4:
tạo thêm 50000 phần tử
bộ nhớ phụ là O(n)
5:
Chỉ số đơn mới nhất của trang trong orders là start = n - 1 - (page - 1) * size. Dùng for lấy từng phần tử từ start giảm dần, dừng khi đủ size hoặc chỉ số âm.
Trang 2: start = 7 - 1 - (2 - 1) * 3 = 3.
| i | start - i | Đơn hàng |
| 0 | 3 | DH8004 |
| 1 | 2 | DH8003 |
| 2 | 1 | DH8002 |
6:

Thời gian Trước : O(n)
Thời gian sau : O(size)

Bộ nhớ phụ (gồm list kết quả) trước: O(n)
Bộ nhớ phụ (gồm list kết quả) sau: O(size)