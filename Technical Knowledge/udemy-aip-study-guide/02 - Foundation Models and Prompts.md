# Foundation Models and Prompts

#flashcards

**Main idea:** Pick the smallest change that fixes the real problem: instructions for format or tone, retrieval for changing facts, and fine-tuning for repeatable behavior.

**Worked example:** A Spring Boot support API already knows the account status but the model returns inconsistent JSON. Fix the output contract first; a bigger model or a vector database won’t repair a missing contract.

## Flashcards

What makes a foundation model (FM) different from a model built for one task?::An FM is pretrained broadly and can be adapted to many tasks. Example: the same text model can summarize a ticket or classify it with different instructions.

When is fine-tuning a better fit than adding retrieval?::When you need to change recurring model behavior and have representative training examples. Example: learn 40 stable ticket labels from reviewed examples; use retrieval instead for a return policy that changes weekly.

What does few-shot prompting add?::A small set of example inputs and desired outputs. Example: show two real-looking ticket-to-JSON examples before giving the model a new ticket.

Why use Bedrock Prompt Management rather than hard-coded prompt text?::It lets you reuse and version templates with variables. Example: compare prompt v3 and v4 on the same 50 tickets without changing your Java handler.

Does asking a model to return JSON guarantee schema compliance?::No. Prefer supported structured outputs, then validate business rules. Example: a schema can require a numeric refund amount; code must still check that it is within the actual order balance.

What does temperature change?::It adjusts how strongly sampling favors likely tokens; low temperature does not guarantee identical results. Example: lower it for consistent ticket labels rather than varied marketing copy.

How do top-p and top-k differ in generation?::Top-p limits candidates by cumulative probability, while top-k limits their count where supported. Example: top-k = 10 keeps at most ten candidates; top-p = 0.9 keeps enough candidates to reach 90% probability.

When would you choose Bedrock Flows instead of giving an agent open-ended tool choice?::Use a flow when the sequence or branches can be defined in advance. Example: classify a request, then send billing tickets through a fixed policy lookup.

## References

- [Primary reference 1](https://docs.aws.amazon.com/bedrock/latest/userguide/structured-output.html)
- [Primary reference 2](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-management.html)
