# Data Preparation and Vector Storage

#flashcards

**Main idea:** Preserve structure during extraction, attach useful metadata, and test retrieval quality before trading precision for storage savings.

**Worked example:** An invoice total is legible but detached from its currency column. Extract the table as a table, preserve headers, and index a chunk with those labels intact.

## Flashcards

Why preserve headings and table headers before chunking?::They give isolated passages meaning. Example: “90 days” is useless without the column heading “commercial return window.”

When should you use Amazon Textract?::To extract text, layout, forms or tables from supported documents. Example: capture line items and headers from scanned supplier invoices.

What does a custom Bedrock Data Automation blueprint define?::The fields to extract into structured output for supported input types. Example: define invoice number, currency and total rather than accepting only a generic summary.

When should you use Amazon Transcribe custom vocabulary?::When specific product names, acronyms or jargon are repeatedly misrecognized. Example: teach the recognizer how to spell a product name in support calls.

How does a Transcribe custom language model differ from custom vocabulary?::It adapts recognition to how words are used in domain-specific context, not just individual terms. Example: use representative radiology transcripts to capture recurring phrase patterns, where supported.

What is named entity recognition (NER) useful for?::Finding spans of text that refer to entities. Example: Comprehend can identify general entities, while a custom recognizer can learn an organization's part numbers.

What is the trade-off of FP16 or binary vector storage?::Smaller representations can reduce storage and memory, but search quality can change. Example: compare recall on known queries before compressing a million support articles.

What role can OpenSearch play in a RAG pipeline?::It can index and search documents using lexical or semantic retrieval; supported integrations can generate embeddings. Example: use keyword match for an error code and vectors for a paraphrased symptom.

## References

- [Primary reference 1](https://docs.aws.amazon.com/bedrock/latest/userguide/bda.html)
- [Primary reference 2](https://docs.aws.amazon.com/textract/latest/dg/what-is.html)
- [Primary reference 3](https://docs.aws.amazon.com/transcribe/latest/dg/how-it-works.html)
- [Primary reference 4](https://docs.aws.amazon.com/comprehend/latest/dg/what-is.html)
