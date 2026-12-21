---
title: "Clean up resources"
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

## Finish the workshop

If you only split the documents locally, save the source files and close PowerShell. If you deployed the lab, save the test results and verify the AWS account, Region, resource names and test API ID before cleanup.

```powershell
$region = "us-east-1"
aws sts get-caller-identity
aws apigatewayv2 get-apis --region $region --query "Items[?Name=='handbook-lab-http'].[Name,ApiId]"
aws lambda list-functions --region $region --query "Functions[?FunctionName=='handbook-lab'].FunctionArn"
aws ecr describe-repositories --region $region --query "repositories[?repositoryName=='handbook-lab'].repositoryUri"
```

1. **Amplify and API Gateway.** Remove the test site and API by their recorded IDs. For shared services, remove only the parts dedicated to this exercise.
2. **Lambda and ECR.** Remove the test function first, then its image and dedicated repository. Set retention or delete the function’s CloudWatch log group if no longer needed.
3. **IAM.** Detach lab-specific policies and remove the test role once no resources reference it.
4. **Qdrant.** Remove both the initial and 48-hour test collections. Revoke read and write keys and check whether a dedicated cluster can still incur charges.
5. **Supabase and Resend.** Revoke the dedicated SMTP key and remove the test user. Delete a project only after confirming that it has no shared data. Preserve DNS records used by other services.

Repeat the inventory, review Amplify and external services and check billing once usage updates. Keep `.env.example` files for future builds and clear revoked secrets from your workstation.

**Return to** · [5 · Workshop]({{< relref "/5-Workshop/" >}})
