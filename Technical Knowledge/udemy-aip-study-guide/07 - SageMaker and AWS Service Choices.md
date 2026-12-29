# SageMaker and AWS Service Choices

#flashcards

**Main idea:** Choose the service by the job, not by whether it has an AI label. Use SageMaker AI when you need control over training or deployment; Bedrock is a managed model integration path.

**Worked example:** A custom model scores 2 million records each night. Use an offline batch path rather than keeping an interactive endpoint running for a job with no live callers.

## Skim once: what the supporting services do

| Need | Service or pattern |
|---|---|
| Dashboard usage and performance metrics | Amazon QuickSight for business analytics and dashboards; CloudWatch for operational monitoring |
| Cache static web content close to users | Amazon CloudFront; AWS WAF filters web requests and AWS Shield provides DDoS protection |
| Large-scale data processing with Spark or Hadoop | Amazon EMR |
| Store relationships and transactions or high-volume key-value records | RDS/Aurora for relational data; DynamoDB for key-value/document access designed around known query patterns |
| Sign in users and protect credentials | Amazon Cognito for application identity; IAM for AWS resource permissions; Secrets Manager for secrets |
| Generate draft labels for specialist review | Rekognition for image recognition, Comprehend for text analysis; validate labels before training |
| Add human judgement to review workflows | Human approval in the application; Amazon Augmented AI (A2I) is a service to recognize for supported review workflows |
| Protect and monitor an application across its lifecycle | AWS Well-Architected Generative AI Lens, from design and evaluation through deployment and improvement |

## Product details not to memorize from the PDF

- **Amazon Q Business / Q Apps:** Recognize the employee knowledge assistant and its task-app feature. [AWS documents that Q Business closed to new customers](https://docs.aws.amazon.com/amazonq/latest/qbusiness-ug/doc-history.html); don't assume it is a new-account option.
- **CloudWatch Evidently:** [AWS discontinued support](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/DocumentHistory.html). Learn to compare variants with a fixed evaluation set or controlled traffic instead.
- **Model catalog, thresholds and routing:** Model support, minimum cache prefixes, Regions and applicable API parameters change. Verify the relevant model card and regional docs before implementing.
- **Prompted reasoning:** Asking for a concise justification or intermediate artifact can be useful, but it does not guarantee correctness. Test on representative cases instead of treating a prompting technique as a reliability control.

## Flashcards

When should you favor SageMaker AI real-time inference over Batch Transform?::Use a real-time endpoint for live requests; use Batch Transform for offline datasets. Example: interactive support suggestions versus a nightly job scoring two million historical tickets.

What does SageMaker Model Monitor detect?::Configured deviations relative to a baseline, such as data-quality drift. Example: alert when missing income values become far more common than in training.

How does SageMaker Clarify differ from Model Monitor?::Clarify measures bias and explains predictions; Model Monitor tracks deployed behavior against a baseline and can run configured bias or attribution monitoring. Example: use Clarify to investigate whether one group gets systematically different outcomes.

What should you check if a large SageMaker model fails to start?::Separate storage-download time from container startup health checks, and confirm the instance has sufficient resources. Example: a model artifact can finish downloading after the default startup budget expires.

Where does AWS Lambda fit in a GenAI application?::Short-lived event-driven glue or tool handling. Example: validate an order lookup, call the backend and return only the fields the agent needs.

How do AppFlow and AWS Transfer Family differ?::AppFlow integrates supported SaaS and AWS data services; Transfer Family receives files through managed transfer protocols. Example: sync Salesforce cases with AppFlow; receive a vendor's nightly SFTP drop with Transfer Family.

What does AWS CDK produce?::CloudFormation templates synthesized from infrastructure code. Example: define an API Gateway and Lambda in TypeScript rather than configuring them manually.

How do Amazon Kendra and Neptune Analytics differ?::Kendra indexes and searches documents; Neptune Analytics analyzes graph relationships and can run vector queries on graph nodes. Example: search HR manuals with Kendra; explore related customer accounts with Neptune Analytics.

What is a sensible role for API Gateway in a GenAI application?::Expose an authenticated and throttled API in front of backend logic. Example: accept a feedback submission and invoke a Lambda that writes only necessary fields to DynamoDB.

## References

- [Primary reference 1](https://docs.aws.amazon.com/sagemaker/latest/dg/deploy-model.html)
- [Primary reference 2](https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor.html)
- [Primary reference 3](https://docs.aws.amazon.com/sagemaker/latest/dg/clarify-configure-processing-jobs.html)
