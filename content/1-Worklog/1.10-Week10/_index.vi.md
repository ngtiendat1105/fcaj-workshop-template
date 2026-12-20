---
title: "Tuần 10 - Design System và tối ưu giao diện"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**Thời gian** 16/11–22/11/2026

### Mục tiêu

Hoàn thiện Design System và Chat Workspace, kiểm thử giao diện responsive và xử lý lỗi build Next.js trên Amplify.

### Các công việc cần triển khai trong tuần này

**Nhật ký Word** Tuần 7 cùng khoảng ngày.

Các ngày được phân theo đề cương tuần. Mốc đã xác nhận có nguồn đối chiếu.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Rà bố cục, màu và các luồng chat cần giữ khi đổi giao diện. | 16/11/2026 | 16/11/2026 | [PR #5 · Chat Workspace](https://github.com/ngtiendat1105/Rag/pull/5)<br>[PR #9 · Cập nhật giao diện](https://github.com/ngtiendat1105/Rag/pull/9) |
| 3 | Làm mới Chat Workspace, bảng nguồn, trang chủ và giao diện tài khoản.<br>Sửa build Next.js SSR trên Amplify để xuất `.next`. | 17/11/2026 | 17/11/2026 | [PR #5 · Chat Workspace](https://github.com/ngtiendat1105/Rag/pull/5)<br>[PR #8 · Bảng nguồn](https://github.com/ngtiendat1105/Rag/pull/8)<br>[PR #9 · Cập nhật giao diện](https://github.com/ngtiendat1105/Rag/pull/9)<br>[PR #6 · Build Amplify](https://github.com/ngtiendat1105/Rag/pull/6) |
| 4 | Rà tên tài liệu, đoạn trích và thao tác mở nguồn trên desktop và mobile. | 18/11/2026 | 18/11/2026 | [PR #5 · Chat Workspace](https://github.com/ngtiendat1105/Rag/pull/5)<br>[PR #8 · Bảng nguồn](https://github.com/ngtiendat1105/Rag/pull/8) |
| 5 | Kiểm tra Tab, Escape, vị trí focus và chế độ giảm chuyển động. | 19/11/2026 | 19/11/2026 | [PR #8 · Bảng nguồn](https://github.com/ngtiendat1105/Rag/pull/8)<br>[PR #9 · Cập nhật giao diện](https://github.com/ngtiendat1105/Rag/pull/9)<br>[MDN – `prefers-reduced-motion`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion)<br>[W3C WAI APG – mẫu hộp thoại và quản lý focus](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/) |
| 6 | Tổng hợp checklist responsive và đối chiếu build local với cấu hình Amplify. | 20/11/2026 | 20/11/2026 | [PR #6 · Build Amplify](https://github.com/ngtiendat1105/Rag/pull/6)<br>[PR #9 · Cập nhật giao diện](https://github.com/ngtiendat1105/Rag/pull/9)<br>[Playwright – emulation và viewport](https://playwright.dev/docs/emulation) |

### Kết quả đạt được tuần 10

- Chat Workspace có giao diện sáng/tối, lịch sử tìm kiếm được và bảng nguồn cho phép đọc đoạn trích, sao chép hoặc mở tài liệu. [PR #5 · Chat Workspace](https://github.com/ngtiendat1105/Rag/pull/5) · [PR #8 · Bảng nguồn](https://github.com/ngtiendat1105/Rag/pull/8)
- Trang chủ, đăng nhập, OTP và hồ sơ được đồng bộ về bố cục. Kiểm thử Edge/Playwright ở 320–1440 px dùng API mô phỏng. [PR #9 · Cập nhật giao diện](https://github.com/ngtiendat1105/Rag/pull/9)
- Bốn PR giao diện và build đã merge ngày 17/11. Build Next.js SSR tạo artifact trong `.next` trên máy local. [PR #6 · Build Amplify](https://github.com/ngtiendat1105/Rag/pull/6)
