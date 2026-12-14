# Phân tích và thiết kế: Xem tiếp FPT Play

## 1. Input / Output

Tên chương trình được bỏ khoảng trắng ở hai đầu; tên hợp lệ dài 1–40 ký tự. Danh sách mẫu có 4 chương trình và giới hạn tối đa 5.


| Chức năng               | Input         | Kết quả / thông báo                                                                                                                                                                                      |
| ------------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Xem danh sách            | Không có    | In danh sách từ head đến tail, rồi Có<n> chương trình. Rỗng: None và Có 0 chương trình.                                                                                                       |
| Mở chương trình       | Tên (chuỗi) | Đưa tên lên đầu, in “Đang xem: <tên>.”; nếu vượt 5, bỏ tail và in “Đã bỏ chương trình cũ nhất: <tên>.”. Tên sai: “Lỗi: Tên chương trình phải có từ 1 đến 40 ký tự”. |
| Xem tiếp                 | Không có    | In “Tiếp tục xem: <tên>”. Rỗng: “Danh sách Xem tiếp đang trống.”                                                                                                                                 |
| Đánh dấu đã xem xong | Tên (chuỗi) | Xóa tên, in “Đã xem xong <tên>.”. Tên không có: “Lỗi: Không có <tên> trong danh sách xem tiếp”. Tên sai dùng thông báo tên không hợp lệ ở trên.                                  |
| Thoát                    | Lựa chọn 5  | In Hẹn gặp lại trên FPT Play! rồi kết thúc.                                                                                                                                                           |
| Lựa chọn menu           | Chuỗi 1–5   | Giá trị khác: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.; tiếp tục menu.                                                                                                            |

## 2. Luồng chương trình

1. Khởi tạo danh sách mẫu.
2. Bắt đầu vòng lặp menu:
   - In menu và đọc lựa chọn.
   - Nếu lựa chọn là 1, in danh sách và số chương trình.
   - Nếu lựa chọn là 2:
     - Đọc và kiểm tra tên chương trình.
     - Đưa chương trình lên đầu; nếu vượt quá 5 chương trình, bỏ chương trình ở cuối.
     - In thông báo kết quả.
   - Nếu lựa chọn là 3, in chương trình ở đầu danh sách; nếu danh sách rỗng, báo danh sách trống.
   - Nếu lựa chọn là 4:
     - Đọc và kiểm tra tên chương trình.
     - Xóa chương trình nếu có, rồi in thông báo kết quả.
   - Nếu lựa chọn không hợp lệ, in thông báo lỗi.
   - Với dữ liệu sai, in thông báo lỗi và tiếp tục vòng lặp.
3. Nếu lựa chọn là 5, in lời chào và kết thúc chương trình.

## 3. Sơ đồ head, tail

### Mở lại chương trình ở cuối (C)

- Trước: head -> A -> B -> C -> None; tail -> C.
- Xóa C: head -> A -> B -> None; tail -> B.
- Thêm C vào đầu: head -> C -> A -> B -> None; tail -> B.

### Mở chương trình thứ sáu (F)

- Trước: head -> A -> B -> C -> D -> E -> None; tail -> E.
- Thêm F: head -> F -> A -> B -> C -> D -> E -> None; tail -> E.
- Bỏ chương trình cũ nhất E: head -> F -> A -> B -> C -> D -> None; tail -> D. Danh sách còn 5 node.

## 4. Trường hợp biên


| Phương thức | Trường hợp                         | Kết quả                                                                                |
| -------------- | ------------------------------------- | ---------------------------------------------------------------------------------------- |
| add_first      | Rỗng                                 | Node mới là cả head và tail.                                                         |
| add_first      | Có node                              | Node mới thành head; tail không đổi.                                                |
| remove         | Rỗng / không tìm thấy             | Trả False; danh sách không đổi.                                                     |
| remove         | Xóa node duy nhất                   | Trả True; head và tail thành None.                                                    |
| remove         | Xóa head                             | head chuyển sang node kế tiếp; tail không đổi.                                     |
| remove         | Xóa node giữa                       | Node trước nối đến node sau; head, tail không đổi.                               |
| remove         | Xóa tail                             | Node trước thành tail, tail.next là None.                                            |
| watch          | Mở lại tên ở head                 | Không tạo bản trùng; danh sách không đổi.                                        |
| watch          | Mở lại tên ở tail                 | Xóa node cuối, cập nhật tail, rồi đưa tên lên đầu.                            |
| watch          | Đã đủ 5, mở tên mới            | Thêm vào đầu, bỏ tail cũ; tổng vẫn là 5.                                        |
| watch / finish | Tên rỗng hoặc dài hơn 40         | Báo “Tên chương trình phải có từ 1 đến 40 ký tự”; danh sách không đổi. |
| finish         | Tên hợp lệ nhưng không tồn tại | Báo “Không có <tên> trong danh sách xem tiếp”; danh sách không đổi.          |

## 5. Big-O

Gọi n là số node:

- add_first, add_last: O(1); add_last dùng con trỏ tail.
- count, find, remove: O(n) do cần duyệt danh sách.
- watch, finish: O(n) do tìm và có thể xóa node.
- Bộ nhớ phụ trợ: O(1). Với giới hạn thực tế 5 node, các thao tác duyệt bị chặn bởi hằng số.
