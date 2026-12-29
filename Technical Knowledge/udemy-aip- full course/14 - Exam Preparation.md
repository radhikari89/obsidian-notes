# Exam Preparation

[Course source](https://drive.google.com/file/d/1JvVwHOGoPhslM9GOBO4eWKyQ4CId-DeX/view#page=664) · PDF pages 664–682

```mermaid
flowchart TD
  A["Read the current AWS exam guide"] --> B["Try an official practice set"]
  B --> C["Identify why each miss happened"]
  C --> D["Review the relevant topic and diagram"]
  D --> E["Solve a new scenario without notes"]
  E -->|still weak| C
  E -->|consistently explain trade-offs| F["Try a timed mixed practice set"]
```

## Source-derived map

- **pp. 664–668:** Use course practice, AWS Skill Builder and the official exam guide. Treat sample sets as practice about reasoning, not predictions of real exam questions.
- **pp. 669–673:** The foundational AI Practitioner credential is an optional on-ramp, not a prerequisite. Practice reading requirements, optimization goals and constraints before selecting a service. Use flag/review and practice your pace; consult current testing-provider rules rather than memorizing older handout logistics.
- **pp. 674–681:** The visual maps describe certification levels and show illustrative paths by job family: architecture; operations; testing/DevOps/DevSecOps; security; development and networking; data engineering; and ML engineering, prompt engineering, MLOps and data science. They are role suggestions, not required sequences. Refer to [AWS certification paths](https://aws.amazon.com/certification/exams/) to check active credentials rather than drilling every badge.
- **p. 682:** Closing slide; no testable content.

## Current official exam outline

The [official exam guide](https://docs.aws.amazon.com/aws-certification/latest/ai-professional-01/ai-professional-01.html) is the source of truth for the domains and question types. Checked December 20, 2026.

| Weight | Domain in plain language |
|---|---|
| 31% | Models, data and compliance |
| 26% | Implementation and integration |
| 20% | Safety, security and governance |
| 12% | Operational efficiency and optimization |
| 11% | Testing, validation and troubleshooting |

The guide lists multiple-choice and multiple-response questions, with 65 scored and 10 unscored questions. There is no guessing penalty. Use the [current AWS exam page](https://aws.amazon.com/certification/certified-generative-ai-developer-professional/) for time, price and exam delivery rules.

## Supplemental practice

After each miss, write one sentence: “I missed **the requirement / the mechanism / the trade-off**.” Then answer one fresh example without notes. For instance, explain why a hard regional processing restriction can outweigh the throughput benefit of a global inference profile. Don't make cards from booking procedures, prices or certification badges.
