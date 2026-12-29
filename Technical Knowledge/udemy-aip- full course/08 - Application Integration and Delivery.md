# Application Integration and Delivery

#flashcards

**Core model:** An API receives a request, a worker executes code, a queue absorbs bursts, a state machine owns progress, and a delivery pipeline changes what runs. Those are distinct jobs.

```mermaid
flowchart TD
    UI["Client or Amplify app"] -->|request| API["API Gateway"]
    API -->|synchronous call| L["Lambda: validate and invoke"]
    L --> BR["Bedrock"]
    API -->|enqueue job| Q["SQS"]
    Q -->|buffered work| W["Worker"]
    W --> SF["Step Functions: branch and retry"]
    SF -->|large payload via reference| S3["S3"]
    SF -->|publish status| EB["EventBridge: match and route"]
    EB -->|fan out notification| SNS["SNS"]
    C["Versioned source"] --> P["CodePipeline"]
    P --> B["CodeBuild: test and package"]
    B --> D["CodeDeploy: shift traffic"]
    D -.->|release version| L
    A["AppConfig: validate and roll out"] -.->|change settings| L
```

**Terminology:** CRUD = create, read, update, delete. ETL = extract, transform, load. CI/CD = continuous integration and continuous delivery or deployment. API Gateway is the front door; IAM = Identity and Access Management; ACM = AWS Certificate Manager. Events describe something that happened, whereas queued jobs are work to be processed. An artifact is a versioned pipeline output, not the same thing as an optional build cache.

## Source-derived reference

- **342–357 · Lambda, serverless APIs and processing.** An event invokes code without your fleet management; execution still has time, concurrency and payload limits. Uses include file transforms, streaming transformations, lightweight ETL, scheduled tasks, application CRUD, webhook validation, model invocation, agent tool handlers, and model-output aggregation. Supported runtimes change; container images broaden packaging choices. Triggers/integrations shown include S3, SES, Data Firehose, Kinesis streams, DynamoDB, SNS, SQS, AWS Config, legacy IoT Button, Lex, CloudWatch, CloudFormation, API Gateway, CloudFront, Cognito-related workflows, and CodeCommit. The diagrams connect web clients to API Gateway/Lambda with identity and DynamoDB, illustrate stream-fed order history and transaction alarms, and show S3-triggered OpenSearch indexing and legacy Data Pipeline activation. The Redshift example batches S3 loads with COPY and records processed inputs; the Kinesis example batches shard records, retries failures, and can hold up progression behind a poison record. Tune batch size/payload, parallelization, failure age, retry and partial batch handling to match your workload. Do not treat depicted trigger types as one interchangeable integration mechanism.
- **358–363 · API Gateway.** REST, HTTP and WebSocket APIs have different capabilities. REST concepts include stages, version paths, OpenAPI import, request validation/mapping, caching, documentation/SDK generation, and usage plans. Lambda proxy, HTTP proxy, and AWS service integrations solve different needs; p360 illustrates direct stream ingest to Kinesis Data Streams with Data Firehose delivery to S3. Edge-optimized REST endpoints use a managed CloudFront distribution while the API stays in one Region; Regional REST APIs may sit behind a separately managed CloudFront distribution; private REST APIs use an interface endpoint and resource policy. Use IAM, Cognito or authorizers as supported; API keys identify usage-plan clients, are not authentication, and throttles/quotas are best effort. Custom domain certificates are in us-east-1 for edge-optimized REST and the API Region for Regional; Route 53 alias/DNS mapping associates the name. Use request schemas for structure, backend checks for token/semantic budgets, and load-test usage settings against model capacity; p363 rates are illustrative.
- **364–373 · AppConfig and workflow execution.** AppConfig supports dynamic model selections/flags and configuration profiles separately from code; validate syntax with JSON Schema where applicable or meaning through Lambda; use progressive deployment and CloudWatch alarm monitoring for rollback. The architecture shows clients polling configuration and alarm-driven reversal. Step Functions state machines encode Task, Choice, Wait, Parallel, Map, Pass, Succeed and Fail. Parallel runs different branches; Map repeats steps for items from sources such as JSON/CSV/S3 as supported. The three examples diagram train/save/transform, generate/tune/save/transform, and submit batch work with separate success or failure notification. Combine Retry/Catch, explicit review or model routing, and an externally persisted breaker when needed. Large inputs/outputs belong in object storage with a reference passed through the state machine. Bedrock service integrations can invoke models or start supported customization jobs; specify guardrail parameters where supported. Standard can run up to a year; Express up to five minutes; the payload quota is 256 KiB, not an invitation to transport raw datasets.
- **374–389 · CI/CD.** CodePipeline sequences or parallelizes source/build/test/approval/deploy actions and can invoke Lambda or Step Functions. S3 artifact storage passes outputs to later actions; use EventBridge for execution-state notifications, action details for failure and role permissions when delivery is blocked, and CloudTrail for API audit. CodeBuild runs compilation and tests in a managed build image (standard or custom); source + image + buildspec govern repeatability. Buildspec includes environment values from Parameter Store or Secrets Manager, install/pre-build/build/post-build, artifacts, and dependency cache; cache is optional, distinct from deployable output. Logs can go to CloudWatch Logs/S3; KMS, IAM and VPC setup have separate jobs. CodeDeploy AppSpec controls the deployment, lifecycle hooks and traffic strategy; EC2/on-premises uses the agent and artifact permissions, may replace hosts or update in place; Lambda deploys versions behind aliases; ECS CodeDeploy blue/green switches between target groups. All-at-once, linear and canary are different traffic shifts; support depends on platform and balancer. Alarm health or hook failures can trigger rollback when configured.
- **390–396 · Alternate application and placement building blocks.** Managed MLflow on SageMaker AI tracks experiments, versions and evaluation/tracing context; integrate with Studio, Model Registry/inference, and IAM as applicable. AppSync offers managed GraphQL and real-time APIs; resolvers use JavaScript or VTL mappings where supported, including Lambda-backed inference. Outposts extend selected AWS infrastructure into a customer site for on-premises locality; verify which resources, identity flows, dependencies and inference remain local, and account for physical security. Wavelength puts selected computing in carrier facilities and connects back to its parent Region; divide latency-sensitive eligible work from heavier Regional work, and check actual service/price/coverage constraints.
- **397–417 · Messaging and integration.** SQS separates producer and worker scaling; Standard delivery is at least once with best-effort order. Receive gives temporary invisibility; process idempotently, then delete; retention is finite, failing work can be redriven, and workers can scale on backlog or age. Scope roles and queue policies, especially for cross-account or service-to-service publishing; transport and at-rest encryption are separate. Amplify provides frontend hosting/deployment and library/backend integrations such as authentication, APIs, storage or analytics. EventBridge routes by event pattern, can coordinate scheduled work (dedicated EventBridge Scheduler available), exposes default/partner/custom buses, supports archive/replay, schema discovery and versioning, and permits cross-account delivery via appropriate resource policies and roles. SNS fans a publication out to subscriptions; filter policies may route by attributes or body, and subscribers include SQS, Lambda, HTTP(S), email, SMS/mobile and delivery integrations as supported. Distinguish publishing to a topic from direct mobile platform endpoint publishing. AppFlow moves mapped and optionally filtered/validated data between supported SaaS connectors, S3, Redshift and other supported destinations on a schedule, event, or demand; availability, source/destination pair and private-connectivity support vary.

## Current-behavior checks and supplement

- **p347, p352–353:** slide diagrams have legacy product names. AWS lists [Kinesis Data Analytics for SQL in full shutdown](https://docs.aws.amazon.com/general/latest/gr/full_shutdown_services.html) and [AWS Data Pipeline unavailable to new customers](https://docs.aws.amazon.com/datapipeline/latest/DeveloperGuide/DocHistory.html). Use the generic streaming/ETL pattern; for replacement paths evaluate Managed Service for Apache Flink, Glue, or Step Functions against the actual need.
- **p355, p363, p366, p373:** see [Lambda Kinesis processing configuration](https://docs.aws.amazon.com/lambda/latest/dg/services-kinesis-parameters.html), [API Gateway usage-plan caveats](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-api-usage-plans.html) and [Step Functions quotas](https://docs.aws.amazon.com/step-functions/latest/dg/service-quotas.html). Default behavior is not the only configurable behavior.
- **p365, p382, p389, p395:** [CloudWatch Evidently support ended](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/DocumentHistory.html); [CodeBuild buildspec location is configurable](https://docs.aws.amazon.com/codebuild/latest/userguide/build-spec-ref.html); [CodeDeploy ECS supports ALB or NLB with distinct strategies](https://docs.aws.amazon.com/codedeploy/latest/userguide/deployment-configurations.html); [Wavelength resource prices can differ](https://aws.amazon.com/wavelength/pricing/). Don't memorize console screenshots, example throughput/cost figures, exact runtime lists, or legacy branded icons as durable facts.
- The diagrams and scenarios in this note are original learning syntheses. Source trace: [course deck, PDF p342–417](https://drive.google.com/file/d/1JvVwHOGoPhslM9GOBO4eWKyQ4CId-DeX/view). Visual checks: p345, 351–353, 360, 364, 367–369, 375, 381, 389, 405, 407, 411, 417.

## Flashcards

Why use an event-driven Lambda function for a small file transformation?::It runs the transformation when a file arrives without maintaining an idle worker. Example: an S3 upload invokes a function to produce thumbnail metadata even when uploads stop overnight.

When is an API Gateway AWS service integration preferable to a Lambda proxy?::When the gateway can authorize and map the request straight to the service with no custom work. Example: put an upload job on SQS directly; add Lambda only if per-tenant business rules require code.

Why batch Amazon S3 inputs before a Redshift COPY?::COPY is designed to load many staged records efficiently rather than issue a database call per event. Example: aggregate a minute of click files, load one manifest, and record the processed batch ID.

How does partial batch failure reporting help a Lambda consumer of a Kinesis stream?::It identifies failed records so processing can restart from the failure checkpoint rather than treating the whole response as failed. Example: report a malformed record’s sequence number; later records may still replay, so make writes idempotent.

What does an API Gateway private REST endpoint change?::Access reaches the API through a VPC interface endpoint instead of its ordinary public endpoint path. Example: internal batch clients use a specific permitted VPC endpoint while the resource policy denies unapproved endpoints.

Why is an API Gateway API key not proof of a caller's identity?::A usage-plan key meters a client; independent authentication and authorization are still needed. Example: authenticate a broker with IAM or a JWT in the appropriate API type before enforcing that client's quota.

Why choose AWS AppConfig for a model version change instead of a new code deployment?::It validates and rolls out runtime configuration separately, with monitored rollback if configured. Example: move a small portion of clients to a new model ID; a latency alarm can restore the previous configuration.

How does a Step Functions Map state differ from a Parallel state?::Map repeats one workflow for each collection item; Parallel runs separately defined branches. Example: Map classifies every uploaded file, while Parallel runs one billing check and one compliance check.

When should a Step Functions state pass an S3 reference instead of an entire result?::When the data is too large to carry within the state payload quota. Example: save a 10 MB evaluation result to S3 and pass its object key to the scoring state.

How do AWS CodePipeline, CodeBuild, and CodeDeploy divide delivery work?::Pipeline sequences actions, Build runs tests and packages code, and Deploy releases the resulting revision. Example: stage a revision in S3 after tests, wait for manual approval, then shift the Lambda alias.

What distinguishes a CodeBuild buildspec from a CodeDeploy AppSpec?::The buildspec controls build commands and outputs; AppSpec defines deployment targets or hooks. Example: Maven runs in buildspec, while a deployment lifecycle hook validates service health before traffic advances.

What makes a blue/green deployment easier to roll back than an in-place deployment?::The original environment can remain intact while traffic moves to a replacement. Example: when errors rise on green ECS tasks, redirect traffic to the healthy blue target group instead of reinstalling code.

What is managed MLflow useful for before a model change is approved?::It tracks the experimental runs and evidence behind a release decision. Example: compare two classifiers’ dataset versions, metrics and artifacts rather than judging a model by the final notebook output alone.

When would AWS AppSync fit a GenAI front end better than a single REST endpoint?::When clients need a managed GraphQL or real-time interface across data sources. Example: a GraphQL resolver calls Lambda only for a generated summary field while other fields use application data.

What distinguishes AWS Outposts from AWS Wavelength?::Outposts extends selected AWS infrastructure into your site; Wavelength places selected AWS compute in carrier facilities. Example: keep an on-site data-processing dependency local with Outposts or shorten network paths for nearby mobile clients with Wavelength.

Why should an Amazon SQS Standard consumer delete a message only after a durable result?::Standard delivery can repeat, and deletion before committing loses retriable work. Example: write the index update with a deduplication key, then delete the message; a crash between those steps can safely replay the update.

When is Amazon SNS preferable to sending one job to Amazon SQS?::Use SNS when one publication should reach multiple subscriptions; SQS buffers work for consumers. Example: publish an ingestion completion once to a topic, then deliver to independent billing and audit queues.

How does EventBridge differ from a plain notification fan-out?::It routes events to targets based on event patterns and supports workflow-oriented bus features such as archiving. Example: route a failed indexing event to incident handling and a successful upload event to enrichment.

When would you pick Amazon AppFlow rather than writing a custom data connector?::When a supported source-to-destination transfer meets your mapping, filtering, and timing needs. Example: move selected Salesforce fields to S3 nightly without operating a custom polling service.

How should an SQS worker avoid duplicating a side effect after processing succeeds but acknowledgement fails?::Make the write idempotent with a stable business key. Example: the same document and version upsert one index entry when the queue redelivers the message.
