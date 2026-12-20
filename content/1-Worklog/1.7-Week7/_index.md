---
title: "Week 7 - Connecting the frontend to APIs"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

**Dates (DD/MM/YYYY)** 26/10–01/11/2026

### Objective

Trace API data and response states from the frontend.

### Tasks for the week

**Supplementary week** Frontend preparation or follow-up from the worklog outline.

Dates follow the weekly outline. Verified milestones include source links.

| Day | Task | Start date | Completion date | References |
| --- | --- | --- | --- | --- |
| Mon | Map the chat, profile, feedback and document-preview endpoints. | 26/10/2026 | 26/10/2026 | [Legal AI – `/api/rag/chat` Route Handler](https://github.com/ngtiendat1105/Rag/blob/8838a8e/src/app/api/rag/chat/route.ts)<br>[Legal AI – `ragChatService.ts` frontend service](https://github.com/ngtiendat1105/Rag/blob/8838a8e/src/services/ragChatService.ts)<br>[Next.js 14 – Route Handlers](https://nextjs.org/docs/14/app/building-your-application/routing/route-handlers) |
| Tue | Review the response types for answers, citations and preview URLs. | 27/10/2026 | 27/10/2026 | [Legal AI – `ragChatService.ts` frontend service](https://github.com/ngtiendat1105/Rag/blob/8838a8e/src/services/ragChatService.ts)<br>[TypeScript Handbook – Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)<br>[PR #8 · Source panel](https://github.com/ngtiendat1105/Rag/pull/8) |
| Wed | Review HTTP errors and how the UI handles an expired session or unavailable RAG service. | 28/10/2026 | 28/10/2026 | [Legal AI – `/api/rag/chat` Route Handler](https://github.com/ngtiendat1105/Rag/blob/8838a8e/src/app/api/rag/chat/route.ts)<br>[MDN – Fetch, HTTP status handling and cancellation](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) |
| Thu | Plan checks for cancellation, attachments and switching conversations. | 29/10/2026 | 29/10/2026 | [Legal AI – `/api/rag/chat` Route Handler](https://github.com/ngtiendat1105/Rag/blob/8838a8e/src/app/api/rag/chat/route.ts)<br>[MDN – Fetch, HTTP status handling and cancellation](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)<br>[PR #5 · Chat Workspace](https://github.com/ngtiendat1105/Rag/pull/5) |
| Fri | Prepare mock responses for sourced answers, missing fields and network errors. | 30/10/2026 | 30/10/2026 | [Playwright – network request mocking](https://playwright.dev/docs/network)<br>[Legal AI – retrieval and deployment update on 27 October](https://github.com/ngtiendat1105/Rag/commit/d82041b) |

### Outcomes and evidence

- Traced requests from the frontend through the Route Handler to RAG and responses back to chat.
- Identified required and optional data for answers, citations and preview links.
- Prepared checks for expired sessions, missing data, cancellation, attachments and retrying after errors. [Legal AI – retrieval and deployment update on 27 October](https://github.com/ngtiendat1105/Rag/commit/d82041b)
