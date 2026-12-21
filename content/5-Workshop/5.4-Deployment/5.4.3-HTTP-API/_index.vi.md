---
title: "Kết nối API Gateway"
weight: 3
chapter: false
pre: " <b> 5.4.3. </b> "
aliases: ["/5-workshop/5.4-s3-onprem/5.4.3-test-endpoint/"]
---

## Tạo địa chỉ HTTPS cho Lambda

1. Trong API Gateway ở `us-east-1`, chọn **Create API → HTTP API → Build**. Đặt tên `handbook-lab-http` và tạo tích hợp với hàm `handbook-lab`. Chọn [định dạng sự kiện 2.0](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-lambda.html).
2. Tạo hai tuyến `GET /health` và `POST /api/chat` cùng trỏ tới tích hợp trên. Bỏ tuyến tự sinh không dùng. Để FastAPI kiểm tra phiên bên trong hàm. Kiểm tra quyền API Gateway gọi hàm trong Lambda.
3. Chọn stage `$default` và bật tự động triển khai. Trong phần CORS, cho phép nguồn `http://localhost:3000`, phương thức `GET`, `POST` và tiêu đề `authorization`, `content-type`. [API Gateway sẽ xử lý yêu cầu kiểm tra trước của trình duyệt](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-cors.html).
4. Cấu hình ngưỡng số yêu cầu mỗi giây (rate) và ngưỡng tăng đột biến (burst) cho môi trường thử nghiệm. Sao chép **Invoke URL** và bỏ dấu gạch chéo cuối nếu có. [Giới hạn lưu lượng HTTP API](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-throttling.html)

```powershell
$api = "https://YOUR_API_ID.execute-api.us-east-1.amazonaws.com"
Invoke-RestMethod "$api/health"
Invoke-RestMethod "$api/api/chat" -Method Post -ContentType "application/json" -Body '{"question":"Who approves a shift swap?"}'
```

`GET /health` trả `status: ok`. Yêu cầu `POST /api/chat` trong ví dụ thiếu mã phiên nên PowerShell báo HTTP 401. Nếu trả 404, kiểm tra stage và tên tuyến. Nếu trả 502, xem nhóm log `/aws/lambda/handbook-lab` và xác nhận đường dẫn `main.handler`.

Giữ địa chỉ gốc để cấu hình trang web. Sau khi có địa chỉ Amplify, bạn sẽ thêm nguồn đó vào CORS. CORS chỉ kiểm soát quyền đọc phản hồi của trình duyệt. Phần xác thực ở FastAPI vẫn cần thiết.

**Tiếp theo** · [5.4.4 · Viết giao diện Next.js và đưa lên Amplify]({{< relref "/5-Workshop/5.4-Deployment/5.4.4-Amplify" >}})
