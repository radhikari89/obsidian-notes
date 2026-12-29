# Architecture Decisions and Case Studies

#flashcards

[Course source](https://drive.google.com/file/d/1JvVwHOGoPhslM9GOBO4eWKyQ4CId-DeX/view#page=655) · PDF pages 655–663

## Mental model: protect the evidence path, not just the model endpoint

```mermaid
flowchart TD
  U["Caller"] --> E["Application entry point"]
  E --> I["Verify user identity"]
  I -->|derive document scope| A["Authorized retrieval"]
  S["Source documents"] -->|parse and index changes| X["Search index"]
  X --> A
  A -->|permitted evidence only| M["Generate with Bedrock"]
  M --> V["Validate answer and citations"]
  V --> R["Return answer or abstain"]
  V --> T["Record quality and latency metrics"]
```

Public edge controls and authentication are distinct from document authorization. A public workload may use CloudFront and AWS WAF; the site's risk and requirements determine whether either is needed. An internal workload still needs caller and data authorization.

```mermaid
flowchart TD
  C["Choose the dominant requirement"] --> K{"Document permissions?"}
  K -->|Yes| K2["Kendra or permission-aware retrieval"]
  K -->|No| T{"Search ranking and tuning?"}
  T -->|Yes| T2["OpenSearch"]
  T -->|No| R{"Relational or graph joins?"}
  R -->|Relational| R2["Aurora PostgreSQL and pgvector"]
  R -->|Graph| G2["Neptune Analytics"]
  R -->|Neither; vector cost dominates| S2["Benchmark S3 Vectors"]
```

## Terms

- **ACL:** access control list for a document. Its entries say which users or groups may read it.
- **Authentication vs. authorization:** login proves who the caller is; authorization decides what they may do or see.
- **Control plane vs. data path:** configuration changes and runtime requests can have different APIs, roles and audit logs.
- **Callback:** resume a paused workflow when a trusted approval service records the review outcome.

## Course-derived coverage

| PDF pages | What to retain |
|---|---|
| 655–656 | The reference architecture illustrates a complete application: interactions, data ingestion, retrieval, model invocation, safety, feedback and operations. Treat each as a separately testable boundary. The diagram is architectural, not a required list of products. |
| 657–660 | Select a store by access model, search features, transactional or graph needs, and measured latency/cost. Kendra is enterprise document search with supported access context; OpenSearch is search-first; Aurora + pgvector is relational-first; Neptune Analytics is graph-first; S3 Vectors is cost-first candidate for similarity workloads. Compare provisioned OpenSearch and serverless by tuning, capacity model, availability and workload. |
| 661 | Step Functions makes retries, failure branches, approval waits and observable state transitions explicit. A direct request handler is simpler for one synchronous operation; durable orchestration earns its keep when work must pause or recover. |
| 662 | Internal Q&A: application entry point → verified identity → document-restricted retrieval against indexed content from sources such as S3 or SharePoint → generation and citations. Passing a login token to a downstream service is not, by itself, an ACL implementation. |
| 663 | Public Q&A: choose an edge and ingress strategy; use identity for private data, a trusted backend for retrieval/tool calls, and separate ingestion for document changes. The slide pairs S3 events, EventBridge, Lambda, embeddings and an OpenSearch index as one possible ingest path. |

## Current-document qualifications

- **Kendra, pages 657 and 662:** [User-context filtering](https://docs.aws.amazon.com/kendra/latest/dg/user-context-filter.html) varies by edition and API. GenAI Enterprise Edition does not support token-based user access control; verify supported user/group and attribute filters and test them end to end.
- **OpenSearch, page 660:** Serverless pricing uses compute and storage components, not simply per request. Check [pricing](https://aws.amazon.com/opensearch-service/pricing/) and [scale-to-zero behavior](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scale-to-zero.html).
- **Public edge, page 663:** CloudFront, WAF and API Gateway are a pattern, not a universal requirement. Choose ingress and network controls for the protocol, exposure and threat model.
- **Approval, page 661:** See the official [Step Functions callback patterns](https://docs.aws.amazon.com/step-functions/latest/dg/connect-to-resource.html). Approval should be authenticated and separate from model output.

## Flashcards

Where must a chatbot enforce document ACLs before sending text to a model?::At trusted retrieval, using the verified caller's identity or derived permissions. Example: a contractor's search must exclude an employee-only legal memo even when the query matches its title exactly.

When is Amazon Kendra worth comparing for enterprise retrieval?::When permission-aware search across supported enterprise documents is a major requirement. Example: retain the source permissions on a SharePoint policy rather than copying all policies into an unrestricted similarity index.

When is provisioned Amazon OpenSearch Service a better candidate than OpenSearch Serverless?::When you require controls exposed by provisioned domains and can operate/tune that capacity. Example: benchmark a sustained workload with specific shard-placement and performance needs before trading knobs for serverless operations.

What does a Step Functions callback add to an approval workflow?::A durable pause until an authorized external process returns a result. Example: a report waits for a reviewer overnight without a Lambda function polling all night.

Why separate a public chatbot's ingestion path from its question path?::Document processing is long-running and bursty; question answering needs a ready index. Example: upload 5,000 manuals into an ingest queue while existing indexed content still answers questions.

Why isn't AWS WAF a substitute for chatbot user authorization?::It filters web traffic; it does not decide which application records a caller owns. Example: a syntactically normal HTTPS request passes a WAF rule but must still be denied when it asks for another account's order.

What useful behavior should a RAG app have when authorized retrieval returns no credible evidence?::Abstain or route for review rather than invent an answer. Example: an employee sees “No policy I can verify” instead of a plausible reimbursement amount generated from generic knowledge.
