---
title: "Week 8 - Amplify configuration and OTP flow"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

**Dates (DD/MM/YYYY)** 02/11–08/11/2026

### Objective

Review Next.js deployment on AWS Amplify, backend connectivity and OTP verification on the deployment domain.

### Tasks for the week

**Word journal** Week 5 covers these dates.

Dates follow the weekly outline. Verified milestones include source links.

| Day | Task | Start date | Completion date | References |
| --- | --- | --- | --- | --- |
| Mon | Read `amplify.yml` and review dependency installation, the Next.js SSR build and artifact collection. | 02/11/2026 | 02/11/2026 | [AWS configuration](https://github.com/ngtiendat1105/Rag/commit/1565679)<br>[AWS Amplify · build settings](https://docs.aws.amazon.com/amplify/hosting/userguide/build-settings.html)<br>[AWS Amplify · Next.js SSR](https://docs.aws.amazon.com/amplify/hosting/userguide/server-side-rendering-amplify.html) |
| Tue | Review the team’s 3 November deployment update and the OTP origin issue on Amplify. | 03/11/2026 | 03/11/2026 | [AWS configuration](https://github.com/ngtiendat1105/Rag/commit/1565679)<br>[OTP origin fix](https://github.com/ngtiendat1105/Rag/commit/bd79a8b) |
| Wed | Review environment settings for authentication and frontend connectivity to the RAG backend. | 04/11/2026 | 04/11/2026 | [AWS Amplify · environment variables](https://docs.aws.amazon.com/amplify/hosting/userguide/environment-variables.html)<br>[AWS configuration](https://github.com/ngtiendat1105/Rag/commit/1565679) |
| Thu | Plan checks for OTP sending, verification and backend connectivity on the deployment domain. | 05/11/2026 | 05/11/2026 | [OTP origin fix](https://github.com/ngtiendat1105/Rag/commit/bd79a8b)<br>[AWS Amplify · Next.js SSR](https://docs.aws.amazon.com/amplify/hosting/userguide/server-side-rendering-amplify.html) |
| Fri | Compile post-build checks for Amplify configuration, navigation and chat. | 06/11/2026 | 06/11/2026 | [AWS Amplify · build settings](https://docs.aws.amazon.com/amplify/hosting/userguide/build-settings.html)<br>[AWS Amplify · Next.js SSR](https://docs.aws.amazon.com/amplify/hosting/userguide/server-side-rendering-amplify.html) |

### Outcomes and evidence

- Understood the Amplify build flow and environment settings to review for authentication, APIs and the RAG backend. [AWS Amplify · build settings](https://docs.aws.amazon.com/amplify/hosting/userguide/build-settings.html) · [AWS Amplify · environment variables](https://docs.aws.amazon.com/amplify/hosting/userguide/environment-variables.html)
- Reviewed the team’s 3 November OTP origin fix and prepared authentication checks for the deployment domain. [OTP origin fix](https://github.com/ngtiendat1105/Rag/commit/bd79a8b)
- Prepared build and route checks. The `.next` fix is documented in web week 10, on 17 November. [PR #6 · Amplify build](https://github.com/ngtiendat1105/Rag/pull/6)
