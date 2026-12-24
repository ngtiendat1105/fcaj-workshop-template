---
title: "Tự đánh giá"
date: 2026-12-05
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

### Khi nào em có thể nói một tính năng đã hoàn thành?

Ở [tuần cuối]({{< relref "/1-Worklog/1.12-Week12/" >}}), em sửa lỗi phản hồi trên từng câu trả lời của Legal AI. Em đã thử bấm thích, không thích và gửi lại sau khi gặp lỗi. Các thao tác đều hoạt động trên máy với API mô phỏng. Tuy vậy, Amplify Preview lại báo lỗi khi build [bản sửa này](https://github.com/ngtiendat1105/Rag/pull/13).

Qua lần đó, em nhận ra câu “em đã kiểm tra rồi” vẫn để lại nhiều thắc mắc cho người nhận bàn giao. Bây giờ, khi mô tả kết quả, em muốn người đọc biết em đã thử thao tác nào, dùng dữ liệu gì và còn bước nào cần kiểm tra trên môi trường thật.

### Những việc em làm tốt

**Để ý đến cách người dùng nhập câu hỏi.** Khi gõ tiếng Việt, người dùng có thể nhấn Enter để hoàn tất một từ trong lúc bộ gõ vẫn đang xử lý. Em đã chỉnh [ô nhập trong Chat Workspace](https://github.com/ngtiendat1105/Rag/pull/5) để câu hỏi không bị gửi đi giữa chừng. Đây là thay đổi nhỏ mà em thấy có ích mỗi khi soạn một câu hỏi dài.

**Giúp người đọc kiểm tra câu trả lời.** Với [bảng nguồn](https://github.com/ngtiendat1105/Rag/pull/8), em quan tâm đến việc người đọc có thể tìm lại đúng đoạn văn bản mà trợ lý vừa nhắc tới. Em dùng React và TypeScript để hiển thị đoạn trích, hỗ trợ sao chép và mở tài liệu. Sau đó, em kiểm tra lại các thao tác bằng bàn phím và trên màn hình nhỏ.

### Em tự đánh giá ra sao?

| Nhóm kỹ năng | Mức tự đánh giá | Căn cứ |
| --- | --- | --- |
| Lập trình và xử lý lỗi | Tốt | Em sửa được lỗi phản hồi theo từng tin nhắn và kiểm tra cả trường hợp gửi lại. |
| Chủ động học và thử nghiệm | Tốt | Em tìm hiểu cách Amplify đóng gói ứng dụng Next.js và [kiểm tra đầu ra của bản build](https://github.com/ngtiendat1105/Rag/pull/6) trên máy. |
| Phối hợp với nhóm | Khá | Em cần trao đổi sớm hơn với người phụ trách API về trường hợp có đoạn trích nhưng thiếu đường dẫn xem trước. |
| Ghi chép và bàn giao | Khá | Em đã tổng hợp kịch bản demo và các pull request, nhưng vẫn cần ghi kết quả ngay sau mỗi lần thử. |

### Việc em sẽ làm ở dự án tiếp theo

Em sẽ chọn một luồng ngắn để kiểm tra ngay khi có bản triển khai đầu tiên. Với Legal AI, em sẽ đăng nhập bằng OTP, gửi một câu hỏi rồi mở tài liệu được trích dẫn. Em sẽ nhờ một bạn trong nhóm chạy lại theo hướng dẫn của em. Nếu bạn phải hỏi thêm ở bước nào, đó là chỗ em cần bổ sung vào tài liệu.
