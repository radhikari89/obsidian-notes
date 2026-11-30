---
title: "03 - Bedrock essentials and APIs"
tags: [aws, aip-c01, flashcards, genai]
---

# 03 - Bedrock essentials and APIs

#flashcards

What is Amazon Bedrock?::Amazon Bedrock is a managed service for building generative artificial intelligence applications using foundation models, retrieval, agents and safety tools without managing model-serving infrastructure.

Why use the Bedrock model catalog?::The catalog helps compare available models by capabilities such as text generation, embeddings or image understanding before choosing one for a workload.

What is the Converse API (application programming interface) for?::The Converse application programming interface (API) provides a common message format across supported models, reducing code changes when switching providers.

What does InvokeModel do?::InvokeModel sends a synchronous inference request using the model’s native request format and returns the generated result.

When use InvokeModelWithResponseStream?::Use InvokeModelWithResponseStream when supported and the user should see generated text progressively instead of waiting for the full answer.

What does Retrieve do?::Retrieve searches a Bedrock Knowledge Base and returns relevant passages and metadata without asking a model to write an answer.

What does RetrieveAndGenerate do?::RetrieveAndGenerate retrieves relevant passages and passes them to a model to produce a grounded answer, reducing custom retrieval orchestration.

When use Retrieve instead of RetrieveAndGenerate?::Use Retrieve when you need to inspect search results or control reranking, prompt assembly and generation yourself.

What does CountTokens provide?::CountTokens estimates the number of tokens in a supported request without generating an answer, helping check context limits and estimate input cost.

What does ApplyGuardrail do?::ApplyGuardrail checks supplied text against a configured safety policy independently of a model invocation, for example before forwarding a prompt.

What is Bedrock Prompt Management for?::Bedrock Prompt Management lets teams store, version and reuse prompts so changes can be tested and deployed consistently.

What are Bedrock Flows for?::Bedrock Flows connects model calls, data and other supported nodes into a visual workflow, such as classifying a document and routing it for summarization.

What is a Bedrock Agent action group?::An action group describes operations an agent can invoke, such as checking an order or creating a ticket, with defined parameters and execution handling.

What do Bedrock agent traces help explain?::Agent traces show observable processing steps, tool calls and failures, helping identify why an agent selected the wrong operation or failed to complete a task.

What does Bedrock Data Automation specialize in?::Bedrock Data Automation extracts structured information from supported documents, images, audio and video, such as invoice fields from a scanned invoice.

What is intelligent prompt routing?::Intelligent prompt routing selects among supported models based on the request, balancing predicted response quality and cost without custom routing logic.

What does cross-Region inference do?::Cross-Region inference routes supported model requests to available capacity in eligible AWS Regions, helping handle demand beyond a single Region.

When consider Provisioned Throughput?::Consider Provisioned Throughput when a supported model needs reserved capacity for sustained predictable demand; compare its commitment and cost against on-demand options.

When choose Bedrock batch inference?::Use batch inference for large offline workloads, such as summarizing thousands of records stored in Amazon S3, when immediate responses are unnecessary.

How can Bedrock prompt caching help?::Prompt caching can reuse processing of repeated prompt prefixes, such as long shared instructions, reducing latency and input processing cost on supported models.

Does cross-Region inference guarantee disaster recovery of the whole app?::No. Cross-Region inference routes model requests; the application still needs its own disaster recovery design for databases, compute and other dependencies.

When is cross-Region inference inappropriate?::Avoid an inference profile whose destination Regions violate data residency or organizational policy. Verify the permitted routing destinations before deployment.

Which Bedrock operation creates an asynchronous batch inference job?::CreateModelInvocationJob creates a Bedrock batch inference job using configured input and output locations, typically in Amazon S3.

Which Bedrock operation creates a model evaluation job?::CreateEvaluationJob creates a Bedrock evaluation job to assess supported model or retrieval workloads against evaluation data.

Which Bedrock operation configures model invocation logging?::PutModelInvocationLoggingConfiguration configures supported model invocation logging. Protect logged prompts and outputs because they can contain sensitive data.

Which Bedrock operations discover foundation models?::ListFoundationModels lists models; GetFoundationModel retrieves details about a particular model, helping discover supported capabilities.

What is a Bedrock Data Automation blueprint?::A blueprint specifies the fields and structure to extract from source material, such as invoice number, date and total from invoices.

Which Bedrock operations create and modify a Knowledge Base?::CreateKnowledgeBase creates the resource; UpdateKnowledgeBase changes its supported configuration. Data sources and ingestion jobs have separate operations.

What does a Bedrock inference profile identify?::An inference profile identifies a supported model and inference routing configuration. Application inference profiles can also help attribute usage to a workload.

A chat application receives occasional throttling during bursts. What should you investigate before purchasing reserved model capacity?::Check quotas, request and token rates, backoff and supported cross-Region inference options; reserve capacity only if workload and cost justify it.

A team wants to process 100,000 independent prompts overnight. Which Bedrock inference mode fits?::Batch inference, because results can be generated asynchronously without keeping interactive requests open.

Which Bedrock operation creates a guardrail?::CreateGuardrail defines the safety configuration; ApplyGuardrail evaluates content using a configured guardrail.

Source and caveats: [[00 - Study index and references]].
