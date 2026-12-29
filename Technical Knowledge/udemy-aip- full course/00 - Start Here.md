# AIP-C01 — Full-Course Obsidian Audit

**Start with one topic, not the whole deck.** Read [[01 - Terminology First]], then the diagram in [[02 - Bedrock and Model Integration]] or [[04 - Search and Storage]]. Do only a few new cards per session. Use the reference lists when you need more detail; they aren't a second memorization assignment.

```mermaid
flowchart TD
  D["Prepare and govern the data"] --> I["Index and retrieve evidence"]
  I --> M["Select and invoke the model"]
  M --> A["Orchestrate tools and approvals"]
  A --> R["Return checked results"]
  R --> E["Evaluate quality, safety and cost"]
  E -->|fix the failing boundary| D
  E -->|regression test| M
```

## Use this vault folder

1. Unzip the folder into Obsidian. Mermaid displays in Reading View or Live Preview when supported by your Obsidian version. Diagrams use theme defaults and no hard-coded light-only colors.
2. The flashcard notes use [Spaced Repetition](https://github.com/st3v3nmw/obsidian-spaced-repetition) with the default `#flashcards` tag and one-line separator. Keep only this version active to avoid reviewing repeated concepts from earlier decks.
3. An answer is the short rule; its example shows what changes in a real decision. Stop after the answer when reviewing at speed, and use the example when a rule feels abstract.

## Topic map

211 flashcards. If you liked the 45-card deck, keep that as your daily review and use this expansion to look up gaps. Activate only one deck at a time.

- [[02 - Bedrock and Model Integration]] · 26 cards
- [[03 - Data Preparation and Ingestion]] · 12 cards
- [[04 - Search and Storage]] · 27 cards
- [[05 - Agents and Workflows]] · 20 cards
- [[06 - Cost Latency and Reliability]] · 15 cards
- [[07 - SageMaker Model Lifecycle]] · 16 cards
- [[08 - Application Integration and Delivery]] · 20 cards
- [[09 - Evaluation and Observability]] · 22 cards
- [[10 - Security Identity and Compliance]] · 18 cards
- [[11 - Supporting Services - Analytics and Compute]] · 18 cards
- [[12 - Supporting Services - Network Storage and Transfer]] · 10 cards
- [[13 - Architecture Decisions and Case Studies]] · 7 cards
- [[14 - Exam Preparation]] · reference

## Evidence and limits

- **Original source:** [682-page AWS Certified Generative AI Developer course deck](https://drive.google.com/file/d/1JvVwHOGoPhslM9GOBO4eWKyQ4CId-DeX/view). The front matter (PDF pp. 1–15) introduces scope and candidate background; the certificate validates applied integration and operation, not advanced model development or training from scratch.
- **Audit trail:** [[15 - Coverage Audit]] and the Slide Page Index CSV map the source to this folder rather than pretending each page deserves a separate card.
- **Current AWS differences:** [[16 - Source Corrections]]. Topic files separate course-derived reference notes from supplemental diagrams, examples and current-document qualifications. Do not rely on dated screenshots for live prices, quotas, UI paths or availability.

## 90-second interview check

A return-policy assistant still says 30 days after the limit became 14. It occasionally cites another team's handbook, and it receives throttling errors after a launch. Explain what you would fix first, how you would isolate each cause, and how you would prove the fixes work.

> [!check]- Compare after answering
> **Access first:** derive scope from verified identity and prevent the unauthorized handbook from reaching retrieval or generation. Prove this with two tenants asking the same question.
> **Evidence second:** sync ingestion and inspect the exact context. Fix retrieval if the 14-day clause was absent; debug generation if it was present but the answer said 30.
> **Load third:** measure token/request demand, bound retries with jitter, and verify latency, throttles and degraded behavior under realistic load.

