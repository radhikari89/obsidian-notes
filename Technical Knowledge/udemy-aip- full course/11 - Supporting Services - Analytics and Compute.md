# Supporting Services: Analytics, Compute and Operations

#flashcards

Source: [course PDF](https://drive.google.com/file/d/1JvVwHOGoPhslM9GOBO4eWKyQ4CId-DeX/view#page=523), pp. 523–619. The diagram is supplemental synthesis; arrows show one feasible pipeline, not mandatory wiring.

## Mental model: from raw signal to operational decision

```mermaid
flowchart TD
  Events["Operational events"] -->|"publish"| Stream["Kinesis Data Streams or MSK"]
  Stream -->|"consumer persists"| Lake["S3 event lake"]
  Lake -->|"ad hoc SQL"| Athena["Athena"]
  Lake -->|"distributed processing"| EMR["EMR"]
  EMR -->|"write curated data"| Lake
  Athena -->|"query results"| BI["QuickSight dashboards"]
  Build["CodeArtifact and infrastructure as code"] -->|"package and deploy"| App["App on EC2, ECS or EKS"]
  App -->|"metrics and logs"| Ops["Grafana and operational tools"]
  App -->|"operational events"| Events
```

## Terminology

- **SPICE:** Super-fast, Parallel, In-memory Calculation Engine, imported analytics storage. **HDFS:** Hadoop Distributed File System. **MSK:** Managed Streaming for Apache Kafka.
- **ECS:** Elastic Container Service. **EKS:** Elastic Kubernetes Service. **ECR:** Elastic Container Registry. **CSI:** Container Storage Interface.
- **CDK:** Cloud Development Kit. **SAM:** Serverless Application Model. **SSM:** AWS Systems Manager service prefix.

## Source coverage reference

- **pp. 523–529, query and data processing:** Athena runs SQL over supported formats in S3 without a separate import; partition pruning and columnar formats can lower bytes scanned. Use logs in S3 for ad hoc diagnostics or analysis. EMR supports distributed frameworks including Spark and Hadoop; primary nodes coordinate, core nodes can hold HDFS and run work, and task nodes run work without hosting HDFS. Transient clusters suit finite steps whose durable outputs are elsewhere; long-running clusters keep an environment available. Consider interruption risk when using Spot task capacity.
- **pp. 530–541, BI and data access:** QuickSight/Quick BI builds reports, ad hoc analysis, dashboards and anomaly views. SPICE imports accelerate repeated interactive queries but have refresh/freshness and capacity trade-offs; direct query hits the source. Use Glue for substantial ETL. Sources include databases, Athena/S3, SaaS and files as supported. Design dataset row/column access separately from source credentials and network reachability. Private VPC connections, route and security group configuration, peering/Transit Gateway/PrivateLink and cross-account patterns depend on source, Region and edition. The slide saying no customer-provided encryption keys is outdated: supported SPICE datasets can use a customer-managed KMS key. [AWS KMS keys for Quick](https://docs.aws.amazon.com/quick/latest/userguide/managing-aws-kms-keys.html).
- **pp. 542–548, streams:** Kinesis Data Streams retains ordered-by-shard records for replay; choose partition keys to co-locate events that need sequencing and avoid hot shards, and handle retries/duplicates. Provisioned mode manages shards explicitly; on-demand manages stream capacity with documented scaling behavior. Producers, client libraries, Lambda, Managed Service for Apache Flink, Firehose and other consumers serve different processing/delivery roles. MSK preserves Kafka topics, partitions, consumer groups and existing tooling; choose managed broker or serverless options as applicable. The deck's 1 MiB limit is the Kinesis default, not the full configurable maximum; consumer support still matters. New supported MSK versions can use KRaft rather than ZooKeeper. [Kinesis large records](https://docs.aws.amazon.com/streams/latest/dev/large-records.html) · [MSK metadata modes](https://docs.aws.amazon.com/msk/latest/developerguide/metadata-management.html).
- **pp. 549–564, hosting and contact centers:** EC2 choices include OS, CPU/memory/network/storage, security groups and launch user data (first boot by default; not a secret store). ECS and EKS orchestrate tasks/pods, ECR stores images, Fargate provides managed task/pod capacity. EC2-backed ECS requires host capacity and agent management; ECS instance, execution, and task roles are distinct. Match ALB versus NLB to protocol/features. EKS can use managed/self-managed EC2 nodes or supported Fargate workloads; use a compatible CSI driver and StorageClass for persistent volumes. EFS can provide shared filesystem storage for supported ECS/EKS workloads. Lex identifies intents (including speech inputs); Connect orchestrates a contact center and its contact flows.
- **pp. 565–574, data-layer choices:** DocumentDB offers MongoDB compatibility for document-oriented workloads; verify features and compatibility instead of assuming equivalence. ElastiCache supports low-latency caching and shared sessions; cache-aside requires invalidation or expiry. Valkey/Redis OSS offer richer data structures, replication and applicable persistence features versus typical Memcached use; assess engine and deployment differences. Amazon MemoryDB is a durable in-memory database; selected configurations support vector search. Don't assume claimed speed or recall without benchmarking engine, dimensions, filters and load. Neptune Database serves graph relationships; Neptune Analytics can run graph and vector operations, such as top-K similarity over nodes.
- **pp. 575–592, delivery:** CDK constructs synthesize into CloudFormation templates; SAM provides serverless templates and local testing tools (can use a synthesized CDK template in supported workflows). CloudFormation manages stacks using declarative resource dependencies; review changes, clean up test stacks and use Infrastructure Composer when helpful. Console, CLI, and SDK are interfaces to AWS; for workforce and workloads prefer federation/roles rather than static access keys. CodeArtifact stores package versions, can proxy approved upstreams, use resource policies and emit events for CI; an npm/Maven repository is not a container registry.
- **pp. 593–604, supporting ML APIs:** Amazon Augmented AI (A2I) introduces human review; Kendra indexes enterprise documents for search; Lex handles conversational intents; Rekognition recognizes image/video features and can label/moderate; Textract extracts document text, forms and tables; Transcribe handles speech-to-text, custom vocabulary/language models, and supported redaction/language identification and toxicity features. Match the operation and supported configuration to the modality. Treat confidence scores as routing inputs, not guarantees; calibrate moderation against real cases.
- **pp. 605–619, operations:** Auto Scaling adjusts capacity with a policy such as target tracking; choose the metric/type and account for warmup and scale-in effects. Cost Anomaly Detection alerts on unexpected spend; Cost Explorer analyzes spend/usage, forecasts and recommendations subject to retention/granularity. Managed Grafana unifies supported metrics/logs/traces data sources with managed workspaces and identity; separate dashboards from collection/storage. Systems Manager supports managed-node patching, commands, inventory, Session Manager and Parameter Store. Session Manager requires managed-node prerequisites (agent, permissions, and service connectivity), not public SSH. Parameter Store provides versioned application configuration and optional KMS-backed SecureString; use Secrets Manager when a credential needs managed rotation.

## Flashcards

When is Athena a good fit compared with processing a dataset in an EMR job?::Use Athena for ad hoc SQL over supported data in S3. Example: query yesterday's ALB request records without launching a Spark cluster.

Why can Athena cost less against partitioned Parquet than a flat CSV lake?::Partition pruning and column selection can reduce bytes read. Example: a one-day query for status code need not read last month's files or every column.

What separates an EMR task node from a core node?::A task node runs jobs but does not store HDFS data. Example: add interruptible task capacity to process S3 files without putting HDFS blocks on those workers.

What does SPICE trade for faster QuickSight dashboards?::It serves imported data, so freshness depends on refresh. Example: board reports tolerate a nightly snapshot; a live incident view may need more frequent refresh or direct query.

Why choose the same Kinesis partition key for events from one account?::It routes that account's records to the same shard at a time. Example: keep signup and activation on one ordered path rather than treating whole-stream order as guaranteed.

When does Amazon MSK fit better than a new Kinesis Data Streams integration?::When retaining Kafka protocols, topics and client behavior is a requirement. Example: migrate existing Kafka producers and Flink consumers without rewriting their producer API.

What changes when an ECS service moves from EC2 capacity to Fargate?::AWS manages the task compute capacity instead of your team managing container hosts. Example: deploy the same compatible task definition without patching the cluster's EC2 fleet.

What does an ECS task role control?::The AWS actions that code running inside that task can perform. Example: the app reads support files from S3, while container image pulls are authorized separately by the task execution role or relevant infrastructure configuration.

When is Amazon EKS preferable to ECS?::When the workload needs the Kubernetes API or ecosystem. Example: a team can retain its Helm charts and Kubernetes operators rather than translate deployment manifests into ECS task definitions.

What makes a cache-aside application return stale values even when its database is correct?::The cached value outlives a source-data change unless expiry or invalidation refreshes it. Example: invalidate a plan's price when billing publishes the new amount.

When would you use a persistent in-memory database rather than a disposable cache?::When loss of in-memory state would lose authoritative data. Example: a rebuildable rendered response can be cached, but unprocessed durable session events need a persistence design.

What problem fits Neptune's graph model better than plain document similarity search?::Answering questions that depend on traversing relationships. Example: find which applications depend on a retired service through chains of owners and APIs.

How are AWS SAM and CDK different despite using CloudFormation?::SAM is serverless-focused and declarative; CDK synthesizes templates from general-purpose code and constructs. Example: use a SAM template for a Lambda API, or reusable CDK constructs across a larger platform.

What does CodeArtifact store that Amazon ECR is not designed to serve?::Package-manager dependencies and versions. Example: Maven pulls an approved Java library from CodeArtifact; ECS pulls a built container image from ECR.

Why keep human review in a Rekognition moderation workflow for borderline scores?::Model scores do not settle ambiguous policy decisions. Example: automatically accept low-risk product photos, but queue ambiguous artwork for a reviewer.

What is the actionable difference between Cost Anomaly Detection and Cost Explorer?::Anomaly Detection alerts on unusual spend; Cost Explorer helps investigate cost and usage. Example: investigate an alert by grouping spend by service, account and tag.

How can Systems Manager Session Manager reduce exposure when administrators need shell access?::It connects to a properly managed node without inbound SSH. Example: a private instance has no public IP or open port 22, but an authorized engineer can open an audited session.

When does Secrets Manager fit better than a Parameter Store configuration value?::When the credential needs a dedicated secret lifecycle such as managed rotation. Example: store a feature endpoint in Parameter Store and rotate the database password through Secrets Manager.
