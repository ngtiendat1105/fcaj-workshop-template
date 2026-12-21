---
title: "Create an empty project"
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
aliases: ["/5-workshop/5.2-prerequiste/"]
---

## Prepare the tools

Use Python 3.12 and PowerShell for document processing. Install AWS CLI v2 before calling Bedrock, Docker Desktop in Linux container mode to package Lambda, and Node.js 24 with npm for the interface. Start in the parent directory where you want the project to live.

```powershell
New-Item -ItemType Directory policy-assistant
Set-Location policy-assistant
New-Item -ItemType Directory -Path api, web, web\app
python -m venv .venv
$py = ".\.venv\Scripts\python.exe"
$region = "us-east-1"
```

Run commands from `policy-assistant` unless instructed otherwise. If you reopen PowerShell there, set `$py` and `$region` again as shown above. Save all text files as UTF-8.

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

## Configure AWS permissions

Use a test account. Configure the AWS CLI with your sign-in profile and run these commands to inspect the identity and Nova Lite inference profile. For IAM Identity Center, select the profile with `$env:AWS_PROFILE` and sign in with `aws sso login`.

```powershell
aws sts get-caller-identity
aws bedrock get-inference-profile --inference-profile-identifier us.amazon.nova-lite-v1:0 --region $region --query "{profile:inferenceProfileArn,models:models}"
```

Create an IAM policy from this example. Replace `ACCOUNT_ID` with the account ID returned above. Compare the profile ARN and `models` list with the values in your account. If destination Regions differ, adjust each model ARN accordingly. Attach the policy to the identity running Python and keep it for the Lambda role in section 5.4.2.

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

This policy covers model calls only. The operator also needs permission to create lab resources and pass the execution role to Lambda. Review [Bedrock cross-Region inference](https://docs.aws.amazon.com/bedrock/latest/userguide/geographic-cross-region-inference.html) before sending data.

## Track costs with AWS Budgets

Before calling a Bedrock model, open **Billing and Cost Management → Budgets** and [create a monthly cost budget](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-create.html). Choose an amount for your lab, set an alert threshold and enter a recipient email address. If the status is **Pending**, open the verification email and confirm the address.

<figure style="margin: 1.5rem 0; text-align: center;">
  <img class="border" src="./legalai-budgets.png" alt="The legalai-demo budget shows $4.09 in actual costs and a $5.94 forecast against a $10 monthly budget." loading="lazy" style="width: 100%; height: auto; margin: 0 auto .5rem;">
  <figcaption><em>Figure 5.2.1 · Monthly budget for LegalAI in AWS Budgets.</em></figcaption>
</figure>

At the time of the screenshot, LegalAI had spent **$4.09** of its **$10** budget. The **$5.94** figure is the forecast for the full month. Email alerts help you track spending. Services can continue to incur charges after you cross the threshold.

## Create the configuration file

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

Store real values locally in `api/.env`. Fill in Qdrant settings in section 5.3.2 and Supabase settings in section 5.4.1. Leave AWS keys out of this file. The boto3 library uses your local sign-in profile and the Lambda execution role in the cloud.

**Next** · [5.3 · Build the knowledge base and answer engine]({{< relref "/5-Workshop/5.3-Knowledge-base" >}})
