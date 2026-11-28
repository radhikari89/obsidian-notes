# Domain 2 practice

## Printed page 211

Conclusion
Domain 2 of the AIP-C01 certification recognizes the vital transition from model selection to system
engineering. It requires a comprehensive understanding of how to embed probabilistic AI models in
deterministic software patterns. From the memory architectures of Agentic AI to the secure VPC networking of
enterprise integration, the skills detailed in this guide establish the backbone of any production-grade
Generative AI application on AWS. The successful practitioner does not merely invoke a model; they build a
versatile, secure, and scalable ecosystem that allows the model to deliver long-term business value.

## Printed page 212

Sample Questions: Implementation and Integration Domain

1. A company is developing a RAG-based knowledge management system to help employees quickly access
internal documentation. The system retrieves relevant documents from Amazon OpenSearch Service and
passes the content to an Amazon Bedrock foundation model to generate concise answers. Early evaluation
using only standard correctness metrics showed the answers were mostly accurate, but internal reviewers
noticed that some responses were too informal or inconsistent with the company’s style guidelines.

The team wants to ensure that answers adhere to the company-specific tone and formality, but evaluating the
entire production dataset would be expensive. Some engineers suggest using automated sentiment scoring or
relying on retrieval relevance as a proxy for style, while others propose evaluating only a small number of
outputs manually. The team needs a method that provides meaningful, repeatable evaluation results while
controlling costs.

Which approach is the most effective and cost-efficient way to perform this evaluation?

   a. Use an industry-standard benchmark dataset and conduct a human evaluation to assess formality and
       company-specific tone.
   b. Build an automated evaluation pipeline that uses sentiment analysis and readability metrics to
       approximate tone and formality.
   c. Run Bedrock’s default evaluation workflow using LLM-as-a-judge across the full production dataset to
       score style and tone.
   d. Create a human-validated evaluation dataset and define custom metrics that measure formality and
       the company’s specific tone and style in model outputs.

Explanation:

Amazon OpenSearch Service provides capabilities for storing, indexing, and retrieving organizational
documents and other content, including support for vector embeddings used in semantic search. This
functionality makes it well-suited for Retrieval-Augmented Generation (RAG) systems, where relevant context
must be dynamically fetched from a private knowledge base rather than relying solely on a model’s pretrained
knowledge. Integrating OpenSearch into a RAG workflow enables applications to query indexed content and
supply retrieved passages to a generative model, helping ensure outputs are grounded in authoritative
company data and reducing hallucinations.

## Printed page 213

Amazon Bedrock provides managed access to foundation models and includes tools for structured model
evaluation using LLMs-as-a-judge. One of its key capabilities is support for custom metrics, allowing
organizations to define evaluation criteria that reflect specific business requirements, such as writing style,
formality, or brand voice, rather than relying only on built-in metrics like correctness or completeness. Custom
metric definitions are configured when creating an evaluation job and the results are stored in a designated
location, such as an S3 bucket.




When evaluating with a judge model, Bedrock processes a prompt dataset (typically stored in S3) that contains
input prompts and optionally reference outputs. Each item is scored according to the chosen metrics, whether
built-in or custom, and the evaluation job produces both per-prompt results and aggregated summaries. This
setup enables automated, repeatable scoring at scale while providing detailed insights into model
performance.

Developing a human-validated evaluation dataset ensures that evaluation inputs are representative of real
organizational use cases and domain-specific content. When combined with Bedrock’s custom metrics, this
allows outputs to be assessed on nuanced attributes such as tone, formality, and adherence to corporate
guidelines. Custom metrics are configured via AutomatedEvaluationCustomMetricConfig, which specifies the
metric definitions, evaluator model configuration, and expected output schema. By pairing representative data

## Printed page 214

with custom metrics and LLM-as-a-judge, teams can conduct meaningful, repeatable evaluations that reflect
real business requirements, rather than relying on generic benchmarks or purely subjective feedback.

Hence, the correct answer is: Create a human-validated evaluation dataset and define custom metrics that
measure formality and the company’s specific tone and style in model outputs.

The option that says: Use an industry-standard benchmark dataset and conduct a human evaluation to assess
formality and company-specific tone is incorrect because it only evaluates outputs against a generic dataset,
which does not reflect the company’s internal documentation or domain-specific style. While human evaluation
is included, it is simply insufficient for capturing company-specific tone and formality, and it would not produce
meaningful or representative results for internal knowledge workflows.

The option that says: Build an automated evaluation pipeline that uses sentiment analysis and readability
metrics to approximate tone and formality is incorrect. Automated sentiment and readability tools primarily
measure general emotional polarity or text complexity, not nuanced aspects such as brand-specific style or
formal communication standards. Although it is cost-effective, it is just an approximation and does not provide
reliable, repeatable evaluation of tone or formality.

The option that says: Run Bedrock’s default evaluation workflow using LLM-as-a-judge across the full
production dataset to score style and tone is incorrect because it would be typically expensive and inefficient,
as it evaluates every output in production rather than using a representative sample. Additionally, relying solely
on default metrics does not capture custom business requirements, such as company-specific tone or formal
style, making it only partially effective in this scenario.

References:
https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-evaluation-prompt.html
https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-evaluation-metrics.html
https://aws.amazon.com/about-aws/whats-new/2025/04/amazon-bedrock-rag-model-evaluations-custom-me
trics/

Check out this Amazon Bedrock Cheat Sheet:
https://tutorialsdojo.com/amazon-bedrock/



2. A data science team is running an anti-financial crime workload using Amazon SageMaker Training and
SageMaker Feature Store. The team stores transactional features inside the Feature Store offline store, and
those features are periodically retrieved and consumed by SageMaker model training jobs inside a scheduled
retraining pipeline. The binary classifier is used for real-time fraud detection involving regulated payment flows,
but the team is consistently observing a very high count of false negatives, even though the overall model

## Printed page 215

accuracy is greater than 96%. The core issue is the severe class imbalance condition, where fraud transactions
represent less than one-half of one percent of the entire dataset, and historical fraud samples remain
extremely limited.

The goal is to increase the model’s ability to correctly detect fraudulent cases. The team wants to directly
correct this imbalance problem before running the next retraining cycle.

Which solution will increase the fraudulent case detection performance?

   a. Perform random oversampling on the non-fraudulent transactions to equalize batch sizes during
       training.
   b. Enable early stopping in SageMaker to automatically halt training when the model's accuracy on the
       validation set no longer improves.
   c. Enable automatic model tuning in SageMaker using Bayesian Optimization to find the best
       hyperparameters by running multiple training jobs. Increase the number of hyperparameter tuning jobs
       to explore a broader range of hyperparameter values and potentially improve model performance.
   d. Integrate a preprocessing step that applies the Synthetic Minority Oversampling Technique (SMOTE)
       on the minority fraudulent transaction class only before the training run begins.

Explanation:

Amazon SageMaker Data Wrangler offers a variety of machine learning data transformations that help simplify
the processes of cleaning, transforming, and feature engineering your data. When you add a transformation, it
creates a new step in the data flow. Each transformation modifies your dataset and produces a new dataframe.
All subsequent transformations will then apply to this newly created dataframe.

## Printed page 216

Data Wrangler includes built-in transformations that allow you to modify columns without any coding required.
Additionally, you can create custom transformations using PySpark, Python (User-Defined Functions), pandas,
and PySpark SQL. Some transformations operate directly on the existing data, while others generate a new
output column in your dataset.

You can utilize the Balance data operation to balance your dataset using one of the available operators:

- Random oversampling randomly duplicates samples in the minority category. For example, if you're trying to
detect fraud, you might only have cases of fraud in 10% of your data. For an equal proportion of fraudulent and
non-fraudulent cases, this operator randomly duplicates fraud cases within the dataset 8 times.

- Random undersampling is roughly equivalent to random oversampling. Randomly removes samples from the
overrepresented category to get the proportion of samples that you desire.

- Synthetic Minority Oversampling Technique (SMOTE) uses samples from the underrepresented category to
interpolate new synthetic minority samples.

Hence, the correct answer is: Integrate a preprocessing step that applies the Synthetic Minority Oversampling
Technique (SMOTE) on the minority fraudulent transaction class only before the training run begins. It directly
addresses the severe class imbalance by generating synthetic examples of the minority class (fraudulent

## Printed page 217

transactions). This helps the model learn better decision boundaries and improves its ability to detect rare
fraud cases, reducing false negatives without simply duplicating data.

The option that says: Perform random oversampling on the non-fraudulent transactions to equalize batch
sizes during training is incorrect because it increases the number of majority class samples (non-fraud), which
worsens the class imbalance. This leads to further bias toward the non-fraud class and reduces the model’s
ability to detect fraud.

The option that says: Enable early stopping in SageMaker AI to automatically halt training when the model's
accuracy on the validation set no longer improves is incorrect because early stopping only prevents overfitting
but does not address class imbalance or improve the model’s ability to detect rare fraudulent cases. It’s a
general optimization technique, not a targeted solution for this scenario.

The option that says: Enable automatic model tuning in SageMaker AI using Bayesian Optimization to find the
best hyperparameters by running multiple training jobs. Increase the number of hyperparameter tuning jobs
to explore a broader range of hyperparameter values and potentially improve model performance is incorrect
because while hyperparameter tuning primarily enhances overall model performance, it does not solve the
underlying issue of class imbalance. Without addressing the skewed distribution, tuning alone won’t
significantly reduce false negatives.

References:
https://docs.aws.amazon.com/sagemaker/latest/dg/data-wrangler-transform.html#data-wrangler-transform-b
alance-data
https://aws.amazon.com/blogs/machine-learning/balance-your-data-for-machine-learning-with-amazon-sage
maker-data-wrangler/

Check out this Amazon SageMaker AI Cheat Sheet:
https://tutorialsdojo.com/amazon-sagemaker/