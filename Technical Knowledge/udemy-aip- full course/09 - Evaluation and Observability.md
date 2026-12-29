# Evaluation and Observability

#flashcards

**Core model:** Evaluation tells you whether an AI response is good enough. Operational telemetry tells you where production is failing. Audit events tell you who did what. Data permissions determine what the system may access in the first place.

```mermaid
flowchart TD
    D["Labeled prompts and target behavior"] --> R["Run candidate or deployed workflow"]
    R -->|contexts| X["Retrieval relevance and coverage"]
    R -->|responses| Y["Answer quality and safety"]
    D -->|references and rubric| X
    D -->|references and rubric| Y
    X --> G{"Meets release gates?"}
    Y -->|metrics, judges and human checks| G
    G -->|no| F["Fix retrieval, generation or policy"]
    G -->|yes| P["Release and monitor"]
    P -->|rates, tokens and latency| C["CloudWatch metrics and alarms"]
    P -->|request spans| T["Distributed tracing"]
    P -->|AWS API events| A["CloudTrail audit"]
    P -.->|authorized datasets| L["Lake Formation access controls"]
```

**Terminology:** SME = subject-matter expert. RAG = retrieval-augmented generation. Benchmark = a repeatable test dataset and scoring policy. Ground truth = reference judgments or expected sources. Metric = aggregated measurement; log = event detail; trace = correlated request work across systems; audit event = evidence of an API action. RUM = Real User Monitoring. LF-tags = Lake Formation tags used in authorization, not general resource labels.

## Source-derived reference

- **418–424 · Trace and evaluation foundations.** Bedrock Agents Classic can emit preprocessing, orchestration and tool/knowledge-base observations, postprocessing, custom-orchestration, routing-classifier, failure and guardrail traces, where applicable. Trace output is diagnostic, not authoritative evidence of agent reasoning or permissions; don't log sensitive data unnecessarily. Human review assesses subjective or contextual outcomes such as usability, sensitivity, creativity and handling novel cases. A benchmark uses fixed prompts, references and repeatable scoring for accuracy, response time, scalability or retrieval relevance; its usefulness is bounded by labeled-data coverage. An LLM judge can score outputs using rubrics and references at scale but can share generator biases or prefer verbosity. Validate with independent SME reviews and combine complementary tests.
- **425–431 · Metrics and release validation.** ROUGE-N uses n-gram overlap; ROUGE-L uses longest common subsequence, so order can matter without requiring adjacent matches. BLEU uses modified n-gram precision with a brevity penalty, usually interpreted across a corpus rather than as human judgment of one sentence. BERTScore uses contextual token embeddings and similarity, often crediting paraphrases missed by lexical metrics. p428's decision tree distinguishes discrete labels/known answers, similarity when there are multiple valid phrasings, manual judgment and automated LLM judgment where labels are lacking. Bedrock evaluations can compare models using automatic metrics, human workers, or an LLM judge, depending on the job. RAG retrieval-only evaluates returned contexts for relevance/coverage; retrieve-and-generate additionally evaluates answers for dimensions such as correctness, completeness, helpfulness and coherence. Run against representative prompts and optional reference responses or contexts per metric; datasets can be provided through S3 in JSON Lines format. Custom judge metrics are available for supported jobs. Run end-to-end synthetic canaries against deployed dependencies before/after updates, repeat stochastic cases, track variability and policy/grounding regressions, and measure thresholds independently of exact answer wording. The slide also illustrates custom Lambda/Step Functions checks and storage/analysis via S3, Athena and QuickSight.
- **432–433 · Responsible AI.** Evaluate fairness, explainability, privacy/security, safety, controllability, veracity/robustness, governance, and transparency. Bedrock Evaluations can test behavior; SageMaker Clarify measures selected bias and explanations; Model Monitor checks configured production baseline changes, not universal GenAI correctness. Human review (for example, a supported Augmented AI workflow) can route uncertain cases to review. Model Cards, Model Dashboard and Role Manager help document intended use/risk and operational oversight or scope ML roles.
- **434–447 · CloudWatch.** Log groups collect related streams and carry retention policy; streams distinguish sources such as functions, containers, hosts or applications. Sources can include ECS, Lambda, agents, VPC Flow Logs, API Gateway, CloudTrail and Route 53. Logs are encrypted at rest by default, with customer-managed KMS keys supported where needed. Logs Insights discovers fields and searches/filter/aggregates historical logs across selected groups; saved queries can appear in dashboards. Batch S3 export is not a live feed; subscription filters deliver matching events to suitable Kinesis Data Streams, Data Firehose or Lambda processing, with OpenSearch/S3 downstream as appropriate. Metric filters turn matched log events into metrics. Alarms evaluate periods/statistics and can be OK, ALARM or INSUFFICIENT_DATA; composite alarms apply logic to other alarm states, and allowed actions depend on alarm type. Targets can include SNS, scaling and supported instance actions; check EC2 instance, system or attached EBS status before selecting remediation. A supported system status alarm can recover the instance under supported configurations, not repair a broken application. Watch app/business quality, hallucination or response drift, latency, error rate, token and cost anomalies; model payload traces need restricted access and appropriate retention. RUM measures real client sessions; Synthetics measures scripted user paths even without traffic.
- **448–461 · Audit and distributed tracing.** CloudTrail records configured AWS activity from principals using the SDK, console, CLI or services. Default Event history is 90 days of Regional management events; configure trails/event data stores and data event selectors for selected high-volume operations. Trail destinations such as S3 and optional CloudWatch Logs support longer retention/analysis; query archived S3 logs with Athena when needed. CloudTrail Insights compares configured call/error rates to a baseline and emits insights for unusual activity; it is not raw prompt monitoring. Bedrock model invocation logging captures supported request/response payloads separately when enabled. X-Ray follows a sampled request across service segments/subsegments, producing service maps and latency/error attribution; indexed annotations help filter traces. Instrument and propagate context across boundaries, configure a supported exporter (legacy daemon in the slide), verify IAM and active tracing/integration where relevant, and protect trace data.
- **462–469 · Lake Formation.** Data remains in an S3 data lake, with definitions in the Glue Data Catalog and centralized permissions for compatible engines such as Athena, Redshift Spectrum or EMR. Source, cleanup/ETL, catalog, registration and query permissions are separate steps; register paths, grant principals appropriate database/table permissions and SELECT filters, and verify underlying IAM/KMS/RAM requirements for the chosen access path. Cross-account sharing can use AWS Resource Access Manager; data location registration is not a grant to every principal. LF-tags can scale permissions across many catalog objects; explicit resource grants are another option. A row filter restricts records, a column grant restricts attributes, and combining them restricts cell intersections. Compute, storage and integrations can incur charges even when Lake Formation itself is not the billed component for that operation.

## Current-behavior checks and supplement

- **p419, p453:** [Agents Classic runtime tracing requires enableTrace](https://docs.aws.amazon.com/bedrock/latest/userguide/trace-view.html). [Bedrock CloudTrail event configuration](https://docs.aws.amazon.com/bedrock/latest/userguide/logging-using-cloudtrail.html) and [invocation payload logging](https://docs.aws.amazon.com/bedrock/latest/userguide/model-invocation-logging.html) are separate.
- **p447, p450–452, p459:** [RUM includes actual web application sessions](https://docs.aws.amazon.com/xray/latest/devguide/xray-services-RUM.html); 90 days refers to [CloudTrail Event history and management events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/how-cloudtrail-works.html), not all stored trails or event data. [CloudTrail Insights](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-insights-events-with-cloudtrail.html) can also analyze configured data events; the exact selectors vary by Insight type. The [X-Ray SDK and daemon timeline](https://docs.aws.amazon.com/xray/latest/devguide/xray-sdk-daemon-timeline.html) lists legacy maintenance beginning February 25, 2026; use OpenTelemetry for new instrumentation as AWS recommends. This is a tooling change, not removal of X-Ray tracing.
- **p465–467:** IAM users and legacy blueprint steps in diagrams are examples, not obligatory; prefer appropriate roles and temporary credentials. AWS lists [Lake Formation Governed Tables in full shutdown as of Dec 31, 2024](https://docs.aws.amazon.com/general/latest/gr/full_shutdown_services.html). Evaluate Iceberg or another supported transactional table format separately; [Lake Formation data filtering](https://docs.aws.amazon.com/lake-formation/latest/dg/data-filtering.html) remains a meaningful distinct topic. Do not memorize obsolete console layouts or outdated demo paths.
- [Bedrock Knowledge Bases evaluation metrics](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-evaluation-metrics.html), [CloudWatch Logs subscriptions](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Subscriptions.html), [CloudWatch Logs S3 exports](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/S3Export.html).
- The diagrams and scenarios in this note are original learning syntheses. Source trace: [course deck, PDF p418–469](https://drive.google.com/file/d/1JvVwHOGoPhslM9GOBO4eWKyQ4CId-DeX/view). Visual checks: p419–420, 422–423, 428, 430, 433, 436, 439, 442, 447, 449, 451, 455, 459, 463, 465, 467, 469.

## Flashcards

What must an InvokeAgent request do to expose Bedrock Agents Classic diagnostic traces?::Enable tracing on the request and inspect the returned trace events. Example: for a wrong benefits answer, examine which knowledge base returned the passage and whether a subsequent action changed the result.

When is human review more informative than a single automatic score?::When acceptable outputs vary or the outcome requires contextual judgment. Example: benefits advisors compare which of two equal-support replies is clear and appropriately cautious for a confused employee.

What makes a benchmark useful for a production GenAI application?::Representative inputs and ground truth let you measure consistently against real failure modes. Example: include expired and current policy versions alongside easy queries, or both models may score well while missing stale citations.

What does ROUGE-L measure in a summary evaluation?::Word overlap in relatively similar order through the longest common subsequence. Example: a summary that preserves the reference sequence of approval steps tends to match better than one that rearranges every step; it can still miss a factual error.

What does BLEU penalize that pure matching n-gram precision can miss?::An overly short translation through its brevity penalty. Example: returning only a common translated phrase may have high phrase precision but is penalized for leaving out most of the reference.

When can BERTScore be more informative than exact word overlap?::When different wording can preserve the meaning, because it compares contextual token embeddings. Example: “disable auto-renewal” and “turn off automatic renewal” may match semantically despite weak exact overlap.

Which Bedrock RAG evaluation mode isolates whether search returns useful evidence?::Retrieve-only evaluation assesses retrieved passages without scoring a generated answer. Example: if the updated return clause never appears, tune indexing or ranking before changing the generation prompt.

Why run a production synthetic canary repeatedly after a prompt change?::An end-to-end canary tests the deployed path, and repeated inputs reveal unstable behavior. Example: repeatedly request an approved policy and require the right version’s citation, not byte-for-byte wording.

When would you use a SageMaker Model Card in addition to evaluation results?::When you need durable documentation of intended use, limitations and approvals. Example: record that a support classifier was evaluated only on English billing requests and requires review for other languages.

How does a CloudWatch log group differ from a log stream?::A group is a policy and organization boundary; streams separate event sources within it. Example: set one retention policy for checkout logs while streams record separate container activity.

When should you choose a CloudWatch Logs subscription instead of an S3 export task?::Use a subscription for near-real-time processing, and an export for batch archival. Example: send new failed-generation events into Data Firehose for monitoring rather than wait for a periodic S3 export.

What does a CloudWatch Logs metric filter add to a log event?::It produces a numeric metric from matching events that you can alarm on. Example: convert each deployment-check failure log into a count and alarm when failures exceed your threshold.

When is a CloudWatch composite alarm preferable to paging on every metric alarm?::When notifying on a combination of alarm states better reflects real impact. Example: page only when error rate and latency are both high, without discarding the original metrics.

How do CloudWatch RUM and a synthetic canary differ?::RUM observes actual user sessions; a canary executes a controlled test path. Example: RUM reveals checkout slowness for real mobile-browser users while a canary tests the same checkout overnight without customers.

Why can a CloudTrail Event history search miss a specific Amazon S3 object deletion?::Event history shows management events; object-level actions are data events and require configured capture. Example: find DeleteBucket in default history, but look in a trail that recorded S3 data events for DeleteObject.

What does CloudTrail Insights detect instead of inspecting model outputs?::An unusual rate of selected AWS API calls or errors relative to a baseline. Example: it can flag a sudden burst of role-policy attachment calls, not whether the chatbot invented a policy.

When is an X-Ray trace more actionable than a dashboard showing slow requests?::When you need latency or error attribution across request dependencies. Example: trace a slow assistant response and distinguish a vector-store delay from normal Bedrock inference time.

What Lake Formation filter is needed to let one team see only its own rows and approved columns?::Use a data filter combining a row predicate and allowed columns. Example: Team A queries only Team A records and only case ID and status; it never reads customer notes.

What is an advantage of Lake Formation tag-based access control over one grant per table?::Grants can match policy tags shared by many catalog resources. Example: give analysts read access to tables tagged domain=usage and classification=public, so the policy can apply to newly tagged tables.

How can a RAG answer be faithful but incorrect?::It accurately follows context that is wrong or stale. Example: the assistant quotes last year's $50 allowance correctly; retrieval should have supplied this year's $75 clause.

How can you tell that an LLM-as-judge isn't ready to gate a release?::It systematically disagrees with qualified reviewers on important cases. Example: it rewards detailed policy answers even when they invent deadlines that experts flag.

What can Bedrock model invocation logging tell you that a CloudTrail management event does not?::It can capture model input and output where enabled and supported. Example: a restricted log shows a customer ID was passed in a prompt; the management event shows only who changed the logging configuration.
