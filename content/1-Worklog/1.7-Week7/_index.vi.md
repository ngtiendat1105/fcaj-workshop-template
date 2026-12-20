---
title: "Tuần 7 - Kết nối frontend với API"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

**Thời gian** 26/10–01/11/2026

### Mục tiêu

Đối chiếu dữ liệu và trạng thái khi frontend gọi API.

### Các công việc cần triển khai trong tuần này

**Tuần bổ sung** Nội dung chuẩn bị hoặc rà soát theo đề cương frontend.

Các ngày được phân theo đề cương tuần. Mốc đã xác nhận có nguồn đối chiếu.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Lập danh sách endpoint chat, hồ sơ, phản hồi và xem trước tài liệu. | 26/10/2026 | 26/10/2026 | [Legal AI – Route Handler `/api/rag/chat`](https://github.com/ngtiendat1105/Rag/blob/8838a8e/src/app/api/rag/chat/route.ts)<br>[Legal AI – service phía frontend `ragChatService.ts`](https://github.com/ngtiendat1105/Rag/blob/8838a8e/src/services/ragChatService.ts)<br>[Next.js 14 – Route Handlers](https://nextjs.org/docs/14/app/building-your-application/routing/route-handlers) |
| 3 | Đối chiếu kiểu dữ liệu câu trả lời, trích dẫn và URL xem trước. | 27/10/2026 | 27/10/2026 | [Legal AI – service phía frontend `ragChatService.ts`](https://github.com/ngtiendat1105/Rag/blob/8838a8e/src/services/ragChatService.ts)<br>[TypeScript Handbook – Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)<br>[PR #8 · Bảng nguồn](https://github.com/ngtiendat1105/Rag/pull/8) |
| 4 | Rà lỗi HTTP và cách giao diện xử lý phiên hết hạn hoặc RAG tạm thời không phản hồi. | 28/10/2026 | 28/10/2026 | [Legal AI – Route Handler `/api/rag/chat`](https://github.com/ngtiendat1105/Rag/blob/8838a8e/src/app/api/rag/chat/route.ts)<br>[MDN – Fetch, trạng thái HTTP và hủy yêu cầu](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) |
| 5 | Lập ca kiểm tra dừng yêu cầu, gửi tệp đính kèm và chuyển hội thoại. | 29/10/2026 | 29/10/2026 | [Legal AI – Route Handler `/api/rag/chat`](https://github.com/ngtiendat1105/Rag/blob/8838a8e/src/app/api/rag/chat/route.ts)<br>[MDN – Fetch, trạng thái HTTP và hủy yêu cầu](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)<br>[PR #5 · Chat Workspace](https://github.com/ngtiendat1105/Rag/pull/5) |
| 6 | Chuẩn bị dữ liệu mô phỏng cho câu trả lời có nguồn, nguồn thiếu và lỗi mạng. | 30/10/2026 | 30/10/2026 | [Playwright – mô phỏng phản hồi qua Network](https://playwright.dev/docs/network)<br>[Legal AI – thay đổi truy hồi và triển khai ngày 27/10](https://github.com/ngtiendat1105/Rag/commit/d82041b) |

### Kết quả đạt được tuần 7

- Mô tả được đường đi của yêu cầu từ frontend qua Route Handler đến dịch vụ RAG và cách dữ liệu quay lại màn hình chat.
- Xác định các trường bắt buộc và tùy chọn của câu trả lời, nguồn trích dẫn và đường dẫn xem trước.
- Có checklist cho phiên hết hạn, dữ liệu thiếu, hủy yêu cầu, đính kèm và thử lại sau lỗi. [Legal AI – thay đổi truy hồi và triển khai ngày 27/10](https://github.com/ngtiendat1105/Rag/commit/d82041b)
