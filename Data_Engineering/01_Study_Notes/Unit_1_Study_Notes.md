# Unit 1: Foundations of Data Engineering and Data Lifecycle

**Course:** 23CSE3017 - Data Engineering  
**Unit:** I - Foundations of Data Engineering and Data Lifecycle  
**Course outcome focus:** CO1  
**Prepared from:** `UNIT 1 - DE.pptx`, Unit 1 pages of `DATA ENGINEERING NOTES.pdf`, `Assignment 1.pdf`, and both Repeat TA question sets.

---

## 0. How to use these notes

1. Read Sections 1-8 for full understanding.
2. Learn the comparison tables. Examiners reward clear comparisons.
3. Practice the scenario drills in Section 9. Your exam asks you to **apply** concepts, not only define them.
4. Use Section 10 for last-minute revision.
5. Solve Section 11 without looking at the answers first.

**Exam pattern signal:** In the repeat TA papers, Unit 1 appears as 4-mark questions under CO1. The wording uses verbs such as *apply*, *classify*, *compare*, *analyze*, and *illustrate*. A strong answer usually has: definition, example, comparison, and final decision/reason.

---

## 1. What is data?

### 1.1 Core definition

**Data** is a collection of facts, figures, text, images, audio, video, or other raw material that can be processed and analyzed.

By itself, data may not give a complete meaning. For example:

```text
500, 700, 450, 1200, 900, 2000
```

These are only numbers. If you are told that they are amounts spent by six customers on an online shopping website, the same numbers become useful.

**Information** is processed data with context. It answers questions such as *who*, *what*, *when*, *where*, *how much*, or *why*.

| Concept | Meaning | Example |
|---|---|---|
| Data | Raw facts without full context | `500, 700, 450` |
| Information | Processed data with meaning | "Customer A spent ₹500 on electronics during the Diwali sale." |

### 1.2 Why data engineering matters

A data-driven organization needs reliable data before analytics, machine learning, dashboards, or business decisions can work. A data engineer builds and manages that foundation.

A data engineer:

- collects data from many sources,
- stores it in suitable systems,
- cleans and transforms it,
- makes it available for analysis,
- keeps it secure, scalable, and cost-effective.

### 1.3 Opportunities for data engineers

The course slides connect data engineering to industries such as:

- e-commerce and supply chains,
- financial services,
- healthcare,
- energy management,
- urban traffic management,
- recommendation systems,
- fraud detection,
- real-time analytics,
- data warehousing and business intelligence.

These opportunities exist because organizations collect more data than manual methods or single traditional databases can handle.

---

## 2. Types of data: structured, semi-structured, and unstructured

### 2.1 Main definitions

**Structured data** has a predefined format and fixed organization. It is easy to search, sort, filter, and analyze. It is commonly stored in relational database tables or spreadsheets.

**Semi-structured data** has some organization, often through tags, markers, keys, or metadata, but it does not require a rigid predefined schema.

**Unstructured data** has no predefined format or schema. It often contains rich content but needs extra processing before analysis.

### 2.2 Comparison table

| Aspect | Structured | Semi-structured | Unstructured |
|---|---|---|---|
| Schema | Fixed and predefined | Partially defined, flexible | No fixed schema |
| Organization | Rows and columns | Tags, keys, markers, metadata | No standard organization |
| Storage examples | Relational tables, spreadsheets | JSON, XML, logs, email metadata | Media files, free text, images, video |
| Ease of search/analysis | Easy | Moderate | Difficult without extra processing |
| Machine readability | High | High to moderate | Low unless processed |
| Course approximation | About 20% of data | Falls between the other two | About 80-90% of data |
| Examples | Order table, bank transaction record, inventory list | JSON API response, XML config, application log, email headers | Social media post, photo, video, voice recording, customer review |

**Caution:** The percentages are approximate. Different reports give different values. In an exam, say "approximately" and do not treat them as universal constants.

**Email note:** The course material lists email under semi-structured data. An email is often mixed: headers, sender, receiver, timestamp, and subject are structured/semi-structured metadata, while the body is unstructured free text.

### 2.3 Why the type matters

The data type affects:

- storage choice,
- processing method,
- query style,
- cleaning effort,
- analysis technique.

### 2.4 Use cases from the course

| Data type | Strong use cases | Why it works there |
|---|---|---|
| Structured | Financial transactions, CRM, inventory management | Values are consistent, comparable, and easy to filter or aggregate |
| Semi-structured | Web services, configuration files, web content, social network data, IoT data | JSON/XML can exchange data while allowing variation |
| Unstructured | Market research, scientific research, fraud detection | Reviews, images, sensor streams, and activity data reveal patterns that fixed tables may miss |

### 2.5 Restaurant example from the slides

A restaurant produces all three types:

| Data produced | Type | Reason |
|---|---|---|
| Sales record: order number, item, price, time | Structured | Fixed fields and consistent values |
| Customer review: "The pasta was great, but service was slow." | Unstructured | Free text with sentiment and detail |
| Menu item: dish name and price plus free-text description | Semi-structured | Combines fixed fields with flexible description |

### 2.6 Rapid identification drill

Classify each item before checking the answer.

| Item | Likely type | Reason |
|---|---|---|
| SQL table of orders | Structured | Fixed rows and columns |
| JSON response from a web API | Semi-structured | Key-value structure with flexible fields |
| CCTV video file | Unstructured | No schema; needs media processing |
| CSV sales report | Structured | Tabular rows and columns |
| XML configuration file | Semi-structured | Tags provide partial structure |
| Doctor's free-text clinical note | Unstructured | Natural language, no fixed fields |
| Bank transaction record | Structured | Consistent fields such as account, amount, timestamp |
| Application log file | Semi-structured | Usually has timestamps and tags, but format can vary |
| Instagram photo | Unstructured | Image pixels; metadata alone is semi-structured |

---

## 3. Data lifecycle

The **data lifecycle** is the journey of data from creation/collection to storage, processing, analysis, visualization, and eventually archiving or disposal.

The syllabus focuses on five stages:

```text
Capture -> Store -> Process -> Analyze -> Visualize
```

### 3.1 Lifecycle diagram

```mermaid
flowchart LR
    A[Capture / Collection] --> B[Storage]
    B --> C[Processing]
    C --> D[Analysis]
    D --> E[Visualization]
    E --> F[Decision making]
```

Text version:

```text
+-----------+     +-----------+     +------------+     +-----------+     +---------------+
|  Capture  | --> |   Store   | --> |  Process   | --> |  Analyze  | --> |  Visualize    |
+-----------+     +-----------+     +------------+     +-----------+     +---------------+
```

### 3.2 Stage-by-stage explanation

| Stage | Main question | What happens | Examples | Common risks |
|---|---|---|---|---|
| 1. Capture / Collection | Where does data come from? | Gather raw data from internal and external sources | Forms, mobile apps, websites, sensors, IoT devices, cameras, transaction systems, surveys | Missing values, duplicates, inconsistent formats, privacy issues |
| 2. Storage | Where do we keep it? | Persist data securely and efficiently | Databases, data warehouses, data lakes, cloud storage | Wrong storage choice, poor access control, high cost |
| 3. Processing | Is the data usable? | Clean, validate, transform, integrate, and prepare data | Remove duplicates, standardize spellings, handle missing values, aggregate records | Bad cleaning logic, data loss, incorrect joins |
| 4. Analysis | What does the data mean? | Find patterns, relationships, trends, and predictions | Data mining, statistics, machine learning | Wrong assumptions, biased samples, misleading correlations |
| 5. Visualization | How do we communicate it? | Present results clearly for decisions | Charts, graphs, dashboards, maps | Cluttered visuals, wrong chart type, hidden context |

### 3.3 One continuous e-commerce example

| Stage | E-commerce example |
|---|---|
| Capture | Website clicks, app orders, payment records, delivery GPS, product reviews |
| Store | Orders and payments in relational tables; clickstream and reviews in a data lake; reporting data in a warehouse |
| Process | Remove duplicate orders, standardize `Pune`, `pune`, and `PUNE`, fix missing pin codes, convert currencies, join orders with customers |
| Analyze | Find best-selling products, repeat-purchase rate, festival demand, product pairs bought together |
| Visualize | Dashboard showing revenue by city, inventory alerts, delivery delays, and customer segments |

### 3.4 Ride-hailing lifecycle and data-quality risks

This matches the assignment question: a ride-hailing company captures trip data from booking to payment.

| Lifecycle stage | Data produced | Possible quality issue |
|---|---|---|
| Booking | Rider ID, pickup point, destination, requested time | Duplicate bookings, wrong GPS location |
| Ride | Driver ID, route, distance, timestamps | GPS gaps, network loss, mismatched driver/rider data |
| Completion | Fare, distance, duration, surge details | Incorrect fare calculation, missing trip-end event |
| Payment | Amount, method, status, refund details | Failed payment, duplicate charge, pending status |
| Post-trip | Ratings, complaints, support tickets | Spam, fake reviews, incomplete complaint data |

**Likely highest-risk points:** capture and processing. Capture creates raw, incomplete, or duplicated events. Processing can also create errors if cleaning, joining, or fare logic is wrong.

### 3.5 Exam-ready summary of the lifecycle

Write this if you get a 4-mark question:

1. **Capture:** collect data from sources.
2. **Store:** keep it securely in a suitable storage system.
3. **Process:** clean, validate, and transform it.
4. **Analyze:** extract patterns and insights.
5. **Visualize:** present insights through charts/dashboards for decisions.

Then add a short example. A lifecycle answer without an example usually looks incomplete.

---

## 4. Big Data and its characteristics

### 4.1 Meaning

**Big Data** refers to datasets that are so large, fast, or varied that traditional storage and processing systems struggle to handle them efficiently.

The course focuses on the **3 Vs**:

1. Volume,
2. Velocity,
3. Variety.

**Exam trap:** This unit asks for three Vs. Some sources add Veracity, Value, Variability, and Visualization, but do not replace the required three with optional extensions.

### 4.2 The 3 Vs

| V | Meaning | Key question | Example | Engineering challenge |
|---|---|---|---|---|
| Volume | Sheer size of data | How much data do we have? | Terabytes to petabytes of orders, logs, images, or sensor readings | Traditional single-server storage may fail; need distributed storage, compression, tiering, partitioning |
| Velocity | Speed of generation and processing | How fast is data arriving or needed? | Millions of events per minute; real-time fraud detection | Batch jobs may be too slow; need streaming, caching, load balancing |
| Variety | Different forms and types of data | What kinds of data are involved? | Tables, JSON, XML, logs, images, audio, video | Rigid schema may fail; need semi-structured storage, schema-on-read, preprocessing |

### 4.3 News portal scenario

A news portal gets sudden traffic spikes and handles many content formats.

| V | Effect on the portal | Storage/processing choice |
|---|---|---|
| Volume | Many articles, comments, images, videos, and logs | Scalable distributed/object storage and warehouse/lake setup |
| Velocity | Traffic rises suddenly during breaking news | Caching, load balancing, streaming ingestion for live events |
| Variety | Text, photos, video, metadata, comments, logs | Store raw text/media in object storage and metadata in flexible/semi-structured formats |

### 4.4 Applying the 3 Vs to bottlenecks

The repeat TA asks you to identify and resolve bottlenecks using Big Data characteristics.

| Bottleneck | Likely cause | Resolution strategy |
|---|---|---|
| Storage fills up | High volume | Distribute data across nodes, compress data, archive old data, use cost-based storage tiers |
| Dashboard updates late | High velocity | Introduce streaming or micro-batch processing, cache frequent results, partition hot data |
| Pipeline cannot handle mixed inputs | High variety | Keep raw zone for all formats, add schema-on-read/semi-structured storage, validate before analysis |
| Queries time out | High volume + poor design | Partition data, index appropriate fields, aggregate precomputed summaries |
| System fails under traffic spikes | High velocity + single point of failure | Scale horizontally, add replicas, balance load, use queues |

---

## 5. Real-world use cases of data engineering

Data engineering provides the infrastructure that makes these applications possible.

| Use case | Data involved | Data engineering work | Business value |
|---|---|---|---|
| E-commerce and supply chain | Customer behavior, orders, inventory, logistics | Build pipelines to analyze demand and stock levels | Better demand prediction, lower cost, faster fulfillment |
| Financial services | Transactions, spending patterns, customer profiles | Build secure pipelines for fraud/risk analytics | Fraud detection, risk management, personalized products |
| Healthcare | Patient records, clinical trials, medical images | Integrate and prepare clinical/research data | Better patient care, disease prevention, resource planning |
| Energy management | Smart meter readings, sensor data | Process consumption patterns | Energy savings, lower carbon footprint, targeted efficiency |
| Urban traffic management | Sensor, camera, and GPS data | Build real-time traffic pipelines | Reduced congestion and better route decisions |
| Personalization/recommendations | User profiles, browsing history, preferences | Build behavioral data pipelines | Relevant recommendations and marketing |
| Fraud detection | Transactions, claims, user activity | Detect anomalies across systems | Prevent suspicious activity and losses |
| Real-time analytics | Live event streams | Build low-latency pipelines | Immediate decisions in trading, risk, and operations |
| Data warehousing and BI | Departmental data | Integrate sources into a warehouse | Unified reporting and informed decisions |

The slides mention PayPal as an example of using data engineering to analyze spending patterns and detect suspicious activity.

---

## 6. Overview of NoSQL databases

### 6.1 Definition

**NoSQL** means **Not Only SQL**. NoSQL databases are non-relational database systems designed for flexible data models and horizontal scalability.

They are useful when applications need:

- flexible or changing structures,
- large data volumes,
- high availability,
- low latency,
- distributed scaling.

**Clarification:** NoSQL does not always mean "no SQL." It means the system is not limited to the traditional relational model. Some NoSQL systems provide SQL-like query languages.

### 6.2 Why traditional relational databases may not fit every case

| Relational database strength | Possible limitation |
|---|---|
| Fixed schema gives consistency | Changing or varied data requires schema changes |
| Strong structure supports relationships | Very large distributed workloads can become expensive to scale |
| SQL is standardized | Some modern applications need document, graph, key-value, or wide-column access patterns |
| Vertical scaling adds power to one server | Horizontal scaling spreads load across many commodity servers |

### 6.3 Key characteristics of NoSQL databases

| Characteristic | Meaning | Benefit |
|---|---|---|
| Flexible data models | Key-value, document, column-family, and graph models | Match storage shape to application need |
| Horizontal scalability | Add more servers/nodes instead of only upgrading one machine | Handles large datasets and high traffic |
| Schema flexibility | Dynamic or schema-less design | Supports evolving and varied data |
| High availability | Designed for distributed operation and replication | Better uptime and responsiveness |
| Performance | Low-latency access for suitable workloads | Useful for real-time applications |
| CAP theorem trade-offs | Distributed systems choose behavior during network partitions | Explains consistency/availability decisions |

### 6.4 CAP theorem in simple words

CAP stands for:

| Property | Meaning |
|---|---|
| Consistency | Every read receives the most recent write |
| Availability | Every request receives some response, even if not the latest |
| Partition tolerance | The system continues working despite network failures between nodes |

In a real distributed system, network partitions can happen. During a partition, the system generally chooses between consistency and availability.

- **AP systems** stay available and may allow temporary inconsistency, with eventual consistency.
- **CP systems** preserve consistency and may reject or delay some requests.

**Exam-safe wording:** Many NoSQL databases prioritize availability and partition tolerance over strict consistency, but behavior varies by system and configuration. Do not claim every NoSQL database behaves the same way.

### 6.5 SQL vs. NoSQL

| Feature | SQL / relational database | NoSQL database |
|---|---|---|
| Data model | Tables, rows, columns | Key-value, document, column-family, graph |
| Schema | Fixed, predefined | Flexible, dynamic, or schema-less |
| Query language | SQL | System-specific query APIs; some have SQL-like syntax |
| Scaling | Often vertical; distributed setups are possible | Usually designed for horizontal scaling |
| Best suited for | Strong consistency, structured data, complex joins, transactions | Flexible schema, high volume, high speed, varied data |
| Consistency | Typically strong ACID behavior | Often eventual/eventually consistent, though this varies |
| Examples | MySQL, PostgreSQL, Oracle, SQL Server | Redis, MongoDB, Cassandra, HBase, Neo4j |

### 6.6 When to choose SQL vs. NoSQL

| Requirement | Better choice | Reason |
|---|---|---|
| Bank ledger or payment transaction | SQL | Strong consistency and transactional integrity |
| Fixed schema with many related tables | SQL | Relational joins and constraints work well |
| Product catalog with different attributes | Document NoSQL | Flexible fields per product |
| Session store or cache | Key-value store | Very fast lookup by key |
| Massive time-series/IoT analytics | Column-family store | Efficient writes and column-oriented reads |
| Social network or fraud relationship tracing | Graph database | Relationship traversal is efficient |
| Sudden traffic spikes | NoSQL, depending on workload | Horizontal scaling and low-latency access |

**Answer template for a 4-mark SQL/NoSQL question:**

1. State the workload.
2. Compare schema, scalability, consistency, and access pattern.
3. Give one SQL option and one NoSQL option.
4. Choose one and justify with the workload's priority.

---

## 7. Four types of NoSQL databases

The four required types are:

```text
Key-value -> Document -> Column-family -> Graph
```

Mnemonic: **K-D-C-G** = "Keys, Documents, Columns, Graphs."

### 7.1 Key-value databases

#### Structure

A key-value store saves each record as:

```text
key -> value
```

The key must be unique. The value can be a simple string or a more complex object. The database often treats the value as opaque and retrieves it using the key.

Example:

```text
session:1029 -> { "user_id": "U29", "cart_items": 3, "status": "active" }
leaderboard:player:77 -> 9450
```

#### Course examples

- Redis
- Memcached

DynamoDB is another commonly cited key-value database, but the Unit 1 slides specifically list Redis and Memcached.

#### Strengths

- Very fast key-based lookup,
- simple model,
- easy horizontal scaling,
- suitable for caching and session management.

#### Limitations

- Limited querying on values,
- usually not ideal for complex relationships,
- less suitable when you need rich filters or joins.

#### Best use cases

- caching,
- session management,
- leaderboards,
- user preferences,
- simple lookup data.

### 7.2 Document databases

#### Structure

A document database stores self-describing documents, usually in JSON or BSON format. Related documents are grouped into collections.

Example:

```json
{
  "student_id": "S101",
  "name": "Aarav",
  "department": "CSE",
  "skills": ["Python", "SQL", "MongoDB"],
  "contact": {
    "email": "aarav@example.com",
    "phone": "9876543210"
  }
}
```

Documents in the same collection can have different fields.

Example variation:

```json
{
  "student_id": "S102",
  "name": "Isha",
  "department": "CSE",
  "projects": [
    {
      "title": "Traffic dashboard",
      "tech": ["Spark", "Power BI"]
    }
  ]
}
```

#### Course examples

- MongoDB
- Couchbase

#### Strengths

- Flexible schema,
- natural fit for JSON-like application data,
- supports variation between records,
- good for hierarchical/nested data.

#### Limitations

- Heavy many-to-many relationship traversal may be less natural than in graph databases,
- design mistakes such as unbounded document growth can hurt performance.

#### Best use cases

- content management systems,
- blogging platforms,
- e-commerce product catalogs,
- user profiles,
- mobile and web application data.

### 7.3 Column-family databases

#### Structure

Column-family databases organize data by rows and column families. Related columns are grouped into column families. This layout supports efficient storage and retrieval of selected columns.

Conceptual view:

```text
Row key: user_101
  Column family: profile
    name        = Aarav
    city        = Pune

  Column family: activity
    logins_2026 = 180
    last_login  = 2026-12-01
```

#### Course examples

- Cassandra
- HBase

#### Strengths

- Handles large-scale data,
- efficient for analytical and write-heavy workloads,
- good for sparse data where different rows have different columns,
- scales across many nodes.

#### Limitations

- Data modeling is query-first and can be less intuitive than tables,
- not the first choice for complex multi-entity transactions or joins.

#### Best use cases

- big data analytics,
- time-series data,
- IoT/event data,
- real-time analytics,
- very large sparse datasets.

### 7.4 Graph databases

#### Structure

A graph database stores:

- **nodes:** entities such as people, accounts, products, or cities,
- **edges:** relationships such as *friends with*, *transferred to*, or *purchased*,
- **properties:** attributes of nodes and edges.

Example:

```text
(Aarav:Person) -[:FRIENDS_WITH]-> (Isha:Person)
(Isha:Person) -[:PURCHASED]-> (Laptop:Product)
(Account:101) -[:TRANSFERRED_TO]-> (Account:207)
```

#### Course examples

- Neo4j

#### Strengths

- Excellent for connected data,
- relationship traversal is efficient,
- models many-to-many relationships naturally.

#### Limitations

- Simple bulk aggregations may be handled better by other systems,
- usually not chosen when the workload is mainly key-based caching or tabular analytics.

#### Best use cases

- social networks,
- recommendation engines,
- fraud detection,
- knowledge graphs,
- network/dependency analysis.

### 7.5 Comparison table

| Type | Data unit | Query style | Course examples | Best for | Weak for |
|---|---|---|---|---|---|
| Key-value | Unique key and value | Lookup by key | Redis, Memcached | Caching, sessions, leaderboards | Complex filters/relationships |
| Document | JSON/BSON document | Query fields inside documents | MongoDB, Couchbase | Flexible records, catalogs, profiles | Heavy multi-entity relationship traversal |
| Column-family | Row key + column families | Read selected columns/families | Cassandra, HBase | Large-scale analytics, IoT, time series | Complex transactional joins |
| Graph | Nodes and edges | Traverse relationships | Neo4j | Connected data, recommendations, fraud | Simple key lookup or bulk tabular reporting |

### 7.6 Selection drill

| Scenario | Better database type | Reason |
|---|---|---|
| Store frequently read session data | Key-value | Fast lookup by session ID |
| Store products with different attributes | Document | Each product can have different fields |
| Store millions of sensor readings for analytics | Column-family | Efficient large-scale/write-heavy storage |
| Trace accounts linked through suspicious transfers | Graph | Relationship traversal is central to the question |
| Cache API responses | Key-value | Simple high-speed lookup |
| Blogging platform with posts, tags, and comments | Document | Nested, flexible content |
| Fraud network of users, devices, and transactions | Graph | Nodes/edges model relationships directly |
| Player profiles and fast-changing leaderboard | Document + key-value | Profiles fit documents; leaderboard needs fast score updates |

---

## 8. Scenario answer frameworks

Use these patterns for CO1 exam questions.

### 8.1 Classify datasets

**Question pattern:** Classify raw datasets into structured, semi-structured, and unstructured data.

**Answer template:**

1. Define the three types in one line each.
2. Assign each dataset to a type.
3. Justify using schema, organization, and storage format.
4. Mention one use case for each.

Example: weather-monitoring agency

| Data | Likely type | Justification |
|---|---|---|
| Satellite images | Unstructured | Pixel/media data; needs image processing |
| Station readings saved as fixed database fields | Structured | Consistent fields such as station ID, timestamp, temperature |
| Station logs with timestamps/tags plus variable content | Semi-structured | Partial structure but variable format |
| Forecaster notes | Unstructured | Free natural-language text |

### 8.2 Apply the lifecycle

**Question pattern:** Explain how the data lifecycle supports a scenario.

**Answer template:**

1. Name the five stages.
2. Map each stage to the scenario.
3. Identify data-quality risks at each stage.
4. End with why the lifecycle improves reliability and decision-making.

### 8.3 Apply the 3 Vs

**Question pattern:** Analyze Volume, Velocity, and Variety for a business case.

**Answer template:**

| V | State the effect | State the engineering response |
|---|---|---|
| Volume | Say what grows large | Distributed/object storage, compression, partitioning |
| Velocity | Say what must be fast | Streaming/caching/micro-batching |
| Variety | Say what formats vary | Flexible/raw storage plus schema-on-read |

### 8.4 Choose SQL or NoSQL

**Answer template:**

1. Identify structure, scale, consistency, and access pattern.
2. Compare SQL and NoSQL on those four points.
3. Choose one.
4. Justify with the highest-priority requirement.

### 8.5 Choose a NoSQL type

**Decision shortcut:**

```text
Need fastest lookup by ID?            -> Key-value
Need flexible JSON-like records?      -> Document
Need huge analytics/time-series data? -> Column-family
Need relationship traversal?          -> Graph
```

For the gaming scenario from the assignment:

| Requirement | Better choice | Reason |
|---|---|---|
| Player profiles with varied attributes | Document database | Profiles can have different fields and nested objects |
| Fast-changing leaderboard | Key-value database | Fast score lookup/update by key; Redis is a common choice |

---

## 9. Common exam mistakes

1. Confusing data with information. Add context when explaining information.
2. Saying unstructured data has no value. It has high value but needs extra processing.
3. Writing only definitions in scenario questions. Always apply them to the given case.
4. Listing only one difference in SQL vs. NoSQL. Cover schema, scalability, consistency, and use case.
5. Saying "NoSQL has no schema" without explaining schema flexibility/dynamic schema.
6. Mixing up column-family and relational column storage. Column-family databases are non-relational and optimized around column families.
7. Treating CAP as "choose two forever." It mainly describes trade-offs during partitions.
8. Forgetting examples for key-value, document, column-family, and graph databases.
9. Claiming all NoSQL systems are identical. They differ in data model and query style.
10. Drawing no diagram for lifecycle questions. The exam instructions specifically ask for neat diagrams where necessary.

---

## 10. Rapid revision

### 10.1 One-line definitions

| Term | One-line definition |
|---|---|
| Data | Raw facts/figures that can be processed and analyzed |
| Information | Processed data with context and meaning |
| Structured data | Fixed-schema, organized, easy-to-query data |
| Semi-structured data | Partially organized data using tags/keys/metadata |
| Unstructured data | Data without a predefined format/schema |
| Data lifecycle | Capture, store, process, analyze, and visualize data |
| Big Data | Data too large, fast, or varied for traditional systems |
| Volume | Size/scale of data |
| Velocity | Speed of data generation/processing |
| Variety | Diversity of data types |
| NoSQL | Non-relational "Not Only SQL" databases with flexible models and horizontal scaling |
| Key-value database | Stores values against unique keys |
| Document database | Stores JSON/BSON-like self-describing documents |
| Column-family database | Groups related columns into column families for large-scale analytics |
| Graph database | Stores entities as nodes and relationships as edges |
| CAP theorem | Describes consistency, availability, and partition-tolerance trade-offs |

### 10.2 Mnemonics

- Lifecycle: **C-S-P-A-V**. "Cats Sit Peacefully After Volleyball" maps to Capture, Store, Process, Analyze, Visualize.
- Big Data: **3 Vs = Size, Speed, Shapes**.
- NoSQL types: **K-D-C-G** = Key-value, Document, Column-family, Graph.
- SQL vs. NoSQL: choose SQL for **structure + transactions**; choose NoSQL for **scale + flexible schema**.

### 10.3 Quick diagrams

Lifecycle:

```text
Capture -> Store -> Process -> Analyze -> Visualize
```

Big Data:

```text
Volume  = how much
Velocity = how fast
Variety = how different
```

NoSQL:

```text
Redis/Memcached      -> key-value
MongoDB/Couchbase    -> document
Cassandra/HBase      -> column-family
Neo4j                -> graph
```

---

## 11. Practice questions

### 11.1 MCQs

1. Data becomes information when it is:
   - A) deleted
   - B) processed and given context
   - C) copied
   - D) stored only

2. Which is structured data?
   - A) Instagram photo
   - B) SQL order table
   - C) MP4 video
   - D) free-text review

3. JSON is an example of:
   - A) structured data
   - B) unstructured data
   - C) semi-structured data
   - D) metadata only

4. Correct lifecycle order:
   - A) Store -> Capture -> Process -> Visualize -> Analyze
   - B) Capture -> Store -> Process -> Analyze -> Visualize
   - C) Capture -> Process -> Store -> Visualize -> Analyze
   - D) Analyze -> Process -> Store -> Capture -> Visualize

5. Which Big Data V describes processing speed?
   - A) Volume
   - B) Velocity
   - C) Variety
   - D) Value

6. NoSQL stands for:
   - A) No SQL allowed
   - B) Not Only SQL
   - C) New SQL
   - D) Non-Standard Query language

7. Which database is best for caching?
   - A) Neo4j
   - B) Cassandra
   - C) Redis
   - D) HBase

8. MongoDB stores data as:
   - A) rows only
   - B) JSON/BSON-like documents
   - C) graph edges
   - D) column families

9. Cassandra and HBase are examples of:
   - A) graph databases
   - B) document databases
   - C) column-family databases
   - D) relational databases

10. Neo4j is best suited for:
   - A) relationship traversal
   - B) caching only
   - C) simple spreadsheets
   - D) fixed-schema transactions

11. During a network partition, an AP system prioritizes:
   - A) consistency over availability
   - B) availability over strict consistency
   - C) neither availability nor consistency
   - D) partition intolerance

12. Which scenario most strongly favors a graph database?
   - A) storing user session tokens
   - B) tracing fraud links between accounts
   - C) caching API responses
   - D) storing a fixed payroll table

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | Information is processed data with context |
| 2 | B | SQL tables are structured |
| 3 | C | JSON has flexible key-based structure |
| 4 | B | Required lifecycle order |
| 5 | B | Velocity means speed |
| 6 | B | NoSQL means Not Only SQL |
| 7 | C | Redis is a key-value cache |
| 8 | B | MongoDB uses BSON/JSON-like documents |
| 9 | C | Cassandra and HBase are column-family databases |
| 10 | A | Neo4j is a graph database |
| 11 | B | AP favors availability and eventual consistency |
| 12 | B | Fraud tracing requires relationship traversal |

---

### 11.2 Short-answer questions

**Q1. Define data and information with one example.**

**Answer:** Data is a collection of raw facts, figures, text, images, or sounds that can be processed. Example: `500, 700, 900`. Information is processed data with context. Example: "These are customer spending amounts from an online store."

---

**Q2. Differentiate structured and unstructured data.**

**Answer:** Structured data has a predefined schema and is stored/queried efficiently, such as an order table. Unstructured data has no predefined format and needs extra processing, such as video, images, or free-text reviews.

---

**Q3. Why is email often considered semi-structured?**

**Answer:** Email has semi-structured metadata such as sender, receiver, timestamp, and subject, while the body is usually unstructured free text. Therefore, it combines partial structure with flexible content.

---

**Q4. List the five stages of the data lifecycle with one activity each.**

**Answer:** Capture: collect from sensors/apps/forms. Store: keep in databases/lakes/warehouses. Process: clean, validate, and transform. Analyze: find patterns and insights. Visualize: present results through charts/dashboards.

---

**Q5. Explain the 3 Vs of Big Data.**

**Answer:** Volume is the scale of data, from terabytes to petabytes. Velocity is the speed at which data is generated and processed. Variety is the diversity of data types, including structured, semi-structured, and unstructured data.

---

**Q6. Why do NoSQL databases use horizontal scaling?**

**Answer:** Horizontal scaling distributes data and workload across multiple servers. This helps handle large datasets and high traffic more flexibly than continuously upgrading one server.

---

**Q7. Name the four NoSQL database types with one example each.**

**Answer:** Key-value: Redis. Document: MongoDB. Column-family: Cassandra. Graph: Neo4j.

---

**Q8. When should a team choose SQL over NoSQL?**

**Answer:** Choose SQL when the schema is stable, relationships are complex, and strong transactional consistency matters, such as banking ledgers or inventory systems with strict integrity requirements.

---

### 11.3 Long-answer/scenario questions

**Q1. A weather agency collects satellite images, station logs, and forecaster notes. Classify the data and explain how the lifecycle supports its use.**

**Model answer:**

- Satellite images are unstructured because they are media data without a fixed schema.
- Station logs are semi-structured if they contain timestamps/tags plus variable entries; they are structured if saved in fixed relational fields.
- Forecaster notes are unstructured because they are free text.
- Capture: collect images, logs, and notes from stations/satellites.
- Store: keep media in object/data-lake storage and readings/metadata in databases.
- Process: standardize timestamps, clean invalid readings, tag files, and link metadata.
- Analyze: detect weather patterns and compare observations with forecasts.
- Visualize: display rainfall, temperature, storm movement, and alerts on dashboards/maps.

---

**Q2. A ride-hailing company captures trip data from booking to payment. Identify lifecycle stages and data-quality risks.**

**Model answer:**

- Capture: booking, driver/rider IDs, GPS route, timestamps, payment events.
- Store: store trip events and payment records in suitable operational/analytics storage.
- Process: remove duplicate bookings, reconcile failed/pending payments, standardize locations, and join trip/payment data.
- Analyze: calculate peak demand, cancellations, average fare, route efficiency, and driver earnings.
- Visualize: show live trips, cancellations, payment failures, and city-level demand.
- Quality risks: duplicate bookings, GPS gaps, network loss, wrong pickup points, missing trip-end events, failed payments, and inconsistent driver/rider records.

---

**Q3. A news portal sees sudden traffic spikes with varied content. Explain how the 3 Vs shape storage and processing.**

**Model answer:**

- Volume: articles, comments, images, videos, and logs grow quickly, so the portal needs scalable distributed/object storage.
- Velocity: breaking news creates sudden spikes, so the portal needs caching, load balancing, and possibly streaming ingestion.
- Variety: text, images, video, comments, and metadata need different handling, so the portal should store raw formats flexibly and use semi-structured metadata/schema-on-read.
- Conclusion: a scalable, distributed, mixed-format pipeline is more suitable than one rigid traditional system.

---

**Q4. Compare key-value and document databases for a gaming company storing player profiles and fast-changing leaderboards.**

**Model answer:**

- A key-value database stores data by unique key and gives very fast lookup/update. It suits leaderboards because scores can be stored/updated by player or leaderboard key.
- A document database stores JSON/BSON-like documents with flexible fields. It suits player profiles because players may have different attributes, achievements, devices, and nested settings.
- Decision: use document storage for rich player profiles and key-value storage for the fast-changing leaderboard.

---

**Q5. Compare SQL and NoSQL databases for schema flexibility, scalability, and access patterns.**

**Model answer:**

| Point | SQL | NoSQL |
|---|---|---|
| Schema | Fixed predefined tables | Dynamic/flexible models |
| Scalability | Often vertical, though distributed SQL exists | Usually horizontal across nodes |
| Access pattern | SQL joins, filters, transactions | Key lookup, document query, column analytics, graph traversal |
| Best case | Structured, consistent, transaction-heavy data | Flexible, high-volume, high-speed, varied data |

Therefore, choose SQL for strict transactional systems and NoSQL when flexible schema, distributed scale, or a specialized access pattern dominates.

---

**Q6. A fraud-detection team must trace relationships between accounts and transactions. Compare graph and document databases.**

**Model answer:**

- A graph database stores accounts as nodes and transactions/links as edges. Investigators can traverse relationships such as "same device," "transferred to," or "shared address" efficiently.
- A document database stores each account/transaction as a separate document. It is good for flexible record details but less natural for repeated multi-hop relationship traversal.
- Decision: use a graph database for the fraud relationship network; document storage can still hold detailed account/transaction records.

---

## 12. Glossary

| Term | Meaning |
|---|---|
| ACID | Atomicity, Consistency, Isolation, Durability; transactional reliability properties common in relational systems |
| BSON | Binary JSON format used by MongoDB |
| CAP theorem | Framework describing consistency, availability, and partition-tolerance trade-offs |
| Collection | Group of documents in a document database |
| CSPAV | Initial letters of Capture, Store, Process, Analyze, Visualize |
| Dashboard | Visual interface showing metrics and charts |
| Data lake | Storage for large amounts of raw data in native formats |
| Data warehouse | Storage optimized for integrated analytical reporting |
| Eventual consistency | Replicas become consistent after a short delay |
| JSON | JavaScript Object Notation; readable key-value/data-interchange format |
| Node/edge | Entity and relationship in a graph database |
| Partition tolerance | Ability to keep operating despite network splits |
| Schema-on-read | Structure applied when data is read, not when it is stored |
| XML | Extensible Markup Language using tags for semi-structured data |

---

## 13. Unit 1 checklist

You are ready for Unit 1 when you can do all of these:

- [ ] Define data, information, and data engineering.
- [ ] Classify structured, semi-structured, and unstructured examples.
- [ ] Explain all five lifecycle stages with an example.
- [ ] Apply Volume, Velocity, and Variety to a scenario.
- [ ] Describe at least five real-world data engineering use cases.
- [ ] Explain why NoSQL is used.
- [ ] Compare SQL and NoSQL on schema, scalability, consistency, and access.
- [ ] Explain CAP theorem in simple words.
- [ ] Compare key-value, document, column-family, and graph databases.
- [ ] Choose the correct database type for a given scenario.
- [ ] Draw the lifecycle diagram neatly.
- [ ] Solve the assignment scenario questions without looking at answers.

---

**Next chapter when you are ready:** Unit 2 - MongoDB for Data Engineering.
