---
title: "Connect API Gateway"
weight: 3
chapter: false
pre: " <b> 5.4.3. </b> "
aliases: ["/5-workshop/5.4-s3-onprem/5.4.3-test-endpoint/"]
---

## Give Lambda an HTTPS endpoint

1. In API Gateway in `us-east-1`, choose **Create API → HTTP API → Build**. Name it `handbook-lab-http` and integrate the `handbook-lab` function using [payload format 2.0](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-lambda.html).
2. Route `GET /health` and `POST /api/chat` to that integration. Remove unused generated routes. Leave session validation to FastAPI inside the function. Check that API Gateway can invoke the function in Lambda permissions.
3. Select the `$default` stage and enable automatic deployment. Under CORS, allow origin `http://localhost:3000`, methods `GET` and `POST`, and headers `authorization` and `content-type`. [API Gateway handles browser preflight requests](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-cors.html).
4. Set the request rate and burst limits for the test environment. Copy the **Invoke URL** without a trailing slash. [HTTP API throttling](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-throttling.html)

```powershell
$api = "https://YOUR_API_ID.execute-api.us-east-1.amazonaws.com"
Invoke-RestMethod "$api/health"
Invoke-RestMethod "$api/api/chat" -Method Post -ContentType "application/json" -Body '{"question":"Who approves a shift swap?"}'
```

`GET /health` returns `status: ok`. The example request to `POST /api/chat` omits the session token, so PowerShell reports HTTP 401. For 404, check the stage and route names. For 502, inspect `/aws/lambda/handbook-lab` and verify the `main.handler` entry point.

Keep the base address for the web client. Add the Amplify origin to CORS once it is available. CORS governs browser access to responses. FastAPI still needs to check the session.

**Next** · [5.4.4 · Build the Next.js website and host it on Amplify]({{< relref "/5-Workshop/5.4-Deployment/5.4.4-Amplify" >}})
