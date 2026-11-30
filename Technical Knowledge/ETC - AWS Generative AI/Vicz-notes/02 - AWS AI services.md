---
title: "02 - AWS AI services"
tags: [aws, aip-c01, flashcards, genai]
---

# 02 - AWS AI services

#flashcards

Which AWS service extracts entities and sentiment from text?::Amazon Comprehend analyzes text for sentiment, entities and key phrases; for example, it can identify negative customer feedback and mentioned products.

Which AWS service discovers sensitive data in S3 (Simple Storage Service)?::Amazon Macie discovers sensitive data in Amazon Simple Storage Service (S3) objects. It helps locate exposed personal information but does not automatically redact it.

Which AWS service extracts text and tables from scanned forms?::Amazon Textract extracts text and structured information such as tables and form fields from scanned documents, avoiding custom optical character recognition code.

Which AWS service transcribes speech to text?::Amazon Transcribe converts recorded or live speech into text, such as producing searchable call-center transcripts.

Which AWS service analyzes images and videos?::Amazon Rekognition analyzes images and videos for supported objects, labels and moderation categories.

Which AWS service builds conversational bot interfaces?::Amazon Lex builds conversational interfaces using intents and slots, such as a bot that collects a booking date and destination.

Which AWS service supports enterprise search over connected documents?::Amazon Kendra provides enterprise search across connected document repositories, returning relevant passages and documents.

What is Amazon Q Developer mainly for?::Amazon Q Developer assists developers with coding and AWS development tasks, such as explaining code or suggesting changes.

What is Amazon Q Business designed for?::Amazon Q Business provides an enterprise assistant grounded in connected business data, with access controls for authorized users.

Which AWS service can move SaaS (software as a service) data into AWS?::Amazon AppFlow transfers data between supported software-as-a-service (SaaS) applications and AWS destinations, such as Salesforce records into Amazon S3.

What is AWS Glue used for in generative AI (artificial intelligence) pipelines?::AWS Glue prepares data through extract, transform and load (ETL) jobs and catalogs its structure. For example, clean source records before generating embeddings.

What does AWS Glue Data Catalog store?::AWS Glue Data Catalog stores metadata such as table schemas and storage locations, allowing services to discover and query datasets.

What does AWS Lake Formation provide?::AWS Lake Formation manages fine-grained data lake permissions, such as allowing analysts to read only approved columns.

When choose Glue Data Quality?::Use AWS Glue Data Quality to check rules such as required fields, uniqueness or acceptable values before data enters a training or retrieval pipeline.

Which service extracts clinical entities from medical text?::Amazon Comprehend Medical identifies clinical entities in medical text, such as medications and conditions.

How do Amazon Transcribe custom vocabularies and custom language models differ?::A custom vocabulary helps recognize particular words or names; a custom language model adapts recognition to broader domain-specific language patterns.

Which Rekognition feature trains image classifiers on custom categories?::Amazon Rekognition Custom Labels trains models to identify your own image categories, such as manufacturing defects.

What does Amazon Augmented AI (A2I) support?::Amazon Augmented AI (A2I) supports human review workflows for machine learning predictions, such as sending uncertain classifications to reviewers.

What does an AWS Glue crawler do?::A Glue crawler inspects supported data sources, infers their schemas and creates or updates table metadata in the Data Catalog.

A scanned invoice contains tables and handwritten notes. Which service should you evaluate for document extraction?::Amazon Textract for supported text and structured document extraction; consider Bedrock Data Automation if the workload requires broader multimodal extraction or custom blueprints.

How does Amazon Kendra differ from Amazon Q Business?::Kendra provides enterprise search; Q Business provides a generative assistant over connected business information.

Source and caveats: [[00 - Study index and references]].
