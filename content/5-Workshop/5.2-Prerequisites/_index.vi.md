---
title: "Tạo dự án từ thư mục trống"
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
aliases: ["/5-workshop/5.2-prerequiste/"]
---

## Chuẩn bị công cụ

Dùng Python 3.12 và PowerShell cho phần xử lý tài liệu. Chuẩn bị AWS CLI v2 trước khi gọi Bedrock, Docker Desktop ở chế độ Linux containers để đóng gói Lambda và Node.js 24 cùng npm để xây giao diện. Các lệnh sau bắt đầu ở thư mục bạn muốn lưu dự án.

```powershell
New-Item -ItemType Directory policy-assistant
Set-Location policy-assistant
New-Item -ItemType Directory -Path api, web, web\app
python -m venv .venv
$py = ".\.venv\Scripts\python.exe"
$region = "us-east-1"
```

Từ đây, chạy lệnh tại thư mục gốc `policy-assistant` trừ khi có chỉ dẫn khác. Nếu mở lại PowerShell ở thư mục này, hãy đặt lại biến `$py` và `$region` như trên. Lưu tất cả các tệp văn bản dưới dạng UTF-8.

**`.gitignore`**

```text
.venv/
.env
.env.local
__pycache__/
node_modules/
.next/
out/
*.zip
```

**`api/requirements.txt`**

```text
fastapi>=0.115,<1
mangum>=0.19,<1
boto3>=1.36,<2
httpx>=0.28,<1
python-dotenv>=1,<2
uvicorn>=0.34,<1
```

```powershell
& $py -m pip install -r api\requirements.txt
```

## Thiết lập quyền AWS

Dùng tài khoản thử nghiệm. Cấu hình AWS CLI bằng hồ sơ đăng nhập của bạn rồi chạy lệnh sau để xem danh tính và hồ sơ suy luận Nova Lite. Nếu dùng IAM Identity Center, chọn hồ sơ bằng `$env:AWS_PROFILE` rồi đăng nhập với `aws sso login`.

```powershell
aws sts get-caller-identity
aws bedrock get-inference-profile --inference-profile-identifier us.amazon.nova-lite-v1:0 --region $region --query "{profile:inferenceProfileArn,models:models}"
```

Tạo chính sách trong IAM theo mẫu dưới đây. Thay `ACCOUNT_ID` bằng mã tài khoản trả về ở trên. Đối chiếu ARN của hồ sơ và danh sách `models` với kết quả trong tài khoản. Nếu các vùng đích khác mẫu, cập nhật từng ARN mô hình cho đúng. Gắn chính sách cho danh tính dùng để chạy Python và lưu lại để gắn cho Lambda ở mục 5.4.2.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "bedrock:InvokeModel",
      "Resource": [
        "arn:aws:bedrock:us-east-1::foundation-model/amazon.titan-embed-text-v2:0",
        "arn:aws:bedrock:us-east-1:ACCOUNT_ID:inference-profile/us.amazon.nova-lite-v1:0"
      ]
    },
    {
      "Effect": "Allow",
      "Action": "bedrock:InvokeModel",
      "Resource": [
        "arn:aws:bedrock:us-east-1::foundation-model/amazon.nova-lite-v1:0",
        "arn:aws:bedrock:us-east-2::foundation-model/amazon.nova-lite-v1:0",
        "arn:aws:bedrock:us-west-2::foundation-model/amazon.nova-lite-v1:0"
      ],
      "Condition": {
        "StringEquals": {
          "bedrock:InferenceProfileArn": "arn:aws:bedrock:us-east-1:ACCOUNT_ID:inference-profile/us.amazon.nova-lite-v1:0"
        }
      }
    }
  ]
}
```

Chính sách này chỉ cấp quyền gọi mô hình. Người thực hiện triển khai còn cần quyền tạo tài nguyên của bài và chuyển vai trò thực thi cho Lambda. Xem [cơ chế suy luận liên vùng của Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/geographic-cross-region-inference.html) trước khi gửi dữ liệu.

## Theo dõi chi phí với AWS Budgets

Trước khi gọi mô hình trên Bedrock, mở **Billing and Cost Management → Budgets** và [tạo ngân sách chi phí theo tháng](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-create.html). Chọn số tiền phù hợp với buổi thực hành, đặt ngưỡng cảnh báo và nhập email nhận thông báo. Nếu trạng thái còn là **Pending**, hãy mở thư xác minh và xác nhận địa chỉ.

<figure style="margin: 1.5rem 0; text-align: center;">
  <img class="border" src="../../../5-workshop/5.2-prerequisites/legalai-budgets.png" alt="Ngân sách legalai-demo hiển thị chi phí thực tế 4,09 USD và dự báo 5,94 USD trên mức 10 USD mỗi tháng." loading="lazy" style="width: 100%; height: auto; margin: 0 auto .5rem;">
  <figcaption><em>Hình 5.2.1 · Ngân sách hằng tháng của LegalAI trên AWS Budgets.</em></figcaption>
</figure>

Khi chụp ảnh, chi phí của LegalAI là **4,09 USD** trên ngân sách **10 USD**. AWS dự báo tổng chi phí cả tháng là **5,94 USD**. Tài nguyên vẫn có thể phát sinh phí sau khi AWS gửi cảnh báo qua email.

## Tạo tệp cấu hình

**`api/.env.example`**

```text
BEDROCK_REGION=us-east-1
MODEL_ID=us.amazon.nova-lite-v1:0
QDRANT_URL=https://YOUR-CLUSTER:6333
QDRANT_KEY=YOUR_WRITE_KEY
COLLECTION=handbook_lab_v1
SUPABASE_URL=https://YOUR-PROJECT.supabase.co
SUPABASE_PUBLISHABLE_KEY=YOUR_PUBLISHABLE_KEY
```

```powershell
Copy-Item api\.env.example api\.env
```

Tệp `api/.env` chứa giá trị thực trên máy bạn. Điền thông tin Qdrant ở mục 5.3.2 và Supabase ở mục 5.4.1. Không chép khóa AWS vào tệp. Thư viện boto3 dùng hồ sơ đăng nhập trên máy và vai trò thực thi khi chạy trong Lambda.

**Tiếp theo** · [5.3 · Xây kho tài liệu và bộ hỏi đáp]({{< relref "/5-Workshop/5.3-Knowledge-base" >}})
