---
title: "Dọn dẹp tài nguyên"
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

## Kết thúc bài thực hành

Nếu chỉ chạy bước tách tài liệu, hãy lưu mã và đóng PowerShell. Nếu đã triển khai, lưu kết quả kiểm thử rồi đối chiếu tài khoản AWS, Region, tên tài nguyên và ID của API thử nghiệm trước khi xóa.

```powershell
$region = "us-east-1"
aws sts get-caller-identity
aws apigatewayv2 get-apis --region $region --query "Items[?Name=='handbook-lab-http'].[Name,ApiId]"
aws lambda list-functions --region $region --query "Functions[?FunctionName=='handbook-lab'].FunctionArn"
aws ecr describe-repositories --region $region --query "repositories[?repositoryName=='handbook-lab'].repositoryUri"
```

1. **Amplify và API Gateway.** Xóa ứng dụng thử và API theo đúng mã đã ghi. Nếu dùng chung dịch vụ, chỉ gỡ phần dành riêng cho buổi học.
2. **Lambda và ECR.** Gỡ hàm thử nghiệm trước, sau đó xóa image và kho riêng. Đặt thời hạn lưu hoặc xóa nhóm CloudWatch Logs của hàm nếu không cần giữ.
3. **IAM.** Gỡ chính sách cấp riêng cho bài, xóa vai trò thử nghiệm khi không còn tài nguyên tham chiếu.
4. **Qdrant.** Dọn cả collection ban đầu lẫn bản thử 48 giờ. Thu hồi khóa đọc, khóa ghi và kiểm tra xem cụm riêng còn phát sinh phí không.
5. **Supabase và Resend.** Thu hồi khóa SMTP riêng và xóa tài khoản thử. Chỉ xóa dự án khi chắc chắn không có dữ liệu dùng chung. Giữ các bản ghi DNS dùng cho dịch vụ khác.

Chạy lại lệnh kiểm kê, kiểm tra Amplify và các dịch vụ bên ngoài rồi xem báo cáo chi phí khi dữ liệu cập nhật. Bạn có thể giữ các tệp mẫu `.env.example` để tái tạo hệ thống và xóa giá trị bí mật trên máy sau khi thu hồi.

**Quay lại** · [5 · Workshop]({{< relref "/5-Workshop/" >}})
