---
title: "Workshop"
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## Tự xây trợ lý tra cứu tài liệu trên AWS

Trong bài thực hành này, bạn xây một trợ lý hỏi đáp dựa trên ba quy định giả định trong sổ tay nhân viên. Bạn sẽ viết chương trình lập chỉ mục tài liệu, API hỏi đáp và giao diện web. Người dùng đăng nhập bằng email và có thể mở đoạn trích ngay dưới câu trả lời.

> **Câu hỏi** Tôi gửi đề nghị đổi ca trước 26 giờ thì lịch đã đổi chưa?
>
> **Câu trả lời mong đợi** Bạn đã gửi đúng hạn. Lịch chỉ thay đổi khi trưởng ca xác nhận.
>
> **Nguồn cần tìm** Sổ tay nhân viên, mục 1 về đổi ca.

## Các bước thực hành

- [5.1 · Thiết kế kiến trúc]({{< relref "/5-Workshop/5.1-Workshop-overview" >}})
- [5.2 · Tạo dự án từ thư mục trống]({{< relref "/5-Workshop/5.2-Prerequisites" >}})
- [5.3 · Xây kho tài liệu và bộ hỏi đáp]({{< relref "/5-Workshop/5.3-Knowledge-base" >}})
- [5.4 · Đưa trợ lý lên web]({{< relref "/5-Workshop/5.4-Deployment" >}})
- [5.5 · Kiểm thử và sửa lỗi]({{< relref "/5-Workshop/5.5-Validation" >}})
- [5.6 · Dọn dẹp tài nguyên]({{< relref "/5-Workshop/5.6-Cleanup" >}})

Mỗi bước ghi rõ đường dẫn của các tệp cần tạo. Bạn có thể tải mã mẫu để đối chiếu với bài làm và dùng tài khoản thử nghiệm của mình để chạy.

<a href="../../5-workshop/policy-assistant.zip" download>Tải mã mẫu hoàn chỉnh (ZIP)</a>

## Phạm vi và chi phí

Bạn có thể hoàn thành bước tách tài liệu bằng Python trên máy. Từ mục 5.3.2, bạn cần tài khoản dịch vụ và có thể phát sinh phí khi gọi mô hình, lưu dữ liệu và triển khai ứng dụng. Dùng một môi trường riêng, đặt cảnh báo ngân sách và thực hiện mục 5.6 sau buổi học.

Các tài khoản được cấp quyền tra cứu cùng một sổ tay giả định. Hệ thống xử lý từng câu hỏi riêng và hiển thị tối đa một đoạn trích. Để đưa tài liệu thật vào ứng dụng, cần bổ sung phân quyền theo tài liệu và kiểm tra chất lượng câu trả lời.
