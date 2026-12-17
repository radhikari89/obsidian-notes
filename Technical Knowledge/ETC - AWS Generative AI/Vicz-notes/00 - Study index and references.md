# AWS AIP-C01 — V3 topic index

Open a topic and use **Spaced Repetition: Cram Flashcards in this note**.

- [[01 - AI and model fundamentals]] — 27 cards
- [[02 - AWS AI services]] — 21 cards
- [[03 - Bedrock essentials and APIs]] — 32 cards
- [[04 - RAG and Knowledge Bases]] — 31 cards
- [[05.0 - Databases and retrieval architecture]] — 27 cards
- [[06 - Agents, orchestration and MCP]] — 26 cards
- [[07 - Evaluation and observability]] — 29 cards
- [[08 - Security, privacy and governance]] — 33 cards
- [[09 - SageMaker and data pipelines]] — 20 cards
- [[10 - Production patterns and architecture scenarios]] — 27 cards

**Total: 273 cards.**

> [!info] Provenance
> Based on [vicsz/aip-c01-study-notes README](https://github.com/vicsz/aip-c01-study-notes/blob/main/README.md), accessed 2026-11-30; source commit `d790e5fd536237fac4c195285e7b3037d38b958a`. Cards are original paraphrases and scenario-oriented reformulations, not verbatim reproductions.
> These cards cover major topics in the README, not a verified 100% mapping of every sentence or the complete AWS examination blueprint.

> [!tip] Obsidian Spaced Repetition
> Use **Spaced Repetition: Cram Flashcards in this note**. Each single-line `Question::Answer` item is a flashcard.
> Review by section, then shuffle in cram mode.

> [!warning] Source caveats and corrected oversimplifications
> - Cross-Region inference is model inference routing, **not** complete application failover.
> - S3 data-source changes require ingestion/sync; do not assume automatic sync for every connector.
> - Bedrock throttling does **not** automatically imply Provisioned Throughput; check quotas, retry settings, cross-Region inference and workload shape first.
> - Metadata filters support scoped retrieval but do **not** replace authorization or tenant isolation.
> - MCP is a tool interface protocol; it does **not** automatically guarantee secure execution.
> - PII choices depend on location: Macie (S3 discovery), Comprehend (text analysis), Guardrails (model input/output).
> - Temperature and top-p heuristics are model-specific; do not memorize numerical settings as universal.
> - Services, feature support, model availability and region restrictions can change. Confirm in AWS documentation.

## Revision notes — V3

- Rewrote all 251 original answers in natural language, adding context, examples and decision criteria. Added focused application cards.
- Preserved the V2 topic structure and source corrections; this is a teaching-oriented revision, not a fresh exhaustive source audit.
- This revision is a source-based editorial review, not a full independent AWS documentation audit.

## AWS reference links

Reference starting points for verification (not a card-by-card independent audit):

- [Bedrock API reference](https://docs.aws.amazon.com/bedrock/latest/APIReference/Welcome.html)
- [Bedrock user guide](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html)
- [OpenSearch documentation](https://docs.opensearch.org/)
- [SageMaker AI documentation](https://docs.aws.amazon.com/sagemaker/)
- [Model Context Protocol specification](https://modelcontextprotocol.io/specification)

- [Amazon Bedrock documentation](https://docs.aws.amazon.com/bedrock/)
- [Bedrock Knowledge Base ingestion and sync](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-data-source-sync-ingest.html)
- [Bedrock throughput and scaling](https://docs.aws.amazon.com/bedrock/latest/userguide/scaling-throughput-best-practices.html)
- [Bedrock cross-Region inference](https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html)
- [Official certification exam guide](https://docs.aws.amazon.com/aws-certification/latest/examguides/generative-ai-developer-professional-01.html)

## Coverage and source notes

- **Total cards:** 273
- **Sections:** 10
- The repository emphasizes implementation tradeoffs, managed vs custom design, security, evaluation, RAG retrieval and inference costs.
- Any study heuristic presented in the source should be tested against real requirements and updated AWS features.
- This note is a secondary learning tool, not official AWS certification content.
