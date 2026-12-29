# Terminology First

Use the relevant group as a lookup before reviewing the cards. This glossary does not create flashcards.

## Models and retrieval

- **Foundation model (FM):** a broadly trained model reused for many tasks. **Inference:** running that model to get an output.
- **Token:** a model-specific unit of text or other input representation. **Context window:** the available input/output token capacity for a particular model request.
- **Prompt template:** reusable instructions with variables. **Structured output:** a supported output constraint, such as a JSON schema, not a truth check.
- **Supervised fine-tuning:** adapt behavior using input and desired-output examples. **Continued pretraining:** expose a model to additional unlabeled material. **LoRA:** train small low-rank updates while leaving original weights frozen.
- **RAG:** retrieval-augmented generation. Find source evidence first, then put it in the model's context.
- **Chunk:** part of a document retrieved as a unit. **Embedding:** an item's numeric representation used in similarity comparisons. **Vector index:** a structure for searching these representations efficiently.
- **Lexical, vector, hybrid:** match words, match semantic representations, or combine both. **Metadata filter:** excludes ineligible records. **Reranker:** changes the order of eligible results.
- **Precision:** proportion of retrieved items that were relevant. **Recall:** proportion of all relevant items that were retrieved. **ANN:** approximate nearest-neighbor search; faster search can miss some exact nearest results.
- **HNSW / IVF:** graph navigation versus cluster selection for vector retrieval. **Quantization:** lower-precision representation to reduce memory/storage, with quality trade-offs.
- **Grounding / faithfulness:** whether claims follow the supplied evidence. **Correctness:** whether the answer is actually right. A stale source can make a faithful answer wrong.

## Data and systems

- **ETL:** extract, transform, load. **Catalog:** metadata describing where datasets and their columns/partitions are, not necessarily where the data is copied.
- **Blueprint:** expected fields or shape of custom document extraction output. **OCR:** optical character recognition, extracting text from an image.
- **ASR:** automatic speech recognition. **NER:** named entity recognition, finding spans such as organizations or custom identifiers.
- **Partition:** a physical or logical slice used to route work or prune reads. **Shard:** a slice of a search index. **Replica:** another copy used for resilience or read capacity depending on the service.
- **CDC:** change data capture. **TTL:** time to live, after which cached or transient data can expire under service-specific behavior.
- **RPO/RTO:** tolerated data loss versus time to restore service; use both when choosing backups and recovery architecture.
- **SQS / SNS / EventBridge:** work queue, publish-subscribe fan-out, and rule-based event routing.
- **IaC:** infrastructure as code. **CI/CD:** continuous integration plus continuous delivery or deployment; make testing and promotion explicit.

## Agents, performance and model delivery

- **Agent:** a model-driven loop that can select tools based on what it discovers. **Workflow:** explicitly defined steps and branches.
- **MCP:** Model Context Protocol, a standard way to expose tools and context. **OpenAPI:** a machine-readable description of an HTTP API.
- **Tool contract:** expected inputs, outputs and failure behavior. **Human-in-the-loop:** a person validates evidence or approves an action at a defined point.
- **TTFT:** time to first token, not time to complete the answer. **p95:** threshold at or below which approximately 95 percent of samples fall.
- **RPM/TPM:** requests per minute and tokens per minute. Both can constrain throughput.
- **Backoff / circuit breaker:** wait and retry transient failures versus temporarily stop calling a repeatedly failing dependency.
- **Idempotency:** repeating an operation does not repeat its side effect. **Visibility timeout:** an SQS message is temporarily hidden while an attempt is processing.
- **Canary / shadow:** serve a small share of live responses from a new version versus copy requests without using the new results as live responses.
- **Model registry / lineage:** record versions and approval status versus trace how artifacts, data and jobs connect.
- **Drift:** change against a baseline. It can affect inputs, predictions, outcomes or explanations; these are different signals.

## Security, evaluation and evidence

- **ACL:** access control list defining users/groups allowed to access a resource. **Tenant isolation:** one organization's private content must not reach another.
- **Data residency:** where data is stored or processed. **Sovereignty:** broader control and jurisdiction questions; residency alone does not answer them.
- **PII:** personally identifiable information. **Masking:** reducing what is visible; it does not automatically make data anonymous.
- **IAM / KMS / SCP:** identity and access management; key management; and an AWS Organizations service control policy, respectively.
- **Authentication / authorization:** prove who someone is versus decide what they can access. **PrivateLink:** a private network path, not an authorization rule.
- **CloudWatch / CloudTrail / tracing:** operational signals and logs; AWS API audit records; and the timed path of a request through components.
- **ROUGE / BLEU / BERTScore:** reference overlap, translation-oriented n-gram precision with brevity adjustment, and contextual similarity; none is a universal truth meter.
- **Ground truth:** expected output or labeled target for an evaluation. A human rater or another model can score subjective quality using a clear rubric.
