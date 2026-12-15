# Câu trả lời của chị Linh về khách mời

Chỉ mở sau khi đã liệt kê xong các quy tắc agent tự đặt.

1. Khách mời là tên người, không bắt buộc có.
2. Tổng số người (người đặt cộng khách) không được vượt sức chứa của phòng.
3. Hai khách trùng tên trong một lịch thì chỉ ghi một lần.
4. Đổi giờ thì giữ nguyên danh sách khách.
5. Thẻ lịch hiện tên khách, quá ba người thì ghi "và N người nữa".

Tương thích ngược với dữ liệu cũ: Khi thêm cột guests trong bookings, kiểm tra PRAGMA table_info(bookings) trước khi ALTER TABLE và cho phép guests là NULL/rỗng để không làm hỏng các lịch họp đã có sẵn.
Chuẩn hóa dữ liệu ở ranh giới API: Dù client gửi guests dạng chuỗi cách nhau bởi dấu phẩy hay mảng, backend đều chuẩn hóa qua parseGuests thành mảng chuỗi sạch (cắt khoảng trắng, bỏ phần tử rỗng) trước khi lưu JSON và khi trả về.
Bảo toàn thông tin khi đổi lịch: Khi reschedule (hủy dòng cũ, tạo dòng mới theo quy ước dự án), luôn sao chép lại guests từ dòng cũ sang dòng mới để không bị mất danh sách khách mời.
Ẩn phần hiển thị khi không có dữ liệu: Trên thẻ lịch họp ở MyBookings, chỉ render dòng Khách mời: ... khi booking.guests?.length > 0 để giữ giao diện thẻ gọn gàng với các lịch không có khách mời.