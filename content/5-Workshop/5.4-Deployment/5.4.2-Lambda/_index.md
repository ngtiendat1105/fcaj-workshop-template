---
title: "Build FastAPI and deploy Lambda"
weight: 2
chapter: false
pre: " <b> 5.4.2. </b> "
aliases: ["/5-workshop/5.4-s3-onprem/5.4.2-create-interface-enpoint/"]
---

## Implement two API routes

Create the application below. Mangum converts an AWS HTTP event into a request FastAPI understands. During local testing, browser requests come from `http://localhost:3000`. The server passes questions to `answer` only after validating the session.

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

Open `http://localhost:8000/docs`. Check that `GET /health` returns HTTP 200. Submit a valid question to `POST /api/chat` without an `Authorization` header and check for HTTP 401. Keep the server running for local web testing. Use a second PowerShell window at the project root for the following steps.

## Package the query service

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

Only the three query modules go into the image. Source documents, credentials and ingestion tools stay outside. Start Docker Desktop and consult the [Lambda Python image guide](https://docs.aws.amazon.com/lambda/latest/dg/python-image.html) for architecture details.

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

## Create the function and grant permissions

In IAM, create `handbook-lab-role` for Lambda. Attach `AWSLambdaBasicExecutionRole` for logging and the Bedrock policy from 5.2. Continue in the same PowerShell window used to push the image.

```powershell
$role = aws iam get-role --role-name handbook-lab-role --query Role.Arn --output text
aws lambda create-function --function-name $name --package-type Image --code "ImageUri=$image" --role $role --architectures x86_64 --memory-size 1024 --timeout 28 --region $region --query FunctionArn
aws lambda wait function-active-v2 --function-name $name --region $region
```

Under Lambda → Configuration → Environment variables, fill in the seven names from `api/.env.example` with your actual values, replacing `QDRANT_KEY` with a read-only key for the collection. Leave static AWS keys out of the function. Wait for the configuration update before connecting HTTP.

## Check the function in AWS Lambda

Open the Lambda function list in `us-east-1`, find `handbook-lab` and check the **Package type** column. **Image** indicates that the function uses the container image you pushed to Amazon ECR.

<figure style="margin: 1.5rem 0; text-align: center;">
  <img class="border" src="./legalai-lambda.png" alt="The AWS Lambda function list shows legalai-rag with the Image package type." loading="lazy" style="width: 100%; height: auto; margin: 0 auto .5rem;">
  <figcaption><em>Figure 5.4.2 · LegalAI uses <code>legalai-rag</code> to handle RAG requests. The workshop function is named <code>handbook-lab</code>.</em></figcaption>
</figure>

**Next** · [5.4.3 · Connect API Gateway]({{< relref "/5-Workshop/5.4-Deployment/5.4.3-HTTP-API" >}})
