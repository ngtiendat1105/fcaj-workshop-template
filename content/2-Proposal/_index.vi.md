---
title: "Bản đề xuất"
date: 2026-09-16
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Legal AI — Trợ lý tra cứu pháp lý và quy định nhân sự

## 1. Tóm tắt điều hành

Legal AI hỗ trợ bộ phận nhân sự, hành chính và pháp chế tra cứu văn bản tiếng Việt bằng câu hỏi tự nhiên. Hệ thống dùng RAG (Retrieval-Augmented Generation) để truy xuất các đoạn tài liệu liên quan trước khi tạo câu trả lời. Người dùng có thể xem tên văn bản, đoạn trích và vị trí Điều/Khoản hoặc trang khi metadata có sẵn.

Đề xuất kết hợp frontend Next.js trên AWS Amplify Hosting với backend FastAPI chạy trên AWS Lambda sau Amazon API Gateway. Amazon Bedrock cung cấp Titan Text Embeddings V2 để tạo vector và Nova Lite để sinh câu trả lời. Qdrant Cloud lưu chỉ mục truy xuất, Supabase PostgreSQL lưu dữ liệu ứng dụng và Resend gửi mã OTP qua email. [Kiến trúc trong repository Legal AI](https://github.com/ngtiendat1105/Rag/blob/8838a8e/README.md)

## 2. Vấn đề, mục tiêu và phạm vi

Văn bản pháp luật, quy chế nhân sự và hướng dẫn nội bộ thường nằm ở nhiều tệp. Người tra cứu phải chọn đúng văn bản, tìm điều khoản liên quan và kiểm tra phiên bản trước khi sử dụng. Tìm kiếm từ khóa có thể bỏ sót đoạn dùng cách diễn đạt khác. Câu trả lời do mô hình sinh cần có căn cứ để người đọc đối chiếu.

| Mục tiêu | Phạm vi thử nghiệm |
| --- | --- |
| Tra cứu tiếng Việt theo ngữ nghĩa | Lập chỉ mục văn bản công khai và tài liệu nội bộ được phép sử dụng. Ưu tiên Markdown, PDF có lớp văn bản và DOCX. |
| Hiển thị căn cứ có thể kiểm tra | Trả câu trả lời kèm nguồn khi truy xuất đủ căn cứ. Hiển thị trạng thái thiếu căn cứ và hướng dẫn đối chiếu văn bản gốc hoặc hỏi bộ phận phụ trách khi cần. |
| Hoàn thiện luồng người dùng | Đăng nhập OTP, hỏi đáp, xem nguồn, gửi phản hồi và kiểm tra trên desktop, mobile. |
| Đánh giá giá trị sử dụng | Đo thời gian tìm đúng căn cứ trước và sau khi dùng Legal AI trên cùng bộ câu hỏi. Ghi tỷ lệ câu trả lời có nguồn đúng và các trường hợp hệ thống cần từ chối trả lời. |

Phạm vi frontend của dự án gồm trang chủ, đăng nhập và OTP, Chat Workspace, bảng nguồn, trạng thái gửi hoặc lỗi, kiểm thử giao diện và cấu hình build Next.js SSR trên Amplify. Nhóm tích hợp các luồng giao diện với API xác thực và dịch vụ RAG để người dùng tra cứu, đối chiếu nguồn và gửi phản hồi. [Chat Workspace](https://github.com/ngtiendat1105/Rag/pull/5) · [Bảng nguồn](https://github.com/ngtiendat1105/Rag/pull/8) · [Trang chủ và giao diện tài khoản](https://github.com/ngtiendat1105/Rag/pull/9)

## 3. Kiến trúc đề xuất

<a href="/images/2-Proposal/legalai_architecture.png" target="_blank" rel="noopener" aria-label="Mở sơ đồ kiến trúc Legal AI ở kích thước gốc" style="display: block;">
  <img src="/images/2-Proposal/legalai_architecture.png" alt="Sơ đồ Legal AI với Route 53, Amplify Hosting, API Gateway, Lambda, Bedrock, Qdrant Cloud, Supabase, email OTP, IAM và CloudWatch" width="1131" height="798" style="width: 100%; max-width: 1131px; height: auto;">
</a>

*Sơ đồ kiến trúc đích của Legal AI.*

| Thành phần | Vai trò trong giải pháp |
| --- | --- |
| Amazon Route 53 và AWS Amplify Hosting | Route 53 quản lý DNS cho tên miền riêng `legalai.id.vn` trong thiết kế. Amplify Hosting triển khai Next.js SSR theo nhánh Git và phân phối nội dung qua CloudFront do Amplify quản lý. |
| Next.js và Supabase PostgreSQL | Next.js cung cấp giao diện, kiểm tra phiên và chuyển tiếp yêu cầu qua server routes. Supabase lưu tài khoản, hồ sơ, câu hỏi và phản hồi. Lịch sử hội thoại hiện được lưu trên trình duyệt. Đồng bộ hội thoại theo tài khoản là phần mở rộng trong thiết kế. |
| Resend | Gửi OTP qua email từ route xác thực phía server. |
| Amazon API Gateway và AWS Lambda | API Gateway tiếp nhận yêu cầu từ Next.js. Lambda chạy backend FastAPI để tạo embedding truy vấn, lấy nguồn và điều phối mô hình sinh. Sơ đồ dùng REST API làm cấu hình dự toán. |
| Amazon Bedrock | Titan Text Embeddings V2 chuyển đoạn văn bản và câu hỏi thành vector. Nova Lite nhận câu hỏi, ngữ cảnh và yêu cầu trích dẫn để soạn câu trả lời. |
| Qdrant Cloud | Lưu vector và metadata tài liệu. Truy vấn theo độ tương đồng cosine và lọc theo phạm vi tài liệu người dùng có quyền tra cứu. |
| AWS IAM và Amazon CloudWatch | IAM cấp quyền thực thi tối thiểu cho Lambda. CloudWatch ghi nhận lỗi, thời lượng xử lý và dữ liệu phục vụ cảnh báo. |

Mục tiêu triển khai dùng Titan V2 với collection Qdrant 1.024 chiều. Tài liệu vận hành trong repo còn ghi nhận phương án cũ dùng embedding 768 chiều và HTTP API. Thông tin môi trường chạy thực tế cần được đối chiếu với phiên bản Lambda, cấu hình API Gateway và collection trước khi công bố kết quả triển khai. [Cấu hình kiến trúc đích](https://github.com/ngtiendat1105/Rag/blob/8838a8e/README.md) · [Ghi chú vận hành Lambda](https://github.com/ngtiendat1105/Rag/blob/8838a8e/deployment/lambda/BEDROCK.md) · [Schema Supabase](https://github.com/ngtiendat1105/Rag/blob/8838a8e/supabase/schema.sql) · [Lưu lịch sử chat](https://github.com/ngtiendat1105/Rag/blob/8838a8e/src/store/chatStore.ts)

## 4. Luồng xử lý và triển khai kỹ thuật

1. **Lập chỉ mục tài liệu.** Trích xuất văn bản, chuẩn hóa định dạng và chia đoạn theo Điều/Khoản hoặc mục khi có cấu trúc. Gắn tên tài liệu, phiên bản, trang và mã định danh nguồn. Tạo vector bằng Titan V2 rồi nạp vào collection Qdrant dành riêng cho mô hình đó.
2. **Xác thực và gửi câu hỏi.** Người dùng mở ứng dụng trên Amplify, đăng nhập và xác thực OTP qua email. Next.js kiểm tra phiên, xác thực dữ liệu đầu vào và gọi API Gateway từ phía server.
3. **Truy xuất căn cứ.** Lambda tạo embedding cho câu hỏi bằng cùng mô hình và số chiều dùng khi lập chỉ mục. Qdrant chọn các đoạn phù hợp theo độ tương đồng và bộ lọc phạm vi tài liệu.
4. **Sinh và hiển thị câu trả lời.** Nova Lite tổng hợp câu trả lời dựa trên các đoạn được chọn. Frontend trình bày nội dung và nguồn thành các phần có thể đọc, sao chép và mở tài liệu khi có bản xem trước.
5. **Theo dõi và xử lý ngoại lệ.** Ghi mã yêu cầu, độ trễ và loại lỗi vào CloudWatch. Khi nguồn thiếu hoặc API lỗi, giao diện hiển thị trạng thái tương ứng và cho phép thử lại khi phù hợp.

Các khóa Resend, Supabase, Qdrant và khóa API nội bộ được giữ phía server. Lambda gọi Bedrock bằng execution role. Luồng chat cần kiểm thử phiên hết hạn, câu hỏi thiếu căn cứ và thời gian chờ, ngoài ca thành công. [Titan Text Embeddings V2](https://docs.aws.amazon.com/bedrock/latest/userguide/titan-embedding-models.html) · [Qdrant collections](https://qdrant.tech/documentation/manage-data/collections/) · [AWS Amplify Hosting hỗ trợ SSR](https://docs.aws.amazon.com/amplify/hosting/userguide/server-side-rendering-amplify.html)

## 5. Lộ trình thực hiện

| Giai đoạn | Công việc | Đầu ra |
| --- | --- | --- |
| Tuần 1–4 | Làm quen AWS, khảo sát người dùng, xác định luồng chính và phác thảo trang chủ. | Phạm vi frontend, sơ đồ người dùng và bố cục ban đầu. |
| Tuần 5–7 | Xây dựng cấu trúc frontend, đăng nhập và chat. Phối hợp chuẩn bị tài liệu, chỉ mục và hợp đồng dữ liệu RAG. | Giao diện ban đầu và luồng gửi câu hỏi, nhận câu trả lời có nguồn. |
| Tuần 8–10 | Rà cấu hình Amplify và OTP, hoàn thiện sáng/tối, bảng nguồn, giao diện responsive và đầu ra build SSR. | Bản giao diện tích hợp, smoke test và minh chứng build. |
| Tuần 11–12 | Kiểm thử hồi quy, rà lỗi và cập nhật tài liệu kỹ thuật, Proposal, Workshop cùng kịch bản bàn giao. | Checklist nghiệm thu, tập minh chứng và hướng dẫn demo. |

Bản sửa đầu ra `.next` và kiểm thử giao diện bằng API mô phỏng được ghi trong các PR ngày 17/11. [PR build Amplify](https://github.com/ngtiendat1105/Rag/pull/6) · [PR kiểm thử giao diện](https://github.com/ngtiendat1105/Rag/pull/9)

## 6. Dự toán chi phí

Kịch bản cơ sở dùng giá tham khảo ở **US East (N. Virginia)** và tải **10.000 câu hỏi/tháng**. Giả định mỗi câu hỏi gọi API, Lambda và Next.js SSR một lần. Mỗi lượt sử dụng trung bình 100 token embedding, 1.500 token đầu vào Nova Lite gồm ngữ cảnh và 300 token đầu ra. Thời lượng tính giá giả định cho Lambda và Amplify SSR là 3 giây mỗi lượt ở 1 GB bộ nhớ.

| Hạng mục | Cơ sở tính theo tháng | Ước tính (USD) |
| --- | --- | ---: |
| AWS Amplify Hosting và CloudFront quản lý | 20 phút build, 0,2 GB lưu trữ, 2 GB dữ liệu phân phối và 10.000 lượt SSR. [Giá Amplify Hosting](https://aws.amazon.com/amplify/amplifyhosting/) | 2,17 |
| Amazon Route 53 | 1 hosted zone chuẩn. [Giá Route 53](https://aws.amazon.com/route53/pricing/) | 0,50 |
| Amazon API Gateway | 10.000 lượt gọi REST API, theo đơn giá lượt gọi của vùng dự toán. [Giá API Gateway](https://aws.amazon.com/api-gateway/pricing/) | 0,04 |
| AWS Lambda | 10.000 lượt gọi và 30.000 GB-giây trên x86, tính trước hạn mức miễn phí. [Giá Lambda](https://aws.amazon.com/lambda/pricing/) | 0,50 |
| Bedrock Titan Text Embeddings V2 | 1 triệu token đầu vào × 0,02 USD/triệu token. [Ví dụ giá Titan V2 của AWS](https://aws.amazon.com/blogs/machine-learning/get-started-with-amazon-titan-text-embeddings-v2-a-new-state-of-the-art-embeddings-model-on-amazon-bedrock/) | 0,02 |
| Bedrock Nova Lite | Đầu vào 15 triệu token × 0,06 USD và đầu ra 3 triệu token × 0,24 USD theo đơn vị triệu token. [Giá Bedrock](https://aws.amazon.com/bedrock/pricing/) · [Mức tham chiếu Nova Lite](https://aws.amazon.com/blogs/machine-learning/prompting-for-the-best-price-performance/) | 1,62 |
| Amazon CloudWatch Logs | 0,1 GB log nạp vào và 0,1 GB-tháng lưu trữ. [Giá CloudWatch](https://aws.amazon.com/cloudwatch/pricing/) | 0,05 |
| Amazon ECR | 1 GB lưu container image của Lambda. [Giá ECR](https://aws.amazon.com/ecr/pricing/) | 0,10 |
| Qdrant Cloud, Supabase và Resend | Giả định sử dụng trong hạn mức các gói miễn phí. [Qdrant](https://qdrant.tech/pricing/) · [Supabase](https://supabase.com/pricing) · [Resend](https://resend.com/pricing) | 0,00 |
| **Tổng ước tính** | **Dùng đơn giá và số liệu trước khi làm tròn từng dòng** | **5,00** |

Với tải giữ nguyên, tổng tương đương khoảng **60,05 USD cho 12 tháng**. Dự toán tính trước ưu đãi AWS và chưa bao gồm phí tên miền, lần đầu lập chỉ mục toàn bộ kho tài liệu, lưu lượng phát sinh ngoài kịch bản, cảnh báo tùy chỉnh hoặc nâng cấp gói bên ngoài. Độ trễ thực tế, chi phí SSR và lượng token cần được cập nhật sau khi đo trên môi trường thử nghiệm. [AWS Pricing Calculator](https://calculator.aws/)

## 7. Rủi ro và phương án giảm thiểu

| Rủi ro | Ảnh hưởng dự kiến | Phương án |
| --- | --- | --- |
| Trả lời thiếu căn cứ, dẫn sai điều khoản hoặc dùng văn bản cũ | Cao | Đánh giá theo bộ câu hỏi có nguồn chuẩn, lưu metadata phiên bản và yêu cầu đối chiếu tài liệu gốc khi căn cứ chưa đủ. |
| Timeout ở Lambda, Bedrock hoặc Qdrant | Trung bình đến cao | Đo thời gian từng tầng và phần khởi động nguội. Giới hạn lượng ngữ cảnh, kiểm thử timeout đầu cuối và hiển thị trạng thái lỗi rõ ràng. |
| Dùng sai mô hình hoặc sai chiều vector | Cao | Giữ collection mới và cũ riêng biệt. Kiểm tra mô hình, số chiều và khả năng truy xuất trước khi chuyển lưu lượng thử nghiệm. |
| Truy cập nhầm tài liệu hoặc lộ dữ liệu trong log | Cao | Kiểm tra quyền ở API, lọc theo phạm vi tài liệu, giữ khóa phía server và chỉ ghi metadata kỹ thuật cần thiết. |
| Tăng chi phí do token, tần suất gọi hoặc log | Trung bình | Đặt cảnh báo AWS Budgets, giới hạn tần suất và theo dõi token, độ trễ cùng dung lượng log trong đợt thử nghiệm. |

## 8. Kết quả kỳ vọng và tiêu chí nghiệm thu

- Demo được đường đi từ đăng nhập OTP, đặt câu hỏi, đọc câu trả lời có nguồn đến mở tài liệu và gửi phản hồi trên desktop, mobile.
- Có bộ câu hỏi kiểm thử gồm truy vấn có nguồn, thiếu nguồn, ngoài phạm vi và lỗi dịch vụ. Báo cáo số ca trích dẫn đúng, độ trễ và cách giao diện xử lý từng trường hợp.
- Bàn giao sơ đồ, hướng dẫn chạy, giới hạn của bản thử nghiệm, minh chứng build và kiểm thử, cùng dự toán dựa trên tải sử dụng.
