# Security, Identity and Compliance

#flashcards

Source: [course PDF](https://drive.google.com/file/d/1JvVwHOGoPhslM9GOBO4eWKyQ4CId-DeX/view#page=470), pp. 470–522. The diagram and examples are supplemental synthesis, not reproductions.

## Mental model: four separate checks

```mermaid
flowchart TD
  User["App user"] -->|"signs in"| Pool["Cognito user pool"]
  Pool -->|"app token"| API["API authorizer"]
  API -->|"passes verified identity"| App["Application checks record access"]
  App -->|"uses scoped workload role"| Service["AWS service API"]
  App -->|"connects over private path if required"| Endpoint["VPC endpoint"]
  Endpoint --> Service
  Service -->|"stores encrypted data"| Storage["Storage protected by key policy"]
  Review["CloudTrail and governance controls"] -->|"audit and restrict"| Service
```

A private route doesn't grant access; encryption doesn't authorize a user; a token doesn't establish ownership of a record.

## Terminology

- **IAM:** AWS Identity and Access Management. **Principal:** entity making a request. **Role:** assumable identity with temporary credentials. **MFA:** multi-factor authentication.
- **SCP:** service control policy; sets a permissions ceiling in applicable member accounts. **KMS:** AWS Key Management Service. **PII:** personally identifiable information.
- **VPC:** virtual private cloud. **AZ:** Availability Zone. **ENI:** elastic network interface. **NACL:** network access control list. **NAT:** network address translation.

## Source coverage reference

- **pp. 470–484, access and privacy fundamentals:** Scope permissions by action, resource, and condition; review explicit denies and trust separately. Understand IAM users, user groups (no nested groups), inline versus reusable managed policies, statement fields, root account protection and MFA options, account password policy, and service roles for EC2, Lambda, and CloudFormation. Password masking is presentation, not safe password storage. Masking, suppression, and pseudonymization have different privacy effects: reversible encryption, shuffling, or deterministic transforms do not on their own establish anonymity. The slides use a salted fast hash to illustrate differing stored verifiers; for production, use a managed identity provider or an established framework password-storage implementation, not the demo.
- **pp. 485–491, workforce and accounts:** Identity Center federates human access across accounts/apps using a built-in or external directory. Assign permission sets to users/groups per account, not simply to the entire organization. Control Tower builds/governs a multi-account landing zone using Organizations; preventive controls restrict behavior, detective controls identify violations and can feed a separate notification/remediation workflow. Modern Control Tower also supports proactive controls, subject to support and scope. [Control Tower control types](https://docs.aws.amazon.com/controltower/latest/controlreference/control-behavior.html).
- **pp. 492–498, encryption boundaries:** TLS protects a correctly configured connection in transit; server-side encryption covers persistence at the service; client-side encryption covers data before upload and limits where plaintext can be processed. KMS commonly protects data keys; distinguish symmetric encryption keys used by service integrations from supported asymmetric key operations, and AWS-owned, AWS-managed, and customer-managed categories. Key policy/lifecycle, import, rotation support, CloudTrail visibility, and pricing vary by category. Snapshot copies can be encrypted under an eligible destination key. Do not memorize the deck's old prices. [KMS key types](https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html).
- **pp. 499–501, data discovery and secrets:** Macie identifies sensitive data in supported S3 objects and emits findings; it doesn't remove or remediate it automatically. Secrets Manager stores credentials encrypted, can use managed or Lambda-based rotation depending on the secret, and can replicate to another Region. Plan promotion/failover, destination key permissions, and app-side cache expiration separately.
- **pp. 502–507, application identity:** Cognito user pools handle app sign-in, federation, verification, MFA, and token issuance. Authorizers for supported API Gateway or ALB patterns use those sign-in flows. Identity pools can exchange a trusted identity for scoped temporary AWS credentials. If using direct DynamoDB access, constrain it to the caller's actual leading partition key; prefer a backend when access rules are more complex.
- **pp. 508–509, HTTP protection:** AWS WAF evaluates layer-7 web requests for supported resources with managed/custom rule groups, request attributes, geo/IP matching, and rate rules as available. This is separate from application authentication, access checks, and Bedrock content guardrails. Check supported resource types and rule quotas before deployment.
- **pp. 510–522, network controls:** A VPC is regional, a subnet is AZ-scoped, and route tables determine the permitted path along with other controls. A public subnet has an internet-gateway route; a workload still requires suitable addresses and policy. Private IPv4 egress often uses a public NAT gateway; private AWS API access can use an endpoint instead. Security groups are stateful allow rules at the network interface; NACLs are ordered, stateless subnet allow/deny rules. Flow Logs record connection metadata rather than payloads. Peering is non-transitive and requires compatible, non-overlapping CIDR ranges; gateway endpoints cover supported S3 and DynamoDB paths, while interface endpoints generally expose private network interfaces and can use PrivateLink. For private provider services, the endpoint service design may use an NLB or other supported endpoint patterns. Site-to-Site VPN uses IPsec; Direct Connect is private connectivity, **not encrypted by default**. [AWS Direct Connect encryption](https://docs.aws.amazon.com/directconnect/latest/UserGuide/encryption-in-transit.html).

## Flashcards

What makes an AWS workload permission least-privilege?::It allows only the applicable actions, resources, and conditions. Example: an ingestion role can read the approved S3 prefix but cannot delete objects or read another team's prefix.

What does an IAM role's trust policy decide?::Who or what may assume the role. Example: Lambda can assume its execution role; the role's separate permissions policy decides whether it can write to DynamoDB.

What must a masked value not be mistaken for?::An anonymized record. Example: displaying a customer ID as ending in 1234 does not make the record anonymous if it is still joined to that customer's order.

What does an IAM Identity Center permission set define?::The AWS account permissions assigned to selected workforce users or groups. Example: developers select read-only production access instead of carrying their development administrator permissions into production.

How does a preventive Control Tower control differ from a detective one?::A preventive control restricts disallowed actions; a detective control identifies violations. Example: prohibit deployment into an unapproved Region, but report already-created untagged resources for remediation.

What is the difference between transport encryption and storage encryption?::Transport encryption protects the connection; storage encryption protects persisted data. Example: HTTPS alone doesn't encrypt the exported database snapshot on disk.

When can client-side encryption change how an AWS workflow processes a document?::When server-side steps need plaintext but only the client may decrypt it. Example: an extractor cannot read a file from S3 if its authorized runtime never receives decryption access.

When is a customer-managed KMS key preferable to an AWS-managed key?::When you need control over the key policy or lifecycle. Example: allow a specifically named recovery role to use the destination key instead of relying on a fixed service-managed policy.

Which service discovers possible sensitive data in S3 without changing the objects?::Amazon Macie. Example: classify an archive, then send suspicious findings to a human review queue rather than deleting files automatically.

Why put a database password in AWS Secrets Manager instead of code?::An authorized workload can fetch the active value independently of deployments. Example: rotate the database credential without baking a new secret into the container image.

When should a Cognito identity pool be added to a user-pool design?::When the client needs scoped temporary AWS credentials, not just a sign-in token. Example: upload directly to an authorized S3 prefix; an app that sends every upload through its backend may not need it.

What does AWS WAF filter that a VPC security group does not?::Application-layer HTTP request properties. Example: apply a rate-based rule to requests targeting a login path while the security group controls permitted network connections.

Why must a network ACL account for return traffic explicitly?::It is stateless and evaluates traffic each way. Example: allowing an outbound HTTPS request is not enough if the return traffic is denied by subnet rules.

What does a VPC Flow Log show that an application request log might not?::Network-flow metadata such as addresses, ports, and accept or reject status. Example: a rejected connection may never reach the API, so it appears only in network diagnostics.

Why can't two peered VPCs use their neighbor as an automatic transit hub?::VPC peering does not provide transitive routing. Example: A–B and B–C connections alone don't let a caller in A reach an API in C.

Does Direct Connect's private physical path encrypt its traffic by default?::No; add a suitable transit-encryption option when required. Example: a regulated workload explicitly configures encryption rather than treating a private circuit as sufficient.

What does AWS PrivateLink provide without replacing authorization?::A private network path to a supported service. Example: an inference workload can reach a Bedrock endpoint privately and still receive AccessDenied if its IAM role lacks invoke permission.

Why can't a contextual grounding check enforce tenant isolation?::It checks whether evidence supports claims, not whether the caller may see that evidence. Example: a grounded response can still leak Team B's handbook to Team A if retrieval isn't access-controlled.
