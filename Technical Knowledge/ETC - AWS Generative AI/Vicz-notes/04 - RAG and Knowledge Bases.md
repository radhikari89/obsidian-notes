---
title: "04 - RAG and Knowledge Bases"
tags: [aws, aip-c01, flashcards, genai]
---

# 04 - RAG and Knowledge Bases

#flashcards

## Quick Summary

Retrieval-Augmented Generation (RAG) supplies relevant external knowledge to a foundation model at inference time without retraining its weights.

Amazon Bedrock Knowledge Bases (KB) simplifies the implementation of RAG by managing supported ingestion, indexing and retrieval operations.

### RAG Architecture

```mermaid
flowchart TD
    A[Source Documents] --> B[Parsing]
    B --> C[Chunking]
    C --> D[Embedding Model]
    D --> E[(Vector Store)]
    Q[User Query] --> F[Retrieval]
    E --> F
    F --> G[Reranking]
    G --> H[Prompt + Retrieved Context]
    H --> I[Foundation Model]
    I --> J[Answer + Citations]
```

### Key Architectural Decisions

| Requirement | Approach |
|---|---|
| Frequently changing knowledge | RAG |
| Persistent model behavior change | Fine-tuning |
| Less implementation overhead | Bedrock Knowledge Bases |
| Specialized retrieval requirements | Custom RAG |
| Exact identifiers and similar meaning | Hybrid search |
| Precise matching with broader context | Hierarchical chunking |
| Improve candidate ordering | Reranking |
| Restrict accessible documents | Authorization + metadata filters |
| Debug retrieval separately | Retrieve API |

## 1. RAG Fundamentals

What problem does RAG solve?::It supplies external, domain-specific or current knowledge that a foundation model may not possess.

How does RAG differ from fine-tuning?::RAG changes the context supplied during inference; fine-tuning changes learned model behavior through training.

Does RAG eliminate hallucinations?::No. Incorrect retrieval, incomplete evidence or poor generation can still produce unsupported answers.

What are the two main phases of RAG?::Ingestion and indexing (prepare knowledge); retrieval and generation (answer questions using that knowledge).

What does Amazon Bedrock Knowledge Bases manage?::Supported data ingestion, parsing, chunking, embedding, indexing and retrieval, with optional answer generation.

When prefer Bedrock Knowledge Bases over custom RAG?::When its supported features meet requirements and reducing development and operational overhead is important.

When prefer custom RAG?::When specialized parsing, indexing, authorization, retrieval or ranking requirements exceed managed capabilities.

## 2. Data Ingestion and Synchronization

What is the typical vector-based ingestion pipeline?::Source documents → parsing → chunking → embedding → vector indexing.

What does StartIngestionJob do?::Synchronizes supported source changes, including new, modified and deleted documents, with the Knowledge Base index.

Does uploading a document to Amazon S3 immediately update a Knowledge Base?::Not necessarily. For an ingestion-job-based source, synchronization must complete before the updated content becomes retrievable.

How can S3 synchronization be automated?::Use S3 events to trigger a workflow that batches changes, starts ingestion jobs and handles retries and concurrency.

When use Bedrock Data Automation (BDA) for ingestion?::When complex documents, images, audio or video require supported content extraction before retrieval.

## 3. Chunking Strategies

What is a document chunk?::A smaller passage extracted from a document for independent indexing and retrieval.

What are the main Bedrock text chunking strategies?::Default, fixed-size, semantic, hierarchical and no chunking.

What is the default Bedrock Knowledge Bases chunk size?::Approximately 300 tokens, respecting sentence boundaries.

What is fixed-size chunking?::Split text using a configurable token limit and overlap percentage.

Why use chunk overlap?::Preserve information across boundaries, such as a policy rule ending in one chunk and its exception beginning in another.

What is semantic chunking?::Split text at meaningful changes in subject rather than relying only on a fixed token count.

What is hierarchical chunking?::Search smaller child chunks and return larger parent chunks to balance precise matching with broader context.

When use no chunking?::When documents are already appropriately segmented or chunking is handled externally.

What is the trade-off between small and large chunks?::Small chunks improve matching precision but may lose context; large chunks preserve context but can introduce noise and increase input tokens.

Why can hierarchical retrieval return fewer results than requested?::Multiple matching child chunks may belong to the same parent chunk.

## 4. Embeddings and Vector Stores

What is an embedding?::A numerical vector representing characteristics of content so semantic similarity can be measured.

What is the difference between an embedding and a chunk?::An embedding represents content numerically for search; a chunk contains the actual evidence used for generation.

Why must query and document embeddings be compatible?::Similarity comparisons are meaningful only when vectors occupy compatible semantic spaces.

Why does changing an embedding model usually require reindexing?::The new model may produce different dimensions or semantic representations, making existing vectors incompatible.

What information is associated with an indexed vector?::Source content, metadata and source references, allowing relevant evidence to be recovered and traced.

## 5. Metadata and Authorization

What is metadata in a Knowledge Base?::Descriptive attributes such as tenant, product, category or modification date used for filtering and traceability.

What is an example of an S3 metadata sidecar filename?::For policy.pdf, use policy.pdf.metadata.json.

How can metadata improve retrieval relevance?::Restrict candidates to applicable documents, such as policies for a specific product or date range.

Does metadata filtering replace authorization?::No. Trusted application logic must determine which documents and filters the authenticated caller is permitted to access.

How should tenant isolation be enforced in RAG?::Derive tenant identity from trusted authentication data and enforce mandatory retrieval restrictions before generation.

Do Bedrock Guardrails automatically inspect retrieved Knowledge Base references?::No. Runtime Guardrails evaluate applicable model inputs and generated responses, not the retrieved references themselves.

## 6. Retrieval and Ranking

What is semantic search?::Retrieve content by similarity of meaning using embeddings.

What is keyword search?::Retrieve content through lexical matching, useful for identifiers, names and error codes.

What is hybrid search?::Combine semantic and keyword retrieval to capture both conceptual similarity and exact matches.

When is hybrid search particularly useful?::When queries contain exact identifiers alongside natural-language descriptions, such as "E403 during login."

What does a reranker do?::Rescore retrieved candidates for relevance and improve their ordering before generation.

Can a reranker recover a document missing from the candidate set?::No. Initial retrieval must find the document before reranking can prioritize it.

What is top-K retrieval?::Select up to K of the highest-ranked retrieval candidates.

What is the trade-off when increasing top-K?::More candidates may improve recall but can increase noise, latency and generation input cost.

## 7. Bedrock Knowledge Base APIs

When use Retrieve?::When only retrieved evidence is needed or the application requires control over context assembly, generation or evaluation.

When use RetrieveAndGenerate?::When Bedrock should retrieve relevant evidence and generate an answer through an integrated workflow.

What does a Retrieve result contain?::Retrieved content, relevance score, metadata and source location.

How do fully managed and custom Knowledge Bases differ in search configuration?::Fully managed KBs use managedSearchConfiguration with hybrid search; custom KBs use vectorSearchConfiguration with supported search options.

## 8. Evaluation and Troubleshooting

What should be investigated first when RAG produces poor answers?::Source freshness, parsing, chunking, retrieval relevance, filters and ranking before changing the generation model.

How can retrieval be evaluated independently?::Use Retrieve with labeled queries and expected relevant passages, without involving answer generation.

What does Recall@K measure?::The proportion of known relevant items found within the first K retrieved results.

What does Precision@K measure?::The proportion of the first K retrieved results that are relevant.

What is groundedness or faithfulness?::The degree to which generated claims are supported by the retrieved evidence.

Why are citations important?::They connect generated claims to inspectable source evidence, although they do not guarantee correctness.

## 9. Scenario-Based Flashcards

A support assistant finds similar descriptions but misses exact error codes. What should you try?::Hybrid search to combine keyword matching with semantic similarity.

A policy heading is retrieved but its exception is missing. What should you investigate?::Chunk boundaries, overlap and hierarchical chunking to preserve surrounding context.

Relevant passages are retrieved but ranked below irrelevant passages. What should you try?::Reranking to improve candidate ordering.

Relevant documents never appear in the candidate set. Will reranking fix the problem?::No. Improve ingestion, chunking, query formulation, filters or initial retrieval.

A recently updated policy is missing from answers. What should you check?::Whether ingestion completed successfully and the index reflects the latest source content.

The correct passage is retrieved but the answer contradicts it. What should you investigate?::Prompt grounding, context assembly and generation behavior rather than retrieval alone.

A user requests another tenant's confidential documents. How should the system respond?::Enforce authorization and tenant restrictions before retrieval; never rely solely on prompt instructions.

A Java backend needs custom citation formatting and prompt construction. Which API should it use?::Retrieve followed by a separate foundation model invocation.

## Official AWS References

- https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html
- https://docs.aws.amazon.com/bedrock/latest/userguide/kb-chunking.html
- https://docs.aws.amazon.com/bedrock/latest/userguide/kb-test-retrieve.html
- https://docs.aws.amazon.com/bedrock/latest/userguide/kb-test-config.html
