---
title: "Thiết kế kiến trúc"
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

## Luồng xử lý câu hỏi

<img src="../../../5-workshop/5.1-workshop-overview/legalai-vi.svg" alt="Trình duyệt gửi mã phiên qua API Gateway tới Lambda. Lambda xác thực với Supabase và gọi Bedrock cùng Qdrant.">

Trình duyệt tải trang Next.js tĩnh từ AWS Amplify. Khi người dùng nhập email, Supabase Auth gửi mã dùng một lần (OTP) qua Resend. Sau khi người dùng xác nhận mã, trình duyệt nhận một mã phiên có thời hạn.

Khi người dùng gửi câu hỏi, trình duyệt chuyển câu hỏi và mã phiên đến Lambda qua API Gateway. FastAPI chạy trên Lambda, xác thực phiên với Supabase rồi mới gọi Bedrock và Qdrant.

## Tách việc chuẩn bị tài liệu khỏi việc trả lời

| Thời điểm | Việc bạn sẽ lập trình | Kết quả |
|---|---|---|
| Khi cập nhật sổ tay | Tách theo tiêu đề, dùng Titan chuyển từng đoạn thành một dãy số gọi là vector, lưu vào Qdrant | Một bản ghi cho mỗi quy định |
| Khi có câu hỏi | Dùng cùng mô hình Titan để biểu diễn câu hỏi, tìm hai đoạn có nghĩa gần nhất | Hai đoạn ứng viên |
| Khi viết câu trả lời | Đưa hai đoạn và câu hỏi cho Nova Lite. Kiểm tra mã đoạn Nova chọn trước khi trả văn bản gốc | Câu trả lời kèm nguồn hoặc thông báo thiếu căn cứ |

Đây là kỹ thuật **RAG** (Retrieval-Augmented Generation). Bạn có thể cập nhật sổ tay bằng cách lập lại chỉ mục mà không cần huấn luyện lại mô hình.

## Quy ước giữa giao diện và API

`GET /health` giúp kiểm tra kết nối. `POST /api/chat` nhận một trường `question` và yêu cầu mã phiên trong tiêu đề `Authorization`. Khi thiếu căn cứ, API trả `answer: null` và `sources: []`. Khi dịch vụ gặp sự cố, API trả mã lỗi HTTP để giao diện hiển thị lỗi.

**Tiếp theo** · [5.2 · Tạo dự án từ thư mục trống]({{< relref "/5-Workshop/5.2-Prerequisites" >}})
