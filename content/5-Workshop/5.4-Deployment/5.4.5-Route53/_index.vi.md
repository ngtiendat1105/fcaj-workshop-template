---
title: "Cấu hình tên miền với Amazon Route 53"
weight: 5
chapter: false
pre: " <b> 5.4.5. </b> "
---

## Tên miền của LegalAI

Ảnh bên dưới cho thấy hai bản ghi DNS của LegalAI trỏ đến cùng một bản phân phối CloudFront trong **Route 53 → Hosted zones**. Bản ghi **A** của tên miền gốc có **Alias** là **Yes**. Bản ghi **CNAME** phục vụ `www.legalai.id.vn`.

<figure style="margin: 1.5rem 0; text-align: center;">
  <img class="border" src="../../../../5-workshop/5.4-deployment/5.4.5-route53/legalai-route53.png" alt="Hosted zone legalai.id.vn có bản ghi A Alias cho tên miền gốc và CNAME cho www cùng trỏ đến CloudFront." loading="lazy" style="width: 100%; height: auto; margin: 0 auto .5rem;">
  <figcaption><em>Hình 5.4.5 · Các bản ghi DNS của LegalAI trong Amazon Route 53.</em></figcaption>
</figure>

Các bản ghi MX và TXT liên quan đến email phục vụ luồng đăng nhập ở [mục 5.4.1]({{< relref "/5-Workshop/5.4-Deployment/5.4.1-Identity" >}}). Hãy giữ nguyên chúng khi cấu hình địa chỉ web.

## Kết nối tên miền thử nghiệm

Bước này tùy chọn. Bạn có thể dùng địa chỉ `amplifyapp.com` và chuyển thẳng sang [mục 5.5]({{< relref "/5-Workshop/5.5-Validation" >}}). Nếu đã quản lý một tên miền trong Route 53, hãy chọn một tên miền con chưa sử dụng, ví dụ `lab.example.com`. Thay `example.com` bằng tên miền của bạn.

1. Mở ứng dụng thử nghiệm trong **Amplify Hosting**. Vào **Hosting → Custom domains → Add domain**, chọn tên miền gốc rồi chọn **Configure domain**.
2. Chỉ liên kết tên miền con `lab` với nhánh đã triển khai. Kiểm tra để tránh thay đổi tên miền gốc hoặc `www` đang dùng. Chọn chứng chỉ do Amplify quản lý và nhấn **Add domain**.
3. Đợi [Amplify hoàn tất cấu hình DNS và chứng chỉ](https://docs.aws.amazon.com/amplify/hosting/userguide/to-add-a-custom-domain-managed-by-amazon-route-53.html). Mở **Route 53 → Hosted zones** để đối chiếu bản ghi của `lab` với đích mà Amplify cấp cho ứng dụng của bạn.
4. Thêm địa chỉ HTTPS mới, ví dụ `https://lab.example.com`, vào [danh sách nguồn được phép trong CORS của API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-cors.html). Bỏ dấu gạch chéo cuối và phần đường dẫn.

Mở địa chỉ mới, đăng nhập và gửi câu hỏi về đổi ca. Nếu trang tải được nhưng trình duyệt báo lỗi CORS khi gửi câu hỏi, hãy đối chiếu địa chỉ trên thanh trình duyệt với nguồn đã thêm ở bước 4.

Khi kết thúc bài, gỡ liên kết tên miền con thử nghiệm trong Amplify trước khi xóa ứng dụng. Giữ nguyên hosted zone và các bản ghi dùng chung.

**Tiếp theo** · [5.5 · Kiểm thử và sửa lỗi]({{< relref "/5-Workshop/5.5-Validation" >}})
