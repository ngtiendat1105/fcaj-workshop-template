---
title: "Event 3"
date: 2026-12-19
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

## The Software Factory: What It Means for the Next Generation

| Thông tin | Chi tiết |
| --- | --- |
| Thời gian | Thứ Bảy, 19/12/2026, 09:00–12:00 (giờ Việt Nam). |
| Địa điểm | Bitexco Financial Tower, 2 Hải Triều, phường Sài Gòn, TP. Hồ Chí Minh. |
| Vai trò | Người tham dự. |
| Diễn giả | Anurag (Anu), CEO DurrowJones, và Nguyễn Hoài Nhân, AI Engineering Lead. |

Em tham dự workshop *From Coding Agents towards the Software Factory* sau khi kỳ thực tập kết thúc ngày 05/12/2026.

### Nội dung tiếp thu

#### Giao việc và kiểm chứng kết quả của coding agent

Khi agent tạo mã nhanh, người phụ trách cần dự kiến cách kiểm tra trước khi giao việc. Workshop đưa ra một vòng lặp gồm đặt mục tiêu, thực hiện, quan sát kết quả, điều chỉnh và dừng. Kỹ sư chọn mô hình phù hợp, cung cấp tài liệu đúng lúc và quy định quyền dùng công cụ, điều kiện dừng và bước phê duyệt.

#### Năm sự đánh đổi khi dùng agent

| Sự đánh đổi | Điều cần cân nhắc |
| --- | --- |
| Tốc độ và chất lượng | Tính cả thời gian sửa lỗi và bảo trì khi đánh giá lợi ích của việc sinh mã nhanh. |
| Tự chủ và kiểm soát | Quy định trước những thao tác agent có thể thực hiện và việc nào cần người duyệt. |
| Sinh mã và kiểm chứng | Dùng tiêu chí nghiệm thu độc lập để kiểm tra kết quả agent tạo ra. |
| Khả năng và an toàn | Giới hạn công cụ, quyền truy cập và môi trường thực thi theo nhiệm vụ. |
| Năng suất và học hỏi | Dành cơ hội cho kỹ sư mới đọc yêu cầu, phân tích lỗi và giải thích quyết định kỹ thuật. |

#### Quy trình software factory

Công việc đi từ hàng đợi đến agent trong môi trường cô lập. Kiểm thử và các bước xác minh chạy trước khi kết quả được chuyển sang khâu duyệt. Trong quy trình DurrowJones trình bày, người phụ trách sản phẩm, kiến trúc sư, lập trình viên và người quản lý phát hành duyệt ở những bước tương ứng. Công việc nhiều quy tắc nghiệp vụ hoặc có tác động lớn cần thêm điểm kiểm soát.

#### Ví dụ hoàn tiền một món trong đơn hàng

Trong ví dụ của workshop, một món có giá 20 USD trong đơn hàng 60 USD. Nếu đơn được giảm 10%, số tiền hoàn của món đó là 18 USD. Cả 12 bài kiểm thử đều đạt, nhưng nhóm kiểm chứng chỉ tìm được bằng chứng cho hai trong bốn tiêu chí nghiệm thu. Ví dụ cũng cho thấy một thay đổi hoàn tiền có thể ảnh hưởng đến thanh toán, tồn kho, sổ cái và thông báo. Quyết định kiến trúc (ADR), ghi chú triển khai và hướng dẫn xử lý sự cố (runbook) giúp người tiếp quản hiểu hệ thống khi cần sửa hoặc vận hành.

### Bài học cá nhân

Với frontend LegalAI, em có thể áp dụng cách này khi kiểm thử nút sao chép trích dẫn. Em sẽ ghi trước ba tình huống cần kiểm tra. Khi sao chép thành công, chuỗi trong clipboard phải khớp với nguồn đang xem. Khi người dùng đổi nguồn, nút phải lấy trích dẫn mới. Khi trình duyệt từ chối quyền ghi clipboard, giao diện cần hiện thông báo để người dùng biết thao tác chưa hoàn tất. Các tình huống này giúp em kiểm tra hành vi thực tế trước khi chấp nhận thay đổi.

### Hình ảnh check-in và workshop

<figure style="max-width: 24rem; margin: 1rem auto;">
  <a href="/images/4-EventParticipated/event-3/check-in-nhom.png"><img src="/images/4-EventParticipated/event-3/check-in-nhom.png" alt="Ảnh check-in nhóm tại workshop với thẻ khách" loading="lazy" style="display: block; width: 100%; height: auto; margin: 0;"></a>
  <figcaption>Ảnh check-in cùng các bạn dự workshop.</figcaption>
</figure>

<figure style="max-width: 44rem; margin: 1rem auto;">
  <a href="/images/4-EventParticipated/event-3/chuong-trinh.png"><img src="/images/4-EventParticipated/event-3/chuong-trinh.png" alt="Diễn giả giới thiệu chương trình workshop trên màn hình" loading="lazy" style="display: block; width: 100%; height: auto; margin: 0;"></a>
  <figcaption>Phần giới thiệu chương trình workshop.</figcaption>
</figure>

<figure style="max-width: 44rem; margin: 1rem auto;">
  <a href="/images/4-EventParticipated/event-3/vi-du-hoan-tien.png"><img src="/images/4-EventParticipated/event-3/vi-du-hoan-tien.png" alt="Slide One Feature, Five Steps về tính năng hoàn tiền" loading="lazy" style="display: block; width: 100%; height: auto; margin: 0;"></a>
  <figcaption>Ví dụ tính năng hoàn tiền qua năm bước, từ tiếp nhận yêu cầu đến bàn giao vận hành.</figcaption>
</figure>

### Tài liệu tham khảo

- [Trang và chương trình sự kiện trên Luma](https://luma.com/vprex4yt)
- [Lịch sự kiện theo giờ Việt Nam](https://www.eventmatch.co/en/events/the-software-factory-what-it-means-for-the-next-generation-20261219)
