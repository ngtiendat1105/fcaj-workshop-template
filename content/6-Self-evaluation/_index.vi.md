---
title: "Tự đánh giá"
date: 2026-12-05
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Từ 26/08 đến 05/12/2026, em phụ trách frontend của LegalAI trong chương trình First Cloud AI Journey. Phần em làm tập trung vào giao diện chat, bảng nguồn trích dẫn, luồng nhập OTP và phản hồi theo từng tin nhắn. [Nhật ký công việc]({{< relref "/1-Worklog/" >}})

| STT | Tiêu chí | Mô tả | Tốt | Khá | Trung bình |
| --- | --- | --- | --- | --- | --- |
| 1 | **Kiến thức và kỹ năng chuyên môn** | Em dùng Next.js, React và TypeScript để xây giao diện chat và bảng nguồn. Người dùng có thể đọc đoạn trích, sao chép trích dẫn hoặc mở tài liệu. [PR bảng nguồn](https://github.com/ngtiendat1105/Rag/pull/8) | ✅ | ☐ | ☐ |
| 2 | **Khả năng học hỏi** | Em tìm hiểu cách đóng gói Next.js SSR trên Amplify, sửa cấu hình đầu ra và kiểm tra thư mục `.next` sau khi build trên máy. [PR cấu hình build](https://github.com/ngtiendat1105/Rag/pull/6) | ✅ | ☐ | ☐ |
| 3 | **Chủ động** | Em kiểm tra thao tác gõ tiếng Việt và chỉnh cách xử lý phím Enter để người dùng có thể hoàn tất việc nhập dấu trước khi gửi câu hỏi. [PR giao diện chat](https://github.com/ngtiendat1105/Rag/pull/5) | ✅ | ☐ | ☐ |
| 4 | **Tinh thần trách nhiệm** | Em kiểm tra lại Like, Dislike và thao tác thử lại sau lỗi trước khi bàn giao bản sửa phản hồi. [PR sửa phản hồi](https://github.com/ngtiendat1105/Rag/pull/13) | ✅ | ☐ | ☐ |
| 5 | **Kỷ luật** | Em ghi công việc theo tuần và dùng pull request để theo dõi thay đổi. Em cần ghi kết quả chạy trên máy và trên Preview ngay sau mỗi lần kiểm tra. [Nhật ký tuần 12]({{< relref "/1-Worklog/1.12-Week12/" >}}) | ☐ | ✅ | ☐ |
| 6 | **Tính cầu tiến** | Em rà lại thao tác dùng bàn phím và bố cục trên màn hình nhỏ sau khi dựng xong bảng nguồn. [Nhật ký tuần 11]({{< relref "/1-Worklog/1.11-Week11/" >}}) | ✅ | ☐ | ☐ |
| 7 | **Giao tiếp** | Em tổng hợp cách chạy frontend và kịch bản demo. Khi báo lỗi, em cần ghi rõ dữ liệu đầu vào, kết quả mong đợi và kết quả thực tế. [Nhật ký tuần 12]({{< relref "/1-Worklog/1.12-Week12/" >}}) | ☐ | ✅ | ☐ |
| 8 | **Hợp tác nhóm** | Em đối chiếu cách giao diện dùng dữ liệu API cho câu trả lời, trích dẫn và bản xem trước. Em cần thống nhất sớm với nhóm cách hiển thị khi thiếu nguồn hoặc hết phiên. [Nhật ký tuần 7]({{< relref "/1-Worklog/1.7-Week7/" >}}) | ☐ | ✅ | ☐ |
| 9 | **Ứng xử chuyên nghiệp** | Khi bàn giao, em ghi rõ ca nào đã thử trên máy với API mô phỏng và lỗi nào còn gặp trên Amplify Preview. [Nhật ký tuần 12]({{< relref "/1-Worklog/1.12-Week12/" >}}) | ✅ | ☐ | ☐ |
| 10 | **Tư duy giải quyết vấn đề** | Em xác định và sửa lỗi trạng thái phản hồi ở từng tin nhắn. Bản sửa đã được gộp vào `main`. [PR sửa phản hồi](https://github.com/ngtiendat1105/Rag/pull/13) | ✅ | ☐ | ☐ |
| 11 | **Đóng góp vào dự án và Workshop** | Em phụ trách phần giao diện của các luồng nhập OTP, đặt câu hỏi và mở nguồn. Đây cũng là các tình huống được dùng để đối chiếu với bài thực hành của nhóm. [Workshop của nhóm]({{< relref "/5-Workshop/" >}}) | ☐ | ✅ | ☐ |
| 12 | **Tổng thể** | Em đã hoàn thành các thay đổi chính của giao diện chat và bảng nguồn. Em cần thêm thời gian kiểm thử với backend thật trên môi trường triển khai. | ✅ | ☐ | ☐ |

### Cần cải thiện

- **Kiểm thử trên môi trường triển khai.** Em đã kiểm tra giao diện với API mô phỏng ở các độ rộng từ 320 đến 1440 px. Bước tiếp theo là kiểm tra lại luồng đăng nhập, hỏi đáp và mở nguồn trên môi trường thử nghiệm có backend thật. [PR kiểm thử giao diện](https://github.com/ngtiendat1105/Rag/pull/9)
- **Theo dõi lỗi build.** Với PR sửa phản hồi, em đã kiểm tra luồng trên máy, còn Amplify Preview báo lỗi build. Lần sau, em sẽ lưu thông báo lỗi kèm commit và ghi rõ bước nào đã chạy thành công để nhóm dễ tiếp tục kiểm tra. [Nhật ký tuần 12]({{< relref "/1-Worklog/1.12-Week12/" >}})
