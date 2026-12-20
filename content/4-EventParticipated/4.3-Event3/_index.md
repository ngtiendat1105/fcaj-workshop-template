---
title: "Event 3"
date: 2026-12-19
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

## The Software Factory: What It Means for the Next Generation

| Item | Details |
| --- | --- |
| Date and time | Saturday, December 19, 2026, 9:00 a.m.–noon (ICT). |
| Location | Bitexco Financial Tower, 2 Hai Trieu Street, Saigon Ward, Ho Chi Minh City. |
| Role | Attendee. |
| Speakers | Anurag (Anu), CEO of DurrowJones, and Nguyễn Hoài Nhân, AI Engineering Lead. |

I attended the *From Coding Agents towards the Software Factory* workshop after my internship ended on December 5, 2026.

### Main Topics

#### Assigning work and verifying agent output

When an agent generates code quickly, the person assigning the work needs a way to verify the result. The workshop described a loop of setting a goal, acting, observing the result, adjusting, and stopping. Engineers choose a model, provide relevant information when it is needed, and define tool permissions, stopping conditions, and approval steps.

#### Five trade-offs when using coding agents

| Trade-off | What to consider |
| --- | --- |
| Speed and quality | Include the time spent fixing and maintaining code when estimating the gains from faster generation. |
| Autonomy and control | Define which actions an agent can take and which ones require approval. |
| Generation and verification | Check agent output against independent acceptance criteria. |
| Capability and safety | Limit the tools, permissions, and execution environment to what the task requires. |
| Productivity and learning | Give junior engineers opportunities to read requirements, investigate failures, and explain technical decisions. |

#### The software factory workflow

Tasks move from a queue to agents running in isolated environments. Tests and verification run before the result goes to review. In the DurrowJones workflow presented at the workshop, the product owner, architect, developer, and release manager approve work at different stages. Tasks with complex business rules or a greater impact call for more oversight.

#### A partial refund example

The workshop followed a USD 20 item in a USD 60 order. With a 10% discount, the refund for that item should be USD 18. All 12 tests passed, but the validation team found evidence for only two of the four acceptance criteria. The example also traced the change across payments, inventory, accounting, and notifications. An architecture decision record (ADR), as-built notes, and a runbook help the next engineer understand and operate the feature.

### Personal Takeaway

For the LegalAI frontend, I can use this approach to test the copy citation button. I would write down three cases before reviewing the change. A successful copy should put the citation for the open source on the clipboard. Switching sources should update what the button copies. If the browser denies clipboard access, the interface should explain that the copy failed. I can use those cases to verify the actual behavior before accepting a change.

### Check-In and Workshop Photos

<figure style="max-width: 24rem; margin: 1rem auto;">
  <a href="/images/4-EventParticipated/event-3/check-in-nhom.png"><img src="/images/4-EventParticipated/event-3/check-in-nhom.png" alt="Group check-in photo at the workshop with visitor passes" loading="lazy" style="display: block; width: 100%; height: auto; margin: 0;"></a>
  <figcaption>Group check-in at the workshop.</figcaption>
</figure>

<figure style="max-width: 44rem; margin: 1rem auto;">
  <a href="/images/4-EventParticipated/event-3/chuong-trinh.png"><img src="/images/4-EventParticipated/event-3/chuong-trinh.png" alt="Speaker presenting the workshop agenda" loading="lazy" style="display: block; width: 100%; height: auto; margin: 0;"></a>
  <figcaption>Introduction to the workshop agenda.</figcaption>
</figure>

<figure style="max-width: 44rem; margin: 1rem auto;">
  <a href="/images/4-EventParticipated/event-3/vi-du-hoan-tien.png"><img src="/images/4-EventParticipated/event-3/vi-du-hoan-tien.png" alt="One Feature, Five Steps slide about a refund feature" loading="lazy" style="display: block; width: 100%; height: auto; margin: 0;"></a>
  <figcaption>The refund example in five steps, from feature intake to operational handover.</figcaption>
</figure>

### References

- [Event page and agenda on Luma](https://luma.com/vprex4yt)
- [Event timetable in local time](https://www.eventmatch.co/en/events/the-software-factory-what-it-means-for-the-next-generation-20261219)
