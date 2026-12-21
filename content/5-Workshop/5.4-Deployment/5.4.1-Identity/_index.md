---
title: "Set up email sign-in"
weight: 1
chapter: false
pre: " <b> 5.4.1. </b> "
aliases: ["/5-workshop/5.4-s3-onprem/5.4.1-prepare/"]
---

## Restrict who can sign in

1. Create an isolated Supabase project and enable the Email provider in Authentication. Under Users, create a test user with a mailbox you control and confirm that account. Disable public sign-ups and anonymous sign-ins. Every confirmed email account in this project can read the same handbook.
2. Copy the **Project URL** and **Publishable key** from the project connection settings into `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY` in `api/.env`. Use only the [publishable key](https://supabase.com/docs/guides/getting-started/api-keys) in the web client.
3. In the **Magic Link or OTP** email template, add the line below so recipients can enter the code on the site. If you later enable sign-ups, update the confirmation template too.

```html
<p>OTP {{ .Token }}</p>
```

## Connect Resend for delivery

In Resend, add the sending domain and publish the DNS records shown for that domain. After verification, create a sending-only key. Enable [custom SMTP in Supabase](https://supabase.com/docs/guides/auth/auth-smtp) and enter the following values.

| Field | Value |
|---|---|
| Host | `smtp.resend.com` |
| Port | `465` |
| Username | `resend` |
| Password | Resend sending key |
| Sender email | Address on the verified domain |

For an initial test with a Supabase team member’s address, you can use the default mail service within the project’s limits. Configure custom SMTP for other recipients.

## Connect sign-in to the API

In section 5.4.4, the browser calls `signInWithOtp` for an existing account and then `verifyOtp` to obtain a token. In the next section, FastAPI checks that token with Supabase before retrieving documents. See the [email OTP guide](https://supabase.com/docs/guides/auth/auth-email-passwordless).

**Next** · [5.4.2 · Build FastAPI and deploy Lambda]({{< relref "/5-Workshop/5.4-Deployment/5.4.2-Lambda" >}})
