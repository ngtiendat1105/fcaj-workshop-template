---
title: "Week 10 - Design system and UI refinement"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**Dates (DD/MM/YYYY)** 16/11–22/11/2026

### Objective

Refine the design system and Chat Workspace, test responsive behavior and fix the Next.js build on Amplify.

### Tasks for the week

**Word journal** Week 7 covers these dates.

Dates follow the weekly outline. Verified milestones include source links.

| Day | Task | Start date | Completion date | References |
| --- | --- | --- | --- | --- |
| Mon | Audit layout, colors and existing chat flows to preserve during the redesign. | 16/11/2026 | 16/11/2026 | [PR #5 · Chat Workspace](https://github.com/ngtiendat1105/Rag/pull/5)<br>[PR #9 · UI updates](https://github.com/ngtiendat1105/Rag/pull/9) |
| Tue | Redesign the Chat Workspace, source panel, homepage and account screens.<br>Fix the Amplify SSR build to output `.next`. | 17/11/2026 | 17/11/2026 | [PR #5 · Chat Workspace](https://github.com/ngtiendat1105/Rag/pull/5)<br>[PR #8 · Source panel](https://github.com/ngtiendat1105/Rag/pull/8)<br>[PR #9 · UI updates](https://github.com/ngtiendat1105/Rag/pull/9)<br>[PR #6 · Amplify build](https://github.com/ngtiendat1105/Rag/pull/6) |
| Wed | Review document titles, excerpts and source actions on desktop and mobile. | 18/11/2026 | 18/11/2026 | [PR #5 · Chat Workspace](https://github.com/ngtiendat1105/Rag/pull/5)<br>[PR #8 · Source panel](https://github.com/ngtiendat1105/Rag/pull/8) |
| Thu | Check Tab, Escape, focus and reduced-motion behavior. | 19/11/2026 | 19/11/2026 | [PR #8 · Source panel](https://github.com/ngtiendat1105/Rag/pull/8)<br>[PR #9 · UI updates](https://github.com/ngtiendat1105/Rag/pull/9)<br>[MDN – `prefers-reduced-motion`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion)<br>[W3C WAI APG – modal dialog and focus management](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/) |
| Fri | Summarize responsive checks and compare local builds with Amplify settings. | 20/11/2026 | 20/11/2026 | [PR #6 · Amplify build](https://github.com/ngtiendat1105/Rag/pull/6)<br>[PR #9 · UI updates](https://github.com/ngtiendat1105/Rag/pull/9)<br>[Playwright – emulation and viewport settings](https://playwright.dev/docs/emulation) |

### Outcomes and evidence

- The Chat Workspace gained light and dark themes, searchable history and a panel for reading, copying or opening sources. [PR #5 · Chat Workspace](https://github.com/ngtiendat1105/Rag/pull/5) · [PR #8 · Source panel](https://github.com/ngtiendat1105/Rag/pull/8)
- Homepage and account screens were aligned. Edge/Playwright checks at 320–1,440 px used mocked APIs. [PR #9 · UI updates](https://github.com/ngtiendat1105/Rag/pull/9)
- Four frontend and build PRs merged on 17 November. A local Next.js SSR build generated artifacts in `.next`. [PR #6 · Amplify build](https://github.com/ngtiendat1105/Rag/pull/6)
