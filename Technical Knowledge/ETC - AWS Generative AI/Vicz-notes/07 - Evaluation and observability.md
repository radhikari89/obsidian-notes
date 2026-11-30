---
title: "07 - Evaluation and observability"
tags: [aws, aip-c01, flashcards, genai]
---

# 07 - Evaluation and observability

#flashcards

What does perplexity measure?::Perplexity measures how well a probabilistic language model predicts reference tokens. Lower perplexity generally means better prediction on the same comparable dataset, not necessarily better factual answers.

What is BLEU (Bilingual Evaluation Understudy) typically associated with?::Bilingual Evaluation Understudy (BLEU) measures overlapping word sequences between generated and reference text, commonly for translation evaluation.

What is ROUGE (Recall-Oriented Understudy for Gisting Evaluation) often used for?::Recall-Oriented Understudy for Gisting Evaluation (ROUGE) measures overlap with reference text, commonly for summarization; it can miss meaning-preserving paraphrases.

What is BERTScore?::BERTScore uses contextual token embeddings from models such as Bidirectional Encoder Representations from Transformers (BERT) to compare generated and reference text semantically.

Can perplexity establish that an answer is factual?::No. A model can predict fluent text well while inventing facts. Use groundedness and correctness evaluation for factual answers.

What does faithfulness measure in RAG (retrieval-augmented generation) evaluation?::Faithfulness measures whether generated claims are supported by the retrieved evidence, rather than merely sounding plausible.

How can you evaluate generated answer correctness?::Compare outputs against trusted reference answers or a validated scoring rubric, with human review for ambiguous or high-impact cases.

Why run retrieve-only evaluation?::Retrieve-only evaluation tests whether relevant evidence is found before generation, helping isolate problems in chunking, indexing or ranking.

Why run retrieve-and-generate evaluation?::Retrieve-and-generate evaluation tests the full pipeline, including whether the final answer is correct, relevant and supported by retrieved evidence.

What is LLM (large language model)-as-a-judge?::Large language model (LLM)-as-a-judge uses a model to score another output against a rubric or references. Validate the judge against human judgments because it can make mistakes.

Why maintain a golden evaluation dataset?::A golden dataset contains representative inputs and trusted expected results, allowing teams to detect quality regressions after changing models, prompts or retrieval settings.

What does CloudWatch primarily measure in generative AI (artificial intelligence) apps?::CloudWatch tracks operational signals such as latency, errors, throttling and token usage; those metrics do not by themselves establish answer correctness.

Does good latency prove answer quality?::No. A fast response can still be wrong. Measure operational latency separately from correctness and groundedness.

What is CloudTrail for?::CloudTrail records supported AWS application programming interface (API) activity for auditing, such as identifying which principal invoked an operation.

What does model invocation logging help inspect?::Model invocation logging records configured request and response details for debugging and auditing; restrict access and retention because prompts may contain sensitive data.

What is an agent orchestration trace useful for?::An orchestration trace shows observable agent steps and tool selections, helping diagnose why the agent called an unexpected operation.

What does a guardrail trace help diagnose?::A guardrail trace identifies safety interventions, helping determine whether a sensitive-information filter or another policy blocked content.

What should you do when a tool action fails?::Inspect the failure trace and downstream service logs to distinguish invalid arguments, permission failures, timeouts and other execution errors.

Why track evaluations by model and prompt version?::Recording model and prompt versions lets you connect a quality regression to the specific change that introduced it.

What is an appropriate use of human review?::Use human review when correctness requires nuanced judgment or when an incorrect decision has serious consequences, such as a regulated decision.

Which agent trace helps inspect input preprocessing?::PreProcessingTrace helps inspect how the agent processed its input before orchestration.

Which agent trace helps inspect final response shaping?::PostProcessingTrace helps inspect supported post-processing steps that shape the agent’s final response.

Which agent trace helps inspect a failed tool call?::FailureTrace helps locate failed agent steps and their reported errors; inspect the tool’s own logs for underlying causes.

What does CloudWatch Synthetics test?::CloudWatch Synthetics runs scripted checks against endpoints to detect availability or response failures, not to establish semantic correctness of generated text.

What is BOLD in language model evaluation?::Bias in Open-Ended Language Generation (BOLD) is a benchmark for studying social biases in generated text, not a general correctness metric.

How can you compare two agent configurations?::Run both agent configurations against the same representative tasks and compare task completion, tool selection, safety and final answer quality.

How can requestMetadata help operational analysis?::Supported requestMetadata fields can label requests by application or workload for analysis in CloudWatch Logs Insights. Avoid putting sensitive personal data into labels.

A new embedding model reduces answer accuracy. How do you isolate the cause?::Compare retrieve-only results against labeled relevant passages first, then evaluate generation separately using the same evidence.

An endpoint returns quickly but frequently invents citations. Which measurement should you add?::Groundedness and citation-quality evaluation against trusted source passages; latency metrics cannot detect invented citations.

Source and caveats: [[00 - Study index and references]].
