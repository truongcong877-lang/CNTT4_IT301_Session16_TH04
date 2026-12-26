# Phân tích và thiết kế: soát vé Lotte Cinema

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ                            | Thông báo trong các bẫy                                  |
| --------- | ------------------- | --------------------------------------------------- | -------------------------------------------------------- |
| 1         | str                 | mã hợp lệ                                           | vé đã quết, phòng chiếu không có mã vé này               |
| 2         | str                 | thông báo đã hoàn vé và mở lại vé ghế               | vé không thuộc xuất chiếu này, vé đã quét không thể hoàn |
| 3         | str                 | 1: đã vào k/n khách, 2: vé chưa vào theo thứ tự bán | giảm khi hoàn vé, tất cả đã vào: không có                |
| 4         | không               | thoát chương trình                                  |                                                          |

## 2. Luồng chương trình

1: Gọi scan(show, mã) → hợp lệ thì thêm vào scanned, in ghế
2: Gọi refund(show, mã) → chưa quét thì xóa khỏi tickets
3: In Đã vào k/n khách hoặc danh sách từ not_arrived(show)
4: In số khách đã vào rồi thoát

## 3. Sau từng thao tác

| Thao tác    | scanned              | Số vé của suất | Kết quả                     |
| ----------- | -------------------- | -------------- | --------------------------- |
| Khởi tạo    | rỗng                 | 8              | Sẵn sàng                    |
| Quét LT1001 | {"LT1001"}           | 8              | Mời vào, ghế F07            |
| Quét lt1001 | {"LT1001"}           | 8              | Lỗi: đã quét, ghế F07       |
| Quét LT2001 | {"LT1001"}           | 8              | Lỗi: không thuộc suất chiếu |
| Quét lt1003 | {"LT1001", "LT1003"} | 8              | Mời vào, ghế G01            |

## 4. Dict, set và Big-O

tickets (dict): Lưu mã vé -> ghế để tra nhanh ghế và giữ nguyên thứ tự bán
scanned (set): Kiểm tra vé đã quét và thêm mới nhanh bằng bảng băm, không cần duyệt list
Big-O:
scan: O(1)
refund: O(1)
not_arrived: O(n)
