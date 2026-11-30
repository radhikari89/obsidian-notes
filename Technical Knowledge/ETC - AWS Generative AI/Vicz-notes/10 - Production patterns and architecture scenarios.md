---
title: "10 - Production patterns and architecture scenarios"
tags: [aws, aip-c01, flashcards, genai]
---

# 10 - Production patterns and architecture scenarios

#flashcards

How should transient Bedrock throttling be handled?::Retry transient throttling with exponential backoff and jitter, respecting request and token quotas; also investigate sustained demand rather than retrying indefinitely.

What is a circuit breaker pattern?::A circuit breaker temporarily stops requests to an unhealthy dependency after repeated failures, allowing recovery and preventing failures from spreading through the system.

What does graceful degradation mean?::Graceful degradation keeps useful functionality available when a dependency fails, such as returning search results when answer generation is unavailable.

When use AWS AppConfig in generative AI (artificial intelligence)?::Use AWS AppConfig when model identifiers, feature flags or routing settings need controlled runtime updates without redeploying application code.

When use semantic caching?::Semantic caching reuses an answer for a sufficiently similar request, such as equivalent public frequently asked questions, only when context and freshness allow safe reuse.

When use ordinary response caching?::Ordinary response caching reuses the result of an identical request when inputs, permissions and freshness requirements match.

What tradeoff matters with caching generative AI (artificial intelligence) responses?::Caching can reduce latency and cost but may return stale, incorrect or another user’s private information unless keys and expiration rules account for context and authorization.

How is prompt caching different from response caching?::Prompt caching reuses processing of repeated input prefixes; response caching returns a previously generated answer without necessarily invoking the model again.

What should be checked before increasing model capacity?::Check request and token rates, quotas, latency, retry behavior and workload patterns before paying for additional reserved capacity.

Why should generation temperature not be a security control?::Temperature affects randomness, not authorization or policy enforcement. A low-temperature model can still disclose sensitive information or follow malicious instructions.

When should people approve agent decisions?::Require human approval before irreversible, regulated or high-impact actions, such as issuing a large refund or changing access permissions.

What should be monitored by tenant in a shared generative AI (artificial intelligence) service?::Track usage, cost, latency, errors and security events by tenant so unusual behavior and noisy-neighbor effects can be detected and investigated.

What service moves large datasets between supported storage systems?::AWS DataSync transfers large datasets between supported storage systems, such as on-premises file storage and Amazon S3, with managed transfer capabilities.

What role can Kinesis Data Streams serve?::Amazon Kinesis Data Streams ingests high-volume real-time events for consumers that process them, such as a pipeline analyzing application activity.

When use Amazon Data Firehose?::Amazon Data Firehose delivers streaming data to supported destinations with managed buffering and delivery, useful for sending logs to storage or analytics systems.

A RAG (retrieval-augmented generation) system retrieves relevant evidence but produces unsupported answers. What should you inspect next?::Inspect prompt instructions, context assembly and generation behavior, then measure grounding. Relevant retrieval does not guarantee the model uses the evidence correctly.

How can you assess whether a candidate model improves on a baseline?::Evaluate both models on the same representative held-out dataset and compare correctness, safety, latency and cost against acceptance criteria.

What matters beyond a technically valid exam answer?::Choose the solution satisfying the stated constraints with the best trade-off in cost, operational effort, security and reliability, not merely any working solution.

What does “least operational overhead” generally prioritize?::Prefer managed services that satisfy all required controls and features; avoid custom infrastructure when it adds no necessary capability.

When is custom orchestration justified?::Custom orchestration is justified when managed features cannot meet explicit requirements, such as specialized authorization, branching or integration behavior.

When can CloudFront response caching be safe for generated content?::Cache generated content at CloudFront only when reuse is safe and cache keys and expiration reflect inputs, authorization and freshness. Never share private responses across users.

How can Step Functions implement a model promotion quality gate?::Step Functions can compare evaluation scores against thresholds, branch to rejection or approval and pause for human review when required before model promotion.

How can user feedback support continuous improvement?::Collect feedback with model and prompt versions, then combine it with validated evaluation data to identify recurring failures rather than treating user ratings as ground truth.

When might AWS Outposts or AWS Wavelength be relevant?::Outposts extends supported AWS infrastructure on premises; Wavelength supports eligible edge workloads near telecommunications networks. Verify service availability rather than assuming Bedrock runs there.

How do WebSocket APIs (application programming interfaces) support a streaming application?::WebSocket application programming interfaces (APIs) allow a backend to send incremental messages to connected clients, such as generated text chunks; manage connections, quotas and failures.

A public frequently asked question assistant repeatedly receives identical questions. What optimization could reduce model invocations?::Response caching with appropriate cache keys and expiration, provided answers are safe to reuse and do not contain private context.

A model upgrade improves average quality but fails a critical safety test. Should it be promoted?::No if the safety threshold is mandatory. Use an explicit quality gate to block promotion and investigate the failure.

Source and caveats: [[00 - Study index and references]].
