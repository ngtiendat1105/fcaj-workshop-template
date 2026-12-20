---
title: "Proposal"
date: 2026-09-16
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Legal AI — Vietnamese Legal and HR Policy Assistant

## 1. Executive summary

Legal AI helps HR, administrative and legal teams search Vietnamese documents using natural-language questions. The system uses retrieval-augmented generation (RAG) to retrieve relevant passages before generating an answer. Users can inspect the document title, an excerpt and the article, clause or page when those details are available.

The proposal combines a Next.js frontend on AWS Amplify Hosting with a FastAPI backend on AWS Lambda behind Amazon API Gateway. Amazon Bedrock provides Titan Text Embeddings V2 for vectors and Nova Lite for answer generation. Qdrant Cloud holds the retrieval index, Supabase PostgreSQL holds application data, and Resend delivers email OTPs. [Legal AI repository architecture](https://github.com/ngtiendat1105/Rag/blob/8838a8e/README.md)

## 2. Problem, objectives and scope

Laws, HR policies and internal guidelines are often spread across multiple files. People have to identify the authoritative document, find the relevant clause and check its version before using the information. Keyword search may miss differently worded passages. Generated answers need evidence that users can inspect.

| Objective | Pilot scope |
| --- | --- |
| Support semantic search in Vietnamese | Index approved public documents and authorized internal material, prioritizing Markdown, text-based PDF and DOCX. |
| Make supporting evidence easy to inspect | Return sources when suitable evidence is retrieved. Show an insufficient-evidence state and direct users to the original document or the relevant team when needed. |
| Complete the user journey | Cover OTP sign-in, chat, source inspection and feedback on desktop and mobile. |
| Evaluate practical value | Compare the time needed to find the correct source before and after using Legal AI on the same questions. Record citation accuracy and cases where the assistant should decline to answer. |

The frontend scope includes the homepage, sign-in and OTP, Chat Workspace, source panel, submission and error states, browser checks and the Amplify Next.js SSR build configuration. The team integrates these user journeys with the authentication API and RAG service so users can ask questions, inspect sources and submit feedback. [Chat Workspace](https://github.com/ngtiendat1105/Rag/pull/5) · [Source panel](https://github.com/ngtiendat1105/Rag/pull/8) · [Homepage and account screens](https://github.com/ngtiendat1105/Rag/pull/9)

## 3. Proposed architecture

<a href="/images/2-Proposal/legalai_architecture.png" target="_blank" rel="noopener" aria-label="Open the full-size Legal AI architecture diagram" style="display: block;">
  <img src="/images/2-Proposal/legalai_architecture.png" alt="Legal AI architecture with Route 53, Amplify Hosting, API Gateway, Lambda, Bedrock, Qdrant Cloud, Supabase, email OTP, IAM and CloudWatch" width="1131" height="798" style="width: 100%; max-width: 1131px; height: auto;">
</a>

*Legal AI target architecture.*

| Component | Role in the solution |
| --- | --- |
| Amazon Route 53 and AWS Amplify Hosting | Route 53 manages DNS for the proposed custom domain `legalai.id.vn`. Amplify deploys Next.js SSR from Git branches and serves content through its managed CloudFront distribution. |
| Next.js and Supabase PostgreSQL | Next.js provides the UI, verifies sessions and proxies requests through server routes. Supabase stores accounts, profiles, questions and feedback. Chat history currently persists in the browser. Account-based conversation sync is a design extension. |
| Resend | Sends email OTPs from the server-side authentication route. |
| Amazon API Gateway and AWS Lambda | API Gateway accepts requests from Next.js. Lambda runs the FastAPI backend and coordinates embeddings, retrieval and generation. The diagram uses a REST API for the cost scenario. |
| Amazon Bedrock | Titan Text Embeddings V2 converts passages and questions to vectors. Nova Lite receives the question, retrieved context and citation instructions to draft an answer. |
| Qdrant Cloud | Stores document vectors and metadata. The service searches by cosine similarity and filters results to the documents the user is authorized to query. |
| AWS IAM and Amazon CloudWatch | IAM grants Lambda the execution permissions it needs. CloudWatch records errors and duration and supports alerts. |

The target configuration uses Titan V2 and a 1,024-dimensional Qdrant collection. The repository’s operations notes also describe an earlier 768-dimensional embedding configuration and an HTTP API. Verify the Lambda version, API Gateway configuration and vector collection before reporting the live deployment status. [Target configuration](https://github.com/ngtiendat1105/Rag/blob/8838a8e/README.md) · [Lambda operations notes](https://github.com/ngtiendat1105/Rag/blob/8838a8e/deployment/lambda/BEDROCK.md) · [Supabase schema](https://github.com/ngtiendat1105/Rag/blob/8838a8e/supabase/schema.sql) · [Chat history storage](https://github.com/ngtiendat1105/Rag/blob/8838a8e/src/store/chatStore.ts)

## 4. Data flow and technical implementation

1. **Index documents.** Extract and normalize text, then split it by article, clause or section when a structure is available. Attach the title, version, page and source identifier. Generate vectors with Titan V2 and upload them to a dedicated Qdrant collection.
2. **Verify the user and submit a question.** The user opens the Amplify app, signs in and verifies the email OTP. Next.js checks the session, validates the input and calls API Gateway from the server.
3. **Retrieve evidence.** Lambda embeds the question using the same model and dimension as the indexed passages. Qdrant selects relevant excerpts using similarity and document access filters.
4. **Generate and present the answer.** Nova Lite drafts an answer from the retrieved excerpts. The frontend presents the answer and sources in a format that users can read, copy or open when a document preview is available.
5. **Monitor and handle exceptions.** Record request identifiers, duration and error categories in CloudWatch. When evidence is missing or an API fails, the interface shows the appropriate state and offers a retry where suitable.

Keep Resend, Supabase, Qdrant and internal API credentials on the server. Lambda accesses Bedrock through its execution role. Test expired sessions, insufficient evidence and timeouts alongside the successful chat path. [Titan Text Embeddings V2](https://docs.aws.amazon.com/bedrock/latest/userguide/titan-embedding-models.html) · [Qdrant collections](https://qdrant.tech/documentation/manage-data/collections/) · [Amplify Hosting SSR support](https://docs.aws.amazon.com/amplify/hosting/userguide/server-side-rendering-amplify.html)

## 5. Delivery timeline

| Phase | Work | Output |
| --- | --- | --- |
| Weeks 1–4 | Review AWS, identify users and main journeys, and outline the homepage. | Frontend scope, user journey and initial layout. |
| Weeks 5–7 | Build the initial frontend, sign-in and chat. Coordinate document preparation, indexing and the RAG data contract with the team. | Initial UI and a question-to-sourced-answer flow. |
| Weeks 8–10 | Review Amplify and OTP, refine light and dark modes, source inspection and responsive layouts, and fix SSR build output. | Integrated interface, smoke checks and build evidence. |
| Weeks 11–12 | Run regression checks, review issues and update technical notes, Proposal, Workshop and handoff demo steps. | Acceptance checklist, evidence and demo instructions. |

The `.next` build correction and browser tests using mocked APIs are documented in the 17 November pull requests. [Amplify build PR](https://github.com/ngtiendat1105/Rag/pull/6) · [Frontend testing PR](https://github.com/ngtiendat1105/Rag/pull/9)

## 6. Cost estimate

The baseline uses reference rates for **US East (N. Virginia)** and **10,000 questions per month**. It assumes one API Gateway call, one Lambda invocation and one Next.js SSR request per question. Each question averages 100 embedding input tokens, 1,500 Nova Lite input tokens including context and 300 output tokens. The modeled Lambda and SSR durations are three seconds per request at 1 GB each.

| Item | Monthly assumptions | Estimate (USD) |
| --- | --- | ---: |
| AWS Amplify Hosting and managed CloudFront | 20 build minutes, 0.2 GB of stored data, 2 GB served and 10,000 SSR requests. [Amplify Hosting pricing](https://aws.amazon.com/amplify/amplifyhosting/) | 2.17 |
| Amazon Route 53 | One standard hosted zone. [Route 53 pricing](https://aws.amazon.com/route53/pricing/) | 0.50 |
| Amazon API Gateway | 10,000 REST API calls at the reference Region’s per-call rate. [API Gateway pricing](https://aws.amazon.com/api-gateway/pricing/) | 0.04 |
| AWS Lambda | 10,000 x86 invocations and 30,000 GB-seconds before free-tier allowances. [Lambda pricing](https://aws.amazon.com/lambda/pricing/) | 0.50 |
| Bedrock Titan Text Embeddings V2 | One million embedding input tokens at USD 0.02 per million. [AWS Titan V2 pricing example](https://aws.amazon.com/blogs/machine-learning/get-started-with-amazon-titan-text-embeddings-v2-a-new-state-of-the-art-embeddings-model-on-amazon-bedrock/) | 0.02 |
| Bedrock Nova Lite | 15 million input tokens at USD 0.06 per million and three million output tokens at USD 0.24 per million. [Bedrock pricing](https://aws.amazon.com/bedrock/pricing/) · [Nova Lite reference rates](https://aws.amazon.com/blogs/machine-learning/prompting-for-the-best-price-performance/) | 1.62 |
| Amazon CloudWatch Logs | 0.1 GB ingested and 0.1 GB-month stored. [CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/) | 0.05 |
| Amazon ECR | 1 GB of storage for the Lambda container image. [ECR pricing](https://aws.amazon.com/ecr/pricing/) | 0.10 |
| Qdrant Cloud, Supabase and Resend | Assumes usage stays within each free plan’s limits. [Qdrant](https://qdrant.tech/pricing/) · [Supabase](https://supabase.com/pricing) · [Resend](https://resend.com/pricing) | 0.00 |
| **Estimated total** | **Uses unrounded values for individual line items** | **5.00** |

At constant usage, the estimate is approximately **USD 60.05 over 12 months**. AWS discounts, domain registration, the initial full-corpus indexing run, out-of-scenario traffic, custom alarms and third-party plan upgrades are outside the estimate. Update the model with measured request duration, SSR usage and token counts from the pilot. [AWS Pricing Calculator](https://calculator.aws/)

## 7. Risks and mitigations

| Risk | Expected impact | Mitigation |
| --- | --- | --- |
| Unsupported answers, incorrect citations or outdated documents | High | Evaluate against reference questions and sources, track document versions and direct users to the original source when evidence is insufficient. |
| Timeouts in Lambda, Bedrock or Qdrant | Medium to high | Measure layer-by-layer latency and cold starts, cap context size, test end-to-end timeouts and show clear error states. |
| Embedding model or vector dimension mismatch | High | Keep the old and new collections separate. Verify the model, dimensions and retrieval behavior before shifting pilot traffic. |
| Unauthorized document access or data exposure in logs | High | Enforce access in the API, filter retrieval by document scope, keep credentials server-side and log only necessary technical metadata. |
| Higher token, request or logging costs | Medium | Use AWS Budgets alerts, limit request rates and track token counts, latency and log volume during the pilot. |

## 8. Expected outcomes and acceptance criteria

- Demonstrate email OTP, asking a question, reading a sourced answer, opening a document and submitting feedback on desktop and mobile.
- Use test questions for valid sources, insufficient evidence, out-of-scope requests and service errors. Report correct citations, latency and frontend behavior for each case.
- Deliver the architecture diagram, setup guide, pilot limits, build and testing evidence, and usage-based cost estimate.
