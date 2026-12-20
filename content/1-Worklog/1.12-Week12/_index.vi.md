---
title: "Tuần 12 - Kiểm thử và chuẩn bị bàn giao Legal AI"
date: 2026-11-30
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

**Thời gian** 30/11–05/12/2026

### Mục tiêu

Rà và kiểm thử giao diện, tổng hợp tài liệu kỹ thuật, Proposal, Workshop, sơ đồ kiến trúc và minh chứng để bàn giao.

### Các công việc cần triển khai trong tuần này

**Nhật ký Word** Tuần 8 cùng khoảng ngày.

Các ngày được phân theo đề cương tuần. Mốc đã xác nhận có nguồn đối chiếu.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Đồng bộ `main` vào `dev`. PR #11 được merge vào `main`. | 30/11/2026 | 30/11/2026 | [Legal AI – commit đồng bộ `main` vào `dev` ngày 30/11](https://github.com/ngtiendat1105/Rag/commit/c205760)<br>[PR #11 · Gộp nhánh](https://github.com/ngtiendat1105/Rag/pull/11)<br>[Legal AI – commit hoàn tác trên nhánh riêng ngày 30/11](https://github.com/ngtiendat1105/Rag/commit/b0b4f45) |
| 3 | Sửa lỗi gửi phản hồi theo từng tin nhắn và kiểm tra Like/Dislike bằng API mô phỏng.<br>Tinh chỉnh trang chủ và giao diện OTP sáu số, bộ đếm và thông báo. | 01/12/2026 | 01/12/2026 | [PR #13 · Sửa phản hồi](https://github.com/ngtiendat1105/Rag/pull/13)<br>[Legal AI – commit tinh chỉnh homepage và giao diện OTP ngày 01/12](https://github.com/ngtiendat1105/Rag/commit/127ab498e9f529d867589f8e4c4730429d1efc23)<br>[Legal AI – commit tinh chỉnh chuyển trạng thái OTP ngày 01/12](https://github.com/ngtiendat1105/Rag/commit/8838a8eebbcd8bed07a6b2d5459868e1172b8e6c)<br>[Amplify Preview](https://github.com/ngtiendat1105/Rag/pull/13#issuecomment-7305813500) |
| 4 | Tóm tắt cách chạy Next.js local và luồng frontend → API → RAG. | 02/12/2026 | 02/12/2026 | [Legal AI – README, cấu trúc và hướng dẫn chạy](https://github.com/ngtiendat1105/Rag#legal-ai)<br>[Legal AI – `package.json` và phiên bản thư viện](https://github.com/ngtiendat1105/Rag/blob/8838a8e/package.json)<br>[Legal AI – Route Handler `/api/rag/chat`](https://github.com/ngtiendat1105/Rag/blob/8838a8e/src/app/api/rag/chat/route.ts)<br>[Legal AI – commit giao diện và luồng OTP qua email ngày 06/10](https://github.com/ngtiendat1105/Rag/commit/848c96a) |
| 5 | Chuẩn bị demo và checklist kiểm thử đăng nhập, OTP, chat, xem nguồn và phản hồi. | 03/12/2026 | 03/12/2026 | [PR #5 · Chat Workspace](https://github.com/ngtiendat1105/Rag/pull/5)<br>[PR #8 · Bảng nguồn](https://github.com/ngtiendat1105/Rag/pull/8)<br>[PR #9 · Cập nhật giao diện](https://github.com/ngtiendat1105/Rag/pull/9)<br>[PR #13 · Sửa phản hồi](https://github.com/ngtiendat1105/Rag/pull/13) |
| 6 | Đối chiếu Proposal, Workshop và sơ đồ với phạm vi frontend. | 04/12/2026 | 04/12/2026 | [FCAJ – quy định Workshop và Daily Worklog](https://hcm-rules.awsfcaj.com/3-project/)<br>[Legal AI – tài liệu triển khai và quan hệ frontend/backend](https://github.com/ngtiendat1105/Rag/blob/main/deployment/README.md)<br>[PR #11 · Gộp nhánh](https://github.com/ngtiendat1105/Rag/pull/11)<br>[PR #13 · Sửa phản hồi](https://github.com/ngtiendat1105/Rag/pull/13) |
| 7 | Tổng hợp PR, commit, ca kiểm thử và danh mục tài liệu bàn giao. | 05/12/2026 | 05/12/2026 | [FCAJ – quy định Workshop và Daily Worklog](https://hcm-rules.awsfcaj.com/3-project/)<br>[Legal AI – README, cấu trúc và hướng dẫn chạy](https://github.com/ngtiendat1105/Rag#legal-ai)<br>[GitHub Docs – pull request và lịch sử thay đổi](https://docs.github.com/en/pull-requests/reference/pull-requests) |

### Kết quả đạt được tuần 12

- Tổng hợp cách chạy frontend, kịch bản demo đăng nhập → hỏi đáp → xem nguồn và các PR dùng làm minh chứng bàn giao.
- Bản sửa trạng thái phản hồi của từng tin nhắn đã merge vào `main`. Ca Like/Dislike và thử lại được kiểm tra với API mô phỏng. Amplify Preview của PR báo lỗi build. [PR #13 · Sửa phản hồi](https://github.com/ngtiendat1105/Rag/pull/13)
- Hai commit trên `dev` ghi nhận phần tinh chỉnh trang chủ, giao diện OTP sáu số, bộ đếm gửi lại và chuyển trạng thái xác thực. [Legal AI – commit tinh chỉnh homepage và giao diện OTP ngày 01/12](https://github.com/ngtiendat1105/Rag/commit/127ab498e9f529d867589f8e4c4730429d1efc23) · [Legal AI – commit tinh chỉnh chuyển trạng thái OTP ngày 01/12](https://github.com/ngtiendat1105/Rag/commit/8838a8eebbcd8bed07a6b2d5459868e1172b8e6c)
