# Coverage Audit

## What was audited

All 682 PDF pages were mapped to study sections. The extracted text of the deck was reviewed by section; 291 selected pages were also visually checked, including sparse-text images, major diagrams and tables, and representative console screens. This was **not** a full-resolution transcription of every screenshot, fine-print label or external lab. Linked videos, labs and separate documents were not audited as part of this PDF.

Technical mechanisms, configurations that change behavior, limitations, and decisions go in the cards or reference notes. Current AWS changes are separated in [[16 - Source Corrections]]. Course navigation, repeated material, obsolete prices or quotas, and incidental UI steps are mapped but intentionally not made into cards. The source deck itself is not copied into this archive.

## Prior decks reviewed

| Previous set | Finding | Disposition |
|---|---|---|
| 63-card quick review | Based on a separate 10-page review guide. It could not establish coverage of the 682-page source. | Consolidated its reusable foundations and compared service facts against the full deck. |
| 53-card full-course starter | Useful high-level sweep. Many pages on service configuration and model delivery had no dedicated explanation. | Retained distinct learning objectives; expanded ingestion, search storage, agents, operations, delivery, security and service comparisons. |
| 45-card applied deck | Stronger decision examples; intentionally selective. It did not map all page ranges or include section diagrams. | Keep it as the daily deck if the larger set is too much. This archive expands coverage and incorporates the surviving decision rules; do not activate both decks at once. |

## Page-range crosswalk

| PDF pages | Destination | Concepts mapped |
|---|---|---|
| 1–15 | [[00 - Start Here]] | Course scope and candidate profile; titles, legal notice and illustrations are navigational, not cards. |
| 16–28 | [[02 - Bedrock and Model Integration]] | Foundation models and access; Bedrock control/runtime endpoints and Converse; customization, continued pretraining and LoRA. |
| 29–51 | [[02 - Bedrock and Model Integration]] | RAG workflow; embedding and index choices; fixed, semantic and hierarchical chunks; filtering, ingestion freshness and evaluation. |
| 52–63 | [[02 - Bedrock and Model Integration]] | Multimodal paths, Guardrails, grounding and automated reasoning; redaction; versioned prompts, Flows and structured output. |
| 64–74 | [[02 - Bedrock and Model Integration]] | Prompt construction, examples and pitfalls; enterprise events; Well-Architected lifecycle. |
| 75–91 | [[03 - Data Preparation and Ingestion]] | Structure, JSON and parsing; multimodal extraction and custom output blueprints. |
| 92–110 | [[03 - Data Preparation and Ingestion]] | Data Wrangler flow, preview, transforms and export; Glue catalog, partitions, data quality and metrics. |
| 111–119 | [[03 - Data Preparation and Ingestion]] | Transcribe, custom vocabulary/models and toxicity; Comprehend classification, entities and Medical. |
| 120–144 | [[04 - Search and Storage]] | OpenSearch indexing, sharding, replicas, tiering and operations; vector engines, compression and retrieval pipelines. |
| 145–159 | [[04 - Search and Storage]] | S3 Vectors; RDS and Aurora replicas/storage/availability; pgvector. |
| 160–192 | [[04 - Search and Storage]] | DynamoDB keys, capacity, reads/writes, DAX, TTL, vector indexing, freshness and reranking. |
| 193–220 | [[04 - Search and Storage]] | S3 storage classes, lifecycle, replication, encryption and access points. |
| 221–239 | [[05 - Agents and Workflows]] | Agent loop, orchestration patterns, worker/supervisor and Strands; selection and memory. |
| 240–259 | [[05 - Agents and Workflows]] | AgentCore runtime, tools, Gateway, identity, policy, memory, evaluation and MCP; OpenAPI and approvals. |
| 260–283 | [[05 - Agents and Workflows]] | Q Business/Apps and Amazon Quick; indexing, connectors, agents, applications, flows, security and pricing caveats. |
| 284–305 | [[06 - Cost Latency and Reliability]] | Tokens, model selection, provisioning, caching, streaming, performance, scaling, failover and cross-Region inference. |
| 306–325 | [[07 - SageMaker Model Lifecycle]] | Training, processing, deployment, safeguards, optimization and labeling. |
| 326–341 | [[07 - SageMaker Model Lifecycle]] | Monitor, Clarify, registry, lineage, Neo/edge and Unified Studio. |
| 342–373 | [[08 - Application Integration and Delivery]] | Lambda, API Gateway, AppConfig, Step Functions and failure handling. |
| 374–396 | [[08 - Application Integration and Delivery]] | Source/build/deploy, buildspecs, blue-green, MLflow, AppSync, Outposts and Wavelength. |
| 397–417 | [[08 - Application Integration and Delivery]] | Queue delivery and scaling; Amplify, EventBridge, SNS and AppFlow. |
| 418–433 | [[09 - Evaluation and Observability]] | Trace, human/model/metric evaluation, deployment validation and responsible AI. |
| 434–453 | [[09 - Evaluation and Observability]] | CloudWatch logs, routing, alarms, canaries/RUM; CloudTrail events and audit. |
| 454–469 | [[09 - Evaluation and Observability]] | X-Ray traces and Lake Formation access permissions; retired Governed Tables distinction. |
| 470–491 | [[10 - Security Identity and Compliance]] | Least privilege, privacy concepts, IAM, MFA, IAM Identity Center and Control Tower. |
| 492–509 | [[10 - Security Identity and Compliance]] | Encryption roles and KMS, Macie, secrets, Cognito and WAF. |
| 510–522 | [[10 - Security Identity and Compliance]] | VPC topology, routing, security boundaries, peering/endpoints, VPN and Direct Connect. |
| 523–548 | [[11 - Supporting Services - Analytics and Compute]] | Athena, EMR, QuickSight/SPICE and streaming via Kinesis/MSK. |
| 549–574 | [[11 - Supporting Services - Analytics and Compute]] | EC2, ECS/EKS/Fargate/ECR, Lex/Connect and DocumentDB/cache/Neptune. |
| 575–604 | [[11 - Supporting Services - Analytics and Compute]] | Infrastructure tooling and deployment artifacts; A2I, Kendra, Lex, Rekognition, Textract and Transcribe. |
| 605–619 | [[11 - Supporting Services - Analytics and Compute]] | Scaling, cost investigation, Grafana and Systems Manager. |
| 620–644 | [[12 - Supporting Services - Network Storage and Transfer]] | DataSync and Transfer Family; CloudFront, load balancers, Global Accelerator and Route 53. |
| 645–654 | [[12 - Supporting Services - Network Storage and Transfer]] | EBS snapshots, AZ locality, EFS and storage trade-offs. |
| 655–663 | [[13 - Architecture Decisions and Case Studies]] | Vector store shortlist, Step Functions criteria and internal vs. public chat architecture. |
| 664–682 | [[14 - Exam Preparation]] | Prep resources and approach; replace slide-era logistics with official links; career-path visuals are reference only. |

The optional CSV indexes each individual page and records whether it was checked visually in addition to text review. A visually checked page was not necessarily transcribed in full.
