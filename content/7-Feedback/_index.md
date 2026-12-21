---
title: "Sharing and Feedback"
date: 2026-12-05
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

### Overall Evaluation

**1. Working Environment**

I was satisfied with the internship because I could follow a web feature from local development through pull requests, testing and handover. While reviewing the homepage and sign-in flow, I tested the interface at widths from 320 to 1440 px with a mocked API. This let me check the layout and interactions before connecting to a real backend. [Week 10 worklog]({{< relref "/1-Worklog/1.10-Week10/" >}})

**2. Support from Mentors and Program Coordinators**

I would welcome a short session with a mentor before the demo. Teams could bring build logs or integration errors and leave with a list of checks they can use together. In the final week, the feedback flow worked with a mocked API, and Amplify Preview reported a build error. Bringing the commit, error message and local results would give the team a starting point for the next check. [Week 12 worklog]({{< relref "/1-Worklog/1.12-Week12/" >}})

**3. Relevance to My Academic Major**

My LegalAI frontend work fit my Information Technology major. Connecting the interface to the API taught me to verify its responses and handle expired sessions or answers without sources. If the session expires, the interface should direct the user to sign in again. If the API returns an answer with no source, the interface should make the missing source clear. [Week 7 worklog]({{< relref "/1-Worklog/1.7-Week7/" >}})

**4. Learning and Skill Development**

The discussion on acceptance criteria at the October 8 AWS event helped me define specific test cases. If an API request times out, the interface should tell the user the request stopped and let them retry. I can apply the same approach to OTP sign-in by checking an incorrect code, the resend action and how the wait time is displayed. [Event 1 reflection]({{< relref "/4-EventParticipated/4.1-Event1/" >}})

**5. Team Culture and Collaboration**

The group project showed me how closely the interface depends on coordination with the API team. Agreeing on citation data and error behavior makes the question-and-answer flow easier to test together. The citation panel needs the document name, excerpt and preview URL. One sample response with all three fields and another without a preview URL would help the team agree on what buttons to show in each case. [Week 7 worklog]({{< relref "/1-Worklog/1.7-Week7/" >}})

**6. Internship Policies and Benefits**

I valued the opportunity to attend technical events during the internship. Sharing dates, registration details and photo requirements in advance would help interns plan and collect their evidence. At the December 5 Watch & Build Party, I learned how to turn requirements into a specification and split the work into tasks that can be checked individually. [Event 2 reflection]({{< relref "/4-EventParticipated/4.2-Event2/" >}})

### Additional Questions

- **What did I find most rewarding?** I liked working on the citation panel because users can check the cited passage from the answer and return to the conversation on a smaller screen. I also worked on the copy action so users could save a citation and check it later. [Citation panel PR](https://github.com/ngtiendat1105/Rag/pull/8)
- **What could the program improve?** I would add a practice deployment and log review before teams put their main project on AWS. I would like to trace a known configuration error through the logs and determine whether it happened during the build or when the app called the API.
- **Would I recommend the program?** Yes. I would recommend FCAJ to friends who want to build a web project in a team, integrate an API and learn how to deploy an app on AWS.

### Suggestions and Expectations

1. **Run an Amplify lab before deployment.** Use a small Next.js project to practice reading build logs, checking the output directory and identifying which configuration values go into the build.
2. **Test the main flow before the demo.** Check sign-in, submitting a question and opening a source together. Set aside time for an incorrect OTP, a request timeout and an answer with missing evidence. Record which cases used a mocked API and which ran in a deployed environment.
3. **Share examples of report evidence at the start.** A short example of a test record, a pull request link and an event photo would help interns collect what they need as they work. The sample test record should include both the expected and actual outcomes so readers can see what each case checks.
