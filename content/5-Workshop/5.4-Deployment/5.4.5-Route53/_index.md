---
title: "Configure a custom domain with Amazon Route 53"
weight: 5
chapter: false
pre: " <b> 5.4.5. </b> "
---

## How LegalAI routes web traffic

The screenshot below shows two LegalAI records pointing to the same CloudFront distribution in **Route 53 → Hosted zones**. The **A** record for the root domain has **Alias** set to **Yes**. The **CNAME** record serves `www.legalai.id.vn`.

<figure style="margin: 1.5rem 0; text-align: center;">
  <img class="border" src="./legalai-route53.png" alt="The legalai.id.vn hosted zone shows an A alias at the root and a CNAME for www pointing to the same CloudFront distribution." loading="lazy" style="width: 100%; height: auto; margin: 0 auto .5rem;">
  <figcaption><em>Figure 5.4.5 · DNS records for LegalAI in Amazon Route 53.</em></figcaption>
</figure>

The email-related MX and TXT records support the sign-in flow in [section 5.4.1]({{< relref "/5-Workshop/5.4-Deployment/5.4.1-Identity" >}}). Leave those records in place when configuring the website.

## Connect a test subdomain

This step is optional. You can keep the `amplifyapp.com` URL and go straight to [section 5.5]({{< relref "/5-Workshop/5.5-Validation" >}}). If you already manage a domain in Route 53, choose an unused subdomain such as `lab.example.com`. Replace `example.com` with your own domain.

1. Open the test app in **Amplify Hosting**. Go to **Hosting → Custom domains → Add domain**, select your root domain and choose **Configure domain**.
2. Map only the `lab` subdomain to the deployed branch. Check that the changes leave existing root and `www` mappings intact. Select the Amplify managed certificate and choose **Add domain**.
3. Wait for [Amplify to finish DNS and certificate setup](https://docs.aws.amazon.com/amplify/hosting/userguide/to-add-a-custom-domain-managed-by-amazon-route-53.html). In **Route 53 → Hosted zones**, compare the record for `lab` with the target Amplify assigned to your app.
4. Add the new HTTPS origin, such as `https://lab.example.com`, to [the allowed origins in API Gateway CORS settings](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-cors.html). Omit the path and trailing slash.

Open the new URL, sign in and ask about shift swaps. If the page loads but the browser reports a CORS error when you submit the question, compare the origin in the address bar with the one you added in step 4.

When you finish the lab, disconnect the test subdomain in Amplify before deleting the app. Keep the hosted zone and any shared records.

**Next** · [5.5 · Test and troubleshoot]({{< relref "/5-Workshop/5.5-Validation" >}})
