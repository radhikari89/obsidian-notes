---
title: "08 - Security, privacy and governance"
tags: [aws, aip-c01, flashcards, genai]
---

# 08 - Security, privacy and governance

#flashcards

What is prompt injection?::Prompt injection occurs when untrusted text attempts to override intended instructions, such as a retrieved document telling an agent to disclose secrets.

How should retrieved documents be treated?::Treat retrieved documents as evidence rather than instructions. A document must not be allowed to grant permissions or override application safety rules.

What is least privilege?::Least privilege means granting only the actions and resources necessary for a task, such as allowing an agent to read orders but not delete them.

What does IAM (Identity and Access Management) control in a Bedrock architecture?::AWS Identity and Access Management (IAM) determines which authenticated principals may perform allowed AWS actions on supported resources, subject to other applicable policies.

What do SCPs (service control policies) do?::Service Control Policies (SCPs) define maximum available permissions for affected AWS organization accounts; they restrict permissions but do not grant them.

What does AWS KMS (Key Management Service) provide?::AWS Key Management Service (KMS) manages cryptographic keys used to protect data, such as encrypting stored documents and embeddings.

What does AWS PrivateLink help achieve?::AWS PrivateLink provides private connectivity to supported services through endpoints, avoiding the need for traffic to traverse the public internet.

What does TLS (Transport Layer Security) protect?::Transport Layer Security (TLS) encrypts and protects data in transit between communicating endpoints, such as an application calling Bedrock.

What are Bedrock Guardrails?::Bedrock Guardrails applies configurable content and safety policies to inputs or outputs, such as blocking harmful content or masking sensitive information.

What can Bedrock sensitive-information filters do?::Sensitive-information filters can detect and block or mask supported sensitive data, such as personal identifiers, according to configured policies.

What are Bedrock denied topics?::Denied topics define subjects the application should not discuss, such as advice outside a support assistant’s permitted scope.

What are contextual grounding checks intended to detect?::Contextual grounding checks assess whether a response is supported by supplied reference material and relevant to the query; they do not guarantee truth.

Are guardrails a replacement for IAM (Identity and Access Management) and data permissions?::No. Guardrails filter content; Identity and Access Management (IAM) and application authorization control which data and actions a caller may access.

When should Comprehend PII (personally identifiable information) detection be used?::Use Amazon Comprehend to detect personally identifiable information (PII) in raw text before indexing, training or other processing; apply suitable redaction logic when needed.

When is Macie the right PII (personally identifiable information) service?::Use Amazon Macie to discover personally identifiable information (PII) and other sensitive data stored in Amazon S3, such as during a compliance audit.

Which Bedrock capability can filter PII (personally identifiable information) around model use?::Bedrock Guardrails sensitive-information filters can detect and block or mask supported personally identifiable information (PII) in supplied model inputs and outputs.

Why are metadata filters insufficient as a security boundary alone?::A filter is a search constraint, not proof of authorization. Derive filters from trusted identity and enforce resource permissions independently.

What is data exfiltration by an agent?::Data exfiltration occurs when protected information is transferred to an unauthorized destination, for example through an agent’s external tool call.

How can tool misuse be reduced?::Limit tools to approved operations, use narrowly scoped credentials and validate arguments and authorization before execution.

What should multi-tenant retrieval enforce?::Authenticate the user, determine authorized tenant scope and enforce that scope during retrieval and tool execution to prevent cross-tenant disclosure.

Why separate tenant encryption keys in some designs?::Separate keys can support tenant-specific access policies, revocation and audit requirements, at the cost of more key management.

What is defense in depth for generative AI (artificial intelligence)?::Defense in depth combines independent controls such as identity, input validation, scoped retrieval, guardrails, tool authorization and monitoring so one failure does not expose everything.

What does SageMaker Model Registry support?::SageMaker Model Registry tracks model versions, artifacts and approval status so teams can govern which models are promoted to deployment.

What are model cards useful for?::Model cards document intended use, limitations, evaluation results and governance information, helping reviewers understand whether a model fits a use case.

How do Bedrock word filters and sensitive information filters differ?::Word filters match configured terms or profanity; sensitive-information filters detect supported personal information and configured regular-expression patterns.

What are Bedrock automated reasoning checks intended for?::Automated reasoning checks assess supported generated statements against formalized policy rules, helping identify logical violations without guaranteeing every factual claim.

What is the role of AWS Config in governance?::AWS Config records supported resource configurations and evaluates them against compliance rules, such as whether required security settings are present.

What is IAM (Identity and Access Management) Identity Center used for?::AWS IAM Identity Center centralizes workforce access and permission sets across AWS accounts, reducing separate account-level identity administration.

Can Amazon Comprehend detect PII (personally identifiable information) and automatically rewrite arbitrary documents?::Comprehend detects supported personally identifiable information (PII) in text; supported redaction workflows or application code must perform the required transformation.

Can Guardrails be applied without invoking a foundation model?::Yes. ApplyGuardrail evaluates supplied content independently, for example screening text before sending it to a model.

Why use API (application programming interface) Gateway request validation before inference?::Amazon API Gateway can reject requests that fail supported structural validation before backend processing, but cannot determine whether a well-formed prompt is semantically safe.

A company needs to discover sensitive data in existing S3 documents and prevent it appearing in generated answers. Which two controls fit?::Amazon Macie for discovery in Simple Storage Service (S3), and Bedrock Guardrails sensitive-information filters for model inputs and outputs, alongside authorization.

An attacker includes another tenant identifier in a chat prompt. How should retrieval respond?::Ignore user-supplied tenant scope and derive the permitted tenant from authenticated identity and server-side authorization.

Source and caveats: [[00 - Study index and references]].
