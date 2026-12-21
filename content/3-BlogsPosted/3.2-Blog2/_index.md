---
title: "Blog 2"
date: 2026-11-18
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# GRANTING AWS LAMBDA PERMISSIONS TO INVOKE AMAZON BEDROCK: UNDERSTANDING LEAST PRIVILEGE THROUGH A RAG APPLICATION

When exploring how to build a Q&A application on AWS, AWS Lambda often acts as the central service connecting multiple components. The function receives user queries from API Gateway, invokes an embedding model to vectorize the text, searches for relevant data in a vector database, and calls a language model on Amazon Bedrock to generate the final answer.

### 1. What the Lambda Execution Role Grants

Every AWS Lambda function has an **execution role** in IAM. This role defines which AWS resources Lambda is permitted to access at runtime. Because Lambda retrieves temporary security credentials directly from this role via AWS STS, the application does not need to store static Access Keys inside source code or environment variables.

A **trust policy** allows the Lambda service (`lambda.amazonaws.com`) to assume the role. The **permission policies** specify the actions Lambda can take and the resources it can access.

### 2. Scoping Bedrock Permissions Based on Actual Needs

For least-privilege access, grant the Bedrock actions and resources the function needs to invoke **Titan Text Embeddings V2** and **Amazon Nova Lite**. When using an inference profile, account for the profile and its destination Regions. [AWS documentation on inference profiles](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles-support.html)

When reviewing permissions, ask three key questions:

* Does Lambda need to **invoke the model synchronously** (`bedrock:InvokeModel`) or **stream responses** (`bedrock:InvokeModelWithResponseStream`)?
* Which **exact foundation models** does the application actually use?
* In which **AWS Region** does Lambda call the model, and is it invoked directly or through an **inference profile**?

Answering these questions determines the exact actions and resource ARNs to allow in the IAM policy. If using a cross-Region inference profile, permission scopes must account for both the profile and the destination regions where requests may be routed.

### 3. Separating Logging Permissions and Debugging `AccessDeniedException`

Beyond invoking Bedrock, Lambda needs to send execution logs to **Amazon CloudWatch Logs** so developers can trace execution steps, failed calls, and error messages. Logging permissions should be kept separate from model invocation permissions; AWS provides the managed policy `AWSLambdaBasicExecutionRole` (`logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents`) to cover standard logging needs.

After configuration, test each step of the application and inspect the logs. If an `AccessDeniedException` occurs, check the role attached to Lambda, the denied action, the target model or inference profile ARN, and the active Region. Broadening permissions to full Bedrock access just to bypass an error obscures what permissions the application genuinely requires.

![Granting AWS Lambda Permissions to Invoke Amazon Bedrock under Least Privilege](/3-blogsposted/3.2-blog2/blog2.png)

### Community Post Screenshots

![Facebook Group Post Screenshot](/3-blogsposted/3.2-blog2/2.1.jpg)
![Facebook Group Post Screenshot](/3-blogsposted/3.2-blog2/2.2.jpg)

### Original Post

[View the post on AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/posts/2368151937283098?locale=vi_VN)

### References

* **Lambda Execution Role**: <https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html>
* **Amazon Bedrock and IAM Security**: <https://docs.aws.amazon.com/bedrock/latest/userguide/security_iam_service-with-iam.html>
* **Lambda and CloudWatch Logs**: <https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html>
* **Titan Text Embeddings V2 Model Card**: <https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-titan-text-embeddings-v2.html>
* **Amazon Nova Lite Model Card**: <https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-lite.html>
* **IAM Permissions for Cross-Region Inference**: <https://docs.aws.amazon.com/bedrock/latest/userguide/geographic-cross-region-inference.html>
