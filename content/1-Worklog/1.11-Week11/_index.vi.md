---
title: "Tuần 11 - Kiểm thử UI/UX"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

**Thời gian** 23/11–29/11/2026

### Mục tiêu

Chuẩn bị bộ ca kiểm thử UI/UX cho các luồng chính.

### Các công việc cần triển khai trong tuần này

**Tuần bổ sung** Nội dung chuẩn bị hoặc rà soát theo đề cương frontend.

Các ngày được phân theo đề cương tuần. Mốc đã xác nhận có nguồn đối chiếu.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Lập ma trận mobile, tablet và desktop cho chat, lịch sử và bảng nguồn. | 23/11/2026 | 23/11/2026 | [Playwright – emulation và viewport](https://playwright.dev/docs/emulation)<br>[PR #5 · Chat Workspace](https://github.com/ngtiendat1105/Rag/pull/5)<br>[PR #9 · Cập nhật giao diện](https://github.com/ngtiendat1105/Rag/pull/9)<br>[W3C – WCAG 2.2, tương phản, reflow và bàn phím](https://www.w3.org/TR/WCAG22/) |
| 3 | Lập ca đăng nhập, OTP sai, gửi lại và xác thực thành công. | 24/11/2026 | 24/11/2026 | [Playwright – mô phỏng phản hồi qua Network](https://playwright.dev/docs/network)<br>[Playwright – assertions và kết quả quan sát](https://playwright.dev/docs/test-assertions)<br>[PR #9 · Cập nhật giao diện](https://github.com/ngtiendat1105/Rag/pull/9) |
| 4 | Lập ca gửi, dừng, thử lại và mở hoặc sao chép nguồn trong chat. | 25/11/2026 | 25/11/2026 | [PR #5 · Chat Workspace](https://github.com/ngtiendat1105/Rag/pull/5)<br>[PR #8 · Bảng nguồn](https://github.com/ngtiendat1105/Rag/pull/8)<br>[Playwright – assertions và kết quả quan sát](https://playwright.dev/docs/test-assertions) |
| 5 | Rà thao tác bàn phím, hai giao diện sáng/tối và chế độ giảm chuyển động. | 26/11/2026 | 26/11/2026 | [W3C – WCAG 2.2, tương phản, reflow và bàn phím](https://www.w3.org/TR/WCAG22/)<br>[W3C WAI APG – mẫu hộp thoại và quản lý focus](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/)<br>[MDN – `prefers-reduced-motion`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion)<br>[PR #9 · Cập nhật giao diện](https://github.com/ngtiendat1105/Rag/pull/9) |
| 6 | Chuẩn hóa cách ghi lỗi theo bước tái hiện, viewport và kết quả quan sát. | 27/11/2026 | 27/11/2026 | [Playwright – assertions và kết quả quan sát](https://playwright.dev/docs/test-assertions)<br>[GitHub Docs – pull request và lịch sử thay đổi](https://docs.github.com/en/pull-requests/reference/pull-requests)<br>[PR #13 · Sửa phản hồi](https://github.com/ngtiendat1105/Rag/pull/13) |

### Kết quả đạt được tuần 11

- Có checklist hồi quy cho đăng nhập, OTP, gửi và dừng câu hỏi, mở nguồn và gửi phản hồi.
- Xác định các điểm cần quan sát trên desktop và mobile, gồm thứ tự Tab, focus sau khi đóng hộp thoại và chế độ giảm chuyển động.
- Đối chiếu ca kiểm thử giao diện với PR #9 và ca Like/Dislike, thử lại sau lỗi với PR #13. [PR #9 · Cập nhật giao diện](https://github.com/ngtiendat1105/Rag/pull/9) · [PR #13 · Sửa phản hồi](https://github.com/ngtiendat1105/Rag/pull/13)
