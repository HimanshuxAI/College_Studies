# Unit 4: Data Services on Azure and AWS

**Course:** 23CSE3017 - Data Engineering  
**Unit:** IV - Data Services on Azure and AWS  
**Course outcome focus:** CO4  
**Prepared from:** `UNIT 4 - DE.pptx`, Unit 4 pages of `DATA ENGINEERING NOTES.pdf`, Assignment 2 (Unit 4 portion), and both Repeat TA question sets.

---

## 0. How to use these notes

1. Read Sections 1-9 for the service landscape of both clouds.
2. Learn Sections 10-12 carefully: ETL vs ELT, serverless trade-offs, security/cost/reliability. The repeat TAs test exactly these.
3. Practice the scenario drills in Section 14. Assignment 2 gives one full mark-block to Unit 4 scenarios.
4. Use Section 16 for revision and Section 17 for practice.

**Exam pattern signal:** Unit 4 (CO4) questions use *implement*, *demonstrate*, *construct*, *justify*, *assess*, *evaluate*, and *critically assess*. Answers need service names, design steps, and trade-offs, not just definitions.

---

## 1. Azure data services overview

### 1.1 What they are

Azure data services are cloud-based services that help organizations **store, move, clean/transform, analyze, process real-time data, build AI/ML models, and govern data**. They are built for scalability, performance, and integration with other Azure services and on-premises systems.

**Course analogy:** a supermarket chain (BigBasket/Amazon) generates customer orders, product data, payments, reviews, website data, delivery data, and sales data daily. It needs different systems to **STORE -> INTEGRATE -> PROCESS -> ANALYZE -> PREDICT -> DECIDE**, and Azure provides a service for each task.

### 1.2 Service categories

| Category | Services |
|---|---|
| Data storage and management | Azure SQL Database, Cosmos DB, Data Lake Storage, Blob Storage |
| Data integration and analytics | Data Factory, Synapse Analytics, Databricks, HDInsight, Analysis Services, Stream Analytics |
| AI and machine learning | Azure Machine Learning, Azure AI Services |
| Specialized data services | Health Data Services (FHIR/DICOM), Time Series Insights, Purview (governance) |
| Modernization and hybrid | Azure Arc-enabled data services, migration/modernization tooling |

### 1.3 Storage services quick map

| Service | Type | Use it for |
|---|---|---|
| Azure SQL Database | Managed relational (SQL Server engine) | Structured/tabular data, transactional apps |
| Azure Cosmos DB | Globally distributed multi-model NoSQL | Low-latency, high-availability global apps |
| Azure Data Lake Storage | Scalable storage for structured + unstructured | Data lakes, analytics at scale |
| Azure Blob Storage | Object storage for unstructured data | Images, videos, PDFs, backups, IoT blobs |

---

## 2. Azure Blob Storage in detail

### 2.1 What blobs are

**Blob = Binary Large Object.** Blob Storage stores large amounts of unstructured data (text/binary) that does not fit a fixed data model. Large files upload efficiently because they are split into smaller pieces and reassembled in the cloud.

**Course analogy:** Lindsay tosses accessories into a pile that grows without limit, while Paul arranges shelves that eventually fill. Blob Storage is the pile: no hierarchy needed, near-unlimited growth.

### 2.2 Key features

- Scalability
- Cost-effectiveness
- Accessibility (HTTP/HTTPS anywhere)
- Integration with Azure services
- Data security and compliance

### 2.3 Containers and access

- A **container** groups blobs (like a drawer): one for audio, one for video.
- One storage account: unlimited containers; one container: unlimited blobs; each container can hold up to **500 TB**.
- Access via REST API, Azure CLI, Azure PowerShell, or client libraries (.NET, Node.js, Java, Python, PHP, Ruby, Go).
- Container naming rules: 3-63 characters, start with a lowercase letter or number, dashes allowed (no spaces, no consecutive dashes).

### 2.4 The three blob types

| Type | Structure | Limits | Best for |
|---|---|---|---|
| Block blobs | Files split into blocks committed together | Max 4,000 MiB per block; up to 50,000 blocks (100,000 uncommitted) | Media, text, documents, binary files, backups |
| Page blobs | Collection of 512-byte pages; random read/write | Up to 8 TiB | Random-access workloads (e.g., VHD disks) |
| Append blobs | Blocks appended to the end; existing blocks immutable | Max 4 MiB per block; up to 50,000 blocks | Logs and audit trails (append-only) |

Once created, a blob's type cannot be changed.

### 2.5 Use cases

- Data lakes
- Backup and disaster recovery
- Websites/applications content
- High-performance computing (via Azure Managed Lustre integration)
- IoT data ingestion

### 2.6 Access tiers for archiving (enrichment for the media-archiving scenario)

| Tier | Access pattern | Cost profile |
|---|---|---|
| Hot | Frequent access | Highest storage cost, lowest access cost |
| Cool | Infrequent access (30+ days) | Lower storage cost, higher access cost |
| Archive | Rare access (180+ days), rehydration delay | Lowest storage cost, highest retrieval cost |

Lifecycle management policies can auto-move footage metadata/blobs between tiers as they age, which is exactly how a media company archives raw footage metadata cheaply (Assignment 2 Q4a).

---

## 3. Azure Data Factory (ADF) for ETL/ELT orchestration

### 3.1 Definition

**Azure Data Factory** is Azure's cloud-based data integration service for building **data-driven workflows (pipelines)** that ingest, transform, and move data, supporting both **ETL** (transform before load) and **ELT** (load raw, transform in the target).

### 3.2 Core capabilities

| Capability | What it does |
|---|---|
| Data ingestion | Pulls from 90+ sources (SQL, APIs, Blob, SAP, and more) |
| Data transformation | Data Flows or external compute (Databricks, HDInsight) |
| Data movement | Reliable, secure, scalable transfers |
| Orchestration | Complex workflows, dependencies, conditional logic |

### 3.3 Benefits

- Low-code drag-and-drop authoring
- Pay-as-you-go cost model
- Hybrid support (on-prem + cloud)
- Scalable/performant (handles petabytes via Spark or SSIS engines)

### 3.4 The four common use cases

| Use case | Objective | ADF's role |
|---|---|---|
| Data warehousing + BI | Consolidate sources into Synapse | Automated ETL: extract from SQL/APIs/files, cleanse, load; Power BI/Analysis Services report on fresh data |
| Real-time synchronization | Keep cloud and on-prem in sync | Event-based triggers (e.g., new blob file) run near-real-time pipelines; e-commerce inventory sync, IoT ingestion |
| Legacy migration | Move Oracle/flat files to cloud | Built-in connectors, incremental migration with validation and error logging; less downtime |
| Predictive analytics pipelines | Feed clean labeled data to ML | Automates extraction/feature loading into data lake/ML workspace; integrates Azure ML + Databricks; reproducible training pipelines |

### 3.5 Creating a pipeline (exam steps)

1. **Create:** ADF Studio -> Author -> Add new pipeline.
2. **Add activities:** Copy Activity (transfer), Data Flow (transform), Web Activity, Stored Procedure Activity.
3. **Create linked services:** connection details for sources/sinks (Blob, SQL DB, S3, REST APIs).
4. **Define datasets:** structure of the data (format, schema, folder path) used as activity inputs/outputs.
5. **Configure:** drag Copy Data, name it, link source + sink via datasets.
6. **Test and debug:** preview data, validate, run debug session.
7. **Publish and run:** publish, trigger, observe execution.

### 3.6 Trigger types

| Trigger | Behavior |
|---|---|
| Schedule | Fixed time (e.g., daily midnight) |
| Tumbling window | Recurring fixed intervals with dependency control |
| Event-based | Reacts to events (e.g., new blob created) |
| Manual/debug | Development and testing |

### 3.7 Monitoring

The ADF monitoring interface shows execution history, success/failure status, performance metrics, and supports alerts and error thresholds.

---

## 4. Azure Synapse Analytics

### 4.1 Definition

**Azure Synapse Analytics** unifies enterprise data warehousing, big data analytics, and data integration in one platform, bridging data lakes and data warehouses.

### 4.2 Key capabilities

| Capability | Detail |
|---|---|
| Unified platform | Integration + warehousing (SQL) + big data (Spark) + exploration |
| Scalable architecture | Massively parallel processing (MPP); **dedicated** and **serverless** compute options |
| Data integration | Built-in pipelines (ADF-like) + connectors |
| SQL analytics | Dedicated SQL pools (predictable workloads) + serverless SQL pools (on-demand T-SQL) |
| Apache Spark integration | Deep integration for data engineering, ETL, ML |
| Synapse Studio | One workspace for integration, analytics, visualization |
| Azure integration | Data Lake Storage, Power BI, Azure ML |

### 4.3 Benefits

- Accelerated time to insight
- Scalability/flexibility with cost optimization (pay-as-you-go serverless, reserved capacity)
- Unified analytics platform, better productivity
- Advanced security: encryption, role-based access control, compliance

### 4.4 Use cases

- Enterprise data warehousing (centralized structured reporting)
- Big data analytics (Spark over structured/semi/unstructured data)
- Real-time insights (fraud detection, equipment monitoring)
- AI/ML pipeline orchestration

---

## 5. Azure Databricks

### 5.1 What it is

A fully managed, scalable **Apache Spark** platform: create a workspace, start a cluster in minutes, and build models using **R, Python, Scala, and SQL**. Includes deep learning frameworks (TensorFlow, PyTorch, scikit-learn, Spark MLlib).

### 5.2 Integrations

- Azure Storage, Cosmos DB, Event Hubs, Data Factory, Active Directory
- Event Hubs + ADF load stream/batch data into storage; Databricks processes; Cosmos DB serves results at scale

### 5.3 Platform patterns

| Pattern | Flow |
|---|---|
| Modern data warehouse + advanced analytics | ADF + Databricks collect/transform -> SQL DW/Analysis Services -> Power BI |
| Real-time analytics | Streaming sources/clickstreams -> Databricks near-real-time processing -> Cosmos DB serving |
| ML/data science platform | Spark APIs prepare features; MLlib/ML frameworks train models |

Getting started requires an Azure subscription, a Databricks workspace, and a cluster (ML runtime for ML work).

---

## 6. AWS data services overview

### 6.1 Database services

| Family | Services |
|---|---|
| Relational | Aurora (MySQL/PostgreSQL-compatible), RDS (MySQL, PostgreSQL, SQL Server, Oracle, MariaDB, Db2) |
| NoSQL | DynamoDB (managed key-value/document), DocumentDB (JSON documents), Neptune (graph) |
| In-memory | ElastiCache (caching) |
| Other | QLDB (ledger database) |

### 6.2 Analytics services

| Purpose | Services |
|---|---|
| Data warehousing | Redshift |
| Data lakes | S3 + Lake Formation |
| Real-time processing | Kinesis, MSK (managed Kafka) |
| Big data processing | EMR (managed Hadoop/Spark) |
| BI | QuickSight |
| Search/analytics | OpenSearch |
| Serverless analytics | Athena, Redshift Serverless |
| ETL | Glue, Data Pipeline |

### 6.3 Key benefits

- Scalability and flexibility (scale on demand, no overspending)
- Cost-effectiveness (pay-as-you-go)
- Security and compliance (certifications, controls)
- Managed services (less operational burden)
- Seamless integration across services
- AI/ML innovation services

---

## 7. Amazon S3 for object storage

### 7.1 What it is

**Amazon S3 (Simple Storage Service)** is object storage with industry-leading scalability, availability, security, and performance, used for data lakes, cloud-native apps, mobile apps, backups, and analytics.

### 7.2 Key benefits (exam numbers)

| Benefit | Detail |
|---|---|
| Scalability | Virtually unlimited, elastic, no provisioning, pay only for use |
| Durability/availability | Designed for **99.999999999% (11 nines) durability** and **99.99% availability** by default |
| Security | Encrypted by default, private, access controls, audit capabilities |
| Cost/performance | Multiple storage classes + automated lifecycle management |

### 7.3 Storage classes (enrichment for the archive scenario)

| Class | Pattern |
|---|---|
| S3 Standard | Frequent access |
| S3 Standard-IA / One Zone-IA | Infrequent access |
| S3 Glacier (Instant/Flexible) / Deep Archive | Archival, rare access |
| S3 Intelligent-Tiering | Automatic tier moves by access pattern |

Lifecycle policies transition objects between classes automatically, which is how a large-scale raw-data archive stays cheap (repeat TA Set 2 Q7a).

### 7.4 Data lake role

S3 is the foundation of AWS data lakes: centralized storage of all structured/unstructured data at any scale, with analytics/AI/ML/HPC run directly on it, under governed access.

---

## 8. Amazon Redshift for data warehousing

### 8.1 What it is

**Amazon Redshift** is a fully managed, cloud-based data warehouse for fast, cost-effective analysis of large-scale data, widely used for BI, operational analytics, and behavior analytics.

### 8.2 Key features

| Feature | Detail |
|---|---|
| Petabyte-scale | Structured + semi-structured data at petabyte/exabyte scale |
| MPP | Query processing distributed across compute nodes |
| AWS integration | S3 (storage), Glue (catalog), SageMaker (ML), federated queries |
| Serverless option | Redshift Serverless scales automatically, no infrastructure management |
| Zero-ETL / lakehouse | Near-real-time analytics from streams/operational DBs/data lakes without complex pipelines |
| Performance | AQUA hardware-accelerated caching; course/AWS claim: up to 10x faster queries vs traditional cloud warehouses |
| Security | Encryption, IAM, SSL, VPC integration, granular access controls, dynamic data masking |
| SQL + BI | ANSI SQL; integrates Tableau, Looker, MicroStrategy |
| ML | In-database ML + SageMaker integration |

### 8.3 Use cases and advantages

| Use case | Why Redshift fits |
|---|---|
| BI and reporting | Fast aggregate queries power dashboards |
| Operational analytics | Real-time analysis of transactional data |
| Lakehouse architectures | Unifies warehouse + data lake |
| Data science/ML | Direct SageMaker/ML integration |

Advantages per course/AWS: up to **3x better price-performance** vs other cloud warehouses, elastic scaling, quick deployment with extensive documentation.

### 8.4 Redshift vs traditional data warehouse (course table)

| Feature | Amazon Redshift | Traditional data warehouse |
|---|---|---|
| Deployment | Fully managed, cloud-based | On-premises, self-managed |
| Scalability | Petabyte/exabyte, elastic | Limited by hardware |
| Performance | MPP + AQUA hardware acceleration | Single-node/SMP typical |
| Integration | Deep AWS ecosystem + BI tools | Limited, often proprietary |
| Security | Built-in, cloud-native | Varies, often manual |
| Cost | Pay-as-you-go, serverless options | High upfront, fixed capacity |

---

## 9. AWS Glue for ETL/ELT jobs

### 9.1 What it is

**AWS Glue** is a fully managed, **serverless** data integration service for ETL/ELT at scale: move, clean, enrich, and prepare data with minimal infrastructure and coding.

### 9.2 Core features

| Feature | Detail |
|---|---|
| Serverless | No provisioning; AWS handles scaling and maintenance |
| Automatic code generation | Generates Python/Scala ETL code running on Apache Spark |
| Glue Studio | Visual drag-and-drop job authoring, running, monitoring |
| Data Catalog | Central searchable metadata repository (tables, schemas, versions) shared with Athena, Redshift Spectrum, EMR |
| Crawlers | Scan sources, infer schemas, populate the catalog automatically |
| Scheduling/triggers | Scheduled, event-triggered, on-demand; workflows chain jobs |
| Broad connectors | S3, Redshift, RDS, DynamoDB, DocumentDB, JDBC databases; batch + streaming sources |
| DataBrew | No-code data preparation, profiling, validation |
| Pricing | Pay per DPU (Data Processing Unit) used during jobs; no upfront cost |

### 9.3 Strengths vs limitations (course table)

| Strengths | Limitations |
|---|---|
| Fully managed, scalable, serverless | Custom ETL code only in Python/Scala |
| Auto schema discovery, code generation, metadata management | Best for AWS-centric architectures; weaker non-AWS integration |
| Visual + code-based development | Advanced customizations benefit from Spark knowledge |
| Deep AWS analytics integration | |

---

## 10. ETL vs ELT design patterns

Repeat TA Set 1 Q7(M): "Implement a data ingestion pipeline by applying either ETL or ELT based on workload needs."

### 10.1 Definitions

- **ETL (Extract, Transform, Load):** data is transformed in a separate compute layer (Spark/Glue/ADF Data Flow) *before* loading into the target.
- **ELT (Extract, Load, Transform):** raw data is loaded into the target (cloud warehouse/lake) first, then transformed inside it using SQL.

### 10.2 Comparison

| Aspect | ETL | ELT |
|---|---|---|
| Transform location | Separate processing engine | Inside the warehouse/lake |
| Data landed | Transformed, schema-ready | Raw, as-is |
| Best target | Any (traditional DW, DBs) | Cloud warehouses with elastic compute (Redshift, Synapse, Snowflake) |
| Latency to raw availability | Raw not retained unless added | Raw available immediately |
| Compute scaling | Scale the ETL cluster | Scale the warehouse |
| Privacy control | PII can be masked before landing | Requires governance on raw zone |
| Flexibility to re-transform | Must re-extract | Re-run SQL on stored raw |

### 10.3 Choosing per workload

| Workload need | Pattern | Reason |
|---|---|---|
| PII must never land raw (compliance) | ETL | Mask/transform before load |
| Fast evolving analytical questions on raw events | ELT | Analysts re-transform raw SQL-side |
| Warehouse compute is cheap/elastic, transformation is SQL-friendly | ELT | Pushes transformation into MPP engine |
| Heavy complex transformations (joins, ML feature prep) offload from DW | ETL | Spark/ADF does heavy lifting before load |

### 10.4 Designing an ingestion pipeline (answer skeleton)

```text
1. Sources + volumes (APIs, databases, files, streams).
2. Ingestion: ADF Copy / Glue job / Kinesis for streams.
3. Landing zone: S3/Blob raw container (raw zone).
4. Choose pattern: ETL (transform in Spark/Data Flow, then load) or ELT (load raw, transform in Redshift/Synapse SQL).
5. Orchestration: ADF pipelines/triggers or Glue workflows; schedule + events.
6. Quality gates: validation, profiling (DataBrew), error logging, alerts.
7. Target: warehouse tables / data lake curated zone for BI.
8. Monitor: execution history, metrics, retries.
```

---

## 11. Serverless data processing (AWS Lambda / Azure Functions)

Repeat TA Set 1 Q8(P): "Justify the benefits and limitations of serverless data processing for ETL tasks."

### 11.1 What serverless means

You deploy code; the provider provisions, scales, patches, and bills only for actual execution (per request/compute time). Examples: AWS Lambda, Azure Functions; also serverless Glue/ADF-style services.

### 11.2 Benefits

| Benefit | Why it matters for ETL |
|---|---|
| No infrastructure management | No servers to provision/patch; focus on logic |
| Automatic scaling | Handles bursts (e.g., new files arriving) without capacity planning |
| Pay-per-use | Zero cost when idle; cheap for sporadic small jobs |
| Event-driven by design | Triggers on S3/Blob uploads, queue messages, schedules |
| Fast development | Small focused functions, quick deployment |

### 11.3 Limitations

| Limitation | Consequence for ETL |
|---|---|
| Execution time limits (e.g., Lambda 15 minutes) | Long heavy transforms must be split or moved to Glue/Spark |
| Memory/CPU ceilings | Large datasets exceed function limits |
| Cold starts | Latency spikes on infrequent invocation |
| Cost at sustained high volume | Continuous heavy workloads can cost more than reserved clusters |
| Statelessness | Orchestration/state needs external services (Step Functions/Durable Functions) |
| Vendor coupling | Function glue is cloud-specific |

### 11.4 Verdict pattern

Use serverless for **event-driven, lightweight, bursty** ETL steps (file validation, small transformations, notifications). Use managed clusters (Glue, Databricks, EMR) for **large, sustained, complex** transformations. A hybrid pipeline combines both.

---

## 12. Security, cost, and reliability of cloud ETL (repeat TA Set 2)

### 12.1 Security considerations for ETL across AWS and Azure

| Layer | AWS controls | Azure controls |
|---|---|---|
| Identity/access | IAM users/roles/policies, least privilege | Microsoft Entra ID (Azure AD), RBAC |
| Data in transit | SSL/TLS endpoints | TLS for all service endpoints |
| Data at rest | S3/Redshift encryption (SSE-KMS) | Storage Service Encryption, Synapse transparent encryption |
| Key management | KMS | Azure Key Vault |
| Network isolation | VPC, security groups, private endpoints | VNet, private endpoints, firewalls |
| Secrets | Secrets Manager / Parameter Store | Key Vault secrets |
| Auditing | CloudTrail, S3 access logs | Monitor/Activity Log, diagnostic settings |
| Data protection extras | Macie (sensitive data discovery), data masking | Purview (governance/classification), dynamic data masking |
| Compliance | Certifications (ISO, SOC, HIPAA-eligible services) | Compliance offerings (ISO, SOC, HIPAA) |

Answer skeleton: identity -> transit -> rest -> keys -> network -> secrets -> audit -> compliance, mapped to the actual pipeline services.

### 12.2 Cost optimization strategies for a cloud data pipeline

| Strategy | How it saves |
|---|---|
| Storage tiering / lifecycle rules | Move aged data to IA/Glue/Archive or Cool/Archive tiers |
| Columnar formats (Parquet/ORC) + compression | Less storage scanned/stored; faster queries |
| Auto-scaling + serverless | Pay only for used compute; no idle clusters |
| Spot instances / Azure low-priority VMs | Deep discounts for interruptible batch work |
| Incremental loads (change data capture, tumbling windows) | Process only new data, not full re-extracts |
| Partitioning + filtering | Query/scan less data (Athena/Redshift/Synapse bill per scan) |
| Deduplication and aggregation | Fewer rows stored and processed |
| Reserved capacity for steady baselines | Discounted predictable warehouse/compute |
| Monitor + budgets + alerts | Catch runaway pipelines early |

### 12.3 Reliability and fault tolerance of a cloud ETL pipeline

| Risk | Measure |
|---|---|
| Transient failures | Automatic retries with exponential backoff |
| Bad/poison messages | Dead-letter queues for inspection and replay |
| Partial pipeline failure | Checkpointing and idempotent design (safe re-runs) |
| Zone/region outage | Redundant storage replication, multi-region targets where needed |
| Data corruption | Validation gates, schema checks, checksums, versioned raw zone |
| Silent data drift | Data quality rules (Glue DataBrew/ADF validations), profiling |
| Slow degradation | Monitoring + alerts on latency, failure rates, cost |
| Recovery gaps | Documented replay procedures from immutable raw zone |
| Untested resilience | Chaos testing / failure drills |

Answer skeleton: identify failure points -> add retry/DLQ/idempotency -> replicate -> validate -> monitor/alert -> rehearse recovery.

---

## 13. ADF vs AWS Glue (assignment comparison)

| Aspect | Azure Data Factory | AWS Glue |
|---|---|---|
| Orchestration | Pipelines with activities, dependencies, 4 trigger types (schedule, tumbling window, event, manual) | Workflows chaining jobs; schedule, event, on-demand triggers |
| Transformation engine | Mapping Data Flows or external compute (Databricks, HDInsight) | Built-in serverless Spark; auto-generated Python/Scala |
| Metadata/schema | Datasets + linked services; no dedicated catalog in core ADF (Purview adds governance) | Central Glue Data Catalog shared with Athena/Redshift/EMR; crawlers infer schemas |
| Authoring | Low-code drag-and-drop canvas | Glue Studio visual editor + code-first options |
| Ecosystem | Azure-native (Synapse, Databricks, Blob, ADLS) | AWS-native (S3, Redshift, RDS, EMR, Athena) |
| Pricing model | Pay-per-use for pipeline activities/Data Flow runs | Pay per DPU-second for jobs/crawlers |
| Ease of maintenance | Managed service; monitoring UI with alerts | Fully serverless; managed; monitoring via console/CloudWatch |
| Best fit | Azure/hybrid Microsoft estates | AWS-centric architectures |

**Assignment answer line:** for a retail chain, choose the one matching the estate; both give managed orchestration and elastic scaling, and maintenance burden is low on both because neither requires cluster management (ADF integration runtimes and Glue DPUs are provider-managed).

---

## 14. Scenario answer frameworks

### 14.1 Cloud storage for a raw-data archive (repeat TA Set 2 Q7a)

```text
1. Requirements: scale, durability, cost, retrieval pattern.
2. S3: 11 nines durability, unlimited elastic capacity, lifecycle to Glacier/Deep Archive.
   Blob: 500 TB containers, unlimited blobs, hot/cool/archive tiers, lifecycle policies.
3. Security: default encryption, IAM/RBAC, versioning, audit logs.
4. Decision: match provider estate; both give cheapest cost via archive tiers + lifecycle automation.
```

### 14.2 Provisioning and querying a warehouse for cost + performance (Q7N)

```text
Redshift path:
1. Provision: Redshift Serverless (or provisioned nodes for steady load).
2. Load: COPY from S3 (Parquet, compressed, partitioned).
3. Query: ANSI SQL; distribute/sort keys; materialized views for dashboards.
4. Cost/perf balance: serverless pays only per use; pause/resume; RA3 nodes separate compute/storage.
Synapse path:
1. Provision: dedicated SQL pool (predictable) or serverless pool (sporadic).
2. Load: ADF/COPY into tables via ADLS staging (Parquet).
3. Query: T-SQL; materialized views; result-set caching.
4. Balance: serverless for exploratory, dedicated for regular BI; pause/resume dedicated pools.
```

### 14.3 Automated ETL orchestration workflow (Q8O)

```text
ADF version:
1. Linked services (source SQL/REST, target Synapse) + datasets.
2. Pipeline: Lookup/Copy -> Data Flow (clean/join) -> Stored Procedure (load).
3. Triggers: tumbling window daily; event trigger on new file.
4. Dependencies: Execute Pipeline / conditions; failure path sends alert.
5. Monitor: run history, metrics, retry policy, alerts.
Glue version:
1. Crawlers populate Data Catalog from S3.
2. Glue Studio job (Spark) transforms; bookmarks enable incremental runs.
3. Workflow chains crawler -> job -> load; triggers on schedule/event.
4. CloudWatch alarms + retries; DLQ for failed records.
```

### 14.4 Media company archiving raw footage metadata (Assignment Q4a)

```text
1. Blob Storage: unlimited blobs, 500 TB containers -> scale for archives.
2. Security: encryption at rest/in transit, SAS/RBAC access, versioning, immutability policies.
3. Cost: lifecycle policies move aged metadata hot -> cool -> archive; only metadata stays hot.
4. Access: REST/SDKs worldwide; rehydrate on demand.
5. Durability: geo-replication options for disaster recovery.
```

### 14.5 Bank quarterly regulatory reports on very large datasets (Assignment Q4b)

```text
Redshift: MPP parallel scans; RA3/serverless elasticity for quarterly peaks; ANSI SQL for finance logic; encryption/IAM/masking for compliance; BI tool integration for regulators.
Synapse: dedicated SQL pool MPP for deterministic quarter-end runs; serverless SQL over ADLS for ad-hoc; Spark for reconciliation; RBAC + encryption + Purview lineage for audit.
Either: partition by quarter, materialized views, cost controls (pause after runs).
```

### 14.6 Slow Power BI logistics dashboard (Assignment Q5a)

```text
1. Move computation upstream: pre-aggregate in ADF Data Flows/Glue into summary tables.
2. Use columnar + partitioned storage (Parquet, partition by date/region).
3. Incremental loads (watermarks/change tracking) instead of full refresh.
4. Increase ADF Data Flow integration units / Glue DPUs for the transform stage.
5. Materialized views + indexes in Synapse/Redshift; result-set caching.
6. Import mode vs DirectQuery choice: import summaries, DirectQuery details.
7. Monitor with run metrics; fix longest pipeline stage first.
```

### 14.7 Marketing social-media ingestion via S3 + Glue + Redshift (Assignment Q5b)

```text
1. S3: raw landing zone for daily social-media exports (JSON/CSV), lifecycle to IA later.
2. Glue: crawler infers schema into Data Catalog; Spark job cleans/deduplicates/standardizes hashtags and timestamps.
3. Redshift: COPY from processed S3 (Parquet); dashboard queries on campaign metrics.
4. Orchestration: Glue workflow triggered daily; CloudWatch alerts on failure.
5. Security: IAM roles per stage, encrypted buckets/cluster, least privilege.
```

---

## 15. Common exam mistakes

1. Confusing ETL and ELT order. ETL transforms before load; ELT loads raw then transforms.
2. Saying Blob/S3 store relational data. They are object stores for unstructured data.
3. Mixing blob types: block = files, page = random read/write (8 TiB), append = logs (4 MiB blocks).
4. Forgetting the Glue Data Catalog and crawlers in orchestration answers.
5. Claiming serverless is always cheaper. Sustained heavy loads can cost more than reserved clusters.
6. Omitting security layers (encryption in transit AND at rest, IAM/RBAC, VPC/VNet, auditing) in ETL security answers.
7. Writing only tool names in comparison questions. State orchestration, scalability, pricing, maintenance differences.
8. Ignoring cost levers (tiering, Parquet, incremental loads, spot/reserved) in cost questions.
9. Missing the reliability trio: retries, dead-letter queues, idempotent re-runs.
10. Forgetting that blob type cannot change after creation, and container naming rules (3-63 chars).

---

## 16. Rapid revision

### 16.1 One-line definitions

| Term | Definition |
|---|---|
| Azure SQL Database | Managed relational SQL Server-based database service |
| Cosmos DB | Globally distributed multi-model NoSQL database with low latency |
| Data Lake Storage | Scalable storage for structured + unstructured analytical data |
| Blob Storage | Azure object storage for unstructured text/binary data |
| Block/Page/Append blob | File blobs (4,000 MiB blocks) / random-access 8 TiB / append-only log blobs |
| Data Factory | Azure cloud ETL/ELT data integration service with pipelines, triggers, monitoring |
| Linked service | ADF connection definition for a source/sink |
| Dataset | ADF structure definition (format, schema, path) used as pipeline input/output |
| Tumbling window trigger | Fixed recurring interval trigger with dependency control |
| Synapse Analytics | Unified Azure platform: SQL pools + Spark + pipelines (MPP) |
| Azure Databricks | Managed Apache Spark workspace with ML framework support |
| Amazon S3 | AWS object storage; 11 nines durability, 99.99% availability, storage classes |
| Glacier / Deep Archive | S3 archival storage classes for rare-access data |
| Amazon Redshift | Managed MPP cloud data warehouse with serverless option and AQUA acceleration |
| AWS Glue | Serverless ETL/ELT with Data Catalog, crawlers, auto-generated Spark code |
| Glue Data Catalog | Central searchable metadata repository shared across AWS analytics |
| Glue crawler | Scans sources, infers schemas, populates the catalog |
| DPU | Glue billing unit (Data Processing Unit) |
| ETL / ELT | Transform-then-load / load-then-transform design patterns |
| Serverless | Provider-managed execution billed per use (Lambda, Functions, Glue) |
| Purview | Azure unified data governance and classification service |

### 16.2 Mnemonics

- ADF pipeline build: **"A-L-D-T"** = Author, Linked services, Datasets, Test/publish.
- ADF triggers: **"SET-M"** = Schedule, Event, Tumbling window, Manual.
- Blob types: **"B-P-A"** = Block (files), Page (random), Append (logs).
- ETL vs ELT: **"T before L, or L before T."**
- Security answer order: **"I-T-R-K-N-A"** = Identity, Transit, Rest, Keys, Network, Audit.

### 16.3 Cheat sheets

```text
Azure stack : Blob/ADLS (store) -> ADF (move/transform) -> Databricks (Spark) -> Synapse (SQL+Spark) -> Power BI (report)
AWS stack   : S3 (store) -> Glue (catalog+ETL) -> EMR (Hadoop/Spark) -> Redshift (warehouse) -> QuickSight (BI)
Numbers     : S3 11 nines / 99.99%; Blob container 500 TB; page blob 8 TiB; append block 4 MiB; block 4,000 MiB x 50,000
Triggers    : Schedule | Tumbling window | Event | Manual
```

---

## 17. Practice questions

### 17.1 MCQs

1. Azure Blob = Binary Large Object. It primarily stores:
   - A) relational rows
   - B) unstructured object data
   - C) graph edges
   - D) ledger entries

2. Which blob type suits random read/write up to 8 TiB?
   - A) block blob
   - B) page blob
   - C) append blob
   - D) delta blob

3. Append blob blocks have a maximum size of:
   - A) 512 bytes
   - B) 4 MiB
   - C) 4,000 MiB
   - D) 8 TiB

4. Which ADF trigger reacts to a new file arriving in a container?
   - A) schedule
   - B) tumbling window
   - C) event-based
   - D) manual

5. In ADF, connection details for a source/sink are stored in a:
   - A) dataset
   - B) linked service
   - C) pipeline
   - D) trigger

6. Synapse queries data on demand without dedicated infrastructure using:
   - A) dedicated SQL pool
   - B) serverless SQL pool
   - C) Apache Kafka
   - D) HDInsight

7. S3's designed durability is:
   - A) 99.99%
   - B) 99.9%
   - C) 99.999999999% (11 nines)
   - D) 100%

8. The cheapest S3 class for data accessed once a year is:
   - A) S3 Standard
   - B) Standard-IA
   - C) Glacier Deep Archive
   - D) Intelligent-Tiering

9. Redshift's query processing architecture is:
   - A) SMP
   - B) single-node
   - C) MPP
   - D) peer-to-peer

10. AWS Glue crawlers:
   - A) run dashboards
   - B) infer schemas and populate the Data Catalog
   - C) replace Redshift
   - D) serve ML models

11. Glue custom ETL code is limited to:
   - A) Python and Scala
   - B) Java and Ruby
   - C) C# only
   - D) Go and Rust

12. In ELT, transformation happens:
   - A) before extraction
   - B) before loading
   - C) after loading into the target
   - D) during extraction

13. Best serverless ETL fit:
   - A) sustained 6-hour daily heavy transform
   - B) event-triggered lightweight file validation
   - C) petabyte ML training
   - D) always-on stream processing at fixed high load

14. Purview provides:
   - A) ETL code generation
   - B) data governance and classification
   - C) BI dashboards
   - D) blob storage

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | Blobs are unstructured objects |
| 2 | B | Page blobs: 512-byte pages, 8 TiB, random I/O |
| 3 | B | Append blocks max 4 MiB each |
| 4 | C | Event triggers react to blob events |
| 5 | B | Linked services hold connections |
| 6 | B | Serverless SQL pool = on-demand |
| 7 | C | 11 nines durability |
| 8 | C | Deep Archive is cheapest for rare access |
| 9 | C | Redshift uses MPP across compute nodes |
| 10 | B | Crawlers discover schema, fill catalog |
| 11 | A | Python/Scala per course limitation |
| 12 | C | ELT = load raw, transform inside target |
| 13 | B | Bursty small jobs fit serverless best |
| 14 | B | Purview governs/classifies data assets |

---

### 17.2 Short-answer questions

**Q1. Differentiate ETL and ELT.**

**Answer:** ETL transforms data in a separate engine before loading, landing clean schema-ready data. ELT loads raw data into the target first, then transforms with SQL inside the elastic warehouse. ETL controls PII before landing; ELT keeps raw data re-transformable.

---

**Q2. List ADF's four trigger types.**

**Answer:** Schedule (fixed time), tumbling window (fixed recurring intervals with dependencies), event-based (reacts to storage events), manual/debug (development runs).

---

**Q3. What is the AWS Glue Data Catalog?**

**Answer:** A central, searchable metadata repository storing table definitions, schemas, and versions; populated automatically by crawlers and shared with Athena, Redshift Spectrum, EMR, and Glue jobs.

---

**Q4. Name the three blob types with one use case each.**

**Answer:** Block blobs: media/documents/backup files. Page blobs: random read/write disks up to 8 TiB. Append blobs: log/audit streams where data is only appended.

---

**Q5. Why is Redshift called MPP?**

**Answer:** Massively Parallel Processing: queries are distributed across multiple compute nodes that work in parallel, enabling fast analysis of petabyte-scale data.

---

**Q6. Give two serverless limitations for ETL.**

**Answer:** Execution time/memory limits cap heavy transforms (e.g., Lambda's 15-minute cap), and statelessness requires external orchestration; sustained high-volume workloads may cost more than dedicated clusters.

---

**Q7. What is Synapse Studio?**

**Answer:** The unified Synapse workspace combining data integration, SQL/Spark analytics, and visualization tasks in one place.

---

**Q8. Why use columnar formats like Parquet in pipelines?**

**Answer:** They store data column-wise with compression, reducing storage cost and the amount scanned by analytics engines, which speeds queries and lowers pay-per-scan costs.

---

### 17.3 Long-answer/scenario questions

**Q1. Implement a data ingestion pipeline applying ETL or ELT based on workload needs.**

**Model answer:** (Use Section 10.4 skeleton.) Example: marketing data lands raw in S3/Blob; because analysts need evolving aggregations and PII is minor, choose ELT: Glue/ADF Copy loads raw to Redshift/Synapse staging, SQL transforms into curated marts. If PII must never land raw, choose ETL: Spark/Data Flow masks fields before load. Add orchestration (triggers/workflows), validation gates, retries/DLQ, and monitoring.

---

**Q2. Demonstrate how to provision and query an analytical warehouse using Amazon Redshift or Azure Synapse while balancing cost and performance.**

**Model answer:** (Use Section 14.2 skeleton.) Redshift Serverless for variable BI loads; COPY Parquet from S3; sort/distribute keys; materialized views for dashboards; pause infra by using serverless; or RA3/provisioned for steady baselines. Synapse dedicated pool for deterministic quarter-end, serverless pool for ad-hoc; result-set caching; pause/resume. Justify: elastic compute + partitioned columnar data gives performance while pay-per-use controls cost.

---

**Q3. Construct an automated ETL orchestration workflow using ADF or AWS Glue for a business pipeline.**

**Model answer:** (Use Section 14.3 skeletons, either version.) Include linked services/datasets/activities/triggers/monitoring (ADF) or crawler/job/workflow/bookmarks/CloudWatch (Glue), plus a failure path with alerts and retries.

---

**Q4. Justify the benefits and limitations of serverless data processing (AWS Lambda / Azure Functions) for ETL tasks.**

**Model answer:** (Use Section 11.) Benefits: zero infrastructure, automatic scaling, event-driven triggers, pay-per-use, fast iteration. Limitations: time/memory caps, cold starts, statelessness, possible higher cost at sustained volume, vendor coupling. Conclusion: serverless suits event-driven lightweight steps; managed Spark (Glue/Databricks) suits heavy transforms; hybrid is common.

---

**Q5. Justify the choice of S3 or Blob Storage for a large-scale raw-data archive.**

**Model answer:** (Use Section 14.1.) Durability (11 nines / geo-redundant options), elastic unlimited capacity, lifecycle-managed archive tiers (Glacier Deep Archive / Archive tier) for lowest cost, encryption + IAM/RBAC + audit, SDK/REST access anywhere. Decision follows the estate: AWS-centric -> S3; Azure/hybrid -> Blob.

---

**Q6. Assess security considerations when implementing ETL across AWS and Azure.**

**Model answer:** (Use Section 12.1.) Cover identity/least privilege (IAM/Entra ID), TLS in transit, encryption at rest (KMS/Key Vault), network isolation (VPC/VNet, private endpoints), secret management, audit logging (CloudTrail/Monitor), sensitive-data discovery/masking (Macie/dynamic masking/Purview), and compliance alignment. Map each control to the pipeline's services.

---

**Q7. Evaluate strategies for optimizing the cost of a cloud data pipeline.**

**Model answer:** (Use Section 12.2.) Storage tiering/lifecycle, Parquet+compression, serverless/auto-scaling, spot/low-priority for batch, incremental loads, partition/filter to cut scans, dedupe/aggregate, reserved capacity for baselines, monitoring + budgets. Prioritize: measure first (what costs most), then apply the matching lever.

---

**Q8. Critically assess the reliability of a cloud ETL pipeline and recommend fault-tolerance measures.**

**Model answer:** (Use Section 12.3.) Failure points: transient API errors, bad records, node/zone loss, schema drift. Measures: automatic retries with backoff, dead-letter queues, idempotent incremental design, checkpointing, replicated storage, validation gates, monitoring/alerts, replay from immutable raw zone, chaos drills. Conclusion: reliability comes from assuming failure and designing re-runs, not from preventing every fault.

---

**Q9. A marketing team ingests daily social-media data for analytics. Design the ETL flow using S3, Glue, and Redshift, examining each service's role.**

**Model answer:** (Use Section 14.7.) S3 = raw landing + lifecycle cost control; Glue = catalog + serverless Spark transformation (clean/dedupe/standardize); Redshift = warehouse for campaign dashboards via COPY; orchestration + security wrap the flow.

---

## 18. Glossary

| Term | Meaning |
|---|---|
| COPY command | Bulk load from S3 into Redshift (or staged files into Synapse) |
| DataBrew | Glue's no-code data preparation/profiling tool |
| Dynamic data masking | Hides sensitive values from unauthorized query users |
| Event Hubs | Azure streaming ingestion service (Kafka-like) |
| Federated query | Querying external/live sources from the warehouse without loading |
| HDInsight | Azure managed Hadoop/Spark/Kafka clusters |
| Integration runtime | ADF compute infrastructure executing activities (incl. on-prem) |
| Kinesis / MSK | AWS streaming ingestion (native / managed Kafka) |
| Lake Formation | AWS service to build/govern S3 data lakes |
| Lifecycle policy | Rule that transitions objects to cheaper tiers with age |
| QuickSight | AWS BI/dashboard service |
| Rehydration | Restoring archived blob data to an online tier for access |
| Resource group | Azure logical container grouping related resources |
| SAS | Shared Access Signature: delegated time-bound access to storage |
| Sort/distribute key | Redshift table design keys controlling data layout for fast queries |

---

## 19. Unit 4 checklist

You are ready for Unit 4 when you can do all of these:

- [ ] Map Azure and AWS data services to pipeline stages.
- [ ] Explain Blob Storage: containers, 3 blob types with limits, use cases, tiers.
- [ ] Build an ADF pipeline: linked services, datasets, activities, triggers, monitoring.
- [ ] Explain Synapse: MPP, dedicated vs serverless pools, Spark, Studio, integrations.
- [ ] Describe Azure Databricks and its integrations.
- [ ] List AWS database and analytics service families.
- [ ] Explain S3 benefits with the 11-nines/99.99% numbers and storage classes.
- [ ] Explain Redshift features and compare it with traditional warehouses.
- [ ] Explain Glue: catalog, crawlers, serverless Spark, strengths/limits.
- [ ] Choose ETL vs ELT per workload and justify.
- [ ] Give serverless benefits and limitations for ETL.
- [ ] List security, cost, and reliability measures for cloud pipelines.
- [ ] Compare ADF vs Glue and answer all assignment scenarios.

---

**Next chapter when you are ready:** Unit 5 - Advanced Tools, Security, and Optimization.
