---
title: "Bài viết đã đăng"
date: 2026-11-24
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Nhóm LegalAI chia sẻ ba bài viết kỹ thuật trên [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj), từ triển khai giao diện đến phân quyền dịch vụ và xây dựng hệ thống hỏi đáp văn bản pháp luật bằng RAG trên AWS.

### [Blog 1 - TRIỂN KHAI GIAO DIỆN WEB CHO HỆ THỐNG RAG VỚI AWS AMPLIFY HOSTING VÀ AMAZON ROUTE 53](3.1-Blog1/)
Bài viết hướng dẫn quy trình tự động hóa CI/CD giao diện web bằng **AWS Amplify Hosting**, cấu hình biến môi trường để kết nối backend và thiết lập tên miền riêng kèm chứng chỉ bảo mật SSL/TLS miễn phí thông qua **Amazon Route 53** và **Amazon CloudFront**.

### [Blog 2 - CẤP QUYỀN CHO AWS LAMBDA GỌI AMAZON BEDROCK: HIỂU LEAST PRIVILEGE QUA MỘT ỨNG DỤNG RAG](3.2-Blog2/)
Bài viết giải thích cách cấp quyền gọi **Amazon Bedrock** cho **AWS Lambda** theo nguyên tắc đặc quyền tối thiểu. Phạm vi quyền phụ thuộc vào mô hình, inference profile và Region được dùng. Quyền ghi nhật ký lên **Amazon CloudWatch Logs** được cấu hình riêng.

### [Blog 3 - XÂY DỰNG HỆ THỐNG RAG VỚI AMAZON TITAN EMBEDDINGS V2 VÀ AMAZON NOVA LITE TRÊN AWS](3.3-Blog3/)
Bài viết trình bày chi tiết kiến trúc hệ thống RAG hỗ trợ tra cứu văn bản pháp luật tiếng Việt gồm hai luồng Data Ingestion và Query & Generation — kết hợp **Amazon S3**, **AWS Lambda**, cơ sở dữ liệu vector **Qdrant**, **Amazon Titan Text Embeddings V2** (ví dụ với vector 512 chiều) và **Amazon Nova Lite** qua Converse API.
