# Evaluation Governance and Security

#flashcards

**Main idea:** Evaluate retrieval, generated answers and tool actions separately. Guardrails, network privacy and authorization solve different problems.

**Worked example:** A bot cites an old policy correctly while giving an answer it cannot support from that policy. Debug retrieval freshness first; then evaluate whether the answer actually follows the retrieved text.

## Flashcards

How do correctness and faithfulness differ in RAG evaluation?::Correctness checks the answer against the intended truth; faithfulness checks whether its claims follow the supplied evidence. Example: an answer can faithfully cite an outdated policy and still be wrong today.

What belongs in a useful RAG evaluation dataset?::Representative questions and, when available, expected answers and relevant source passages. Example: pair a changed refund question with its current answer and policy clause to diagnose retrieval separately from generation.

What does ROUGE measure, and what can it miss?::It measures textual overlap with reference text. Example: a summary can repeat the reference wording yet reverse an important qualification.

Why use human evaluation alongside automated scores?::Humans can judge messy cases where automated metrics miss nuance. Example: compare whether two policy explanations are understandable without penalizing valid paraphrases.

What can a contextual grounding check flag?::Unsupported claims or responses that do not answer the query, depending on configuration. Example: flag a promised refund when the provided policy contains no such promise.

Can Guardrails enforce which documents a tenant may retrieve?::No. Enforce document access at retrieval using verified user identity. Example: Team A must never get Team B's handbook, even if a model would later refuse to quote it.

Why redact sensitive data before sending it to a model?::Downstream filters cannot undo disclosure to the model or upstream logs. Example: remove a member ID from a support ticket before inference and avoid retaining it in traces.

What is an agent trace useful for?::Diagnosing the recorded sequence of retrieval, tool calls and errors. Example: see that an agent queried shipping rather than billing before adjusting its routing; do not assume the trace proves why the model behaved that way.

CloudWatch or CloudTrail: which helps with what?::CloudWatch monitors app and service metrics and logs; CloudTrail records supported AWS API activity. Example: use CloudWatch for rising latency and CloudTrail to investigate a role change.

PrivateLink or IAM: can one replace the other?::No. PrivateLink provides a private network path; IAM controls allowed actions. Example: a request can reach a Bedrock endpoint privately and still be denied if its role lacks permission.

What separate checks matter for data residency in a Bedrock app?::Check where documents, retrieval indexes and logs are stored, and where inference can actually run. Example: an approved S3 Region is insufficient if the inference profile can route outside the allowed geography.

How do KMS, Secrets Manager and Macie differ?::KMS manages encryption keys; Secrets Manager stores and can rotate secrets; Macie discovers sensitive data in S3. Example: encrypt policy files, store a database credential and scan an ingestion bucket for personal data.

## References

- [Primary reference 1](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-evaluation-metrics.html)
- [Primary reference 2](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-contextual-grounding-check.html)
- [Primary reference 3](https://docs.aws.amazon.com/bedrock/latest/userguide/model-invocation-logging.html)
- [Primary reference 4](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles-support.html)
