# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | 3. Mở file câu trả lời, điền cột cuối, đánh dấu chỗ lệch trong folder ex01 đã có cả quy tắc của AI và chị Linh dự án nằm ở bản no1 của starter-booking-app<br>4. Viết hai tình huống mà cả agent lẫn file câu trả lời đều chưa nói tới. Bỏ bản nháp. | Bảng 10 tình huống, 3 điểm lệch và 2 câu hỏi mới. | Đối chiếu từng dòng với 5 câu trả lời. Kiểm tra kết quả thử API và cách thẻ lịch hiển thị tên trong mã nguồn. |
| 2 | Xóa thư mục no1 sau khi đối chiếu | Đã xóa bản nháp sau khi ghi kết quả. | Kiểm tra thư mục dự án còn bản gốc và bài làm trong ex01. |
| 3 | Nộp link GitHub gồm: sản phẩm, `ai-log.md` (theo mẫu), ảnh trong `evidence/`. | Bài nộp gồm bảng đối chiếu, tài liệu đầu vào, nhật ký và ảnh minh chứng. | Kiểm tra các tệp trên nhánh main và mở ảnh trong thư mục evidence. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Tính sức chứa | Tính cả người đặt. | Phòng 6 chỗ chỉ còn 5 chỗ cho khách. |
| Hai khách trùng tên | Ghi tên một lần trong cùng lịch. | Chị Linh đã xác nhận quy tắc này ở mục 3. |
| Thẻ lịch có hơn 3 khách | Hiện 3 tên đầu và số khách còn lại. | Với 4 khách, phần cuối phải ghi “và 1 người nữa”. |
| Người đặt trùng tên khách hoặc khách có hai cuộc họp cùng giờ | Giữ dưới dạng câu hỏi. | Cần chị Linh xác nhận cách phân biệt người cùng tên và việc cảnh báo trùng giờ. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì: Bản no1 cho đặt Phòng Sen 6 chỗ với 6 khách và 1 người đặt.
- Phát hiện bằng cách nào: Gửi yêu cầu đặt lịch ở khung giờ trống với 6 tên khác nhau. API trả HTTP 201 và khi đọc lại lịch vẫn có đủ 6 khách.
- Đã xử lý và kiểm lại ra sao: Đánh dấu **Lệch** ở dòng 3. Kiểm lại theo mục 2 của chị Linh, tổng số người là 1 + 6 = 7, vượt sức chứa 1 người. Bài này dừng ở bước đối chiếu, chưa sửa ứng dụng.
