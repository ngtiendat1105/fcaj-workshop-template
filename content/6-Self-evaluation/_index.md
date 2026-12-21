---
title: "Self-Evaluation"
date: 2026-12-05
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

From August 26 to December 5, 2026, I worked on the LegalAI frontend through First Cloud AI Journey. My work focused on the chat interface, citation panel, OTP entry and feedback for individual messages. [Worklog]({{< relref "/1-Worklog/" >}})

| No. | Criterion | Description | Good | Fair | Average |
| --- | --- | --- | --- | --- | --- |
| 1 | **Technical knowledge and skills** | I used Next.js, React and TypeScript to build the chat interface and citation panel. Users can read an excerpt, copy its citation or open the document. [Citation panel PR](https://github.com/ngtiendat1105/Rag/pull/8) | ✅ | ☐ | ☐ |
| 2 | **Ability to learn** | I studied how Amplify packages Next.js SSR apps, adjusted the build output and checked that a local build produced the `.next` directory. [Build configuration PR](https://github.com/ngtiendat1105/Rag/pull/6) | ✅ | ☐ | ☐ |
| 3 | **Initiative** | I tested Vietnamese typing and adjusted Enter handling so users can finish composing accented characters before submitting a question. [Chat interface PR](https://github.com/ngtiendat1105/Rag/pull/5) | ✅ | ☐ | ☐ |
| 4 | **Responsibility** | I tested Like, Dislike and retry after failure before handing over the feedback fix. [Feedback fix PR](https://github.com/ngtiendat1105/Rag/pull/13) | ✅ | ☐ | ☐ |
| 5 | **Discipline** | I kept a weekly worklog and recorded changes in pull requests. I need to record local and preview results immediately after each check. [Week 12 worklog]({{< relref "/1-Worklog/1.12-Week12/" >}}) | ☐ | ✅ | ☐ |
| 6 | **Willingness to improve** | I reviewed keyboard interaction and the layout on smaller screens after building the citation panel. [Week 11 worklog]({{< relref "/1-Worklog/1.11-Week11/" >}}) | ✅ | ☐ | ☐ |
| 7 | **Communication** | I documented how to run the frontend and prepared the demo flow. My bug reports can be clearer about the input, expected result and actual result. [Week 12 worklog]({{< relref "/1-Worklog/1.12-Week12/" >}}) | ☐ | ✅ | ☐ |
| 8 | **Teamwork** | I checked how the interface uses the API fields for answers, citations and previews. I would agree earlier with the team on how to handle missing sources and expired sessions. [Week 7 worklog]({{< relref "/1-Worklog/1.7-Week7/" >}}) | ☐ | ✅ | ☐ |
| 9 | **Professional conduct** | In the handover notes, I recorded which cases I checked locally with a mocked API and which error still occurred on Amplify Preview. [Week 12 worklog]({{< relref "/1-Worklog/1.12-Week12/" >}}) | ✅ | ☐ | ☐ |
| 10 | **Problem-solving** | I identified and fixed a feedback state bug that affected individual messages. The fix was merged into `main`. [Feedback fix PR](https://github.com/ngtiendat1105/Rag/pull/13) | ✅ | ☐ | ☐ |
| 11 | **Contribution to the project and workshop** | My frontend work covered OTP entry, submitting questions and opening sources. These flows also provided examples to compare with the team’s lab. [Team workshop]({{< relref "/5-Workshop/" >}}) | ☐ | ✅ | ☐ |
| 12 | **Overall** | I completed the main changes to the chat interface and citation panel. I need more time to test against a real backend in a deployed environment. | ✅ | ☐ | ☐ |

### Needs Improvement

- **Testing in a deployed environment.** I tested the interface at viewport widths of 320 to 1440 px with a mocked API. The next step is to check sign-in, question answering and source viewing in a test environment with a real backend. [UI testing PR](https://github.com/ngtiendat1105/Rag/pull/9)
- **Tracking build failures.** I tested the feedback fix locally, and Amplify Preview reported a build failure. Next time I will save the error with the relevant commit and record which steps passed so the team can continue the investigation. [Week 12 worklog]({{< relref "/1-Worklog/1.12-Week12/" >}})
