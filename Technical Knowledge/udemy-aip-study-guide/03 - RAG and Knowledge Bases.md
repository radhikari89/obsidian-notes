# RAG and Knowledge Bases

#flashcards

**Main idea:** Retrieval-Augmented Generation (RAG) fetches evidence before generation. Debug what the model was given before changing the model.

**Worked example:** A runbook bot gets a question containing E409. The exact code matters, but the user's description uses different words from the runbook. Hybrid search can help with both signals.

## Flashcards

Why choose RAG for a policy that changes weekly?::Update and sync the knowledge source rather than retrain the model. Example: replace the travel policy, run ingestion, then test a question about the changed meal allowance.

What does an embedding represent?::A numerical representation used to compare meaning or similarity. Example: “cannot sign in” can be close to “login fails” without sharing the same words.

When does hybrid search beat vector-only search?::When both literal terms and semantic similarity matter and the search backend supports hybrid. Example: retrieve the exact E409 runbook even when the user describes the issue as “repeated save attempts.”

How does hierarchical chunking help?::Small child chunks improve matching; a larger parent can supply surrounding context. Example: match a paragraph on restore timing, then return the section with its exceptions.

How does semantic chunking differ from fixed-size chunking?::It chooses boundaries based on meaning instead of only length. Example: keep an entire refund exception together even if it falls across a fixed token boundary.

What's the difference between metadata filtering and reranking?::Filters restrict eligible items; reranking reorders candidates by relevance. Example: filter to the authorized product manual, then move the most useful clause to the top.

When should you call Retrieve rather than RetrieveAndGenerate?::Use Retrieve when your app needs source chunks without a generated answer. Example: inspect the passages returned for E409 before changing a prompt.

When would you choose a managed Bedrock Knowledge Base rather than a custom one?::Choose managed when built-in ingestion, indexing and retrieval meet the requirements; use a custom option when you need more control. Example: keep a mandated vector backend rather than adopting the managed storage path.

If a RAG answer is wrong, what should you inspect first?::Check whether the right evidence reached the model. Example: if the newest policy was absent from retrieved results, fix ingestion or ranking before changing models.

## References

- [Primary reference 1](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)
- [Primary reference 2](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-chunking.html)
- [Primary reference 3](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-test-retrieve-generate.html)
