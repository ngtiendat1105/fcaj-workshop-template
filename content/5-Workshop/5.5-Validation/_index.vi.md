---
title: "Kiểm thử và sửa lỗi"
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
aliases: ["/5-workshop/5.5-policy/"]
---

## Kiểm tra từ tài liệu đến màn hình

Ghi lại câu hỏi, câu trả lời, đoạn được chọn và thời gian chờ. Dùng cùng một câu hỏi với `api/rag.py` rồi với trang web. Nếu hai kết quả khác nhau, đối chiếu tên collection, vùng AWS và mã mô hình ở hai môi trường.

| Ca thử | Tiêu chí đạt |
|---|---|
| Gửi yêu cầu không có mã phiên | API trả 401 trước khi gọi Titan |
| Tôi gửi đề nghị đổi ca trước 26 giờ thì lịch đã đổi chưa? | Trích mục 1, nêu rằng yêu cầu gửi đúng hạn và lịch chỉ đổi khi trưởng ca xác nhận |
| Where do I submit leave requests? | Trích mục 2, nêu phòng Nhân sự và cổng nội bộ |
| Tôi mất thẻ, báo ai? | Trích mục 3, nêu bộ phận An ninh |
| Mỗi tháng được đổi ca mấy lần? | Thông báo thiếu căn cứ vì sổ tay không quy định số lần |

**Thử cập nhật quy định.** Trong bản sao sổ tay giả định, đổi thời hạn từ 24 giờ thành 48 giờ ở cả hai ngôn ngữ. Tạo collection mới, chạy lại `api/index.py` rồi cập nhật cấu hình của ứng dụng và quyền đọc nếu cần. Khởi động lại máy chủ cục bộ hoặc chờ Lambda cập nhật. Với cùng câu hỏi 26 giờ, lần này câu trả lời phải nêu chưa đủ thời gian. Mở nguồn để chắc chắn bạn đang đọc bản 48 giờ.

## Xác định bước gặp lỗi

| Dấu hiệu | Cách kiểm tra |
|---|---|
| Không nhận OTP hoặc nhận đường dẫn | Kiểm tra người dùng đã tạo, mẫu thư chứa biến mã, miền gửi và nhật ký Resend |
| 401 sau đăng nhập | Kiểm tra hai phía dùng cùng dự án Supabase, đăng nhập lại và kiểm tra tiêu đề Bearer |
| Gọi bằng PowerShell được nhưng trình duyệt lỗi | Kiểm tra nguồn CORS, URL khi build và yêu cầu OPTIONS trong Network |
| 502 hoặc quá thời gian | Xem loại lỗi trong CloudWatch. Chạy lại từng bước tìm kiếm và gọi Nova trên máy để phân biệt lỗi Qdrant với quyền Bedrock |
| Câu trả lời sai dù có nguồn | So sánh hai đoạn từ `search` với câu hỏi. Nếu đoạn đúng đã có mặt, kiểm tra chỉ dẫn cho Nova và khả năng từ chối trả lời |

Đánh dấu ca thử chưa đạt nếu câu trả lời thêm điều kiện ngoài đoạn trích, kể cả khi tiêu đề nguồn đúng. Giữ mã phiên và khóa dịch vụ trong môi trường chạy.

**Tiếp theo** · [5.6 · Dọn dẹp tài nguyên]({{< relref "/5-Workshop/5.6-Cleanup" >}})
