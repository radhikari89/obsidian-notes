# SageMaker Model Lifecycle

#flashcards

**Source:** Course PDF pages 306–341. Keep four different questions separate: what data trained the model, which version may deploy, which variant receives traffic, and whether quality changed after launch.

## Mental model

```mermaid
flowchart TD
    A["Raw training data in Amazon S3"] --> B["Label and prepare data"]
    B --> C["Train and evaluate a version"]
    C --> D["Store model artifact"]
    C --> E["Record lineage"]
    D --> F["Catalog in Model Registry"]
    F -->|Approved| G["Choose real-time, async or batch serving"]
    F -->|Rejected| B
    G --> H["Validate rollout or offline results"]
    H -->|Failure| I["Roll back or repair"]
    H -->|Pass| J["Capture inputs and predictions"]
    J --> K["Compare with baseline and later labels"]
    K -->|Drift or degraded quality| B
```

**Vocabulary.** Artifact = a versioned input/output such as a data snapshot, image, or checkpoint. Registry = deployable packages and approval state. Lineage = how assets and jobs produced that version. Baseline = reference against which observations are compared. Shadow = copied traffic without user-facing exposure. Canary = a small portion of real responses serve the candidate.

## Source coverage and decision notes

- **306–315 | Data, training and hosting:** The source architecture distinguishes S3 data/model artifacts from ECR images and SageMaker training/hosting jobs. Notebooks and Studio can launch jobs and endpoints but need not host production serving. Read from an authorized data source (often S3), prepare using Spark/Python or a SageMaker Processing image, validate the required data format, and persist artifacts. Processing jobs run dedicated compute rather than treating a notebook as a durable pipeline. Real-time inference serves synchronous requests, Asynchronous Inference queues individual requests for later results, and Batch Transform generates dataset results without a persistent endpoint. Inference pipelines chain containers. Blue/green deployment can shift traffic all at once, gradually (linear), or to a small canary with supported rollback-on-alarm behavior. Shadow traffic tests a candidate but does not send its predictions back to end users. Studio gathers notebooks, tuning, debugging, experiments and monitoring tooling. Availability varies by endpoint and deployment configuration. [Deployment options](https://docs.aws.amazon.com/sagemaker/latest/dg/deploy-model.html) · [Deployment guardrails](https://docs.aws.amazon.com/sagemaker/latest/dg/deployment-guardrails.html).
- **316–319 | Platform and deployment decisions:** JumpStart offers pretrained starting points, Data Wrangler prepares data, and Feature Store groups reusable features for low-latency online reads or historical/offline training. Compare single-model, multi-model, multi-container, and inference-component approaches: resource sharing, per-model scaling, isolation and cold loads differ. The slide's general availability of guardrails across all endpoint types should not be assumed. SageMaker training and Bedrock inference are interoperable only for artifacts meeting Bedrock Custom Model Import compatibility; check model/server/framework requirements before selecting. Compression trade-offs: quantization reduces numerical precision, pruning removes parts of the model, and distillation teaches a smaller model with behavior from a larger teacher. Measure actual memory, quality, cost and throughput before changing. Edge Manager and Elastic Inference are legacy mentions rather than choices to assume; [AWS marks SageMaker Edge Manager discontinued](https://docs.aws.amazon.com/sagemaker/latest/dg/edge-eol.html).
- **320–325 | Labeling:** Human labeling collects training/evaluation labels. In supported tasks, automated Ground Truth labeling uses confidence and active learning to reserve human effort for uncertain items. Public, internal or vendor workforces have different privacy and domain skills. Ground Truth Plus is the managed workforce/workflow example; model-assisted labeling using Rekognition/Comprehend can generate candidate labels, not unquestionable truth. Savings are workload-specific. AWS documents that [SageMaker Ground Truth is no longer open to new customers](https://docs.aws.amazon.com/sagemaker/latest/dg/sms-data-labeling.html); learn the active-learning pattern even when implementing elsewhere.
- **326–330 | Monitor and explain:** Capture authorized production inputs/predictions in S3, schedule comparisons, publish CloudWatch metrics and act on alerts. Data quality is about features; model quality compares predictions against true outcomes and often requires delayed labels. Bias drift and feature-attribution drift compare group outcomes and feature contributions respectively. Clarify supplies bias/explainability analyses, including **class imbalance** (facet representation), **difference in proportions of labels** (outcome-rate difference), distribution divergence/distance (KL, JS, Lp, TVD, KS), and **conditional demographic disparity** (compare within relevant subgroups as well as overall). NDCG compares attribution rankings in the course example, not prediction accuracy. AWS documents that [Model Monitor is no longer open to new customers](https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor.html); existing and new implementations should be distinguished. The monitoring pattern and need for ground-truth reconciliation still apply.
- **331–341 | Governance and reusable work:** Registry groups package versions, metadata and approval state and can drive CI/CD promotion; lineage associates data, processes, artifacts and deployments for provenance. Trial components are individual jobs/runs; trials/experiments group related work in the course model. Contexts group lineage entities, actions identify workflow steps, artifacts represent inputs/outputs, and typed associations connect them. Query upstream/downstream lineage to learn what produced or consumed an artifact; cross-account relationships require sharing and AWS Identity and Access Management (IAM) permissions. Neo compilation targets a supported hardware/runtime combination, and local edge inference can avoid uploading every sample; verify current platform support instead of assuming any processor or an old deployment path works. Unified Studio is a team workspace with administrator-controlled domains/projects and assets. A SageMaker Pipeline is a directed acyclic graph of dependent steps; it can be versioned/reused through visual or code-based definitions. [Registry](https://docs.aws.amazon.com/sagemaker/latest/dg/model-registry.html) · [Lineage](https://docs.aws.amazon.com/sagemaker/latest/dg/lineage-tracking.html) · [Pipelines](https://docs.aws.amazon.com/sagemaker/latest/dg/pipelines.html).

**Visual details from the course.** Page 332’s example makes approval an event-driven promotion step: Registry change → EventBridge → notification/approval path → exact model package and target environment → the appropriate inference pipeline. Page 333 shows the audit trail from source datasets and processing through training, artifacts, registry/package, and endpoint context. Page 341 shows a condition after evaluation that splits “register/deploy” from “fail”; the visual editor does not change the dependency graph.

## Flashcards

Why run SageMaker Processing instead of preparing production training data inside a notebook session?::Use a repeatable managed job with explicit inputs, code and outputs. Example: rerun the same image to validate the May data snapshot and write cleaned results to S3 after the developer's laptop has disconnected.

What information distinguishes the SageMaker training container from its model artifact?::The container is executable code and dependencies; the artifact contains the learned output. Example: reuse the same PyTorch training image on two monthly snapshots and register their two different checkpoints.

When should individual predictions use Asynchronous Inference rather than Batch Transform?::Use asynchronous serving when jobs arrive individually and each caller needs a result later. Example: queue each uploaded document on arrival and use a result location; use Batch Transform for a fixed list of archived PDFs.

Why use feature groups with online and offline stores rather than compute training and serving inputs independently?::Share consistent feature definitions while choosing the storage path for each workload. Example: train against the customer's historical order count at prediction time, but read the latest count for a live request.

What operational difference matters between multi-model serving and dedicated deployment per model?::Sharing compute saves cost but can add loading delay and contention. Example: host many rarely accessed model versions together, but test a dedicated endpoint for the hot model with a tight latency target.

Why might knowledge distillation keep more useful behavior than simply pruning a deployed model?::Distillation trains a smaller student to imitate the larger model, rather than just removing components. Example: teach a compact ticket classifier using the larger teacher's output distribution, then compare held-out minority-class recall.

When does active learning reduce the number of human labels you need?::Use model confidence to route uncertain samples to reviewers while validating auto-labeled examples. Example: people double-check photos of nearly identical product variants rather than labeling every obvious category from scratch.

Why does prediction accuracy monitoring often lag behind feature drift monitoring?::Accuracy needs actual outcomes, while feature drift can be measured from incoming data. Example: missing income values spike today; whether repayment predictions were correct may not be known for months.

How do Clarify's class imbalance and difference in proportions of labels metrics differ?::Class imbalance compares representation counts; the label-proportion difference compares outcome rates between facets. Example: group B can be underrepresented even if both groups have the same acceptance rate.

How can attribution drift occur even when prediction accuracy hasn't moved yet?::The model may rely on a different feature ranking under new inputs. Example: postcode becomes the top contributor, displacing recent purchase activity; investigate the shift before delayed outcome labels come back.

What question can SageMaker lineage answer that a registry approval flag cannot?::It can trace which runs and artifacts produced or consumed a model version. Example: find endpoint versions trained using a source dataset that was later found to contain duplicates.

How does a SageMaker Pipeline's directed acyclic graph express dependency?::A downstream step waits for the required upstream outputs; independent branches can run concurrently. Example: approval consumes both fairness and accuracy reports, while their evaluation jobs run in parallel.

Why does a Neo-compiled model need to match its edge target?::Compilation selects optimizations for a supported architecture and runtime. Example: validate the compiler target for the ARM device instead of copying the package compiled for an x86 machine.

What separates SageMaker Batch Transform from a real-time endpoint?::Batch Transform scores a dataset offline; a real-time endpoint serves interactive requests. Example: label yesterday's million tickets overnight, but use live inference for the ticket an agent is editing now.

How does a SageMaker shadow test differ from a canary rollout?::Shadow output is withheld from users; a canary exposes a small share to the new output. Example: compare v2 latency in shadow before allowing five percent of live callers to receive its predictions.

What does a SageMaker Model Registry approval gate prevent?::Deploying a model version simply because it trained most recently. Example: the deployment pipeline keeps using approved v5 until a human approves v6.
