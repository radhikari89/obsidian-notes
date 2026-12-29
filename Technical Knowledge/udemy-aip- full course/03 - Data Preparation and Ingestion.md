# Data Preparation and Ingestion

#flashcards

**Course coverage:** PDF pp. 75–119. **Mental model:** extract structure, validate it, and send only the approved representation to the model or index.

```mermaid
flowchart TD
    A["Source files, audio, and tables"] --> B{"What must be preserved?"}
    B -->|"Tables, layout, and media"| C["Extract with BDA or a suitable parser"]
    B -->|"Speech and speaker context"| D["Transcribe and retain timestamps"]
    B -->|"Tabular model inputs"| E["Transform with Glue or Data Wrangler"]
    C --> F["Normalize fields and validate quality"]
    D --> F
    E --> F
    F -->|"Detect and remove sensitive content"| G["Approved structured records"]
    F -->|"Failed rules"| H["Quarantine and investigate"]
    G -->|"Chunk with layout intact"| I["Knowledge Base or model endpoint"]
    F -->|"Emit counts and rule results"| J["CloudWatch metrics"]
```

## Essential terms

- **ETL:** extract, transform, load. A crawler discovers catalog metadata; an ETL job modifies or moves records. The underlying bytes are separate from their catalog entry.
- **Bedrock Data Automation (BDA):** multimodal extraction service. A **project** holds configurations, and a **blueprint** describes desired custom output.
- **Automatic speech recognition (ASR):** converts speech to text. **Named entity recognition (NER):** finds labeled spans within text. **Classification:** gives an item a category rather than locating a span.
- **DQDL:** Data Quality Definition Language. A quality rule can report a problem, quarantine bad data, or stop publication depending on the pipeline.
- **Metric namespace / dimensions:** group and label metrics. Metric Streams export a continuous subset; dashboards visualize metrics. Metrics are not application log bodies.

## Coverage and reference details

| PDF pages | Source-derived knowledge | Practical qualification or supplement |
|---|---|---|
| 75–81 | Native Bedrock request bodies and model-specific SageMaker endpoint contracts; JSON conversation history with roles/content; HTML/Markdown or equivalent layout retention; OCR and structure extraction; divider strings for chunk boundaries via preprocessing. | Explicitly preserve headers, page provenance, speaker roles and units. Divider markers help only if downstream tooling interprets them. Do not assume a SageMaker endpoint reformats payloads automatically. |
| 82–91 | BDA projects, async invocation and standard/custom output. Document results can expose text, tables, bounding boxes and page/element/word granularity; images can expose captions, logos, text and moderation; video can expose chapter boundaries, transcripts, logos and on-screen text; audio can expose transcript, speakers/channels and topics. Blueprints cover field/table/group types and services can normalize, validate, classify or transform extracted data. | Formats, language support, Regions and blueprint counts change. Compare extracted results to labeled source examples; use deterministic validation for business-critical constraints. Never use an actual sensitive identifier from the slides as study data. |
| 92–101 | SageMaker Data Wrangler imports, profiles and transforms data visually; custom pandas/PySpark transforms; missing values, outliers, balancing, principal component analysis, image transforms, quick model and export to supported jobs, pipelines or feature storage. | Apply transformations consistently in serving and fit learned transformations only on training data. Troubleshoot source IAM, runtime permissions and available quotas without defaulting to broad full-access policies. Screenshots teach workflow, not UI position. |
| 102–108 | AWS Glue crawling and Data Catalog, partitions by dominant access pattern, Glue Studio directed acyclic graph of ETL stages, on-demand/scheduled/event execution, DQDL and CloudWatch reporting. | Catalog discovery does not guarantee a logically correct schema; declare validated types and use alert/fail/quarantine thresholds deliberately. Track the source, parser and rules version for reprocessing. |
| 109–110 | CloudWatch metric namespaces, dimensions, timestamps, dashboards, custom metrics and near-real-time Metric Streams through Amazon Data Firehose to supported destinations. | Limit unnecessary dimensions that increase metric cardinality and cost. Don't treat a metric stream as the raw event audit trail. |
| 111–114 | Transcribe converts speech to text, can identify languages and redact personally identifiable information (PII) in supported workflows; custom vocabulary, custom language model, toxicity analysis; Comprehend handles text insights such as language, sentiment, key phrases and topics. | Exact features depend on mode and locale. A score or signal warrants validation; transcript redaction does not necessarily secure the original audio. |
| 115–119 | Comprehend custom classification versus general/custom entities, sync/async analysis, Lambda preprocessing, and Comprehend Medical for medical entities and protected health information (PHI), ontology linking, and private endpoint support. | Comprehend Medical is **HIPAA eligible**, not proof your workload is compliant. Set retention and purpose controls and validate specialized data handling separately. |

**Source checks:** [BDA concepts and workflows](https://docs.aws.amazon.com/bedrock/latest/userguide/bda-how-it-works.html) · [BDA custom output](https://docs.aws.amazon.com/bedrock/latest/userguide/bda-custom-output-idp.html) · [AWS Glue Data Catalog](https://docs.aws.amazon.com/glue/latest/dg/catalog-and-crawler.html) · [Glue Data Quality](https://docs.aws.amazon.com/glue/latest/dg/glue-data-quality.html) · [CloudWatch Metric Streams](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Metric-Streams.html) · [Comprehend Medical eligibility](https://docs.aws.amazon.com/comprehend-medical/latest/dev/comprehendmedical-welcome.html).

### Data checks to reuse in a real pipeline

- **BDA configuration, pp. 84–91:** use standard output for available built-in content, and a custom blueprint to name fields and shape. Select project configuration at async invocation, retain job/request IDs, choose page/element/word granularity by review need, and verify the resulting structured output after completion. Header retention and bounding boxes let a reviewer find why a numeric field was selected.
- **Data Wrangler, pp. 92–100:** inspect missingness, skew and distributions before selecting a transform. Oversampling, undersampling, or synthetic minority oversampling rebalance training data; imputation handles missing values; principal component analysis reduces feature dimensions. These are not interchangeable. Validate fitted operations on held-out data and reuse identical transforms in production.
- **Document/audio controls, pp. 109–119:** namespace identifies a family of related metrics and a dimension identifies a series such as environment or stage. For audio, use vocabulary for specific terms and a language model when context is systematic. Speaker/channel labels do not themselves identify people with certainty. Comprehend detects standard/custom entities or classifies a document; Comprehend Medical can use a separate PHI detection operation and support clinical ontology linking. Extracted identifiers need purpose and retention controls even if they never enter the model.

## Flashcards

Who is responsible for matching the input format of a SageMaker-hosted model?::The calling application and deployed endpoint contract; SageMaker does not infer the application's payload mapping. Example: an endpoint expects CSV columns in training order, so a JSON body with alphabetized fields must be transformed first.

Why retain table layout and labels before chunking a PDF?::Without them, numerically accurate extraction can still lose the meaning of the value. Example: 80 beside “utilization percent” must not be interpreted as an 80-dollar account balance.

When should a Bedrock Data Automation project use a custom blueprint?::When a consumer needs explicit fields or normalized structures instead of a broad extraction. Example: emit invoice amount, currency and invoice date separately so the validator can reject unsupported currency.

What determines document output granularity in a Bedrock Data Automation workflow?::The level at which extracted content must be traced or processed. Example: page-level results suffice for summaries, but word bounding boxes let a reviewer highlight exactly where a value came from.

Why give an asynchronous ingestion job a durable status record?::Submission proves acceptance, not successful extraction. Example: the application records processing after invoking BDA, then indexes only after it verifies the completed output and passes validation.

What does a SageMaker Data Wrangler flow let you reuse?::A repeatable set of input and transformation steps for supported processing or pipelines. Example: profile missing ZIP codes once, then export the validated transformation for the nightly retraining job.

What does an AWS Glue crawler add to the Data Catalog?::Discovered table definitions and partition metadata rather than copies of the source objects. Example: Athena can query a newly registered December partition while the log objects remain in their original S3 paths.

Why choose S3 partition columns using the most common query filters?::Correct partition predicates let engines skip unrelated partitions and reduce scans. Example: partition event logs by date when almost every investigator starts with an incident day.

What does an AWS Glue DQDL rule do that a crawler does not?::It evaluates an expectation about the data instead of merely discovering its shape. Example: a column can be cataloged as text but still fail the rule requiring ISO country codes.

When is CloudWatch Metric Streams preferable to checking a dashboard periodically?::When another system needs continuous metric delivery rather than occasional visual inspection. Example: stream only ingestion latency and error metrics to an operations platform and keep the high-volume debug series local.

When is a Transcribe custom vocabulary a simpler fix than a custom language model?::When the problem is recognizing particular names or acronyms rather than broad domain speech patterns. Example: add “OpenSearch” and a product codename before collecting a corpus for a language model.

How does Amazon Comprehend custom classification differ from custom entity recognition?::Classification predicts the document's category; entity recognition returns specific labeled spans. Example: tag an email as a billing complaint but separately extract its invoice number from the body.
