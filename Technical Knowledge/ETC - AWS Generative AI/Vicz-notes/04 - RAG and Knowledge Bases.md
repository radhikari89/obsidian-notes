---
title: "04 - RAG and Knowledge Bases"
tags: [aws, aip-c01, flashcards, genai]
---

# 04 - RAG and Knowledge Bases

#flashcards

What does a Bedrock Knowledge Base manage?::It manages supported document ingestion, chunking, embedding generation and retrieval through a connected data store, reducing the code needed to build a retrieval pipeline.

When prefer managed Knowledge Bases over custom RAG (retrieval-augmented generation)?::Choose managed Knowledge Bases when supported data sources and retrieval options meet requirements and you want AWS to handle most ingestion and search plumbing.

When prefer custom RAG (retrieval-augmented generation)?::Build custom Retrieval-Augmented Generation (RAG) when required parsing, ranking, authorization or indexing behavior cannot be achieved with managed features.

What must happen after updating an S3 (Simple Storage Service) Knowledge Base source?::Run a supported ingestion job to synchronize changed documents with the index; uploading a file alone does not guarantee immediate retrieval of its contents.

What does StartIngestionJob do?::StartIngestionJob processes supported source changes so new, modified or deleted documents are reflected in the Knowledge Base index.

What is a document chunk?::A chunk is a smaller passage extracted from a document. A long manual might be split into sections so search returns only relevant passages.

What does chunk overlap protect against?::Overlap repeats some text between adjacent chunks so a sentence or idea split at a boundary remains understandable during retrieval.

When try semantic chunking?::Try semantic chunking when splitting at meaningful topic boundaries is likely to preserve context better than cutting every fixed number of tokens.

What is hierarchical chunking?::Hierarchical chunking embeds smaller child passages for precise search and returns their larger parent passages for surrounding context.

What can overly large chunks cause?::Large chunks can include unrelated material, dilute retrieval precision and consume more model input tokens.

What can overly small chunks cause?::Small chunks can lose necessary surrounding context, such as a policy exception separated from the rule it modifies.

What is Knowledge Base metadata used for?::Metadata attaches attributes such as tenant, product and source to documents or chunks, allowing scoped retrieval and traceable results.

What does an S3 (Simple Storage Service) source metadata sidecar look like?::For an Amazon Simple Storage Service (S3) document named policy.pdf, the matching metadata sidecar is policy.pdf.metadata.json.

Does metadata filtering replace authorization?::No. Metadata filters narrow search results; trusted application authorization must determine which filters and resources the caller may access.

How do tenant metadata filters help RAG (retrieval-augmented generation)?::The application derives the authorized tenant identifier from trusted identity information and applies it to retrieval, rather than trusting a tenant identifier supplied in the prompt.

What is hybrid search?::Hybrid search combines keyword matching with vector similarity so both exact identifiers and semantically related text can be found.

When does hybrid retrieval often outperform vector-only?::Hybrid search helps when a query contains a specific error code as well as a natural-language description of the problem.

What does a reranker do?::A reranker scores initially retrieved passages again to put the most relevant ones first, improving the context sent to the generation model.

What should be checked before changing a model for bad RAG (retrieval-augmented generation) answers?::Inspect whether the right documents were retrieved, whether chunks preserve context, and whether filters and source freshness are correct before blaming the generation model.

How can you test retrieval independently of generation?::Use Retrieve and a labeled relevance dataset to measure whether expected passages appear in search results, without introducing generation errors.

What makes grounded output verifiable?::Citations and source references let users inspect the evidence supporting a generated answer; citations alone do not guarantee correctness.

What is the first step in a typical RAG (retrieval-augmented generation) pipeline?::Prepare trusted source documents, clean or parse them and ingest them into the retrieval pipeline before answering questions.

What follows chunk creation in a vector RAG (retrieval-augmented generation) pipeline?::Generate numerical embeddings for chunks and index them with associated text and metadata so they can be retrieved by similarity.

Why keep source references with retrieved chunks?::Source references let users verify citations and engineers trace a bad answer back to the original document or ingestion process.

What is the approximate default Bedrock Knowledge Bases chunk size?::The default strategy commonly targets about 300 tokens per chunk. Confirm the current Bedrock documentation and parsing configuration before treating this as a fixed limit.

How can S3 (Simple Storage Service) changes trigger Knowledge Base synchronization?::An Amazon S3 event can trigger a workflow that batches changes and calls StartIngestionJob, handling retries and concurrent ingestion limits.

When is Bedrock Data Automation useful before retrieval?::Use Bedrock Data Automation when scanned or multimodal documents need structured extraction before indexing, rather than building all parsing logic yourself.

What is the difference between a vector and a retrieved chunk?::A vector is the numerical representation used for search; the retrieved chunk is the associated human-readable passage and its metadata.

A search finds the right policy heading but misses the exception in the following paragraph. What chunking change might help?::Increase overlap or use hierarchical chunking so retrieval preserves surrounding context; verify the improvement with retrieval evaluation.

Relevant passages appear in the initial results but are ranked below irrelevant ones. What should you try?::A reranker to improve the ordering of retrieved candidates before passing them to the generation model.

A retrieval system misses exact product identifiers despite finding semantically related documents. What search method should you test?::Hybrid search, combining lexical keyword matching with vector similarity.

Source and caveats: [[00 - Study index and references]].
