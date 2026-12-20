---
title: "Tuần 8 - Cấu hình AWS Amplify và luồng OTP"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

**Thời gian** 02/11–08/11/2026

### Mục tiêu

Nghiên cứu và cấu hình triển khai Next.js trên AWS Amplify, rà kết nối backend và xác thực OTP trên tên miền triển khai.

### Các công việc cần triển khai trong tuần này

**Nhật ký Word** Tuần 5 cùng khoảng ngày.

Các ngày được phân theo đề cương tuần. Mốc đã xác nhận có nguồn đối chiếu.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Đọc `amplify.yml` và rà các bước cài dependency, build Next.js SSR và thu thập artifact. | 02/11/2026 | 02/11/2026 | [Cấu hình AWS](https://github.com/ngtiendat1105/Rag/commit/1565679)<br>[AWS Amplify · cấu hình build](https://docs.aws.amazon.com/amplify/hosting/userguide/build-settings.html)<br>[AWS Amplify · Next.js SSR](https://docs.aws.amazon.com/amplify/hosting/userguide/server-side-rendering-amplify.html) |
| 3 | Đối chiếu bản cập nhật triển khai của nhóm ngày 03/11 và lỗi origin khi gọi OTP qua Amplify. | 03/11/2026 | 03/11/2026 | [Cấu hình AWS](https://github.com/ngtiendat1105/Rag/commit/1565679)<br>[Sửa origin OTP](https://github.com/ngtiendat1105/Rag/commit/bd79a8b) |
| 4 | Rà biến môi trường phục vụ xác thực và kết nối frontend tới backend RAG. | 04/11/2026 | 04/11/2026 | [AWS Amplify · biến môi trường](https://docs.aws.amazon.com/amplify/hosting/userguide/environment-variables.html)<br>[Cấu hình AWS](https://github.com/ngtiendat1105/Rag/commit/1565679) |
| 5 | Lập ca kiểm tra gửi mã, xác minh OTP và kết nối backend trên tên miền triển khai. | 05/11/2026 | 05/11/2026 | [Sửa origin OTP](https://github.com/ngtiendat1105/Rag/commit/bd79a8b)<br>[AWS Amplify · Next.js SSR](https://docs.aws.amazon.com/amplify/hosting/userguide/server-side-rendering-amplify.html) |
| 6 | Tổng hợp checklist kiểm tra cấu hình Amplify, điều hướng và luồng hỏi đáp sau build. | 06/11/2026 | 06/11/2026 | [AWS Amplify · cấu hình build](https://docs.aws.amazon.com/amplify/hosting/userguide/build-settings.html)<br>[AWS Amplify · Next.js SSR](https://docs.aws.amazon.com/amplify/hosting/userguide/server-side-rendering-amplify.html) |

### Kết quả đạt được tuần 8

- Nắm quy trình build Next.js SSR bằng Amplify và các biến môi trường cần rà cho xác thực, API và backend RAG. [AWS Amplify · cấu hình build](https://docs.aws.amazon.com/amplify/hosting/userguide/build-settings.html) · [AWS Amplify · biến môi trường](https://docs.aws.amazon.com/amplify/hosting/userguide/environment-variables.html)
- Đối chiếu bản sửa origin OTP trong cấu hình triển khai của nhóm ngày 03/11 và lập ca kiểm tra xác thực trên tên miền triển khai. [Sửa origin OTP](https://github.com/ngtiendat1105/Rag/commit/bd79a8b)
- Tổng hợp checklist theo dõi build và các route chính. Bản sửa đầu ra `.next` có minh chứng ở tuần 10, ngày 17/11. [PR #6 · Build Amplify](https://github.com/ngtiendat1105/Rag/pull/6)
