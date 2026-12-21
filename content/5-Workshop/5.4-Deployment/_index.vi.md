---
title: "Đưa trợ lý lên web"
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
aliases: ["/5-workshop/5.4-s3-onprem/"]
---

## Triển khai trợ lý hỏi đáp

<img src="../../../5-workshop/5.4-deployment/deploy-vi.svg" alt="Docker, ECR và Lambda trước API Gateway, Next.js và Amplify.">

Thiết lập đăng nhập trước, sau đó triển khai API và giao diện theo thứ tự trên sơ đồ. Khi người dùng đặt câu hỏi, trang tải từ Amplify sẽ gửi yêu cầu trực tiếp đến API Gateway.

- [5.4.1 · Xây luồng đăng nhập OTP]({{< relref "/5-Workshop/5.4-Deployment/5.4.1-Identity" >}})
- [5.4.2 · Viết FastAPI và triển khai Lambda]({{< relref "/5-Workshop/5.4-Deployment/5.4.2-Lambda" >}})
- [5.4.3 · Kết nối API Gateway]({{< relref "/5-Workshop/5.4-Deployment/5.4.3-HTTP-API" >}})
- [5.4.4 · Viết giao diện Next.js và đưa lên Amplify]({{< relref "/5-Workshop/5.4-Deployment/5.4.4-Amplify" >}})
- [5.4.5 · Cấu hình tên miền với Amazon Route 53 (tùy chọn)]({{< relref "/5-Workshop/5.4-Deployment/5.4.5-Route53" >}})

## Phân chia thông tin cấu hình

| Thành phần | Thông tin cần dùng |
|---|---|
| Máy nạp tài liệu | Khóa ghi Qdrant và hồ sơ AWS có quyền gọi Titan |
| Supabase Auth | Khóa gửi thư Resend đặt trong cấu hình SMTP |
| Lambda | Vai trò AWS, khóa đọc Qdrant, tên collection, thông tin Bedrock và địa chỉ cùng khóa công khai Supabase |
| Trang web tĩnh | Địa chỉ API, URL Supabase và khóa công khai của dự án |

Để thử toàn bộ trên máy trước, thực hiện mục 5.4.1 và phần chạy FastAPI của 5.4.2 rồi viết giao diện ở 5.4.4 với địa chỉ `http://localhost:8000`. Chế độ này vẫn gọi Bedrock, Qdrant và Supabase.
