---
title: "05 - Databases and retrieval architecture"
tags: [aws, aip-c01, flashcards, genai]
---

# 05 - Databases and retrieval architecture

#flashcards

What is OpenSearch especially good at?::OpenSearch is a search and analytics engine suited to keyword, vector and hybrid retrieval, rather than a general transactional database.

What is approximate nearest-neighbor search?::Approximate nearest-neighbor search finds likely similar vectors without exhaustively comparing every vector, trading some recall for faster search.

What does HNSW stand for, and what is its trade-off?::Hierarchical Navigable Small World (HNSW) builds a graph of nearby vectors to find similar items quickly, typically using more memory for high recall.

What does IVF stand for in vector search?::Inverted File (IVF) groups vectors into clusters and searches selected clusters instead of the entire dataset, trading recall for speed.

What is BM25 (Best Matching 25) used for?::Best Matching 25 (BM25) ranks documents using keyword relevance, including term frequency and document length, useful for exact technical terms.

Why combine BM25 (Best Matching 25) with vector search?::BM25 finds exact terms such as error codes, while vector search finds related meanings. Combining them can improve relevance for mixed queries.

What is the OpenSearch neural search plugin for?::OpenSearch neural search can integrate embedding generation into ingestion and search pipelines, reducing client-side embedding code when you operate your own search system.

When prefer Aurora PostgreSQL with pgvector?::Choose Aurora PostgreSQL with pgvector when the application needs relational queries, joins or transactions alongside vector similarity search.

What does S3 (Simple Storage Service) Vectors provide?::Amazon S3 Vectors provides managed vector storage and similarity search for workloads where cost-efficient storage and retrieval meet latency requirements.

When consider a memory-based vector datastore?::Consider in-memory vector search when very low query latency matters enough to justify memory costs, such as a high-traffic recommendation service.

When is DynamoDB a good choice in a generative AI (artificial intelligence) app?::DynamoDB is useful for keyed application state, such as chat messages, sessions and conversation metadata, rather than native vector similarity search.

What is a DynamoDB partition key pattern for chat threads?::Use a conversation identifier as the partition key and a suitable sort key such as message time to retrieve a thread in order; consider hot partitions at scale.

What does DynamoDB TTL (time to live) do?::Time to Live (TTL) marks items for eventual automatic deletion after an expiration timestamp, avoiding a scheduled cleanup job. Deletion is not immediate.

What does GSI mean in Amazon DynamoDB?::A Global Secondary Index (GSI) supports alternate access patterns, such as finding conversations by user identifier instead of conversation identifier.

Why is DAX (DynamoDB Accelerator) not a universal chat latency fix?::DynamoDB Accelerator (DAX) can cache compatible read requests, but it adds cost and does not solve every latency issue, such as model generation delays.

When is MongoDB Atlas Vector Search attractive?::Choose MongoDB Atlas Vector Search when application documents already reside in MongoDB and you want search over those documents in the same ecosystem.

When consider Pinecone?::Consider Pinecone when a managed third-party vector database meets requirements for scaling, portability and integration; compare cost and security with AWS-native alternatives.

Why avoid too many OpenSearch shards?::A query may need to contact many shards and merge their results. Excessive shard fan-out can increase latency and coordination overhead.

What are vector metadata prefilters for?::Metadata prefilters restrict eligible search candidates, such as searching only documents for an authorized product or tenant, subject to engine support.

What is a router-index pattern?::A lightweight routing index first selects a relevant topic or partition, then a detailed vector index searches that smaller collection.

How does exact nearest-neighbor search differ from approximate search?::Exact search compares candidates to identify the true nearest vectors under a distance metric; approximate search sacrifices some recall to reduce computation.

What do HNSW (hierarchical navigable small world) ef_search and ef_construction tune?::In Hierarchical Navigable Small World (HNSW), ef_search controls search exploration and ef_construction controls graph-building effort. Higher values can improve recall at additional cost.

When consider OpenSearch Serverless?::Choose OpenSearch Serverless when its supported features meet search requirements and you want to avoid provisioning and managing clusters.

How do MemoryDB and ElastiCache differ for vector workloads?::MemoryDB provides durable in-memory database storage; ElastiCache is commonly used for caching and supported in-memory search. Compare persistence and search feature requirements.

When prefer traditional search over generated answers?::Use traditional search when users want ranked documents, exact matches or highlighted snippets rather than a synthesized natural-language answer.

A product catalog already uses PostgreSQL and requires joins between inventory and similarity results. Which vector store should you evaluate?::Aurora PostgreSQL with pgvector, because it combines relational queries and vector search in the same database.

A team needs fast vector retrieval but wants to avoid managing search clusters. Which AWS search option should it evaluate?::OpenSearch Serverless, provided its supported features and cost meet the workload requirements.

Source and caveats: [[00 - Study index and references]].
