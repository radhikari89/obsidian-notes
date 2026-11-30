---
title: "01 - AI and model fundamentals"
tags: [aws, aip-c01, flashcards, genai]
---

# 01 - AI and model fundamentals

#flashcards

What is a foundation model?::A foundation model is trained on large datasets before being adapted to many tasks, such as summarizing documents or answering questions.

What does fine-tuning change?::Fine-tuning adjusts a pretrained model’s weights using task-specific examples, such as labeled support tickets, so it behaves better on that task.

How does continued pretraining differ from task fine-tuning?::Continued pre-training teaches a model more about a domain using mostly unlabeled text; task fine-tuning teaches a specific behavior using examples of the desired output.

What does LoRA stand for, and why use it?::Low-Rank Adaptation (LoRA) trains small additional parameter matrices while keeping the original model weights frozen. This reduces training memory and compute compared with full fine-tuning.

What is inference?::Inference means using a trained model to produce an output, such as generating an answer to a customer question, without training it again.

What does RAG stand for, and how does it work?::Retrieval-Augmented Generation (RAG) retrieves relevant external information and adds it to the model’s prompt before generation, such as retrieving company policies to answer an employee question.

Does RAG (retrieval-augmented generation) update model weights?::No. Retrieval-Augmented Generation (RAG) supplies information in the prompt at inference time; fine-tuning changes model parameters.

What are embeddings?::Embeddings are numerical vectors that capture meaningful features of data. For example, vectors for “dog” and “puppy” are typically closer than those for “dog” and “airplane.”

What is semantic search?::Semantic search finds information by meaning rather than exact words. A query for “car repair” can find a passage about “automobile maintenance.”

What is a foundation model context window?::The context window limits how many tokens a model can process in a request. Instructions, conversation history, retrieved documents and generated output compete for the available budget, depending on the model.

What affects token-based inference cost?::Inference charges depend on the model, input and output token counts, inference mode and applicable caching discounts. Long retrieved documents can increase input costs.

What does temperature control?::Temperature changes the randomness of token selection. Lower values generally make outputs more consistent; higher values encourage variation, but neither guarantees accuracy.

What does top-p control?::Top-p limits sampling to the most probable tokens whose combined probability reaches a chosen threshold. A smaller threshold generally narrows the possible next words.

What is grounding?::Grounding means supplying relevant evidence and encouraging the model to base its answer on that evidence, such as an official policy rather than unsupported guesses.

What is a hallucination?::A hallucination is a plausible but unsupported or incorrect model output, such as inventing a company policy that does not exist.

What is a prompt template?::A prompt template is a reusable instruction structure with placeholders, such as “Summarize this ticket: {ticket},” so applications can send consistent requests.

Why use human-in-the-loop review?::Human-in-the-loop review lets a person check uncertain or high-impact outputs before they are acted on, such as reviewing a proposed insurance decision.

When is batch inference suitable?::Batch inference processes many requests asynchronously. It fits overnight document classification where throughput and cost matter more than immediate answers.

When should a multimodal embedding model be considered?::Use a multimodal embedding model when text and images must be compared in a compatible vector space, such as searching product photos using text descriptions.

How do text generation and embedding models differ?::An embedding model returns numerical representations for similarity comparisons; a generation model returns content such as an answer or summary.

What is continued pre-training (CPT) used for?::Continued Pre-Training (CPT) exposes a pretrained model to additional domain data, such as medical literature, to adapt its knowledge and language patterns.

What is a prompt?::A prompt is the input given to a model, including instructions, user questions, examples and any retrieved context.

Does a low temperature guarantee factual answers?::No. Low temperature reduces sampling randomness, but a model can consistently produce the same incorrect answer. Use grounding and evaluation for factuality.

What does top-k sampling restrict?::Top-k restricts sampling to the k most probable next tokens. For example, k=10 allows selection from at most ten candidates.

Why should document and query embeddings normally use the same compatible embedding model?::They must occupy a compatible vector space for distances to be meaningful. Changing models may require re-embedding the indexed documents.

A company updates its policies weekly. Should it fine-tune a model every week to answer policy questions?::Prefer Retrieval-Augmented Generation (RAG) with refreshed source documents when the goal is current factual knowledge, not changing model behavior.

What is a token in a language model?::A unit of model input or output, often a word fragment rather than a whole word. Token counts affect context limits, latency and cost.

Source and caveats: [[00 - Study index and references]].
