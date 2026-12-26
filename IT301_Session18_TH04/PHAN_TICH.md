# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Input / Output

| Chức năng | Dữ liệu nhập | Kết quả hợp lệ | Gặp bẫy |
|---|---|---|---|
| 1. Xem các bưu cục | Không nhập | In từng bưu cục kèm số bưu phẩm | Không có |
| 2. Nhận bưu phẩm | Số bưu cục, mã, giờ nhận | Thêm vào cuối bưu cục | Sai bưu cục báo trước, sai mã, trùng mã, sai giờ hoặc giờ lùi báo Lỗi |
| 3. Xem bảng kê chung | Không nhập | In toàn bộ bảng kê và tổng số phép so sánh | Rỗng báo 0 bưu phẩm, 0 phép so sánh; dữ liệu bưu cục giữ nguyên |
| 4. Xem trong khung giờ | Giờ bắt đầu, giờ kết thúc | In các bưu phẩm trong khung giờ (gồm cả hai đầu) | Giờ sai, giờ ngược hoặc không có bưu phẩm thì báo thông báo tương ứng |
| Menu | Chọn số từ 1 đến 5 | Chạy mục chọn, chọn 5 thì thoát | Ngoài 1 đến 5 báo Lựa chọn không hợp lệ |

## 2. Luồng chương trình
1. Khởi tạo danh sách mẫu gồm 3 bưu cục đã xếp theo giờ.
2. Lặp lại việc in menu chính và nhận lựa chọn từ 1 đến 5.
3. Chọn 1: in tên từng bưu cục và số lượng bưu phẩm.
4. Chọn 2: nhập số bưu cục, mã, giờ; kiểm tra lần lượt đúng thứ tự rồi thêm vào cuối bưu cục.
5. Chọn 3: gọi merge_all để trộn lần lượt các bưu cục và in bảng kê kèm tổng số phép so sánh.
6. Chọn 4: nhập khung giờ hợp lệ rồi lọc các bưu phẩm từ bảng kê chung để in ra.
7. Chọn 5: in lời tạm biệt và thoát, nhập sai báo lỗi rồi lặp lại.

## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay
Các bước giải thuật merge_all:
- B1: Khởi tạo list result = [] và biến total_count = 0.
- B2: Duyệt từng bưu cục trong offices theo thứ tự.
- B3: Gọi merge_two(result, danh sách của bưu cục) để tạo list mới và đếm số phép so sánh.
- B4: Gán lại result bằng list mới và cộng dồn số phép so sánh vào total_count.
- B5: Hết các bưu cục thì trả về (result, total_count).

Lưu đồ đơn giản:
    Bắt đầu -> result = [], total = 0 -> Còn bưu cục? -> Có: trộn vào result và cộng số so sánh -> Lặp lại
                                                      -> Không: trả về (result, total) -> Kết thúc

Chạy tay trên dữ liệu mẫu (Cầu Giấy 3, Hà Đông 2, Long Biên 3):
- Sau Cầu Giấy: [07:10 VP1001, 08:40 VP1004, 10:05 VP1007], tổng so sánh: 0
- Sau Hà Đông: [07:10 VP1001, 07:10 VP1002, 08:40 VP1004, 09:00 VP1005, 10:05 VP1007], tổng so sánh: 4 (0 + 4)
- Sau Long Biên: [06:55 VP1003, 07:10 VP1001, 07:10 VP1002, 08:40 VP1004, 08:40 VP1006, 09:00 VP1005, 10:05 VP1007, 11:30 VP1008], tổng so sánh: 11 (4 + 7)

## 4. Quy định cùng giờ
- Khi trộn từng bưu cục theo thứ tự trong danh sách, các bưu cục đứng trước luôn nằm ở phía left, bưu cục mới thêm nằm ở phía right.
- Trong merge_two dùng điều kiện left[i][0] <= right[j][0]: khi hai bưu phẩm cùng giờ (dấu =), phần tử của left (bưu cục đứng trước) luôn được chọn đưa vào trước, bảo đảm đúng quy định.

## 5. Chi phí khi có k bưu cục
- Nếu có k bưu cục, mỗi bưu cục có m bưu phẩm và trộn lần lượt từ trái sang phải: lần 2 chép 2m, lần 3 chép 3m, ..., lần k chép km, tổng số phần tử chép cỡ k^2 * m / 2.
- Cách trộn khác tốn ít hơn: chia đôi danh sách k bưu cục rồi trộn theo cặp từng tầng giống cây Merge sort (k bưu cục ghép từng đôi một), khi đó chỉ tốn khoảng k * m * log k bước chép thay vì k^2 * m / 2.
