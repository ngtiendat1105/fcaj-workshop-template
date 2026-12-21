---
title: "Workshop"
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## Build a document assistant on AWS from scratch

In this workshop, you will build an assistant that answers questions about three fictional staff policies. You will write the document indexing code, the question-answering API and the web interface. Users sign in by email and can open the cited passage below the answer.

> **Question** I requested a shift swap 26 hours in advance. Has my schedule changed?
>
> **Expected answer** You met the deadline. The schedule changes only after the shift supervisor confirms.
>
> **Source to look for** Staff handbook, section 1 on shift swaps.

## Workshop steps

- [5.1 · Design the architecture]({{< relref "/5-Workshop/5.1-Workshop-overview" >}})
- [5.2 · Create an empty project]({{< relref "/5-Workshop/5.2-Prerequisites" >}})
- [5.3 · Build the knowledge base and answer engine]({{< relref "/5-Workshop/5.3-Knowledge-base" >}})
- [5.4 · Publish the assistant]({{< relref "/5-Workshop/5.4-Deployment" >}})
- [5.5 · Test and troubleshoot]({{< relref "/5-Workshop/5.5-Validation" >}})
- [5.6 · Clean up resources]({{< relref "/5-Workshop/5.6-Cleanup" >}})

Each step lists the files to create. You can download the example to compare it with your work and run it using your own test accounts.

<a href="./policy-assistant.zip" download>Download the complete example (ZIP)</a>

## Scope and cost

You can split the documents locally with Python. Starting in section 5.3.2, you need service accounts and may incur charges for model calls, storage and deployment. Use a separate environment, set a budget alert and follow section 5.6 when you finish.

Authorized accounts share the same fictional handbook. The assistant handles each question separately and cites at most one passage. Before adding real documents, implement document-level permissions and evaluate answer quality.
