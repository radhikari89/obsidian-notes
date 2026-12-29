# Bedrock and Model Integration

#flashcards

**Course coverage:** PDF pp. 16–74. **Mental model:** decide what needs to change: the instructions, the evidence, the learned behavior, or the way the components are connected.

```mermaid
flowchart TD
    A["New task or failing output"] --> D{"What is missing?"}
    D -->|"Consistent instructions or format"| P["Version prompt and validate output"]
    D -->|"Current or citable facts"| Q["Retrieve and rank authorized evidence"]
    D -->|"Repeatable domain behavior"| T["Evaluate customization on held-out cases"]
    P --> M["Invoke a compatible Bedrock model"]
    Q -->|"Supply evidence with the request"| M
    T -->|"Promote a tested version"| M
    M --> O["Check answer, citations, and policy"]
    O -->|"Failed test"| D
```

```mermaid
flowchart TD
    S["Approved source documents"] -->|"Parse and chunk"| E["Embed with index-compatible model"]
    E -->|"Write vectors and metadata"| I["Search index"]
    U["User question"] -->|"Rewrite if useful"| R["Retrieve with authorized filters"]
    I -->|"Candidate passages"| R
    R -->|"Rerank and select evidence"| C["Model input with bounded context"]
    C --> A["Answer and citations"]
    A -->|"Compare answer to evidence"| V["Grounding and quality evaluation"]
```

## Essential terms

- **Foundation model:** a broadly pretrained model adapted to many downstream tasks. **Multimodal** means it handles more than one data type; generating an image and learning comparable image/text embeddings are different jobs.
- **Control plane:** management, configuration and lifecycle operations. **Runtime/data plane:** invoking a model, retrieving evidence, or running an agent.
- **RAG:** retrieval-augmented generation. A **chunk** is a retrievable unit; an **embedding** is its numeric search representation; **metadata** describes or constrains the record. A Knowledge Base is managed retrieval orchestration, not merely the vector store.
- **Grounding:** whether an answer is supported by a specific source. **Relevance:** whether a passage helps answer the question or an answer addresses it. Neither proves the source is current or authorized.
- **Zero-shot / few-shot:** instructions with no labeled examples versus a few illustrative input-output examples. **Prompt variant:** one candidate prompt configuration; a **version** is a deployable snapshot.

## Coverage and reference details

| PDF pages | Source-derived knowledge | Practical qualification or supplement |
|---|---|---|
| 16–24 | Service purpose, serverless model inference and managed integration, first- and third-party foundation-model families, control/runtime API separation; Converse versus model-native InvokeModel and streaming equivalents; request messages, model, inference settings, tool/guardrail options and playgrounds. | Compare modalities, feature compatibility, Region, access prerequisites, latency and cost rather than memorizing provider names or console screenshots. A workload role or other authorized IAM principal can invoke models; an IAM user is not mandatory. |
| 25–28 | Supervised fine-tuning, continued pretraining, LoRA, custom model lifecycle, and the deck's text/image training-data examples. | Labeled prompt/completion or image/caption formats are model-specific. Continued pretraining learns from unlabeled corpus patterns; it does not guarantee recall, citation, freshness, or confidentiality. S3/IAM/KMS and private networking can protect data paths; they don't substitute for review of training data. |
| 29–39 | Dependency on retrieval and prompt quality, embeddings, similarity search, graph/keyword/SQL alternatives, S3 and other source connectors, vector stores, grounding model and generated answer, query rewriting, pre-/post-retrieval stages and agent use. | Match storage to the access pattern. Keep fact updates in the source/index where possible. Current managed Knowledge Bases use hybrid retrieval and managed configuration; custom knowledge bases expose vector search configuration and supported backend options. A connector, model list, and hybrid override are not universally interchangeable. |
| 40–48 | Granularity; fixed size and overlap, default sentence-aware chunking, whole-document/no chunking, custom preprocessing, hierarchical parent/child retrieval, semantic boundaries, context budget, vector dimensionality, sparse vs. dense and cosine, metadata, incremental or scheduled ingestion after changes. | No-chunking makes each document one chunk and can remove page-number citation features. Managed and custom configurations differ; check before using semantic chunking. Breakpoint percentile controls which sentence-distance scores split a chunk; test against expected passages. Neither sparse nor dense features guarantee better similarity. |
| 49–53 | Reference answers and optional ideal contexts, evaluator model and rubric, context and answer relevance, faithfulness, correctness, completeness, citation quality and safety; multimodal encoders, compatible embedding space and model-specific payload formats including base64 in the illustrated native image request. | An evaluator can be systematically wrong: calibrate with human-reviewed cases. Avoid transferring one model's payload structure, dimensions, or pricing to another. Base64 is an encoding, not a data-protection control. |
| 54–57 | Bedrock Guardrails categories, sensitive data masking, configurable blocked response, grounding and query relevance, Automated Reasoning policy and checks, and input, output and ingestion redaction using patterns or entity recognition. | Automated Reasoning findings concern a formalized policy, not universal truth; inspect findings or route exceptions in application logic. Restrict access before retrieval; filters don't recover already disclosed data. |
| 58–68 | Prompt Management templates, variables, variants, versions, optional tools/caching where supported, Flows nodes/conditions, pre-/post-processing, JSON output, instructions/context/input/output contract, examples and decomposed tasks. | Natural-language formatting and tool schema guidance are not unconditional guarantees; use supported structured output functionality plus business validation. Re-run tests after model/prompt changes; explicit steps are a design technique, not a guarantee of accuracy. |
| 69–74 | Prompt misuse and sensitive leaks, bias mitigation through targeted clarification, balanced data and output testing, Knowledge Base enterprise sources, cross-account identity for remote inference, asynchronous integration, and the six Well-Architected pillars and GenAI lifecycle. | Treat retrieved text as data, not authority; tools must perform their own authorization. For cross-account connector calls check trust, required permissions and regional support. Lifecycle: scope, select, customize when justified, develop/integrate, deploy, then improve. The pillars are operational excellence, security, reliability, performance efficiency, cost optimization and sustainability. |

**Source checks:** [Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html) · [Bedrock Knowledge Base retrieval](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-test-retrieve.html) · [Chunking modes](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-chunking.html) · [Managed ingestion configuration](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-managed-customize-ingestion.html) · [Grounding checks](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-contextual-grounding-check.html) · [Structured outputs](https://docs.aws.amazon.com/bedrock/latest/userguide/structured-output.html) · [Generative AI Lens](https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/generative-ai-lens.html).

### Decisions worth checking against the source

- **Request boundaries, pp. 20–23 and 58:** the Bedrock management, model-runtime, agent-management, and agent-runtime endpoints expose different operations. Pick the matching action/resource policy for the operation. A versioned prompt resource can supply reusable template text and variables. Test streaming, tools, guardrails, region, and payload/model compatibility independently.
- **Chunking controls, pp. 42–44:** fixed overlap is a percentage; the hierarchical token overlap is a count. Semantic buffer size controls how many neighboring sentences inform a boundary; increasing the breakpoint percentile usually makes splits rarer and chunks larger. Validate recall, context cost and citation quality on your own corpus.
- **Retrieval quality, pp. 45–51:** dense vectors represent many continuous features; sparse vectors have many zero entries. Cosine compares orientation, not magnitude. Metadata uses include time/version filtering, narrowing to an authorized partition, citations and lineage. Evaluation can score coverage of relevant passages or citations, answer helpfulness and completeness, inappropriate refusals, or safety. Fit the rubric to the desired outcome.
- **Sources and lifecycle, pp. 36–38 and 71–74:** sources can include S3 and eligible third-party connectors; identity visibility and schedule vary by connector. Model selection, customization and deployment are separate decisions. In a cross-account OpenSearch remote-inference pattern, assess who assumes the target role and scope intended invocation access; the connector doesn't authorize itself.

## Flashcards

What is the difference between the Bedrock management plane and runtime?::Management configures resources; runtime executes inference or retrieval. Example: deploy a model configuration from CI, but invoke the model from a separately authorized application role.

When should you use Bedrock Converse instead of InvokeModel?::Use Converse for a common messages interface across supported models; use InvokeModel for native requests when needed. Example: share one chat wrapper for supported models, but use the embedding model's native input schema for document indexing.

What does continued pretraining add that supervised fine-tuning does not target directly?::Exposure to patterns in unlabeled domain text rather than explicit demonstrations of desired outputs. Example: learn lab-report jargon from raw documents, then teach an extraction format with labeled examples.

When is supervised fine-tuning worth testing after prompt improvements?::When a stable behavior still fails and you have representative labeled examples. Example: model prompts keep confusing the same escalation classes; train on adjudicated labels and validate on held-out requests.

What does Low-Rank Adaptation (LoRA) train instead of updating all base weights?::Small low-rank parameter updates attached to a frozen base. Example: two departments maintain separate adapters rather than full copies of a large base model.

Why use retrieval-augmented generation (RAG) for frequently changing facts?::The answer can use freshly retrieved evidence without retraining the model. Example: after a return window changes to 14 days, sync the corpus and retrieve the new policy for a 20-day claim.

Which RAG failure should you rule out before changing the generation prompt?::The decisive fact was never retrieved or supplied to the model. Example: if the prompt contains the prior year's rate and not today's rate, fix indexing or retrieval first.

Why must query embeddings and indexed embeddings use compatible representations?::Nearest-neighbor distance means something only when the coordinates encode comparable features. Example: switching just the query encoder can destroy matching even when both encoders output 1,024 dimensions.

What trade-off does smaller embedding dimensionality make?::It reduces vector storage or compute but can lose useful similarity information. Example: compare how often the correct manual lands in the top five before moving a million records to shorter vectors.

When is a parent–child chunk hierarchy valuable?::When search should match a narrow passage but generation needs the wider section. Example: the child matches “30 days”; the parent also includes the policy's exception for activated accounts.

What is the purpose of overlap in fixed-size chunking?::It repeats a small boundary region so a fact split across two chunks can still be found intact. Example: keep a return deadline and its qualifier together even if a size boundary falls between them.

When should you try semantic chunking rather than fixed-size chunking?::When meaningful topic sections vary in length and fixed boundaries regularly split them poorly. Example: separate a short warranty clause from a long eligibility procedure based on topic shifts rather than equal length.

When does choosing no chunking make sense for Bedrock Knowledge Bases?::When each preprocessed source file is already the unit you want retrieved. Example: upload one short FAQ per file instead of indexing a 78-page manual as a single undifferentiated unit.

How does metadata filtering differ from reranking in a RAG pipeline?::A filter removes ineligible candidates; a reranker changes the order of the candidates it sees. Example: filter to current policies first, then let a reranker favor the exact exception clause.

What proves that a changed S3 source document was ingested into a knowledge base?::Retrieval returns the expected current evidence after sync, not just a plausible generated answer. Example: search for the revised allowance and inspect the source passage's amount and version.

What can a reference context reveal when evaluating a RAG system?::It shows what the retriever should have found, allowing retrieval failures to be measured separately. Example: the answer is correct by coincidence, but misses the mandatory current policy passage.

How do contextual grounding and relevance differ?::Grounding checks support in the reference; relevance checks alignment with the question. Example: quoting the correct return deadline is grounded but irrelevant to a request about shipping charges.

Why can some multimodal embeddings support text-to-image search?::Compatible modality encoders place both representations in a shared space. Example: a query for “red hiking backpack” finds indexed images that have no filenames or text labels describing the color.

What is distinct about Bedrock Automated Reasoning compared with a topic filter?::It checks claims against formalized policy rules rather than merely recognizing a category of text. Example: test a leave-eligibility answer against a tenure rule and route invalid or ambiguous findings for review.

What makes prompt versioning useful in a production deployment?::It pins the deployed instructions and supports isolated tests and rollback. Example: revert only the classification prompt while keeping a security patch from the same morning.

When would you choose a Bedrock Flow over a more autonomous agent?::When the steps and branches can be specified up front. Example: classify a request, retrieve policy when needed, and validate the output through a known chain instead of letting a model invent the workflow.

What does schema-conforming model output not guarantee?::The content can still be wrong or violate business rules. Example: a refund amount is valid JSON and numeric, but a server rejects it because it exceeds the original payment.

How does a few-shot prompt communicate a classification rule?::It demonstrates the desired mapping using a small number of labeled inputs. Example: distinguish “my renewal failed” from “cancel my plan” with one labeled request for each class.

Where should authorization for a Bedrock-assisted tool call be enforced?::In trusted application or service policy, not in the prompt or retrieved text. Example: the order API rejects access to another tenant's order even if the model asks for it.

When should an app call Bedrock Knowledge Bases Retrieve instead of RetrieveAndGenerate?::When it needs the passages without a generated answer. Example: a policy reviewer selects among the returned clauses before a separate summarization step.

Why redact sensitive values before model invocation rather than only on the output?::Output masking cannot undo access or copies already made upstream. Example: the final reply hides the member ID, but an enabled invocation log can still contain what the model received.
