---
title: "Week 11 - UI/UX testing"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

**Dates (DD/MM/YYYY)** 23/11–29/11/2026

### Objective

Prepare UI/UX checks for the key user journeys.

### Tasks for the week

**Supplementary week** Frontend preparation or follow-up from the worklog outline.

Dates follow the weekly outline. Verified milestones include source links.

| Day | Task | Start date | Completion date | References |
| --- | --- | --- | --- | --- |
| Mon | Plan mobile, tablet and desktop coverage for chat, history and sources. | 23/11/2026 | 23/11/2026 | [Playwright – emulation and viewport settings](https://playwright.dev/docs/emulation)<br>[PR #5 · Chat Workspace](https://github.com/ngtiendat1105/Rag/pull/5)<br>[PR #9 · UI updates](https://github.com/ngtiendat1105/Rag/pull/9)<br>[W3C – WCAG 2.2, contrast, reflow and keyboard](https://www.w3.org/TR/WCAG22/) |
| Tue | Plan sign-in, invalid OTP, resend and successful verification cases. | 24/11/2026 | 24/11/2026 | [Playwright – network request mocking](https://playwright.dev/docs/network)<br>[Playwright – assertions and observable outcomes](https://playwright.dev/docs/test-assertions)<br>[PR #9 · UI updates](https://github.com/ngtiendat1105/Rag/pull/9) |
| Wed | Plan chat checks for sending, stopping, retrying, opening and copying sources. | 25/11/2026 | 25/11/2026 | [PR #5 · Chat Workspace](https://github.com/ngtiendat1105/Rag/pull/5)<br>[PR #8 · Source panel](https://github.com/ngtiendat1105/Rag/pull/8)<br>[Playwright – assertions and observable outcomes](https://playwright.dev/docs/test-assertions) |
| Thu | Review keyboard operation, light/dark themes and reduced motion. | 26/11/2026 | 26/11/2026 | [W3C – WCAG 2.2, contrast, reflow and keyboard](https://www.w3.org/TR/WCAG22/)<br>[W3C WAI APG – modal dialog and focus management](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/)<br>[MDN – `prefers-reduced-motion`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion)<br>[PR #9 · UI updates](https://github.com/ngtiendat1105/Rag/pull/9) |
| Fri | Standardize issue reports with reproduction steps, viewport and observed results. | 27/11/2026 | 27/11/2026 | [Playwright – assertions and observable outcomes](https://playwright.dev/docs/test-assertions)<br>[GitHub Docs – pull requests and change history](https://docs.github.com/en/pull-requests/reference/pull-requests)<br>[PR #13 · Feedback fix](https://github.com/ngtiendat1105/Rag/pull/13) |

### Outcomes and evidence

- Prepared a regression checklist for login, OTP, asking and stopping a question, opening sources and submitting feedback.
- Identified desktop and mobile checks for Tab order, focus restoration and reduced motion.
- Linked the UI checks to PR #9 and Like/Dislike and retry cases to PR #13. [PR #9 · UI updates](https://github.com/ngtiendat1105/Rag/pull/9) · [PR #13 · Feedback fix](https://github.com/ngtiendat1105/Rag/pull/13)
