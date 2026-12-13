# Unit 3: Big Data Technologies and Distributed Computing

**Course:** 23CSE3017 - Data Engineering  
**Unit:** III - Big Data Technologies and Distributed Computing  
**Course outcome focus:** CO3  
**Prepared from:** `UNIT 3 - DE.pptx`, Unit 3 pages of `DATA ENGINEERING NOTES.pdf`, `Assignment 1.pdf`/Assignment 2 (Unit 3 portion), and both Repeat TA question sets.

---

## 0. How to use these notes

1. Read Sections 1-8 for concepts.
2. Memorize the Hadoop/Spark architecture tables in Sections 5-7; the exam asks you to *trace* and *demonstrate*.
3. Learn the comparison tables: MapReduce vs Spark, RDD vs DataFrame, batch vs real-time, Hive vs Pig, AWS vs Azure.
4. Practice the scenario drills in Section 9. Repeat TAs give 4 marks per scenario.
5. Use Section 10 for revision and Section 11 for practice.

**Exam pattern signal:** Unit 3 (CO3) questions use verbs such as *demonstrate*, *classify*, *apply*, and *examine*. Expect: HDFS+MapReduce tracing, YARN container allocation, RDD vs DataFrame code, MapReduce vs Spark workload decisions, batch vs real-time, Hive vs Pig.

---

## 1. Big Data Technologies

### 1.1 Definition

**Big data technologies** are a suite of software tools used to manage, process, and analyze massive, complex datasets that traditional systems cannot handle. They matter because big data is characterized by **Volume, Velocity, and Variety** (the 3 Vs from Unit 1).

### 1.2 Major categories

| Category | Technologies | Role |
|---|---|---|
| Data storage | HDFS, NoSQL databases (Cassandra, MongoDB) | Store petabytes across many machines with flexible models |
| Processing and analytics | Spark, Kafka, Flink, cloud warehouses (BigQuery, Redshift, Snowflake) | Batch and real-time computation at scale |
| Data mining and ML | ML algorithms, data mining tools | Find patterns, predict, detect anomalies |
| Visualization | Tableau, Power BI | Interactive dashboards for decisions |

### 1.3 Key considerations when choosing technology

| Consideration | Question it answers |
|---|---|
| Volume, Velocity, Variety | How big, how fast, how varied is the data? |
| Real-time vs batch | Do results need to be immediate or can they wait for scheduled jobs? |
| Cloud vs on-premise | Rent managed infrastructure or own the hardware? |

### 1.4 Popular big data technologies (course list)

| Technology | What it is | Why it matters |
|---|---|---|
| Apache Cassandra | NoSQL database, highly scalable, multi-datacenter replication | Failed nodes replaced without downtime; high availability |
| Apache Hadoop | Framework with HDFS storage + MapReduce processing | Scalable handling of huge files; e.g., NextBio processes multi-terabyte human-genome data with MapReduce and HBase |
| Apache Hive | SQL-like querying (HiveQL) on Hadoop | Data summarization and ad-hoc analysis for OLAP; not a real-time database |
| Apache Flume | Distributed log collection | Aggregates and moves large log volumes into a central store |
| Apache Spark | In-memory distributed processing engine | Speeds up Hadoop-style workloads; has its own cluster management; interactive queries + stream processing |
| Apache Kafka | Distributed publish-subscribe messaging system | Robust high-volume message queue; replicated to prevent loss; integrates with Storm/Spark; built on ZooKeeper |
| MongoDB | Document NoSQL database | JSON storage, indexing on any attribute, auto-sharding, fast in-place updates |
| Elasticsearch | Distributed full-text search and analytics engine | Petabyte-scale structured/unstructured search via denormalization; used by Wikipedia, GitHub |

---

## 2. Big data processing pipeline

### 2.1 The five stages

| Stage | What happens | Tools |
|---|---|---|
| 1. Data ingestion | Collect from IoT devices, logs, sensors, web APIs, databases | Kafka, Flume, Sqoop |
| 2. Data storage | Persist in distributed systems | HDFS, Amazon S3, Azure Blob Storage |
| 3. Data processing | Batch: Hadoop MapReduce; Real-time: Spark, Storm, Flink | Spark, Hadoop, Flink |
| 4. Data analysis | ML and analytics frameworks | Spark MLlib, Hive, Pig |
| 5. Data visualization | Dashboards and storytelling | Tableau, Power BI, Kibana |

### 2.2 Four application areas (with course examples)

**1. Fraud detection in banking**

- Analyzes transaction patterns; flags unusual spending or location anomalies instantly.
- Cross-references ATMs, banking apps, and card networks to catch inconsistencies.
- ML models reduce false positives; real-time alerts notify customers.
- Course example: a user who spends only in Mumbai suddenly makes a high-value transaction in Singapore; the location+value analysis triggers a fraud alert.

**2. Predictive maintenance in manufacturing**

- IoT sensors (vibration, temperature, pressure) detect performance anomalies.
- Historical breakdown patterns forecast future maintenance needs.
- Maintenance is scheduled when needed, not on fixed intervals; equipment lifespan increases.
- Course example: vibration data from motors predicts bearing wear before failure.

**3. Personalized recommendations in e-commerce**

- Clickstream analysis tracks clicks, views, and time on page.
- Recommendations use purchase history, browsing trends, and peer behavior.
- A/B testing evaluates interfaces; dynamic pricing adjusts to demand.
- Course example: Amazon recommends based on past purchases, cart activity, and similar-user views.

**4. Health monitoring in smart healthcare**

- Wearables collect continuous vitals (heart rate, blood pressure, oxygen).
- EHRs combine patient data across systems; predictive diagnostics estimate disease risk.
- Resource optimization predicts ICU demand and reduces wait times.
- Course example: smartwatches detect irregular heartbeats and notify doctors/emergency contacts automatically.

---

## 3. The need for distributed computing frameworks

### 3.1 Limitations of centralized systems

| Limitation | Consequence |
|---|---|
| Memory bottleneck | One machine cannot hold terabytes-to-petabytes |
| Processing speed | Sequential processing is too slow for time-sensitive analysis |
| Scalability issues | Vertical scaling (bigger hardware) is expensive and has limits |
| Single point of failure | One crash can lose all data and processing |

### 3.2 What distributed frameworks do

They **split large tasks into smaller chunks** and run them in parallel across **multiple nodes** in a cluster. Popular examples: Hadoop (MapReduce), Spark, Flink, Google Dataflow.

### 3.3 Why they are needed

| Benefit | Explanation |
|---|---|
| Volume handling | Petabytes processed by distributing load across machines |
| Faster computation | Parallelism cuts time drastically; Spark reaches up to 100x MapReduce speed for some in-memory operations |
| Fault tolerance | Data replicated across nodes; a failed node's work is taken over without data loss |
| Cost-effective scaling | Horizontal scaling with inexpensive commodity hardware |
| Diverse workloads | One environment handles batch, stream, interactive, and ML jobs |

### 3.4 Real-world distributed use cases

| Domain | Use case |
|---|---|
| Finance | Real-time fraud detection with Spark Streaming |
| Healthcare | Distributed EHR analysis for disease prediction |
| E-commerce | Product recommendations using Flink |
| Smart cities | Sensor data fusion with Hadoop and Spark |

---

## 4. Apache Hadoop ecosystem overview

### 4.1 The four major elements

```text
HDFS (storage) | MapReduce (processing) | YARN (resources) | Hadoop Common (utilities)
```

The Hadoop ecosystem is a platform/suite of Apache projects and commercial tools that solve big data problems: absorption, analysis, storage, and maintenance of data.

### 4.2 Component map

| Component | Full name / type | Role |
|---|---|---|
| HDFS | Hadoop Distributed File System | Stores large datasets across nodes; metadata in log files |
| YARN | Yet Another Resource Negotiator | Schedules jobs and allocates cluster resources |
| MapReduce | Programming model | Distributed parallel data processing |
| Spark | In-memory engine | Fast batch/stream/iterative processing |
| Pig | Pig Latin platform | High-level data-flow scripting; compiles to MapReduce |
| Hive | HiveQL warehouse | SQL-like querying on HDFS data |
| HBase | NoSQL database | BigTable-style random read/write on big data |
| Mahout / Spark MLlib | ML libraries | Collaborative filtering, clustering, classification |
| Solr / Lucene | Search and indexing | Full-text search; Lucene provides Java libraries and spell check; Solr drives Lucene |
| ZooKeeper | Coordination service | Synchronization, inter-component communication, grouping, maintenance |
| Oozie | Scheduler | Chains jobs into workflows; coordinator jobs trigger on data/external stimulus |

---

## 5. HDFS, YARN, and MapReduce in detail

### 5.1 HDFS

HDFS stores large structured/unstructured datasets across many nodes and keeps metadata as log files.

| Component | Role |
|---|---|
| NameNode | Master node; holds metadata (data about data); needs fewer resources than DataNodes |
| DataNode | Commodity hardware nodes; store the actual data blocks |

HDFS coordinates all clusters/hardware interactions, so it works at the heart of Hadoop. Default block size is 128 MB (Hadoop 2+) with a default replication factor of 3.

**Exam tracing answer (repeat TA: "trace data blocks through HDFS"):**

1. A client asks the NameNode to write a large file.
2. The NameNode divides the file into blocks (default 128 MB) and returns DataNode locations.
3. The client writes each block to a pipeline of DataNodes; each DataNode replicates the block (default 3 copies) to other DataNodes, often across racks.
4. The NameNode stores only the metadata: which blocks make up the file and where replicas live.
5. On read, the client asks the NameNode for block locations and fetches blocks from the nearest DataNodes in parallel.
6. If a DataNode dies, the NameNode detects missing replicas via heartbeats and re-replicates the blocks elsewhere, so no data is lost.

### 5.2 YARN

YARN manages resources across the cluster: scheduling and resource allocation.

| Component | Role |
|---|---|
| ResourceManager | Global authority; allocates resources to applications |
| NodeManager | Per-node agent; manages CPU, memory, bandwidth per machine; reports to ResourceManager |
| ApplicationManager | Interface between ResourceManager and NodeManagers; negotiates per-application requirements |

**Exam tracing answer (repeat TA: "how YARN allocates memory and CPU containers"):**

1. A client submits a Spark/MapReduce job to the ResourceManager.
2. The ResourceManager asks a NodeManager to launch the first container, which runs the **ApplicationMaster** for that job.
3. The ApplicationMaster negotiates with the ResourceManager for the remaining containers the job needs (e.g., 8 containers x 4 GB memory + 2 vCPUs each).
4. The ResourceManager grants containers according to availability and scheduling policy (capacity/fairness, queues).
5. NodeManagers launch the granted containers on their nodes and monitor each container's CPU/memory usage.
6. Executors/tasks run inside the containers; when the job finishes, the ApplicationMaster tells the ResourceManager, and containers are released back to the cluster.

### 5.3 MapReduce

MapReduce applies distributed parallel algorithms through two functions:

| Function | Job |
|---|---|
| `Map()` | Sorting and filtering; organizes data and emits key-value pairs |
| `Reduce()` | Summarization; aggregates mapped data into a smaller set of tuples |

**Exam tracing answer (repeat TA: "execution steps through MapReduce")** using word count:

1. **Input split:** HDFS file is divided into splits (usually one per block).
2. **Map:** each split runs map tasks that emit key-value pairs, e.g., `(word, 1)`.
3. **Shuffle and sort:** pairs travel across the network; same keys are grouped and sorted.
4. **Reduce:** each reducer sums values for its key, e.g., `(word, total)`.
5. **Output:** results are written back to HDFS.

Combiners (mini-reducers on the map side) reduce network transfer; YARN supplies the containers for every map/reduce task.

---

## 6. Apache Spark

### 6.1 Definition

**Apache Spark** is a unified, open-source, distributed processing engine for large-scale data processing and analytics. It supports batch processing, real-time streaming, SQL queries, machine learning, and graph processing, and improves on Hadoop MapReduce through in-memory computation and faster iterative algorithms.

### 6.2 Key features

| Feature | Description |
|---|---|
| Speed | In-memory computation; up to 100x MapReduce for some in-memory workloads |
| Ease of use | APIs in Python, Java, Scala, R |
| Advanced analytics | Built-in MLlib (ML), Streaming, GraphX (graphs) |
| Unified engine | Batch + streaming + SQL + ML in one framework |
| Fault tolerance | RDDs track data lineage to rebuild lost partitions |
| Scalability | Scales to thousands of nodes with minimal code changes |

### 6.3 Spark architecture

| Piece | Role |
|---|---|
| Driver program | Runs the main function; coordinates all workers |
| Cluster manager | Allocates resources (YARN, Mesos, Kubernetes, Spark standalone) |
| Executors (workers) | Run tasks on data partitions and return results to the driver |

Tasks operate on **partitioned datasets** spread across the cluster for parallel execution.

### 6.4 Spark core components

| Module | Purpose |
|---|---|
| Spark Core | Base engine: memory management, task scheduling, task distribution |
| Spark SQL | Structured queries via SQL/DataFrames |
| Spark Streaming | Real-time stream processing |
| MLlib | Machine learning algorithms |
| GraphX | Graph computation |

### 6.5 Spark use cases (course examples)

| Use case | How Spark is used |
|---|---|
| Real-time fraud detection | Ingests transactions from Kafka via Spark Streaming; scores anomalies with MLlib models; alerts in milliseconds (foreign-country transaction minutes after a domestic one) |
| Log and event stream analysis | Collects logs with Kafka/Flume; structures them with Spark SQL; detects errors and failed logins; e.g., Netflix/Facebook analyze server logs for uptime |
| ML model training | Distributed DataFrame loading; scalable algorithms (logistic regression, trees, clustering); cross-validation; e.g., recommendation model on millions of users |
| ETL pipelines | Extract from CSV/JSON/HDFS/S3; transform (clean, normalize, aggregate); load to Delta Lake/Snowflake; e.g., retail chain daily sales summaries |
| Social network analysis | GraphX models users as nodes/edges; PageRank, community detection; e.g., LinkedIn's "People You May Know" |

---

## 7. Spark data structures: RDDs, DataFrames, Datasets

### 7.1 The three abstractions

| Aspect | RDD | DataFrame | Dataset |
|---|---|---|---|
| Level | Low-level, fundamental | High-level, built on RDDs | High-level, RDD+DataFrame hybrid |
| Structure | Raw distributed objects | Named columns with schema | Typed rows (compile-time types) |
| Type safety | Runtime | Runtime (schema-checked) | Compile-time (Scala/Java) |
| Optimization | Manual | Catalyst optimizer + Tungsten | Catalyst optimizer + Tungsten |
| Languages | All Spark APIs | All Spark APIs | Scala/Java |
| Best for | Unstructured data, fine-grained control | Structured/tabular data, SQL-style work | Type-safe functional pipelines (Scala/Java) |

### 7.2 RDD properties

- **Fault-tolerant:** lineage information rebuilds lost partitions.
- **Immutable:** data never changes after creation; transformations produce new RDDs.
- **Partitioned:** logical partitions enable parallel processing across the cluster.
- **Flexible creation:** from HDFS, local files, or existing RDDs.
- Mental model: a huge dataset split into chunks that process concurrently.

### 7.3 Transformations vs. Actions

| Aspect | Transformations | Actions |
|---|---|---|
| What they do | Create a new RDD/DataFrame from an existing one | Trigger execution; return results to driver or write to storage |
| Evaluation | **Lazy:** nothing runs until an action fires | **Eager:** executes the whole lineage immediately |
| Examples | `map()`, `filter()`, `flatMap()`, `groupByKey()`, `reduceByKey()` | `count()`, `collect()`, `take(n)`, `saveAsTextFile()`, `foreach()` |

**Why lazy evaluation helps:** Spark sees the full chain of transformations, builds an optimized execution plan (DAG), combines steps, and only moves/reads data when an action demands a result.

**Pipeline example (repeat TA/assignment: filter, group, aggregate raw events):**

```python
# Transformations (lazy - build the plan, run nothing yet)
events = spark.read.json("raw_events.json")            # load
filtered = events.filter(events.action == "click")      # transformation
grouped = filtered.groupBy("user_id").count()           # transformation
ranked = grouped.sort(grouped["count"].desc())          # transformation

# Action (eager - triggers all of the above)
ranked.show(10)                                          # action
```

Execution flow: the driver builds a DAG of `filter -> groupBy -> sort`; when `.show()` fires, the cluster manager schedules tasks on executors; each executor processes its partitions and streams results back.

### 7.4 RDD vs DataFrame in code (repeat TA: low-level vs structured)

```python
# RDD style: manual, function-per-record, no schema
rdd = sc.textFile("telecom_cdr.csv")
pairs = rdd.map(lambda line: line.split(","))
totals = pairs.map(lambda f: (f[1], float(f[3]))) \
              .reduceByKey(lambda a, b: a + b)          # transformation
result = totals.collect()                                # action

# DataFrame style: schema-aware, SQL-like, optimized
df = spark.read.csv("telecom_cdr.csv", header=True, inferSchema=True)
summary = df.groupBy("cell_tower").agg({"call_duration": "sum"}) \
            .sort("sum(call_duration)", ascending=False)  # transformations
summary.show(10)                                          # action
```

**Decision rule (telecom CDR scenario):**

| Workload | Choose | Why |
|---|---|---|
| Nightly batch aggregation of structured CDR columns | DataFrame | Schema known; Catalyst optimizes; less code; SQL-like |
| Parse malformed/proprietary log lines with custom per-record logic | RDD | Full control over parsing; no schema needed |
| ML feature engineering over millions of typed rows | DataFrame | Optimized joins/aggregations; MLlib integration |
| Compile-time type safety required in Scala/Java | Dataset | Strong typing with optimizer benefits |

---

## 8. Framework and platform comparisons

### 8.1 MapReduce vs Spark (repeat TA/assignment: classify workloads)

| Aspect | Hadoop MapReduce | Apache Spark |
|---|---|---|
| Execution model | Disk-based batch: reads/writes HDFS between stages | In-memory: intermediate results stay in RAM |
| Speed | Slower for iterative/multi-stage jobs | Up to 100x faster for in-memory workloads |
| Real-time | No (batch only) | Yes (Spark Streaming) |
| Iterative algorithms (ML) | Poor: reloads data each iteration | Excellent: data cached in memory |
| Ease of use | Java-heavy, verbose | Python/Scala/R/Java; higher-level APIs |
| Fault tolerance | Task-level rerun from HDFS | RDD lineage rebuilds lost partitions |
| Workload fit | Massive one-pass batch jobs, tight hardware budgets | Low-latency, iterative, streaming, ML workloads |

**Decision examples:**

| Scenario | Winner | Reason |
|---|---|---|
| Nightly one-pass aggregation of archive logs, no urgency | MapReduce (or batch Spark) | Simple batch, disk-based is fine |
| Video platform: billions of viewing events per day, low-latency analytics | Spark | In-memory + streaming cut latency |
| Stock-market sub-second insights | Spark | Streaming + in-memory iteration |
| Training ML models repeatedly on the same dataset | Spark | Iterations stay in memory; MapReduce re-reads from disk each pass |

### 8.2 Batch vs real-time processing (repeat TA)

| Aspect | Batch processing | Real-time (stream) processing |
|---|---|---|
| Data arrival | Collected first, processed in scheduled jobs | Processed continuously as events arrive |
| Latency | Minutes to hours | Milliseconds to seconds |
| Typical engines | Hadoop MapReduce, Spark batch | Spark Streaming, Storm, Flink |
| Typical ingestion | Sqoop, bulk file drops | Kafka, Flume |
| Example workloads | Nightly billing, CDR aggregation, payroll | Fraud alerts, live dashboards, sensor alarms |
| Data size per job | Very large volumes | Small continuous events |
| Output | Full recalculated reports | Incremental, rolling updates |

### 8.3 Hive vs Pig (repeat TA)

| Aspect | Apache Pig | Apache Hive |
|---|---|---|
| Origin | Yahoo | Facebook |
| Language | Pig Latin (procedural data-flow) | HiveQL (declarative, SQL-like) |
| Style | Describe the data-flow steps | Describe the query; engine builds the plan |
| Best users | Programmers comfortable with scripting | SQL analysts |
| Execution | Pig Runtime compiles to MapReduce | Hive compiles HiveQL to MapReduce/Tez/Spark jobs |
| Data access | Structured + unstructured | Mostly structured/tabular (schemas via Metastore) |
| Strength | Easy multi-step pipelines, transformations | Ad-hoc querying, summarization, BI tool compatibility |
| Real-time | No | No (batch-oriented; LLAP improves interactivity, not true real-time) |

Course analogy for Pig: giving a chef a recipe instead of dictating every hand movement; you state the data operations and Pig handles the underlying processing.

### 8.4 Introduction to cloud platforms

**Definition:** cloud platforms provide on-demand access to computing resources (storage, servers, databases) over the internet, replacing on-premises infrastructure. Key ideas: on-demand access, pay-as-you-go pricing, provider-managed infrastructure, elastic scalability.

**Service models:**

| Model | You get | Examples |
|---|---|---|
| IaaS | VMs, storage, networking | EC2, Azure VMs |
| PaaS | Managed platform for building/running apps | Azure Data Factory, AWS Glue |
| SaaS | Finished software over the internet | Email, CRM, Office 365 |

**Deployment models:**

| Model | Description |
|---|---|
| Public cloud | Provider-owned resources shared among customers |
| Private cloud | Dedicated to one organization (on-prem or hosted) |
| Hybrid cloud | Public + private combined; keep sensitive workloads private, burst to public |

### 8.5 Benefits of cloud platforms for data engineering

| Benefit | What it means for pipelines |
|---|---|
| Scalability and flexibility | Auto-scaling handles peak data volumes without manual provisioning |
| Cost efficiency | Pay-as-you-go avoids upfront hardware spend and over-provisioning |
| Agility and speed | Pre-configured services + serverless cut development/deployment time |
| Enhanced collaboration | Centralized data access, shared workspaces, version control for teams |
| Security and compliance | Provider-invested firewalls, encryption, access controls, governance tools |
| Streamlined data integration | Managed connectors centralize data into warehouses/lakes |
| Advanced analytics/ML access | Managed ML services plug into pipelines for insights |

### 8.6 Azure vs AWS (slides + notes comparison)

| Feature | AWS | Azure |
|---|---|---|
| Market share | Largest | Close second |
| Hybrid cloud focus | Known for scalability and third-party integrations | Stronger hybrid focus; bridges existing on-prem Microsoft estates |
| Integration | Vast third-party ecosystem | Tight with Windows Server, Office 365, Active Directory |
| Resource management | Accounts as the primary logical boundary | Subscriptions + resource groups |
| Core services (this course) | EC2, S3, EMR, Glue, Athena, Redshift | VMs, Azure Data Factory, Databricks, Synapse |
| Compute naming | EC2 (Elastic Compute Cloud) | Virtual Machines |
| Pricing | Pay-as-you-go, reserved, spot | Similar models + autoscaling |
| Global infrastructure | More availability zones | Extensive but fewer zones |

**Choosing between them (assignment: insurance firm scenario):** decide by existing technology investments (Microsoft shop -> Azure), workload requirements (big data analytics vs. hybrid enterprise), and desired integration. Both deliver scalable distributed data engineering: AWS pairs S3 + Glue + Redshift/EMR; Azure pairs Blob/Data Lake + ADF + Synapse/Databricks.

---

## 9. Scenario answer frameworks

### 9.1 MapReduce vs Spark decision (4 marks)

```text
1. State workload properties: data size, latency need, iterations, streaming?
2. Compare execution models: disk-based batch vs in-memory.
3. Name one concrete mechanism: RDD caching / HDFS round-trips.
4. Decide and justify: low-latency/iterative -> Spark; simple one-pass batch on tight budget -> MapReduce.
```

### 9.2 HDFS + MapReduce tracing (4 marks)

```text
Write path: client -> NameNode (metadata) -> blocks -> DataNode pipeline -> replication (3x).
Read path: NameNode -> nearest DataNodes -> parallel block fetch.
MapReduce: input split -> Map(key-value) -> shuffle & sort -> Reduce(aggregate) -> HDFS output.
Mention YARN supplies containers for map/reduce tasks.
```

### 9.3 YARN allocation (4 marks)

```text
Job submitted -> ResourceManager -> container for ApplicationMaster (on a NodeManager)
-> ApplicationMaster negotiates more containers -> NodeManagers launch them
-> tasks run inside containers (CPU/memory bounded) -> resources released at completion.
```

### 9.4 RDD vs DataFrame decision (4 marks)

```text
1. Is the data structured/tabular? -> DataFrame (schema + Catalyst).
2. Is custom per-record parsing needed? -> RDD.
3. Are compile-time types needed (Scala/Java)? -> Dataset.
4. Show one code snippet for the chosen abstraction.
```

### 9.5 Transformations + actions pipeline (4 marks)

```text
1. Define: transformations lazy (map/filter/groupBy), actions eager (show/collect/save).
2. Build the chain: read -> filter -> groupBy -> sort.
3. One action triggers the whole DAG.
4. Explain the benefit: Spark optimizes the full plan before touching data.
```

---

## 10. Common exam mistakes

1. Saying Spark is "a modified Hadoop." It is an independent engine with its own cluster management; it can use HDFS for storage.
2. Writing "YARN stores data." YARN allocates resources; HDFS stores data.
3. Confusing NameNode and DataNode: NameNode = metadata, DataNode = actual blocks.
4. Forgetting shuffle-and-sort between Map and Reduce.
5. Treating transformations as immediate. They are lazy until an action fires.
6. Using `collect()` on huge RDDs in answers without noting the driver-memory risk.
7. Saying Hive is a real-time query engine. It is batch-oriented OLAP.
8. Mixing up IaaS/PaaS/SaaS examples.
9. Claiming one cloud is always cheaper. Pricing depends on usage patterns, reserved/spot choices, and workload.
10. Ignoring replication factor and block size in HDFS tracing answers (state 128 MB, 3x by default).

---

## 11. Rapid revision

### 11.1 One-line definitions

| Term | Definition |
|---|---|
| HDFS | Hadoop Distributed File System storing large files as replicated blocks across nodes |
| NameNode | HDFS master holding metadata (block locations, file structure) |
| DataNode | HDFS worker storing actual data blocks |
| YARN | Cluster resource manager: scheduling + allocation via containers |
| ResourceManager | YARN global scheduler granting resources to applications |
| NodeManager | YARN per-node agent managing containers (CPU, memory, bandwidth) |
| ApplicationMaster | Per-application YARN agent negotiating containers and monitoring the job |
| Container | YARN unit of allocated CPU/memory on a node |
| MapReduce | Distributed model: Map (filter/sort into key-value pairs) + Reduce (aggregate) |
| Shuffle and sort | Stage that groups map outputs by key before reduce |
| RDD | Resilient Distributed Dataset: immutable, partitioned, fault-tolerant collection |
| DataFrame | RDD-based tabular abstraction with schema and optimizer support |
| Dataset | Strongly typed RDD/DataFrame hybrid for Scala/Java |
| Transformation | Lazy operation producing a new RDD/DataFrame (map, filter, groupBy) |
| Action | Eager operation triggering execution (count, collect, show, save) |
| Lineage | RDD dependency graph used to rebuild lost partitions |
| DAG | Directed acyclic graph of stages Spark builds from transformations |
| Kafka | Distributed publish-subscribe messaging for high-velocity streams |
| ZooKeeper | Coordination service: synchronization and configuration across Hadoop components |
| Oozie | Hadoop scheduler: workflow (sequential) and coordinator (trigger-based) jobs |
| IaaS/PaaS/SaaS | Infrastructure / platform / software service models |
| Auto-scaling | Automatic resource adjustment to demand |

### 11.2 Mnemonics

- Hadoop's four elements: **"Horses Munch Yummy Grass"** = HDFS, MapReduce, YARN, (Hadoop) Common.
- YARN trio: **R-N-A** = ResourceManager, NodeManager, ApplicationMaster.
- MapReduce flow: **I-M-S-R-O** = Input split, Map, Shuffle/sort, Reduce, Output.
- Spark operations: **Transformations are Tomorrow, Actions are Now** (lazy vs eager).
- Cloud models: **I-P-S** from most control to least = IaaS, PaaS, SaaS.

### 11.3 Cheat sheets

```text
HDFS write : client -> NameNode -> blocks (128 MB) -> 3x replication on DataNodes
MapReduce  : split -> map -> shuffle+sort -> reduce -> HDFS
YARN       : ResourceManager -> container -> ApplicationMaster -> NodeManagers -> tasks
Spark      : driver + cluster manager + executors; RDD lineage for recovery
Pipeline   : ingestion (Kafka/Flume/Sqoop) -> storage (HDFS/S3/Blob) -> processing (Spark/MapReduce) -> analysis (MLlib/Hive) -> visualization (Tableau/Power BI)
```

---

## 12. Practice questions

### 12.1 MCQs

1. HDFS metadata is managed by the:
   - A) DataNode
   - B) NameNode
   - C) ResourceManager
   - D) ApplicationMaster

2. The default HDFS block size (Hadoop 2+) is:
   - A) 64 MB
   - B) 128 MB
   - C) 256 MB
   - D) 1 GB

3. YARN stands for:
   - A) Yet Another Resource Negotiator
   - B) Yet Another Reliable Node
   - C) Yielding Allocation of Remote Nodes
   - D) Yet Another Runtime Network

4. Which component negotiates containers for a specific application?
   - A) NodeManager
   - B) ApplicationMaster
   - C) NameNode
   - D) JobTracker

5. Map() primarily performs:
   - A) aggregation
   - B) sorting/filtering into key-value pairs
   - C) file replication
   - D) job scheduling

6. Between map and reduce, the stage that groups values by key is:
   - A) combine
   - B) shuffle and sort
   - C) split
   - D) commit

7. Spark is faster than MapReduce mainly because of:
   - A) bigger blocks
   - B) in-memory computation
   - C) more disk I/O
   - D) Java bytecode

8. Which Spark structure provides compile-time type safety?
   - A) RDD
   - B) DataFrame
   - C) Dataset
   - D) Pair RDD

9. `groupBy()` in Spark is a:
   - A) transformation (lazy)
   - B) transformation (eager)
   - C) action (lazy)
   - D) action (eager)

10. Which tool is a distributed publish-subscribe messaging system?
   - A) Hive
   - B) Kafka
   - C) Solr
   - D) Oozie

11. Which service synchronizes and coordinates Hadoop cluster components?
   - A) Oozie
   - B) ZooKeeper
   - C) Flume
   - D) Mahout

12. Oozie coordinator jobs are triggered by:
   - A) manual clicks only
   - B) data availability or external stimulus
   - C) NameNode restart
   - D) Hive queries

13. Azure's resource organization uses:
   - A) accounts only
   - B) subscriptions and resource groups
   - C) projects and folders
   - D) workspaces only

14. Which model delivers finished software over the internet?
   - A) IaaS
   - B) PaaS
   - C) SaaS
   - D) DaaS

15. Hive's query language is:
   - A) Pig Latin
   - B) HiveQL (HQL)
   - C) Scala
   - D) MQL

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | NameNode holds metadata |
| 2 | B | 128 MB default from Hadoop 2 |
| 3 | A | Yet Another Resource Negotiator |
| 4 | B | ApplicationMaster negotiates per-app containers |
| 5 | B | Map sorts/filters and emits key-value pairs |
| 6 | B | Shuffle and sort groups by key |
| 7 | B | In-memory computation avoids disk round-trips |
| 8 | C | Datasets are strongly typed (Scala/Java) |
| 9 | A | groupBy builds a new dataset lazily |
| 10 | B | Kafka is pub-sub messaging |
| 11 | B | ZooKeeper coordinates/synchronizes |
| 12 | B | Coordinator jobs react to data/stimulus |
| 13 | B | Azure uses subscriptions + resource groups |
| 14 | C | SaaS = software as a service |
| 15 | B | Hive uses HiveQL |

---

### 12.2 Short-answer questions

**Q1. What are big data technologies?**

**Answer:** Software tools that manage, process, and analyze massive complex datasets traditional systems cannot handle, spanning storage (HDFS, NoSQL), processing (Spark, MapReduce, Flink), analytics/ML (MLlib), and visualization (Tableau, Power BI).

---

**Q2. List the five stages of the big data processing pipeline with one tool each.**

**Answer:** Ingestion (Kafka), Storage (HDFS), Processing (Spark), Analysis (Spark MLlib/Hive), Visualization (Power BI).

---

**Q3. Why does Spark suit iterative machine learning better than MapReduce?**

**Answer:** Spark caches working datasets in memory across iterations; MapReduce writes intermediate results to disk and re-reads them each pass, so multi-iteration ML is slow on MapReduce and fast on Spark.

---

**Q4. What does lazy evaluation mean in Spark?**

**Answer:** Transformations only build an execution plan (DAG/lineage); nothing runs until an action requests a result. Spark then optimizes the whole plan before executing.

---

**Q5. Name the three YARN components and their one-line roles.**

**Answer:** ResourceManager: global scheduling/allocation. NodeManager: per-node container management (CPU, memory, bandwidth). ApplicationMaster: per-app negotiator between the two.

---

**Q6. Differentiate Oozie workflow and coordinator jobs.**

**Answer:** Workflow jobs run in a defined sequential order; coordinator jobs trigger when data arrives or an external stimulus occurs.

---

**Q7. Define IaaS, PaaS, SaaS with one example each.**

**Answer:** IaaS: rented VMs/storage/networking (EC2). PaaS: managed development/running platforms (Azure Data Factory). SaaS: ready software over the internet (Office 365).

---

**Q8. Why is data replication essential in distributed frameworks?**

**Answer:** Copies on multiple nodes guarantee that a node failure neither loses data nor halts processing; another replica takes over.

---

### 12.3 Long-answer/scenario questions

**Q1. Demonstrate how a file is stored and processed across Hadoop architecture: trace data blocks through HDFS and execution steps through MapReduce.**

**Model answer:** (Use Sections 5.1 and 5.3 tracing answers.)

- Write: client -> NameNode -> file split into 128 MB blocks -> written to DataNode pipelines -> 3x replication -> NameNode records metadata.
- Read: client asks NameNode for block locations -> parallel fetch from nearest DataNodes.
- Processing: input splits -> Map tasks emit key-value pairs -> shuffle and sort groups by key -> Reduce aggregates -> output written to HDFS.
- YARN allocates containers for every map/reduce task; fault tolerance comes from replication (storage) and task re-execution (compute).

---

**Q2. A video-streaming service must process billions of daily viewing events with low latency. Compare Hadoop MapReduce and Spark and decide.**

**Model answer:**

- MapReduce: disk-based batch; between every stage it writes intermediate results to HDFS and re-reads them; designed for high-throughput one-pass jobs; latency is minutes-plus.
- Spark: in-memory execution keeps intermediate results in RAM; supports streaming (micro-batch) for continuous events; unified engine adds SQL/ML in one platform.
- For billions of events needing low latency, choose Spark: streaming ingestion via Kafka, in-memory transformations, and near-real-time dashboards. MapReduce would only suit a nightly summary of the same data.

---

**Q3. A telecom operator processes nightly call-detail records. Compare RDDs and DataFrames and state when each is appropriate.**

**Model answer:** (Use Section 7.4.)

- DataFrames: CDRs are structured columns (caller, callee, tower, duration); schema-aware operations (`groupBy("tower").agg(...)`) are shorter, optimized by Catalyst/Tungsten, and integrate with SQL/BI; ideal for nightly aggregations.
- RDDs: appropriate when parsing malformed/legacy line formats with custom logic per record, or when fine-grained control over partitions is needed.
- Decision: default to DataFrames for the nightly batch; keep RDDs for messy ingestion parsing.

---

**Q4. Demonstrate how YARN allocates cluster memory and CPU containers when executing a distributed workload.**

**Model answer:** (Use Section 5.2 tracing.) Submission -> ApplicationMaster container launched via a NodeManager -> ApplicationMaster negotiates additional containers (specified in vCPUs + memory) -> ResourceManager grants based on availability/queue policy -> NodeManagers launch and monitor containers -> tasks execute and release resources on completion.

---

**Q5. Analyze how Spark transformations and actions combine to build an efficient data-processing pipeline for raw social-media events.**

**Model answer:** (Use Section 7.3 example.) Read raw events -> `filter` (transformations, lazy) -> `groupBy("user_id").count()` -> `sort(desc)` -> `.show()` (action) triggers the DAG. Efficiency: lazy evaluation lets Spark optimize the whole plan, shuffle only the needed columns, and reuse cached intermediate results; actions control when data leaves the cluster.

---

**Q6. Compare Hive and Pig in terms of usage and capability.**

**Model answer:** (Use Section 8.3 table.) Pig: Yahoo-born, Pig Latin procedural data-flow, suits programmers building multi-step transformations over structured+unstructured data. Hive: SQL-like HiveQL declarative querying over warehouse tables (Metastore schemas), suits analysts and BI reporting; batch/OLAP, not real-time. Both compile to MapReduce/Tez/Spark jobs on Hadoop data.

---

**Q7. Differentiate batch and real-time processing frameworks for distributed computing tasks.**

**Model answer:** (Use Section 8.2 table.) Batch: collect-then-process, high throughput, minutes-hours latency (MapReduce, Spark batch) for billing/summaries. Real-time: process-as-arrives, milliseconds-seconds latency (Spark Streaming, Flink, Storm) fed by Kafka for fraud alerts/live dashboards. Choose by latency requirement and workload pattern.

---

**Q8. An insurance firm plans a distributed data platform on the cloud. Analyze the role of Azure and AWS in supporting scalable, distributed data engineering.**

**Model answer:**

- Both provide elastic compute/storage: AWS EC2 + S3; Azure VMs + Blob/Data Lake.
- Managed processing: AWS EMR (Hadoop/Spark) and Glue (serverless ETL); Azure Databricks (managed Spark) and Data Factory (orchestration).
- Warehousing/analytics: AWS Redshift/Athena; Azure Synapse.
- Choice factors: existing Microsoft estate and hybrid needs favor Azure; broadest third-party ecosystem and more availability zones favor AWS; both use pay-as-you-go/reserved/spot pricing with auto-scaling.

---

## 13. Glossary

| Term | Meaning |
|---|---|
| Block | HDFS unit of file storage (default 128 MB) |
| Combiner | Map-side mini-reducer reducing shuffle data |
| Commodity hardware | Cheap standard machines; cost-effective horizontal scaling |
| Delta Lake | Storage layer adding ACID/versioning to data lakes |
| Heartbeat | Regular DataNode signal used to detect node failure |
| Micro-batch | Small frequent batches used by Spark Streaming |
| Partition | Logical slice of an RDD/DataFrame processed in parallel |
| Queue | YARN resource pool with capacity/fairness policies |
| Rack awareness | Placing replicas across racks to survive rack failures |
| Serverless | Managed execution where the provider handles provisioning |

---

## 14. Unit 3 checklist

You are ready for Unit 3 when you can do all of these:

- [ ] Name the big data technology categories with examples.
- [ ] Explain the five-stage big data processing pipeline.
- [ ] Give all four application areas with one concrete example each.
- [ ] List the limitations of centralized systems and benefits of distributed ones.
- [ ] Trace HDFS write/read with blocks, replication, NameNode/DataNodes.
- [ ] Trace MapReduce execution: split, map, shuffle/sort, reduce, output.
- [ ] Trace YARN container allocation end-to-end.
- [ ] Compare MapReduce vs Spark and decide per workload.
- [ ] Write RDD and DataFrame code for a transformation task and choose between them.
- [ ] Distinguish transformations (lazy) from actions (eager) with examples.
- [ ] Differentiate batch vs real-time frameworks.
- [ ] Compare Hive and Pig.
- [ ] Explain IaaS/PaaS/SaaS and cloud deployment models.
- [ ] Compare AWS and Azure for data engineering workloads.

---

**Next chapter when you are ready:** Unit 4 - Data Services on Azure and AWS.
