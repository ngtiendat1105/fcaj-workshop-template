---
title: "Chia sẻ, đóng góp ý kiến"
date: 2026-12-05
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

### Đánh giá chung

**1. Môi trường làm việc**

Em hài lòng với kỳ thực tập vì được theo một tính năng web từ lúc chạy trên máy đến khi mở pull request, kiểm thử và bàn giao. Khi rà trang chủ và luồng đăng nhập, em thử giao diện từ 320 đến 1440 px với API mô phỏng. Các ca này giúp em kiểm tra bố cục và thao tác khi chưa nối backend thật. [Nhật ký tuần 10]({{< relref "/1-Worklog/1.10-Week10/" >}})

**2. Sự hỗ trợ của mentor và ban điều phối**

Em mong có một buổi ngắn với mentor trước mốc demo để nhóm cùng xem log build hoặc lỗi tích hợp đang gặp và ghi lại các bước cần kiểm tra. Ở tuần cuối, em thử thành công ca gửi phản hồi với API mô phỏng và ghi nhận lỗi build trên Amplify Preview. Nếu mang theo mã commit, thông báo lỗi và kết quả thử trên máy, nhóm sẽ có dữ liệu để chọn bước kiểm tra tiếp theo. [Nhật ký tuần 12]({{< relref "/1-Worklog/1.12-Week12/" >}})

**3. Sự phù hợp giữa công việc và chuyên ngành học**

Phần frontend LegalAI phù hợp với ngành Công nghệ thông tin của em. Khi nối giao diện với API, em học cách kiểm tra dữ liệu trả về và xử lý từng trường hợp. Khi phiên hết hạn, giao diện cần hướng người dùng đăng nhập lại. Với câu trả lời thiếu nguồn, giao diện cần báo rõ thông tin nào đang thiếu. [Nhật ký tuần 7]({{< relref "/1-Worklog/1.7-Week7/" >}})

**4. Cơ hội học hỏi và phát triển kỹ năng**

Phần trao đổi về tiêu chí nghiệm thu tại sự kiện AWS ngày 08/10 giúp em nghĩ cụ thể hơn về ca kiểm thử. Khi API hết thời gian chờ, giao diện cần báo yêu cầu đã dừng và cho người dùng thử lại. Em có thể áp dụng cách viết tiêu chí này cho luồng OTP bằng cách kiểm tra riêng mã sai, thao tác gửi lại và cách hiển thị thời gian chờ. [Bài thu hoạch Event 1]({{< relref "/4-EventParticipated/4.1-Event1/" >}})

**5. Văn hóa và tinh thần đồng đội**

Dự án nhóm giúp em thấy việc trao đổi với người phụ trách API ảnh hưởng trực tiếp đến giao diện. Khi hai bên thống nhất dữ liệu trích dẫn và cách báo lỗi, nhóm dễ kiểm thử luồng hỏi đáp hơn. Chẳng hạn, bảng nguồn cần tên tài liệu, đoạn trích và đường dẫn xem trước. Một phản hồi mẫu có đủ ba trường và một mẫu thiếu đường dẫn sẽ giúp nhóm thống nhất nút nào cần hiển thị trong từng ca. [Nhật ký tuần 7]({{< relref "/1-Worklog/1.7-Week7/" >}})

**6. Chính sách và quyền lợi thực tập**

Em đánh giá cao cơ hội dự sự kiện chuyên môn trong kỳ thực tập. Em mong được biết sớm lịch, cách đăng ký và yêu cầu về ảnh minh chứng để có thời gian sắp xếp. Ở buổi Watch & Build Party ngày 05/12, em tìm hiểu cách chuyển yêu cầu thành đặc tả và chia công việc thành các đầu mục có thể kiểm tra. [Bài thu hoạch Event 2]({{< relref "/4-EventParticipated/4.2-Event2/" >}})

### Một số câu hỏi khác

- **Điều em hài lòng nhất.** Em thích phần bảng nguồn vì người dùng có thể kiểm tra đoạn trích ngay từ câu trả lời và dễ quay lại cuộc trò chuyện trên màn hình nhỏ. Em cũng chú ý đến thao tác sao chép trích dẫn để người dùng có thể lưu lại nguồn cần đối chiếu. [PR bảng nguồn](https://github.com/ngtiendat1105/Rag/pull/8)
- **Điểm em muốn chương trình cải thiện.** Em muốn được làm thử một lượt triển khai và đọc log trước khi nhóm đưa dự án chính lên AWS. Em muốn được thử một lỗi cấu hình có sẵn và lần theo log để biết lỗi xảy ra ở bước build hay khi ứng dụng gọi API.
- **Em có giới thiệu chương trình cho bạn bè không?** Có. Em sẽ giới thiệu FCAJ cho các bạn muốn làm dự án web theo nhóm, thực hành tích hợp API và tìm hiểu cách triển khai trên AWS.

### Đề xuất và mong muốn

1. **Thực hành Amplify trước mốc triển khai.** Dùng một dự án Next.js nhỏ để sinh viên xem log build, kiểm tra thư mục đầu ra và xác định biến cấu hình được đưa vào bản build.
2. **Chạy thử luồng chính trước buổi demo.** Cùng kiểm tra đăng nhập, gửi câu hỏi và mở nguồn. Dành thêm thời gian cho OTP sai, API hết thời gian chờ và câu trả lời thiếu nguồn. Khi ghi kết quả, nên nêu rõ ca nào dùng API mô phỏng và ca nào đã chạy trên môi trường triển khai.
3. **Chia sẻ mẫu minh chứng từ đầu kỳ.** Một ví dụ về cách ghi kết quả kiểm thử, gắn đường dẫn pull request và lưu ảnh sự kiện sẽ giúp sinh viên chuẩn bị báo cáo ngay trong lúc thực tập. Phần kiểm thử nên có cả kết quả mong đợi và thực tế để người đọc biết ca thử đã kiểm tra điều gì.
