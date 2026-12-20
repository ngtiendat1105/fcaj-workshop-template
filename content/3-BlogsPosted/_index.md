---
title: "Published Blog Posts"
date: 2026-11-24
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

The LegalAI team shared three technical articles with [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj), covering frontend deployment, service permissions, and a legal question-answering system built with RAG on AWS.

### [Blog 1 - DEPLOYING A WEB INTERFACE FOR A RAG SYSTEM WITH AWS AMPLIFY HOSTING AND AMAZON ROUTE 53](3.1-Blog1/)
This blog walks through automating frontend CI/CD deployment using **AWS Amplify Hosting**, managing backend API endpoints through environment variables, and configuring custom domains with free SSL/TLS certificates through **Amazon Route 53** and **Amazon CloudFront**.

### [Blog 2 - GRANTING AWS LAMBDA PERMISSIONS TO INVOKE AMAZON BEDROCK: UNDERSTANDING LEAST PRIVILEGE THROUGH A RAG APPLICATION](3.2-Blog2/)
This post explains how to grant **AWS Lambda** least-privilege access to **Amazon Bedrock** based on the models, inference profiles, and Regions it uses. It also covers the separate permissions for **Amazon CloudWatch Logs**.

### [Blog 3 - BUILDING A RAG SYSTEM WITH AMAZON TITAN EMBEDDINGS V2 AND AMAZON NOVA LITE ON AWS](3.3-Blog3/)
This blog details the end-to-end architecture of a Vietnamese legal RAG system divided into Data Ingestion and Query/Generation pipelines—leveraging **Amazon S3**, **AWS Lambda**, **Qdrant** vector search, **Amazon Titan Text Embeddings V2** (using 512-dimensional vectors in the example), and **Amazon Nova Lite** via the Converse API.
