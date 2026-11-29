# Official objective coverage checklist

[AWS exam guide](https://docs.aws.amazon.com/aws-certification/latest/ai-professional-01/ai-professional-01-domain1.html) — inspected for this revision.

All 28 skills are mapped below. Example-level entries are a study checklist, not proof of full explanation or verification. Check each against its note before marking it complete.

## 1.1.1 — [[1.1.1 Architecture and requirements]]
- [ ] Model fit
- [ ] integration patterns
- [ ] deployment choices
- [ ] functional and nonfunctional constraints

## 1.1.2 — [[1.1.2 Proof of concept]]
- [ ] Bedrock prototype
- [ ] feasibility
- [ ] performance
- [ ] business value

## 1.1.3 — [[1.1.3 Reusable architecture]]
- [ ] Standard components
- [ ] Well-Architected Framework
- [ ] Generative AI Lens

Expanded: [[1.1.3a Six pillars and Generative AI Lens]] and [[1.1.3b Standardized technical components]].

## 1.2.1 — [[1.2.1 Model selection]]
- [ ] Benchmarks
- [ ] capabilities
- [ ] limitations

## 1.2.2 — [[1.2.2 Dynamic model routing]]
- [ ] Lambda
- [ ] API Gateway
- [ ] AppConfig
- [ ] provider switching

## 1.2.3 — [[1.2.3 Resilience]]
- [ ] Step Functions circuit breaker
- [ ] cross-Region inference
- [ ] regional deployments
- [ ] graceful degradation

## 1.2.4 — [[1.2.4 Customization lifecycle]]
- [ ] SageMaker AI deployment
- [ ] LoRA
- [ ] adapters
- [ ] Model Registry
- [ ] automated deployment
- [ ] rollback
- [ ] retirement

## 1.3.1 — [[1.3.1 Data validation]]
- [ ] Glue Data Quality
- [ ] Data Wrangler
- [ ] Lambda
- [ ] CloudWatch metrics

## 1.3.2 — [[1.3.2 Multimodal processing]]
- [ ] Text, images, audio, tables
- [ ] Bedrock multimodal
- [ ] SageMaker Processing
- [ ] Transcribe

## 1.3.3 — [[1.3.3 Inference input formatting]]
- [ ] Bedrock JSON
- [ ] SageMaker endpoint payloads
- [ ] conversation formatting

## 1.3.4 — [[1.3.4 Input enhancement]]
- [ ] Bedrock text reformatting
- [ ] Comprehend entities
- [ ] Lambda normalization

## 1.4.1 — [[1.4.1 Vector architecture]]
- [ ] Knowledge Bases hierarchy
- [ ] OpenSearch Neural plugin
- [ ] RDS and S3
- [ ] DynamoDB alongside vector stores

## 1.4.2 — [[1.4.2 Metadata design]]
- [ ] S3 timestamps
- [ ] authorship
- [ ] domain tags

## 1.4.3 — [[1.4.3 Vector performance]]
- [ ] Sharding
- [ ] multiple indexes
- [ ] hierarchical indexing

## 1.4.4 — [[1.4.4 Source integration]]
- [ ] Document systems
- [ ] knowledge bases
- [ ] internal wikis

## 1.4.5 — [[1.4.5 Index maintenance]]
- [ ] Incremental updates
- [ ] change detection
- [ ] synchronization
- [ ] scheduled refresh

## 1.5.1 — [[1.5.1 Chunking]]
- [ ] Bedrock chunking
- [ ] Lambda fixed-size
- [ ] structure-aware hierarchical segmentation

## 1.5.2 — [[1.5.2 Embeddings]]
- [ ] Titan dimensions and domain fit
- [ ] embedding benchmarks
- [ ] Lambda batching

## 1.5.3 — [[1.5.3 Vector search deployment]]
- [ ] OpenSearch vectors
- [ ] Aurora pgvector
- [ ] managed Knowledge Bases

## 1.5.4 — [[1.5.4 Hybrid search and reranking]]
- [ ] Semantic search
- [ ] hybrid lexical and vector search
- [ ] Bedrock rerankers

## 1.5.5 — [[1.5.5 Query handling]]
- [ ] Bedrock query expansion
- [ ] Lambda decomposition
- [ ] Step Functions transformation

## 1.5.6 — [[1.5.6 Retrieval interfaces]]
- [ ] Function calling
- [ ] MCP clients
- [ ] retrieval API contracts

## 1.6.1 — [[1.6.1 Prompt instructions]]
- [ ] Prompt Management roles
- [ ] Guardrails
- [ ] response templates

## 1.6.2 — [[1.6.2 Conversation context]]
- [ ] Step Functions clarification
- [ ] Comprehend intent
- [ ] DynamoDB history

## 1.6.3 — [[1.6.3 Prompt governance]]
- [ ] Parameterized templates
- [ ] approval workflows
- [ ] S3 repositories
- [ ] CloudTrail usage
- [ ] CloudWatch Logs access

## 1.6.4 — [[1.6.4 Prompt quality assurance]]
- [ ] Lambda output checking
- [ ] Step Functions edge cases
- [ ] CloudWatch regression metrics

## 1.6.5 — [[1.6.5 Iterative prompt optimization]]
- [ ] Structured inputs
- [ ] output formats
- [ ] reasoning instruction patterns
- [ ] feedback loops

## 1.6.6 — [[1.6.6 Prompt orchestration]]
- [ ] Bedrock Flows
- [ ] sequential chains
- [ ] conditional branching
- [ ] reusable prompts
- [ ] pre/post-processing
