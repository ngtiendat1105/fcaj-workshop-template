---
title: "Viết FastAPI và triển khai Lambda"
weight: 2
chapter: false
pre: " <b> 5.4.2. </b> "
aliases: ["/5-workshop/5.4-s3-onprem/5.4.2-create-interface-enpoint/"]
---

## Viết hai tuyến API

Tạo ứng dụng dưới đây. Mangum chuyển sự kiện HTTP của AWS thành yêu cầu mà FastAPI có thể đọc. Khi thử trên máy, trình duyệt gọi API từ `http://localhost:3000`. Máy chủ chỉ chuyển câu hỏi sang hàm `answer` khi phiên đăng nhập hợp lệ.

**`api/main.py`**

```python
import logging
import os
import httpx
from fastapi import FastAPI, Header, HTTPException
from fastapi.middleware.cors import CORSMiddleware
from mangum import Mangum
from pydantic import BaseModel, Field
from rag import answer

app = FastAPI()
app.add_middleware(CORSMiddleware, allow_origins=["http://localhost:3000"],
                   allow_methods=["POST"], allow_headers=["Authorization", "Content-Type"])


class Query(BaseModel):
    question: str = Field(min_length=2, max_length=500)


@app.get("/health")
def health():
    return {"status": "ok"}


@app.post("/api/chat")
def chat(body: Query, authorization: str = Header(default="")):
    if not authorization.startswith("Bearer "):
        raise HTTPException(401, "Sign in first")
    try:
        user = httpx.get(os.environ["SUPABASE_URL"].rstrip("/") + "/auth/v1/user",
                         headers={"apikey": os.environ["SUPABASE_PUBLISHABLE_KEY"],
                                  "Authorization": authorization}, timeout=4)
    except httpx.HTTPError:
        raise HTTPException(503, "Auth unavailable")
    if user.status_code in (401, 403):
        raise HTTPException(401, "Sign in again")
    if user.status_code != 200:
        raise HTTPException(503, "Check Auth")
    if not user.json().get("email_confirmed_at"):
        raise HTTPException(403, "Verified email required")
    question = body.question.strip()
    if len(question) < 2:
        raise HTTPException(422, "Question too short")
    try:
        return answer(question)
    except Exception as err:
        logging.error("RAG failure: %s", type(err).__name__)
        raise HTTPException(502, "Check retrieval and model access")


handler = Mangum(app, lifespan="off")
```

```powershell
& $py -m uvicorn main:app --app-dir api --host 127.0.0.1 --port 8000
```

Mở `http://localhost:8000/docs`. Kiểm tra `GET /health` trả HTTP 200. Gửi một câu hỏi hợp lệ vào `POST /api/chat` với tiêu đề `Authorization` để trống và kiểm tra API trả HTTP 401. Giữ máy chủ chạy nếu đang thử giao diện trên máy. Dùng cửa sổ PowerShell mới ở thư mục gốc cho phần sau.

## Đóng gói riêng phần xử lý

**`api/.dockerignore`**

```text
*
!Dockerfile
!requirements.txt
!main.py
!rag.py
!store.py
```

**`api/Dockerfile`**

```dockerfile
FROM public.ecr.aws/lambda/python:3.12
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt --target ${LAMBDA_TASK_ROOT}
COPY main.py rag.py store.py ${LAMBDA_TASK_ROOT}/
CMD ["main.handler"]
```

Chỉ đưa ba mô-đun phục vụ truy vấn vào image. Tài liệu gốc, khóa và công cụ ghi dữ liệu nằm ngoài image. Khởi động Docker Desktop và dùng [hướng dẫn image Python cho Lambda](https://docs.aws.amazon.com/lambda/latest/dg/python-image.html) để kiểm tra kiến trúc khi cần.

```powershell
$region = "us-east-1"
$name = "handbook-lab"
$account = aws sts get-caller-identity --query Account --output text
$registry = "$account.dkr.ecr.$region.amazonaws.com"
$image = "$registry/${name}:v1"
aws ecr create-repository --repository-name $name --region $region
aws ecr get-login-password --region $region | docker login --username AWS --password-stdin $registry
docker buildx build --platform linux/amd64 --provenance=false -t $image --push ./api
```

## Tạo hàm và cấp quyền

Trong IAM, tạo vai trò `handbook-lab-role` cho dịch vụ Lambda. Gắn `AWSLambdaBasicExecutionRole` để ghi nhật ký và chính sách Bedrock đã tạo ở 5.2. Dùng cùng cửa sổ PowerShell đã đẩy image.

```powershell
$role = aws iam get-role --role-name handbook-lab-role --query Role.Arn --output text
aws lambda create-function --function-name $name --package-type Image --code "ImageUri=$image" --role $role --architectures x86_64 --memory-size 1024 --timeout 28 --region $region --query FunctionArn
aws lambda wait function-active-v2 --function-name $name --region $region
```

Trong Lambda → Configuration → Environment variables, nhập bảy biến theo tệp `api/.env.example` với giá trị đã điền, nhưng thay `QDRANT_KEY` bằng khóa chỉ đọc cho collection đã tạo. Không khai báo khóa AWS tĩnh. Đợi cấu hình cập nhật xong rồi chuyển sang bước kết nối HTTP.

## Kiểm tra hàm trên AWS Lambda

Mở danh sách hàm Lambda tại `us-east-1`, tìm `handbook-lab` và kiểm tra cột **Package type**. Giá trị **Image** cho biết hàm dùng container image mà bạn đã đẩy lên Amazon ECR.

<figure style="margin: 1.5rem 0; text-align: center;">
  <img class="border" src="../../../../5-workshop/5.4-deployment/5.4.2-lambda/legalai-lambda.png" alt="Danh sách hàm trên AWS Lambda hiển thị legalai-rag với kiểu đóng gói Image." loading="lazy" style="width: 100%; height: auto; margin: 0 auto .5rem;">
  <figcaption><em>Hình 5.4.2 · Dự án LegalAI dùng hàm <code>legalai-rag</code> để xử lý yêu cầu RAG. Bài thực hành đặt tên hàm là <code>handbook-lab</code>.</em></figcaption>
</figure>

**Tiếp theo** · [5.4.3 · Kết nối API Gateway]({{< relref "/5-Workshop/5.4-Deployment/5.4.3-HTTP-API" >}})
