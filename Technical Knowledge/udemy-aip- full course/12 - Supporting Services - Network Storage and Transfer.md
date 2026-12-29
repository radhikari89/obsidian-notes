# Supporting Services: Network, Storage and Transfer

#flashcards

Source: [course PDF](https://drive.google.com/file/d/1JvVwHOGoPhslM9GOBO4eWKyQ4CId-DeX/view#page=620), pp. 620–654. The diagrams combine source concepts into one supplemental deployment model.

## Mental model: move, serve, and persist separately

```mermaid
flowchart TD
  N["Existing file share"] --> D["DataSync copy task"]
  P["Partner client"] --> T["Transfer Family SFTP"]
  D --> S["Amazon S3"]
  T --> S
  U["Browser"] --> E["CloudFront edge"]
  E -->|Static cache miss with OAC| S
  E -->|Dynamic request| L["Application Load Balancer"]
  L --> A["Healthy application target"]
```

```mermaid
flowchart LR
  Job["Application storage requirement"] --> Choice{"Access model?"}
  Choice -->|"objects over API"| S3["Amazon S3"]
  Choice -->|"AZ-scoped block device"| EBS["Amazon EBS"]
  Choice -->|"shared Linux filesystem"| EFS["Amazon EFS"]
```

## Terminology

- **CDN:** content delivery network. **OAC:** origin access control, CloudFront authentication to a supported origin. **TTL:** time to live, such as cache or DNS validity.
- **ALB / NLB / GWLB:** Application, Network, and Gateway Load Balancers. **DNS:** Domain Name System.
- **EBS:** Elastic Block Store. **EFS:** Elastic File System. **NFS:** Network File System. **SFTP:** SSH File Transfer Protocol.

## Source coverage reference

- **pp. 620–625, moving files:** DataSync copies data and applicable metadata between supported locations, can run scheduled tasks, verify copies and control bandwidth. Agent needs depend on the endpoints and Basic/Enhanced task mode; on-premises NFS/SMB often uses an agent, while many AWS-to-AWS copies do not. Transfer Family provides managed partner-facing endpoints for SFTP, FTPS or FTP as supported, typically backed by S3 or EFS with an identity provider and scoped IAM role. Confirm endpoint/policy choices and use an encrypted option for sensitive data. [DataSync agent requirements](https://docs.aws.amazon.com/datasync/latest/userguide/do-i-need-datasync-agent.html).
- **pp. 626–631, content delivery:** CloudFront edge cache serves responses on hits and retrieves from the origin on misses. Cache key selection, headers, variants, TTL, and invalidation affect correctness and hit rate. Origins include supported S3 REST, VPC origins and public custom HTTP origins; for restricted S3 access use regular bucket origin plus OAC and bucket policy, not the website endpoint. Viewer authorization is a separate decision. S3 Cross-Region Replication produces actual copies in another Region under a replication rule and supported settings; CloudFront cache entries expire and are not a backup. The deck's figures are illustrative, not commitments. [CloudFront OAC limitations](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html).
- **pp. 632–638, load balancing and traffic acceleration:** Load balancers expose a stable endpoint, health-check targets, and route among healthy ones. ALB handles HTTP-family traffic and application routing; NLB handles transport connections and can provide static addresses; GWLB inserts virtual appliances using GENEVE; Classic Load Balancer is an older option. Global Accelerator gives static anycast addresses and network routing/health failover to eligible endpoints; it doesn't cache application content. CloudFront can cache HTTP content and can also deliver dynamic HTTP responses without caching.
- **pp. 639–643, name resolution:** Route 53 can host DNS and support health-based routing and domain registration. Records have a name, type, target/value, applicable routing policy and TTL. A/AAAA map to IP address types; CNAME maps to a name, but cannot be placed at zone apex; Route 53 alias can target supported AWS resources, including at apex. NS delegates authority. A private hosted zone is visible to associated VPC DNS environments, while a public zone answers on the public DNS. DNS failover still depends on cache behavior and correct target health.
- **pp. 644–654, persistent storage:** EBS is a network-attached block device scoped to an AZ. Cross-AZ recovery usually restores a snapshot into a new volume. Some io1/io2 configurations support Multi-Attach; the application still needs a supported concurrency design. Root deletion on termination commonly defaults on, but check the actual block-device mapping. EFS provides a managed POSIX/NFS shared filesystem with mount targets, security groups and lifecycle classes; Regional and One Zone have different resilience. Understand performance and throughput modes instead of memorizing dated benchmarks or prices. EBS persistent block storage, EFS shared files, S3 objects and EC2 instance store ephemeral local storage are different products. [EBS volume constraints](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes.html) · [EFS performance](https://docs.aws.amazon.com/efs/latest/ug/performance.html).

## Flashcards

When should you choose DataSync rather than Transfer Family?::Use DataSync for managed copying or recurring synchronization between storage locations. Example: move an existing on-premises NFS archive to S3; choose Transfer Family when vendors need an SFTP upload endpoint.

What does a CloudFront edge do on a cache miss?::It fetches from the configured origin according to the cache behavior. Example: the first request for a versioned report reaches private S3, while the next matching request can be served at the edge.

What does CloudFront Origin Access Control protect in a private S3 setup?::The CloudFront-to-origin request path. Example: a bucket policy permits the approved distribution to fetch a report, but a separate signed URL or other viewer policy controls who can request it.

What does S3 Cross-Region Replication provide that a CloudFront cache does not?::A replica stored in another Region rather than a temporary edge response. Example: use replication for a recovery data copy and CloudFront to reduce attachment download latency.

Which load balancer is designed to route requests by application path?::An Application Load Balancer. Example: route /api to the Spring service and /assets to a different healthy target group.

What requirement favors Global Accelerator over a CloudFront cache?::Stable anycast addresses and network routing to origins, including eligible non-HTTP applications. Example: send clients of a regional TCP service to a healthy endpoint without expecting CDN object caching.

What allows a Route 53 zone apex to target a supported AWS load balancer without a CNAME?::A Route 53 alias record. Example: point example.com to its ALB using an alias while using a conventional CNAME at a supported subdomain.

When should an internal application use a private hosted zone?::When its records should resolve in associated private DNS environments rather than public DNS. Example: db.example.internal resolves for the application's VPC but is not published as a public record.

How can an EBS-backed volume be recovered in a different Availability Zone?::Restore a snapshot as a new volume in the target zone. Example: recreate the data disk beside the standby instance instead of trying to attach the original disk across zones.

When is EFS a better fit than an ordinary EBS volume for multiple app instances?::When compatible workloads need shared filesystem access across instances. Example: workers in two AZs mount a Regional EFS filesystem to see the same files without copying them between separate disks.
