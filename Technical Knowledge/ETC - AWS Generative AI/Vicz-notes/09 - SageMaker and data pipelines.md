---
title: "09 - SageMaker and data pipelines"
tags: [aws, aip-c01, flashcards, genai]
---

# 09 - SageMaker and data pipelines

#flashcards

When use SageMaker instead of Bedrock?::Choose SageMaker when you need more control over training, model artifacts, serving infrastructure or deployment configuration; choose Bedrock when managed foundation-model access meets requirements.

What does SageMaker Ground Truth provide?::SageMaker Ground Truth provides labeling workflows for creating training datasets, such as annotating images or classifying text examples.

What does SageMaker JumpStart provide?::SageMaker JumpStart provides prebuilt models and deployment or training starting points, reducing the effort of building a model workflow from scratch.

What is SageMaker Feature Store?::SageMaker Feature Store manages reusable machine learning features, such as customer activity statistics, for consistent training and inference access.

What is SageMaker Clarify used for?::SageMaker Clarify supports bias analysis and explainability, helping identify disparities in data or model predictions and understand contributing features.

What is SageMaker Model Monitor for?::SageMaker Model Monitor monitors supported deployed models for issues such as data drift and model quality degradation using configured baselines and checks.

What does SageMaker Pipelines orchestrate?::SageMaker Pipelines coordinates repeatable machine learning steps such as data processing, training, evaluation and model registration.

What does MLflow integration support?::MLflow tracks experiment parameters, metrics and artifacts, making it easier to compare training runs and reproduce model development decisions.

What is SageMaker Data Wrangler used for?::SageMaker Data Wrangler supports interactive data preparation, such as inspecting missing values and transforming columns before training.

What is DJL (Deep Java Library)?::Deep Java Library (DJL) is a Java deep-learning library with inference and training integrations; DJL Serving can host supported models for inference.

What can continuous batching improve?::Continuous batching admits new requests as existing generation requests finish, improving graphics processing unit (GPU) utilization under concurrent load.

What is tensor parallelism?::Tensor parallelism splits model tensor operations across accelerators, allowing large models to fit or execute across multiple devices.

When adjust inference replicas rather than parallelism?::If a model fits on fewer accelerators and concurrent demand is the bottleneck, benchmark more replicas with lower tensor parallelism rather than dedicating all devices to one replica.

A data lake needs column-level access restrictions rather than just metadata discovery. Which service fits?::AWS Lake Formation enforces fine-grained data lake permissions, including supported column-level restrictions; Glue Data Catalog describes the data but is not the equivalent permission system.

What is SageMaker Ground Truth Plus?::SageMaker Ground Truth Plus is a managed labeling offering that helps teams obtain labeled datasets without building the entire workforce and workflow themselves.

What does SageMaker ML (machine learning) Lineage Tracking record?::Machine learning lineage tracking records relationships between data, code, artifacts and executions so teams can trace how a model was produced.

What is SageMaker Neo used for?::SageMaker Neo compiles supported trained models for optimized inference on target hardware, reducing the need for manual hardware-specific optimization.

What is SageMaker Unified Studio?::SageMaker Unified Studio provides an integrated environment for data, analytics and artificial intelligence development workflows.

Why reduce maximum sequence length for short-prompt inference workloads?::A shorter supported maximum sequence length may reduce memory reservation and allow more concurrent requests when prompts are short. Benchmark and preserve required input and output limits.

A team needs to deploy its own model weights with custom accelerator settings. Should it start with Bedrock or SageMaker?::Evaluate SageMaker for greater hosting and infrastructure control; use Bedrock if supported managed model options satisfy those requirements.

Source and caveats: [[00 - Study index and references]].
