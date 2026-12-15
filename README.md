# Bài 01 – Đối chiếu quy tắc khách mời

Đối chiếu bản `starter-booking-app-no1` với [5 câu trả lời của chị Linh](docs/linh-answers.md). Bốn ghi chú kỹ thuật bên dưới là quy tắc của agent. Các dòng **3, 4 và 6** lệch yêu cầu.

| STT | Tình huống | Agent tự quyết | Phát hiện bằng cách nào | Chị Linh muốn |
| --- | --- | --- | --- | --- |
| 1 | Không nhập khách mời | Cho phép bỏ trống. | Đặt phòng với ô khách mời để trống. API tạo lịch và trả về danh sách rỗng khi đọc lại. | **Khớp** – Không bắt buộc có khách mời. |
| 2 | Nhập nhiều tên, có khoảng trắng và mục trống | Tách theo dấu phẩy, bỏ khoảng trắng ở hai đầu mỗi tên và bỏ mục trống. | Nhập `An, , Bình,` rồi đọc lại lịch, chỉ còn An và Bình. | **Chưa quy định** – Chị Linh yêu cầu nhập tên người, chưa nêu cách phân tách tên hay xử lý mục trống. |
| 3 | Người đặt mời 6 khách vào phòng 6 chỗ | Vẫn tạo lịch cho 7 người. | Đặt Phòng Sen với 6 khách khác tên vào giờ trống. API trả về HTTP 201. | **Lệch** – Phải tính cả người đặt. Phòng Sen chỉ nhận tối đa 5 khách cùng người đặt. |
| 4 | Hai khách trùng tên trong một lịch | Giữ cả hai lần xuất hiện. | Nhập `An, Bình, An` rồi đọc lại lịch, thấy đủ 3 mục. | **Lệch** – Chỉ ghi mỗi tên một lần. Kết quả phải là `An, Bình`. |
| 5 | Đổi giờ họp | Sao chép danh sách khách sang lịch mới. | Đổi lịch từ 09:00–10:00 sang 11:00–12:00. API trả về đúng 4 tên ban đầu, cùng thứ tự. | **Khớp** – Giữ nguyên danh sách khách. |
| 6 | Thẻ lịch có 4 khách | Hiển thị toàn bộ tên. | Kiểm tra `MyBookings.jsx` dòng 145–146. Thẻ dùng `guests.join(', ')` cho cả danh sách nên hiện `An, Bình, Chi, Dũng`. | **Lệch** – Hiện 3 tên đầu và số khách còn lại, ví dụ “An, Bình, Chi và 1 người nữa”. |
| 7 | Nhập số thay cho tên | Chấp nhận cả chuỗi chỉ gồm chữ số. | Nhập `123` rồi đọc lại lịch, API trả về một khách tên `123`. | **Cần làm rõ** – Khách mời là tên người. Chị Linh chưa nêu cách kiểm tra tên hoặc xử lý dữ liệu sai. |
| 8 | Mở lịch cũ chưa có thông tin khách mời | Giữ lịch cũ và coi dữ liệu khách bị thiếu là danh sách rỗng. | Kiểm tra `db.js` và `index.js`. Nếu thiếu cột `guests`, ứng dụng thêm cột cho phép giá trị `NULL`. Hàm `parseGuests` trả về mảng rỗng với giá trị này. | **Chưa quy định** – Khách mời không bắt buộc, nhưng chị Linh chưa nói riêng về dữ liệu cũ. |
| 9 | API nhận danh sách dưới dạng mảng | Chấp nhận cả mảng và chuỗi phân cách bằng dấu phẩy. Lưu danh sách có khách dưới dạng JSON. | Đọc nhánh `Array.isArray` trong `parseGuests` và lệnh `INSERT` khi tạo lịch ở `index.js`. | **Chưa quy định** – Chị Linh chưa yêu cầu định dạng dữ liệu API. |
| 10 | Xem thẻ lịch không có khách | Ẩn dòng “Khách mời”. | Kiểm tra điều kiện `booking.guests?.length > 0` trong `MyBookings.jsx`. | **Chưa quy định** – Chị Linh chưa nói có cần hiện dòng này khi danh sách trống hay không. |

## Hai tình huống chưa bên nào đề cập

1. **Người đặt có tên trong danh sách khách.** Nam đặt phòng và nhập “Nam, An”. Nếu Nam tự thêm mình thì có tính hai chỗ không? Nếu khách cũng tên Nam thì phân biệt hai người bằng cách nào?
2. **Một khách được mời dự hai cuộc họp trùng giờ.** An đã được mời họp ở Phòng Sen từ 09:00 đến 10:00, sau đó được mời họp ở Phòng Trúc từ 09:30 đến 10:30. Hệ thống có cần cảnh báo người đặt lịch thứ hai không?

## Nhật ký và minh chứng

[Nhật ký giao việc](ai-log.md) · [Ảnh bảng đối chiếu](evidence/01-doi-chieu.png) · [Ảnh quy tắc và hai câu hỏi](evidence/02-quy-tac.png)

Hai ảnh chụp tài liệu sau khi đối chiếu. Kết quả thử API trên dữ liệu tạm và kiểm tra mã nguồn bản no1 được ghi ở cột “Phát hiện bằng cách nào”.
