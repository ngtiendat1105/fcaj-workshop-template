---
title: "Blog 2"
date: 2026-11-18
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# CẤP QUYỀN CHO AWS LAMBDA GỌI AMAZON BEDROCK: HIỂU LEAST PRIVILEGE QUA MỘT ỨNG DỤNG RAG

Khi tìm hiểu cách xây dựng ứng dụng hỏi đáp bằng AWS, mình thấy Lambda thường là thành phần kết nối nhiều dịch vụ. Hàm nhận câu hỏi từ API Gateway, dùng một mô hình để tạo *embedding*, tìm dữ liệu liên quan trong cơ sở dữ liệu vector, rồi gọi mô hình ngôn ngữ trên Amazon Bedrock để tạo câu trả lời.

### 1. Quyền của Lambda khi chạy

Mỗi hàm Lambda có một *execution role* trong IAM. Role này xác định Lambda được phép truy cập những tài nguyên nào khi chạy. Lambda sử dụng thông tin xác thực tạm thời từ role, nên ứng dụng không cần lưu Access Key trong mã nguồn hay biến môi trường.

**Trust policy** cho phép dịch vụ Lambda đảm nhận role. **Permission policy** quy định những thao tác hàm được phép thực hiện và các tài nguyên tương ứng.

### 2. Cấp quyền Bedrock theo nhu cầu thực tế

Để áp dụng nguyên tắc *Least Privilege*, nhóm cấp quyền gọi Bedrock theo các thao tác và tài nguyên cần cho **Titan Text Embeddings V2** và **Amazon Nova Lite**. Nếu gọi qua inference profile, phạm vi quyền phải tính cả profile và các Region đích. [Tài liệu AWS về inference profile](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles-support.html)

Khi xem xét quyền, mình sẽ tự hỏi:

* Lambda cần **gọi mô hình theo cách thông thường** hay cần **nhận phản hồi theo luồng**?
* Ứng dụng thực sự sử dụng **những mô hình nào**?
* Lambda gọi mô hình ở **region nào**, trực tiếp hay thông qua *inference profile*?

Các câu trả lời này giúp xác định đúng thao tác và tài nguyên cần cho phép trong IAM policy. Nếu dùng inference profile, phạm vi quyền cần được kiểm tra theo profile và các region mà request có thể được chuyển đến.

### 3. Quyền ghi log cần được xem riêng

Ngoài Bedrock, Lambda còn cần gửi nhật ký thực thi đến CloudWatch Logs. Log giúp mình biết hàm đã chạy đến đâu, lời gọi nào thất bại và thông báo lỗi là gì. Đây là một nhóm quyền riêng với quyền gọi mô hình; AWS có policy `AWSLambdaBasicExecutionRole` để đáp ứng nhu cầu ghi log cơ bản.

Sau khi cấu hình, mình sẽ chạy thử từng bước của ứng dụng và xem log. Nếu gặp `AccessDeniedException`, việc đầu tiên là kiểm tra role đang gắn với Lambda, thao tác bị từ chối, mô hình hoặc inference profile đang gọi và region sử dụng. Mở rộng toàn bộ quyền Bedrock chỉ để vượt qua một lỗi sẽ khiến mình khó biết ứng dụng thực sự cần quyền nào.

![Cấp quyền AWS Lambda gọi Amazon Bedrock theo nguyên tắc Least Privilege](/3-blogsposted/3.2-blog2/blog2.png)

### Ảnh chụp bài đăng

![Facebook Group Post Screenshot](/3-blogsposted/3.2-blog2/2.1.jpg)
![Facebook Group Post Screenshot](/3-blogsposted/3.2-blog2/2.2.jpg)

### Bài đăng gốc

[Xem bài đăng trên AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/posts/2368151937283098?locale=vi_VN)

### Tài liệu tham khảo

* **Lambda Execution Role**: <https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html>
* **Bedrock và IAM**: <https://docs.aws.amazon.com/bedrock/latest/userguide/security_iam_service-with-iam.html>
* **Lambda và CloudWatch Logs**: <https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html>
* **Titan Text Embeddings V2**: <https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-titan-text-embeddings-v2.html>
* **Nova Lite**: <https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-lite.html>
* **Quyền IAM cho cross-Region inference**: <https://docs.aws.amazon.com/bedrock/latest/userguide/geographic-cross-region-inference.html>
