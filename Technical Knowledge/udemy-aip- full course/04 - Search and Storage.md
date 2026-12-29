# Search and Storage

#flashcards

**Course coverage:** PDF pp. 120–220. **Mental model:** operational records, search indexes, and raw documents serve different jobs. Connect them deliberately rather than forcing one datastore to do all three.

```mermaid
flowchart TD
  U["Dominant access pattern"] --> Q{"Known keys?"}
  Q -->|Yes| D["DynamoDB"]
  Q -->|No| J{"Relational joins?"}
  J -->|Yes| P["Aurora or RDS; add pgvector if needed"]
  J -->|No| T{"Lexical and vector ranking?"}
  T -->|Yes| O["OpenSearch"]
  T -->|No| S{"Similarity only?"}
  S -->|Yes| V["Benchmark S3 Vectors"]
  S -->|No| B["S3 for file access or archives"]
```

```mermaid
flowchart TD
    A["Write document version to object storage"] --> B["Track the change"]
    B -->|"Event or scheduled sync"| C["Re-embed changed content"]
    C --> D["Update index and metadata"]
    D --> E["Verify expected document version can be retrieved"]
    E -->|"New embedding model or rebuild"| F["Build and evaluate a parallel index"]
    F -->|"Pass quality and safety thresholds"| G["Switch reads; keep rollback path"]
```

## Essential terms

- **Document/index/shard/replica:** a stored record, searchable collection, partition of that collection, and redundant partition copy. **Domain** is an AWS-managed OpenSearch cluster; **collection** is the Serverless resource.
- **ANN:** approximate nearest neighbors. **HNSW** explores a navigable graph; **IVF** narrows search to candidate clusters; **recall** measures how much of the expected relevant set is found.
- **OLTP:** online transaction processing. **AZ:** Availability Zone. A relational writer, relational reader, DynamoDB partition and vector index solve different kinds of scaling problems.
- **WCU / RCU:** provisioned DynamoDB write/read capacity units. **TTL:** an expiration timestamp used for eventual deletion.
- **CRR / SRR:** Cross-Region Replication or Same-Region Replication for S3. **SSE:** server-side encryption; **KMS:** Key Management Service; **TLS:** transport encryption.

## Coverage and reference details

| PDF pages | Source-derived knowledge | Practical qualification or supplement |
|---|---|---|
| 120–128 | OpenSearch search/analytics and dashboards; JSON documents with IDs, inverted indexes, primary shard and replicas; Managed domains, node types, zone awareness, snapshots and ingestion integrations. | The deck visually crosses out historical mapping types on p. 124: use field mappings, not legacy type-based schemas. Monitor shard sizes and node load; the visual example is illustrative, not a requirement to round-robin custom clients. |
| 129–137 | Hot, UltraWarm, and cold storage; Index State Management transitions; rollups/transforms; cross-cluster follower/leader and remote reindex; dedicated cluster managers, disk capacity, JVM memory and shard balance; identity/resource/network controls and dashboard authentication. | Tier names and prerequisites depend on deployment and version. Slide shard/disk sizing estimates are rough, not universal. Search/analytics differs from transactional writes or ad hoc SQL over an object data lake. |
| 138–144 | Serverless collections, OpenSearch Compute Units (OCUs), encryption/network/data access policies, semantic versus hybrid retrieval, exact versus ANN, HNSW/IVF parameters, binary/half precision, shards, multi-index routing and Neural Search connectors. | Course minimum OCUs and no-scale-to-zero claims do not generalize. NextGen collections can use zero minimum compute where supported; storage charges can still apply. Old engine support, shorthand shard sizes and compression benefit require measurement. |
| 145–150 | S3 vector bucket and vector index, dimensions and metric, vector IDs, metadata and put/query APIs; app-managed embeddings or Knowledge Base integration; consistency characteristics, tiered export and query/filter tuning. | Vector bucket differs from normal object storage. Filterable metadata has separate limits. Exporting copies vectors into another engine; estimate dual storage and freshness costs. Performance, quotas, and integration support are workload- and version-specific. |
| 151–159 | Managed Amazon RDS databases, operational features, read replicas versus AZ redundancy, storage auto scaling, S3 document-pointer pattern; Aurora PostgreSQL/MySQL compatibility, shared replicated storage, reader and writer endpoints, failover, backup/PITR, and pgvector. | Do not rely on fixed performance claims, instant failover or Backtrack support across all engines. Distinguish a read replica from backup/recovery and scaling. Reader endpoint balances connections; transaction/read consistency requirements still matter. |
| 160–174 | SQL joins/transactions versus DynamoDB key-first access; DynamoDB multi-AZ design, Streams and storage classes; item attributes; partition and optional sort key; provisioning, on-demand, burst and auto scaling; unit calculations and hotspots. | Choose keys by distribution of actual traffic, not only distinct values. On-demand is not unlimited and can throttle. Standard provisioned write units round to 1 KB, read units to 4 KB; strong/eventual and transactional modes differ. |
| 175–188 | Put/update, conditional operations, GetItem, Query, Scan, filter and projection semantics, paginated results, DeleteItem/DeleteTable, BatchGet/Write and partial retries, PartiQL, DAX, TTL, chat/session storage, native vector SearchVectors, DynamoDB-to-OpenSearch zero-ETL. | DynamoDB is not general relational SQL with joins. Strong reads aren't supported on global secondary indexes. TTL is eventual and should not be the only access or retention control. Vector index capabilities do not imply native Bedrock Knowledge Base backing support; confirm service integration. |
| 189–192 | CDC and scheduled/event sync, S3/Lambda/EventBridge, AWS Batch rebuild with validation and swap, Bedrock rerank API or Knowledge Base reranking. | Treat change order and deletion as explicit correctness problems. Benchmark quality and latency against a frozen reference set before swapping a rebuilt index. |
| 193–205 | S3 Standard, Standard-IA, One Zone-IA, Intelligent-Tiering and Glacier families; durability vs. availability; immediate/retrieval-from-archive and duration/cost comparisons; lifecycle transition, expiration, noncurrent versions and incomplete multipart cleanup; Storage Class Analysis. | Evaluate time-to-retrieve, minimum duration, request charges, object size and resilience with official tables. One Zone-IA is not resilient to complete AZ loss; use it only for data that can be recreated or otherwise recovered. Don't turn the slide's example dollars into evergreen cards. |
| 206–207 | Same-/cross-Region replication, versioning required, asynchronous background copying and roles, existing/failed objects via Batch Replication, scope of delete markers and version-specific deletes. | Do not treat replication or region choice as a compliance guarantee. Replication Time Control, encryption/key policy, account permissions, delete-marker scope and actual residency require separate validation. |
| 208–216 | SSE-S3, SSE-KMS, SSE-C, client-side encryption, KMS calls and quotas, HTTPS, aws:SecureTransport, default bucket encryption versus request-header conditions. | Since April 2026, new general-purpose buckets disable SSE-C on new writes by default. Default SSE-S3 doesn't require an upload header. Enforced explicit headers can reject requests even if default encryption would protect their data. Plan effective KMS permissions separately from S3 permissions. |
| 217–220 | Server access logs, delivery bucket and loop hazard, access points with own hostnames/policies, and points restricted to a VPC with endpoint and policy layers. | Logging is best-effort, not a complete audit guarantee. Use an appropriate separate same-account, same-Region destination. Access point, endpoint and bucket controls are evaluated together; a VPC endpoint is not authorization. |

### Handy decision reference

- **S3 class:** frequently accessed → Standard; unpredictable access → test Intelligent-Tiering; infrequent but immediate → multi-AZ Standard-IA or another verified immediate tier; replaceable single-zone data → One Zone-IA if acceptable; archival → pick Glacier Instant, Flexible or Deep Archive by restore deadline.
- **PutItem versus UpdateItem:** Put replaces contents at the key; Update edits named attributes, and may create an item if not otherwise conditioned. Use conditions when overwrites or duplicate side effects would matter.
- **HNSW knobs:** graph degree affects memory and connectivity; construction search breadth affects build cost and graph quality; query-time breadth affects latency and recall. Increasing any one knob does not necessarily fix an unsuitable embedding.
- **Vector options:** S3 Vectors for similarity and storage economics; OpenSearch for richer lexical/hybrid; Aurora pgvector when joined operational data matters; DynamoDB native vector indexes for embeddings co-located with key-based operational access. Validate requirements rather than choosing by label.

**Source checks:** [OpenSearch scale to zero](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-scale-to-zero.html) · [OpenSearch pricing](https://aws.amazon.com/opensearch-service/pricing/) · [DynamoDB native vector search](https://aws.amazon.com/about-aws/whats-new/2026/08/amazon-dynamodb-vector-search/) · [DynamoDB on-demand scaling](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/on-demand-capacity-mode.html) · [S3 classes](https://aws.amazon.com/s3/storage-classes/) · [S3 pricing](https://aws.amazon.com/s3/pricing/) · [SSE-C defaults](https://docs.aws.amazon.com/AmazonS3/latest/userguide/blocking-unblocking-s3-c-encryption-gpb.html) · [Server access logs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ServerLogs.html).

### Configuration and failure-mode reference

- **OpenSearch, pp. 129–144:** rollups summarize changing query granularity over time; transforms build a different grouped view. Dedicated cluster-manager nodes coordinate state; data nodes store shards and perform work. More shards mean more control and overhead. Half precision can lower bytes/coordinate and binary codes can lower representation size further, but check engine support and relevance on real data. A summary index can route a query to specialized detail indexes; it is not the same feature as hierarchical chunking.
- **S3 Vectors, pp. 145–150:** choose distance geometry and output dimensionality to match the embedding model, choose which metadata fields need filtering, and size concurrency/batches against the current API quotas. Test traffic patterns, hot partitions, filters and throttling. If a two-tier design copies hot vectors into OpenSearch, plan synchronization and removal in both stores.
- **DynamoDB, pp. 167–184:** for ordinary writes use writes/second × ceiling(item bytes ÷ 1 KB); for ordinary strongly consistent reads use reads/second × ceiling(item bytes ÷ 4 KB). Eventually consistent reads cost half of an equivalent strongly consistent read. A PartiQL statement still follows DynamoDB's underlying access constraints; a scan remains a scan. DynamoDB Accelerator (DAX) is a DynamoDB-compatible cache; ElastiCache can hold arbitrary application results. DAX is not a fix for write hotspots. Respect pagination and retry only reported failed items.
- **DynamoDB SearchVectors, pp. 185–188:** choose vector namespace/partitioning, projection and metric intentionally; search is approximate, and index/query capabilities are not interchangeable with table Query, Scan or cache APIs. Distinguish directly indexed embeddings from a separate OpenSearch projection fed through zero-ETL.
- **S3 retention and access, pp. 193–220:** lifecycle transition and expiration solve different problems. Noncurrent version expiration can permanently remove the previous version; exercise restore before enforcing deadlines. Replication is asynchronous, can cross accounts, may handle eligible delete markers depending on configuration and does not copy a specified version deletion. SSE-C supplies a customer key to S3 over TLS, whereas client-side encryption protects the object before upload. For KMS-heavy workloads inspect request limits, permission boundaries and available options before tuning.

## Flashcards

What does an OpenSearch replica add that increasing the primary shard count does not?::A redundant copy of each partition that can also serve reads. Example: if a node hosting a primary shard fails, an eligible replica can be promoted instead of losing that partition.

Why use OpenSearch Index State Management instead of moving old log indexes by hand?::It applies lifecycle actions when configured conditions are met. Example: keep fresh logs on a hot tier, move read-mostly logs to a supported cheaper tier, and expire them after retention ends.

What is the synchronizing relationship in OpenSearch cross-cluster replication?::A follower index tracks a leader index in another cluster. Example: maintain a regional read copy continuously, whereas remote reindex is a copy operation you schedule or request.

When should you choose OpenSearch Serverless over a managed domain?::When you prefer AWS-managed capacity and accept the collection's feature and performance trade-offs. Example: a new variable-load index may benefit from automatic scaling, while a tuned workload needs node and shard controls.

What does increasing the HNSW query exploration parameter usually change?::It tends to improve recall by examining more candidates, at the cost of query time. Example: expand exploration until at least 95 of 100 labeled searches recover their expected passage within budget.

How does IVF reduce the number of vectors examined by an ANN query?::It searches selected candidate clusters rather than evaluating every vector. Example: probe nearby product-image clusters first and add probes only if known matches are being missed.

Why compare ANN search against an exact or labeled baseline?::Speed alone does not reveal missed neighbors. Example: a fourfold speedup that drops the only correct manual from the top five is a regression despite lower latency.

When are S3 Vectors a better candidate than a general full-text search engine?::When similarity/storage economics matter more than advanced keyword ranking. Example: retrieve related archived images by vector distance, but use OpenSearch for a catalog that boosts exact part numbers.

Why must vector index dimensions agree with the embedding model output?::Each indexed and queried vector must match the expected representation length. Example: changing from 512 to 1,024 dimensions requires a compatible index rather than appending new vectors to the old schema.

Why can moving a model's operational context into DynamoDB be insufficient for rich search?::Known-key reads and vector similarity are not the same as lexical scoring, ad hoc joins, or hybrid retrieval. Example: fetch chat history by session key in DynamoDB, but send an exact-code-plus-description query to a richer search index.

When does Aurora PostgreSQL with pgvector avoid a synchronization problem?::When similarity results must join current relational data stored in the same database. Example: filter similar items against today's inventory in one query rather than waiting for a second index to ingest stock changes.

Which Aurora cluster endpoint should an application choose for writes?::The writer endpoint; the reader endpoint distributes read connections to available readers. Example: send stock updates to the writer and browsing reads to the reader endpoint where appropriate.

Why is a high-cardinality DynamoDB partition key not sufficient by itself?::Traffic may still concentrate on a few values. Example: a listing ID column has millions of unique values, but one viral listing can dominate requests and cause throttling.

What does a DynamoDB sort key let you query under a single partition key?::An ordered or bounded subset of related items. Example: query customer 521's tickets for a week without scanning tickets belonging to every other customer.

What do 10 strongly consistent reads per second of 6 KB items consume in DynamoDB provisioned mode?::20 read capacity units, because each item rounds to two 4 KB blocks. Example: projecting only some attributes of a 6 KB item does not turn that strongly consistent read into a one-unit read.

Why does adding a DynamoDB Query filter not necessarily reduce read capacity?::The filter removes results after the query reads candidate items. Example: filtering paid invoices does not avoid reading unpaid invoices in the same key range; a suitable key/index can avoid that work.

How should an application retry a partially successful DynamoDB batch write?::Retry only the items reported as unprocessed, using backoff. Example: if 22 writes succeeded and three are listed in UnprocessedItems, send a retry containing the three rather than the original batch.

Can DynamoDB TTL make an item unavailable at the precise expiration time?::No; background deletion is eventual. Example: a session endpoint rejects a record whose timestamp is in the past even if the database still returns it until cleanup.

How do you reduce migration risk when rebuilding a vector index with a new embedding model?::Build a parallel index and validate it before switching traffic. Example: compare relevant passage recall and tenant filtering before moving reads, and keep the old index as a rollback target.

Why can S3 Glacier Instant Retrieval be a better fit than Glacier Flexible Retrieval for some archives?::It makes infrequently accessed objects available without an archive restore wait. Example: retain old statements cheaply while still returning one during a live customer call.

What does enabling S3 Versioning change about an ordinary delete request without a version ID?::It can create a delete marker while prior object versions remain. Example: recover a mistakenly deleted template from its earlier version if lifecycle has not expired that version.

Why might older objects be missing from a newly enabled S3 replication destination?::Normal replication applies to eligible new writes; existing copies can require Batch Replication. Example: new invoices appear in the second Region, but last year's files need an explicit backfill.

How does SSE-KMS differ from SSE-S3 for an application requiring key-level control?::SSE-KMS adds key permissions, auditability and possible KMS request limits; SSE-S3 uses S3-managed keys. Example: a role may be allowed to read the object but still be denied by the KMS key policy.

What does enforcing HTTPS at the S3 bucket policy add beyond default server-side encryption?::It protects the transfer path rather than just the stored object. Example: an application rejects a non-TLS upload even though S3 would have encrypted the object after receiving it.

Why send S3 server access logs to a different bucket?::Writing logs to the monitored bucket can trigger recursive log delivery. Example: funnel logs from the application bucket to a controlled logging bucket instead of generating more monitored writes.

What does a VPC-origin S3 access point add to prefix-specific access policy?::It restricts the access path to the approved VPC in addition to policy checks. Example: finance access can require both an approved VPC endpoint and a role limited to the finance prefix.

When can hybrid search outperform vector-only retrieval in an OpenSearch application?::When literal terms and semantic intent supply complementary signals. Example: exact matching keeps error E409 distinct from E410, while vector similarity promotes duplicate-save troubleshooting over another E409 article.
