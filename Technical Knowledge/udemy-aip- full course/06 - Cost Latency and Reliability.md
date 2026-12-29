# Cost, Latency and Reliability

#flashcards

**Source:** Course PDF pages 284–305. Choose the intervention from the measured symptom, and validate cost, quality and operational risk together.

## Mental model

```mermaid
flowchart TD
  A["Measure quality, cost and latency"] --> B{"Main bottleneck?"}
  B -->|Input| C["Count and prune tokens"]
  B -->|Serving| D{"What is slow?"}
  C --> Z["Retest on a fixed workload"]
  D -->|Repeated input| E["Test scoped caching"]
  D -->|Time to first token| F["Profile and stream"]
  D -->|Load or failures| H["Check capacity, retries and fallback"]
  E --> Z
  F --> Z
  H --> Z
  Z -->|Compare quality, p95 and cost| A
```

**Vocabulary.** TTFT = time to first token. Output tokens per second measures the rate after output starts; end-to-end latency includes retrieval, model calls, tools and response delivery. TPM and RPM are token and request rates per minute. A retry budget limits repeated work; a cold start includes setup before useful work.

## Source coverage and decision notes

- **284–289 | Measurement and prompt budgets:** CountTokens measures input for a supported model before a full invocation; the same text can have a different count for a different model. Use actual input/output, invocation count, latency, throttling, client/server errors, and token-cost data to choose a lever. Prune redundant retrieved chunks, filter irrelevant evidence, summarize old turns or bound output through a supported max-token setting. Structured JSON controls shape, not necessarily length or correctness. A smaller model can classify or compress context before stronger reasoning. Score representative answers with human review, a calibrated judge or a task metric before optimizing cost. Managed Bedrock Intelligent Prompt Routing routes among supported models within the same family; application routing can apply a different contract. [CountTokens](https://docs.aws.amazon.com/bedrock/latest/userguide/count-tokens.html) · [Intelligent prompt routing](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-routing.html).
- **290–294 | Capacity and caches:** Batch embeddings or use supported Bedrock Batch Inference for offline processing with S3 input/output. Plan both RPM and TPM; use actual quotas and booking models rather than assuming a rate increase. Provisioned Throughput commits model capacity for supported workloads; use the provisioned resource ID for that path. The blanket claim that all custom models must use Provisioned Throughput is outdated: [eligible custom models support on-demand deployment](https://docs.aws.amazon.com/bedrock/latest/userguide/deploy-custom-model-on-demand.html). CloudWatch measures utilization, and Cost Explorer can attribute spend where tagging or cost dimensions support it. Tensor parallelism divides model work/weights across accelerator devices; communication overhead matters. Semantic response caching searches embeddings of similar requests and returns an earlier answer; it needs access/freshness scoping and threshold tests. Model prompt caching reuses an eligible stable prefix and still runs generation; check model-specific minimums, lifetime and read/write rates. Edge caches can help public deterministic responses or static assets; an identical fingerprint must represent an equivalent and safely shareable request. Don't cache personalized replies across callers. [Prompt caching](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-caching.html) · [Scaling guidance](https://docs.aws.amazon.com/bedrock/latest/userguide/scaling-throughput-best-practices.html).
- **295–299 | Latency and quality:** Parallelize independent tool calls, precompute repeated work, stream, and evaluate supported latency-optimized inference on TTFT, generated tokens per second and end-to-end latency. Clean or split query intent before lookup, preserve exact identifiers, and use hybrid scoring if both language intent and literal terms matter. Tuning knobs include temperature (sampling distribution), top-p (cumulative probability), and top-k (candidate count), whose availability and interactions vary by model. Use controlled comparisons, not the retired CloudWatch Evidently service. Profiling and user feedback reveal which intervention earns its cost. Asking for a visible reasoning chain neither guarantees correctness nor substitutes for tests; measure evidence use and outcomes. [CloudWatch document history](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/DocumentHistory.html).
- **300–305 | Infrastructure and failure behavior:** Size CPU/GPU memory to the model and traffic. Increase supported artifact download and container health-check timeouts only if measured initialization needs them. Accelerator interconnects, distributed serving engines, warm pools and on-demand lifecycle management solve different problems; measure the overhead. Tune bounded exponential backoff, jitter, and connection pooling to quota, timeout and workload. The exact slide retry milliseconds and connection count are sample inputs, not universal defaults. Regional profiles spread eligible requests within the documented routing scope; Global and geography-specific options differ. Service control policies (SCPs) and IAM must allow relevant routing and inference operations; a denial is not fixed by retrying. Cross-Region pricing/discount values, supported models, and destination lists are volatile. [Inference destinations](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles-support.html) · [Cross-Region inference](https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html).

## Flashcards

Which metric reveals a streaming delay that total request duration masks?::Time to first token measures how long the caller sees no output. Example: compare two requests that both finish in four seconds, but only one starts showing text in 250 ms.

What can you remove first when retrieved context makes a prompt too large?::Drop irrelevant and redundant passages while keeping the evidence needed to answer. Example: keep the two clauses governing mileage reimbursement rather than sending ten overlapping handbook chunks.

How do you decide whether a cheaper foundation model belongs on the routine request path?::Compare its acceptable-answer rate and actual cost on representative traffic. Example: route simple ticket classification to a lower-cost model only after a confusion-matrix check shows its errors are acceptable for that queue.

What does managed Bedrock Intelligent Prompt Routing choose between?::It selects among supported candidate models in the same model family. Example: use a compatible router for easy and hard questions within that family; use an application-level contract for routing across unrelated providers.

Why size a Bedrock workload using tokens per minute as well as requests per minute?::Request size changes how quickly the token budget is consumed. Example: 100 requests with 20,000 input tokens each can run out of token capacity sooner than 200 brief prompts.

When is batch inference preferable to a synchronous model call per item?::Use batch for large offline jobs with no user waiting for each answer. Example: submit an overnight classification input dataset from Amazon S3 and consume results after completion instead of opening thousands of interactive sessions.

When do prompt caching and semantic response caching save different work?::Prompt caching reuses prefix processing but generates a new answer; semantic caching may return a prior answer. Example: reuse a large public instruction prefix for different tickets, but avoid treating two subtly different refund questions as an identical cached answer.

Why must a semantic response cache apply an authorization and freshness boundary before serving a hit?::Similarity is not permission and does not prove the answer is current. Example: two departments ask “what is my limit?” but use different budgets; a shared cache key could disclose the other department's limit.

When should an inference client stop retrying rather than back off again?::Stop at its retry budget or when the error is non-transient. Example: stagger attempts after a 429, but fix a model request rejected for an invalid payload instead of retrying the same bytes.

What cost does an HTTP connection pool save in a high-throughput model client?::It amortizes connection setup across many calls. Example: reuse already-open connections for a burst of predictions instead of negotiating a new TCP and TLS connection for each one.

Why can a geography-specific inference profile still fail under an AWS Organizations SCP?::The policy may deny an AWS Region that the profile can route to. Example: an approved model in the source Region is not enough if the selected profile can invoke a covered destination explicitly blocked by the organization.

What does tensor parallelism solve before it solves the latency problem?::It partitions model computation and weights so no single accelerator must hold the entire model. Example: split a large model across GPUs to fit its working set, then benchmark whether device-to-device communication slows small batches.

What does the Bedrock CountTokens operation tell you before inference?::The model-specific input token count for a supported request. Example: a measured 11,200-token prompt exceeds your app's 8,000-token budget, so remove weak passages before calling the model.

When is opening a circuit breaker better than adding more retries?::When the dependency keeps failing and further requests magnify delay or load. Example: after repeated model timeouts, serve search-only results until a recovery probe succeeds.

What separate location check is needed even when a Bedrock knowledge index is in an approved Region?::Verify where the selected model and inference profile can actually process the request. Example: a Frankfurt index does not make a Global profile EU-only.
