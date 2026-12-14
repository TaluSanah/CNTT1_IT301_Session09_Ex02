# Phân tích lỗi: kiểm tra dấu ngoặc trong mẫu tin nhắn

## 1. Hàm matches

Trong mã ban đầu, matches("{", "]") trả về True vì chỉ kiểm tra riêng dấu mở có thuộc nhóm dấu mở và dấu đóng có thuộc nhóm dấu đóng; hàm không xác minh hai dấu có cùng cặp.

Hàm đúng chỉ trả về True cho ba cặp: (), [] và {}. Có thể kiểm tra từng cặp bằng cách so sánh đồng thời dấu mở và dấu đóng.

## 2. Chạy tay mẫu thiếu dấu đóng

Xét mẫu “Đơn (dự kiến {ngay}” trong mã ban đầu:

| Dấu ngoặc đọc được | Ngăn xếp sau khi xử lý |
| --- | --- |
| ( | ( |
| { | (, { |
| } | ( |

Kết thúc chuỗi, ngăn xếp còn dấu mở “(”. Mã ban đầu không kiểm tra ngăn xếp ở cuối nên trả về True, dù mẫu chưa cân bằng. Bản sửa kiểm tra ngăn xếp rỗng khi kết thúc và trả về False trong trường hợp này.

## 3. Chạy tay mẫu có dấu đóng thừa

Với mẫu “Hoàn tiền) cho đơn {ma_don}”, khi đọc đến dấu “)” thì ngăn xếp đang rỗng. Trong mã ban đầu, lệnh stack.pop() gây IndexError vì không có dấu mở để lấy ra.

Cần kiểm tra ngăn xếp trước khi pop. Nếu ngăn xếp rỗng mà gặp dấu đóng, hàm trả về False thay vì phát sinh lỗi; chương trình nhờ đó tiếp tục kiểm tra các mẫu còn lại.

## 4. Ba kiểu sai và cách xử lý

| Kiểu sai | Cách phát hiện trong hàm đã sửa |
| --- | --- |
| Lệch cặp | Sau khi lấy dấu mở trên cùng, matches(top, ch) trả False; hàm trả False. |
| Đóng thừa | Ngăn xếp rỗng khi gặp dấu đóng; hàm trả False trước khi gọi pop. |
| Mở thừa | Hết chuỗi nhưng ngăn xếp vẫn còn dấu mở; phép kiểm tra cuối trả False. |

## 5. Số lần push, pop và độ phức tạp

Với chuỗi dài n ký tự, mỗi ký tự dấu mở gây nhiều nhất một lần push và mỗi ký tự dấu đóng gây nhiều nhất một lần pop. Do đó số lần push không quá n, số lần pop không quá n; tổng số thao tác này cũng không quá n.

- Thời gian: O(n), vì mỗi ký tự được duyệt nhiều nhất một lần.
- Bộ nhớ phụ: O(n) trong trường hợp tất cả ký tự đều là dấu mở.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
| --- | --- | --- |
| Chuỗi rỗng | Hợp lệ | True |
| ([)] | Sai ngoặc | False |
| )( | Sai ngoặc | False |
| ({[]}) | Hợp lệ | True |
| ((( | Sai ngoặc | False |

## 7. Vì sao chỉ đếm số dấu mở và đóng là chưa đủ

Mẫu “([)]” có hai dấu mở và hai dấu đóng nên số lượng bằng nhau, nhưng các dấu bị lồng sai thứ tự. Ngăn xếp phát hiện lỗi này vì dấu “)” không khớp với dấu mở “\[” đang ở trên cùng.
