---
title: "Self-Evaluation"
date: 2026-12-05
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

### When can I call a feature complete?

In my [final week]({{< relref "/1-Worklog/1.12-Week12/" >}}), I fixed how Legal AI tracked feedback on individual replies. I could like a reply, dislike it and retry a failed submission locally with a mock API. The Amplify Preview build for [the same change](https://github.com/ngtiendat1105/Rag/pull/13) failed.

That experience changed how I report test results. Saying “I tested it” leaves the next person guessing. I want my handoff notes to say what I tried, which data I used and which steps still need to run against the live backend.

### Two details I got right

**Typing a question in Vietnamese.** Pressing Enter can confirm a word while the input method is still composing it. I adjusted the [Chat Workspace input](https://github.com/ngtiendat1105/Rag/pull/5) so that pressing Enter at that point would not send an unfinished question. I appreciate that small change every time I type a long question.

**Checking an answer against its source.** When I built the [citation panel](https://github.com/ngtiendat1105/Rag/pull/8), I wanted readers to find the exact passage behind an answer. I used React and TypeScript to display excerpts and let readers copy citations or open documents. I then checked how those controls worked with a keyboard and on small screens.

### How I rate my work

| Skill | Rating | Evidence |
| --- | --- | --- |
| Development and debugging | Good | I fixed feedback on individual replies and tested retries after a failed submission. |
| Independent learning | Good | I studied how Amplify packages Next.js applications and [checked the build output](https://github.com/ngtiendat1105/Rag/pull/6) locally. |
| Teamwork | Fairly good | I need to agree with the API developer earlier on how to handle excerpts that lack a preview link. |
| Documentation and handoff | Fairly good | I collected demo steps and pull requests, but I still need to record results as soon as each test finishes. |

### What I will do on my next project

I will test one short user journey as soon as the first deployment is ready. For Legal AI, I would sign in with an OTP, ask a question and open the cited document. Then I would ask a teammate to repeat those steps using my notes. Any point where they need to ask me a question tells me where the instructions need work.
