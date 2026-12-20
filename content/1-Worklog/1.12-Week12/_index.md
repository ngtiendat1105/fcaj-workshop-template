---
title: "Week 12 - Testing and preparing the Legal AI handoff"
date: 2026-11-30
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

**Dates (DD/MM/YYYY)** 30/11–05/12/2026

### Objective

Review and test the interface, and consolidate technical notes, the Proposal, Workshop, architecture and handoff evidence.

### Tasks for the week

**Word journal** Week 8 covers these dates.

Dates follow the weekly outline. Verified milestones include source links.

| Day | Task | Start date | Completion date | References |
| --- | --- | --- | --- | --- |
| Mon | Sync `main` into `dev`. PR #11 was merged into `main`. | 30/11/2026 | 30/11/2026 | [Legal AI – `main` to `dev` sync on 30 November](https://github.com/ngtiendat1105/Rag/commit/c205760)<br>[PR #11 · Branch merge](https://github.com/ngtiendat1105/Rag/pull/11)<br>[Legal AI – revert branch commit on 30 November](https://github.com/ngtiendat1105/Rag/commit/b0b4f45) |
| Tue | Fix per-message feedback and check Like/Dislike with a mocked API.<br>Refine the homepage and six-digit OTP interface, countdown and messages. | 01/12/2026 | 01/12/2026 | [PR #13 · Feedback fix](https://github.com/ngtiendat1105/Rag/pull/13)<br>[Legal AI – homepage and OTP polish on 1 December](https://github.com/ngtiendat1105/Rag/commit/127ab498e9f529d867589f8e4c4730429d1efc23)<br>[Legal AI – OTP verification transition update on 1 December](https://github.com/ngtiendat1105/Rag/commit/8838a8eebbcd8bed07a6b2d5459868e1172b8e6c)<br>[Amplify Preview](https://github.com/ngtiendat1105/Rag/pull/13#issuecomment-7305813500) |
| Wed | Summarize local Next.js setup and the frontend → API → RAG flow. | 02/12/2026 | 02/12/2026 | [Legal AI – README, structure and setup](https://github.com/ngtiendat1105/Rag#legal-ai)<br>[Legal AI – `package.json` and dependency versions](https://github.com/ngtiendat1105/Rag/blob/8838a8e/package.json)<br>[Legal AI – `/api/rag/chat` Route Handler](https://github.com/ngtiendat1105/Rag/blob/8838a8e/src/app/api/rag/chat/route.ts)<br>[Legal AI – initial email OTP and interface commit on 6 October](https://github.com/ngtiendat1105/Rag/commit/848c96a) |
| Thu | Prepare the demo and checks for sign-in, OTP, chat, citations and feedback. | 03/12/2026 | 03/12/2026 | [PR #5 · Chat Workspace](https://github.com/ngtiendat1105/Rag/pull/5)<br>[PR #8 · Source panel](https://github.com/ngtiendat1105/Rag/pull/8)<br>[PR #9 · UI updates](https://github.com/ngtiendat1105/Rag/pull/9)<br>[PR #13 · Feedback fix](https://github.com/ngtiendat1105/Rag/pull/13) |
| Fri | Align the Proposal, Workshop and architecture diagram with the frontend scope. | 04/12/2026 | 04/12/2026 | [FCAJ – Workshop and Daily Worklog requirements](https://hcm-rules.awsfcaj.com/3-project/)<br>[Legal AI – deployment documentation and frontend/backend flow](https://github.com/ngtiendat1105/Rag/blob/main/deployment/README.md)<br>[PR #11 · Branch merge](https://github.com/ngtiendat1105/Rag/pull/11)<br>[PR #13 · Feedback fix](https://github.com/ngtiendat1105/Rag/pull/13) |
| Sat | Collect PRs, commits, test cases and handoff documents. | 05/12/2026 | 05/12/2026 | [FCAJ – Workshop and Daily Worklog requirements](https://hcm-rules.awsfcaj.com/3-project/)<br>[Legal AI – README, structure and setup](https://github.com/ngtiendat1105/Rag#legal-ai)<br>[GitHub Docs – pull requests and change history](https://docs.github.com/en/pull-requests/reference/pull-requests) |

### Outcomes and evidence

- Compiled frontend setup notes, a sign-in-to-citations demo and the PR evidence for handoff.
- The per-message feedback fix reached `main`. Like/Dislike and retry were tested with a mocked API. The PR’s Amplify Preview reported a build failure. [PR #13 · Feedback fix](https://github.com/ngtiendat1105/Rag/pull/13)
- Two `dev` commits record the homepage and six-digit OTP refinements, including resend timing and verification transitions. [Legal AI – homepage and OTP polish on 1 December](https://github.com/ngtiendat1105/Rag/commit/127ab498e9f529d867589f8e4c4730429d1efc23) · [Legal AI – OTP verification transition update on 1 December](https://github.com/ngtiendat1105/Rag/commit/8838a8eebbcd8bed07a6b2d5459868e1172b8e6c)
