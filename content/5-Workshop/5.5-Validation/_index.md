---
title: "Test and troubleshoot"
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
aliases: ["/5-workshop/5.5-policy/"]
---

## Check the complete path from document to screen

Record each question, response, selected passage and elapsed time. Repeat the same prompt with `api/rag.py` and the website. If results differ, compare the collection, AWS Region and model ID in the two environments.

| Test | Pass criterion |
|---|---|
| Request without a session token | API returns 401 before calling Titan |
| I requested a shift swap 26 hours in advance. Has my schedule changed? | Cites section 1 and explains that the request was on time and the schedule changes only after the supervisor confirms |
| Where do I submit leave requests? | Section 2, Human Resources and the staff portal |
| Tôi mất thẻ, báo ai? | Section 3 and Security |
| How many shifts may I swap each month? | Insufficient evidence because the handbook gives no limit |

**Test a policy update.** In a copy of the fictional handbook, change 24 hours to 48 hours in both languages. Choose a fresh collection, rerun `api/index.py` and update the application settings and read permissions as needed. Restart the local server or wait for Lambda to update. Repeat the 26-hour question. This time the reply should flag insufficient notice. Open the source to verify the 48-hour version.

## Locate the failing step

| Symptom | What to check |
|---|---|
| Missing email or a link instead of a code | Check the account, email template token, sender domain and Resend logs |
| 401 after sign-in | Confirm both sides use the same Supabase project, sign in again and check the Bearer header |
| PowerShell works but the browser fails | Inspect CORS origins, the URL used at build time and the OPTIONS request in Network |
| 502 or timeout | Read the exception type in CloudWatch. Run retrieval and generation separately on your workstation to distinguish Qdrant problems from Bedrock permission errors |
| Incorrect answer with a citation | Compare both `search` results with the question. If the right passage was retrieved, check the Nova instructions and its handling of missing evidence |

Mark the test as failed if the answer adds a condition missing from the passage, even when it cites the correct title. Keep session tokens and service keys in the runtime environment.

**Next** · [5.6 · Clean up resources]({{< relref "/5-Workshop/5.6-Cleanup" >}})
