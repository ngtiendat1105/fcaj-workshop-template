---
title: "Design the architecture"
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

## Trace a question through the system

<img src="./legalai-en.svg" alt="The browser sends the token through API Gateway to Lambda, which checks Supabase and calls Bedrock and Qdrant.">

The browser loads a static Next.js site from AWS Amplify. When someone enters an email address, Supabase Auth sends a one-time password (OTP) through Resend. Verifying the code gives the browser a temporary access token.

The browser sends the question and token to Lambda through API Gateway. FastAPI runs on Lambda and checks the session with Supabase before calling Bedrock and Qdrant.

## Separate document preparation from answering

| When | What you will implement | Result |
|---|---|---|
| The handbook changes | Split by heading, use Titan to turn each passage into a list of numbers called a vector, then store it in Qdrant | One record per policy |
| A question arrives | Use the same Titan model for the question and find the two closest passages by meaning | Two candidate passages |
| The assistant replies | Give Nova Lite the passages and question. Check the selected identifier before returning the original text | An answer with evidence or an indication that evidence is insufficient |

This technique is called **retrieval-augmented generation (RAG)**. You can update the handbook by rebuilding the index without retraining the model.

## Define the interface between the website and API

`GET /health` checks connectivity. `POST /api/chat` accepts a `question` field and requires the session token in the `Authorization` header. When evidence is insufficient, the API returns `answer: null` and `sources: []`. A service failure returns an HTTP error that the interface can display.

**Next** · [5.2 · Create an empty project]({{< relref "/5-Workshop/5.2-Prerequisites" >}})
