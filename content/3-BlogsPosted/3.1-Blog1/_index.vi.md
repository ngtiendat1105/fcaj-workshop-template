---
title: "Blog 1"
date: 2026-11-24
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# TRIỂN KHAI GIAO DIỆN WEB CHO HỆ THỐNG RAG VỚI AWS AMPLIFY HOSTING VÀ AMAZON ROUTE 53

Sau khi hoàn thành phần backend với Amazon API Gateway, AWS Lambda và Amazon Bedrock, công việc tiếp theo của nhóm mình là đưa giao diện web lên Internet để người dùng có thể truy cập và tương tác với chatbot.

Trong quá trình phát triển, mỗi lần chỉnh sửa giao diện, việc build lại ứng dụng và cập nhật lên hosting theo cách thủ công khá mất thời gian. Vì vậy, nhóm mình lựa chọn **AWS Amplify Hosting** để tự động hóa quá trình triển khai và sử dụng **Amazon Route 53** để quản lý tên miền.

### 1. Triển khai giao diện với AWS Amplify Hosting

AWS Amplify Hosting cho phép kết nối trực tiếp với repository trên GitHub hoặc GitLab. Khi có thay đổi trên nhánh mã nguồn đã cấu hình, Amplify sẽ tự động thực hiện quá trình build và deploy.

Các bước thực hiện gồm:

* Truy cập AWS Amplify Console và tạo ứng dụng mới.
* Kết nối tài khoản GitHub.
* Chọn repository chứa mã nguồn frontend và nhánh `main`.
* Kiểm tra cấu hình Build Settings.
* Chọn **Save and deploy** để bắt đầu triển khai.

Sau khi deploy thành công, Amplify cung cấp một đường dẫn mặc định có đuôi `.amplifyapp.com` để truy cập ứng dụng. Các tài nguyên như HTML, CSS, JavaScript và hình ảnh được phân phối thông qua **Amazon CloudFront**.

Ngoài ra, nhóm có thể sử dụng tính năng **Web Previews** để kiểm tra giao diện của từng Pull Request trước khi merge vào nhánh chính.

### 2. Cấu hình biến môi trường để kết nối với backend

LegalAI dùng Next.js. Trong phần **Environment variables** của Amplify Hosting, nhóm cấu hình `RAG_API_URL` với địa chỉ API Gateway của môi trường tương ứng. Khi build, Amplify ghi biến này vào `.env.production` và triển khai thư mục `.next`. Route `/api/rag/chat` đọc biến ở phía máy chủ để chuyển câu hỏi đến backend. [Cấu hình Amplify](https://github.com/ngtiendat1105/Rag/blob/8838a8e/amplify.yml) · [Route chat của Next.js](https://github.com/ngtiendat1105/Rag/blob/8838a8e/src/app/api/rag/chat/route.ts)

Giữ khóa truy cập và mật khẩu ở phía máy chủ. Những giá trị được đóng gói vào mã JavaScript phía trình duyệt, chẳng hạn biến có tiền tố `NEXT_PUBLIC_`, có thể được người dùng đọc. [Biến môi trường trên Amplify](https://docs.aws.amazon.com/amplify/latest/userguide/environment-variables.html)

### 3. Cấu hình tên miền với Amazon Route 53

Sau khi giao diện web hoạt động ổn định, nhóm có thể cấu hình tên miền riêng thông qua Amazon Route 53.

Các bước thực hiện gồm:

* Truy cập ứng dụng trong AWS Amplify Console.
* Chọn **Hosting**, sau đó chọn **Custom domains**.
* Chọn **Add domain** và nhập tên miền đã được quản lý trên Route 53.
* Cấu hình subdomain tương ứng với nhánh `main`.
* Chọn **Amplify managed certificate** và hoàn tất cấu hình.

Amplify hỗ trợ tạo các bản ghi DNS cần thiết và tự động cấp phát, gia hạn chứng chỉ SSL/TLS thông qua **AWS Certificate Manager (ACM)**. Sau khi DNS cập nhật thành công, người dùng có thể truy cập ứng dụng bằng tên miền riêng thông qua HTTPS.

### 4. Luồng hoạt động của hệ thống

Dựa trên sơ đồ kiến trúc bên dưới, quá trình triển khai và sử dụng ứng dụng diễn ra theo 7 bước:

* **Bước 1**: Lập trình viên đẩy mã nguồn lên nhánh `main` của GitHub.
* **Bước 2**: AWS Amplify Hosting tự động build và triển khai phiên bản mới.
* **Bước 3**: Khi người dùng truy cập tên miền, Amazon Route 53 thực hiện phân giải DNS.
* **Bước 4**: Amazon CloudFront phân phối giao diện web đến trình duyệt thông qua HTTPS.
* **Bước 5**: Trình duyệt gửi câu hỏi đến `/api/rag/chat`. Route Next.js chuyển yêu cầu đến Amazon API Gateway.
* **Bước 6**: API Gateway kích hoạt AWS Lambda để xử lý yêu cầu và điều phối quá trình truy xuất dữ liệu.
* **Bước 7**: AWS Lambda gọi mô hình trên Amazon Bedrock để tạo câu trả lời dựa trên thông tin đã truy xuất và trả kết quả về giao diện.

![Triển khai web cho hệ thống RAG với AWS Amplify Hosting và Amazon Route 53](/3-blogsposted/3.1-blog1/Blog1.png)

### 5. Một số lưu ý khi triển khai

Nếu trang web mở được nhưng chatbot không trả lời, nhóm kiểm tra giá trị `RAG_API_URL` của nhánh triển khai, phản hồi của `/api/rag/chat` và nhật ký Lambda để xác định yêu cầu dừng ở đâu.

### Ảnh chụp bài đăng

![Facebook Group Post Screenshot](/3-blogsposted/3.1-blog1/baipost1.png)
![Facebook Group Post Screenshot](/3-blogsposted/3.1-blog1/baipost1.2.png)
![Facebook Group Post Screenshot](/3-blogsposted/3.1-blog1/baipost1.3.png)

### Bài đăng gốc

[Xem bài đăng trên AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/posts/2368330297265262?locale=vi_VN)

### Tài liệu tham khảo

* **AWS Amplify Hosting**: <https://aws.amazon.com/amplify/hosting/>
* **Hướng dẫn cấu hình Custom Domain**: <https://docs.aws.amazon.com/amplify/latest/userguide/custom-domains.html>
* **Hướng dẫn kết nối Amazon Route 53**: <https://docs.aws.amazon.com/amplify/latest/userguide/to-add-a-custom-domain-managed-by-amazon-route-53.html>
