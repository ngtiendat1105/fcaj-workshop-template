---
title: "Publish the assistant"
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
aliases: ["/5-workshop/5.4-s3-onprem/"]
---

## Connect the components

<img src="./deploy-en.svg" alt="Deploy Docker, ECR and Lambda before API Gateway, Next.js and Amplify.">

Set up sign-in first, then deploy the API and web interface in the order shown in the diagram. When a user asks a question, the page served by Amplify sends the request directly to API Gateway.

- [5.4.1 · Set up email sign-in]({{< relref "/5-Workshop/5.4-Deployment/5.4.1-Identity" >}})
- [5.4.2 · Build FastAPI and deploy Lambda]({{< relref "/5-Workshop/5.4-Deployment/5.4.2-Lambda" >}})
- [5.4.3 · Connect API Gateway]({{< relref "/5-Workshop/5.4-Deployment/5.4.3-HTTP-API" >}})
- [5.4.4 · Build the Next.js website and host it on Amplify]({{< relref "/5-Workshop/5.4-Deployment/5.4.4-Amplify" >}})
- [5.4.5 · Configure a custom domain with Amazon Route 53 (optional)]({{< relref "/5-Workshop/5.4-Deployment/5.4.5-Route53" >}})

## Decide where configuration belongs

| Component | Configuration |
|---|---|
| Ingestion workstation | Qdrant write key and an AWS profile with access to Titan |
| Supabase Auth | Resend sending key in SMTP settings |
| Lambda | AWS role, Qdrant read key, collection name, Bedrock settings, Supabase URL and publishable key |
| Static website | API endpoint, Supabase URL and project publishable key |

To try the full interface locally first, finish section 5.4.1 and the local FastAPI portion of 5.4.2, then build the interface in 5.4.4 with `http://localhost:8000`. This path still calls Bedrock, Qdrant and Supabase.
