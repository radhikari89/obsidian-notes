# Domain 3 practice

## Printed page 236

Sample Questions: AI Safety, Security, and Governance

1. A financial services enterprise is standardizing on Amazon SageMaker AI for feature engineering and model
lifecycle, while Amazon Fraud Detector scores real-time card transactions using model endpoints hosted on
SageMaker AI. Data scientists routinely train and tune machine learning (ML) models on highly confidential
payment data inside a dedicated VPC.

The security team must prevent data exfiltration paths from notebooks, training jobs, and hosted endpoints,
especially through public internet routes or unauthorized client locations, without breaking internal access for
analysts on the corporate network.

Which solution will meet this requirement while minimizing data egress from SageMaker AI? (Select THREE.)

   a. Route all SageMaker AI API/Runtime calls through VPC interface endpoints (AWS PrivateLink).
   b. Attach a NAT gateway to the SageMaker AI subnets to allow outbound internet access for package
       installations during training and inference.
   c. Use SageMaker AI Lifecycle Configurations to install custom packages and configure notebook
       environments.
   d. Run training jobs and models with network isolation enabled (EnableNetworkIsolation=true).
   e. Enforce IAM policies that restrict notebook presigned URLs to approved corporate IP ranges using
       aws:SourceIpand related conditions.
   f. Implement Amazon CloudWatch Logs ingestion for all SageMaker notebook and training job activities
       and set up AWS Security Hub alerts when unusual outbound network egress occurs.

Explanation:

The SageMaker API and SageMaker AI Runtime support Amazon Virtual Private Cloud (Amazon VPC) interface
endpoints powered by AWS PrivateLink. Each VPC endpoint is represented by one or more Elastic Network
Interfaces, which have private IP addresses in your VPC subnets. For instance, an application within your VPC
can use AWS PrivateLink to communicate with SageMaker AI Runtime. In turn, SageMaker AI Runtime
communicates with the SageMaker AI endpoint. By using AWS PrivateLink, you can access your SageMaker AI
endpoint securely from within your VPC.

## Printed page 237

SageMaker AI training and deployed inference containers are internet-enabled by default. This allows
containers to access external services and resources on the public internet as part of your training and
inference workloads. However, this could provide an avenue for unauthorized access to your data. For example,
a malicious user or code that you accidentally install on the container (in the form of a publicly available source
code library) could access your data and transfer it to a remote host.

If you use an Amazon VPC by specifying a value for the VpcConfig parameter when you call CreateTrainingJob,
CreateHyperParameterTuningJob, or CreateModel. You can protect your data and resources by managing
security groups and restricting internet access from your VPC. However, this comes at the cost of additional
network configuration and has the risk of configuring your network incorrectly. If you do not want SageMaker
AI to provide external network access to your training or inference containers, you can enable network
isolation.

You can access Amazon SageMaker Studio notebooks through the Amazon SageMaker console using AWS
Identity and Access Management (IAM) authenticated federation from your identity provider (IdP), such as
Okta. When a user opens a notebook link in SageMaker Studio, the system validates the federated user's IAM
policy to authorize access and subsequently generates a presigned URL for the user. Since the SageMaker
console operates on an internet domain, this presigned URL becomes visible in the user's browser session.
This visibility creates a potential security risk, as it may lead to unauthorized access to customer data if proper
access controls are not in place.

## Printed page 238

To address this risk, SageMaker Studio offers several methods for enforcing access controls to prevent data
exfiltration via presigned URLs:

- Client IP validation using the IAM policy condition aws:sourceIp

- Client VPC validation using the IAM condition aws:sourceVpc

- Client VPC endpoint validation using the IAM policy condition aws:sourceVpce

Hence, the correct answers are:

- Route all SageMaker AI API/Runtime calls through VPC interface endpoints (AWS PrivateLink). It ensures
all communication with SageMaker stays within the AWS network, avoiding exposure to the public internet
and reducing the risk of data exfiltration.

- Run training jobs and models with network isolation enabled (EnableNetworkIsolation=true). It disables
outbound network access from containers used in training and inference, preventing them from sending data
to external destinations.

- Enforce IAM policies that restrict notebook presigned URLs to approved corporate IP ranges using
aws:SourceIp and related conditions. It limits access to SageMaker notebooks to trusted IP ranges, blocking
unauthorized external access and reducing the risk of data leakage.

The option that says: Attach a NAT gateway to the SageMaker AI subnets to allow outbound internet access
for package installations during training and inference is incorrect because it introduces a direct path to the
public internet, which contradicts the goal of minimizing data egress and preventing exfiltration.

The option that says: Use SageMaker AI Lifecycle Configurations to install custom packages and configure
notebook environments is incorrect because while it typically helps customize environments, it does not
provide any network isolation or data exfiltration controls.

The option that says: Implement Amazon CloudWatch Logs ingestion for all SageMaker notebook and training
job activities and set up AWS Security Hub alerts when unusual outbound network egress occurs is incorrect
because it is primarily a reactive measure that detects anomalies after they occur, rather than proactively
preventing data exfiltration.

References:
https://docs.aws.amazon.com/sagemaker/latest/dg/interface-vpc-endpoint.html
https://docs.aws.amazon.com/sagemaker/latest/dg/mkt-algo-model-internet-free.html

## Printed page 239

https://aws.amazon.com/blogs/machine-learning/secure-amazon-sagemaker-studio-presigned-urls-part-1-fou
ndational-infrastructure/

Check out this Amazon SageMaker AI Cheat Sheet:
https://tutorialsdojo.com/amazon-sagemaker/



2. A financial analytics enterprise is developing a secure generative AI platform that uses Amazon SageMaker
AI for training, fine-tuning, and deploying proprietary foundation models, and Amazon Polly for generating
natural-sounding speech from financial summaries and analytical insights. The platform is designed to unify
both custom and managed AI capabilities, allowing internally developed models in SageMaker AI to work
alongside Polly’s text-to-speech features for use cases such as voice-enabled financial dashboards, automated
earnings calls, and interactive portfolio assistants while maintaining high levels of data privacy and regulatory
compliance.

Due to strict data-governance requirements, the enterprise cloud security team has mandated that all AI
workloads remain within a controlled network environment to eliminate direct internet access. The solution
must ensure that SageMaker notebook instances operate securely within the private environment while
maintaining compliance with organizational connectivity and security policies.

Which solution will enable this requirement?

   a. Establish SageMaker VPC interface endpoints within the organization’s corporate VPC dedicated to AI
       operations.
   b. Configure a proxy server inside the corporate VPC to handle all outgoing SageMaker notebook
       connections.
   c. Provision a standard NAT gateway within the organization’s corporate VPC environment used for AI
       workloads.
   d. Deploy an AWS Site-to-Site VPN connection linking SageMaker notebooks directly to AWS service
       endpoints.



Explanation:

Amazon SageMaker AI is a fully managed machine learning (ML) service that enables data scientists and
developers to build, train, and deploy models at scale. It integrates with other AWS services and provides
capabilities such as managed notebooks, training jobs, and inference endpoints. To support secure
architectures, SageMaker allows the use of VPC interface endpoints powered by AWS PrivateLink, which

## Printed page 240

provide private connectivity between SageMaker resources and other AWS services without using the public
internet. These endpoints are created within an Amazon Virtual Private Cloud (VPC) and use private IP
addresses for communication, helping organizations meet strict compliance, privacy, and network isolation
requirements.




Implementing VPC interface endpoints resolves one of the main challenges in secure machine learning
environments: maintaining complete network isolation while ensuring uninterrupted service functionality. By
routing all SageMaker notebook and API traffic through AWS PrivateLink, communication stays entirely within
the AWS network. This design ensures that sensitive information such as training data, model artifacts, and
logs remains protected within the private environment. Organizations that must adhere to compliance
frameworks and data protection laws can confidently run ML workloads in a closed network while maintaining
full operational access to SageMaker resources.

## Printed page 241

Hence, the correct answer is: Establish SageMaker VPC interface endpoints within the organization’s
corporate VPC dedicated to AI operations.

The option that says: Configure a proxy server inside the corporate VPC to handle all outgoing SageMaker
notebook connections is incorrect because a proxy server typically mediates internet-bound requests rather
than eliminating them. While it can filter or monitor outbound traffic, it does not ensure that SageMaker
notebooks remain fully isolated from the public internet, which is a key requirement for compliance and data
governance in the scenario.

The option that says: Provision a standard NAT gateway within the organization’s corporate VPC environment
used for AI workloads is incorrect because a NAT gateway primarily provides outbound internet access for
resources in private subnets. Using this service would still allow traffic to traverse the public internet, which
violates the requirement to prevent direct internet exposure for SageMaker notebooks.

The option that says: Deploy an AWS Site-to-Site VPN connection linking SageMaker notebooks directly to
AWS service endpoints is incorrect because a Site-to-Site VPN only establishes secure communication
between on-premises environments and AWS resources. It is not designed to create private connectivity
between AWS-managed services such as SageMaker AI and other AWS APIs within the same VPC.

References:
https://docs.aws.amazon.com/sagemaker/latest/dg/interface-vpc-endpoint.html
https://docs.aws.amazon.com/sagemaker/latest/dg/notebook-interface-endpoint.html

Check out these Amazon SageMaker AI and Amazon VPC Cheat Sheets:
https://tutorialsdojo.com/amazon-sagemaker/
https://tutorialsdojo.com/amazon-vpc/