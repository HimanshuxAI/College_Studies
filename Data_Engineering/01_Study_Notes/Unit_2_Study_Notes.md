# Unit 2: MongoDB for Data Engineering

**Course:** 23CSE3017 - Data Engineering  
**Unit:** II - MongoDB for Data Engineering  
**Course outcome focus:** CO2  
**Prepared from:** `UNIT 2 - DE.pptx`, Unit 2 pages of `DATA ENGINEERING NOTES.pdf`, `Assignment 1.pdf`, and both Repeat TA question sets.

---

## 0. How to use these notes

1. Read Sections 1-8 for concepts.
2. Type out every query in Section 6 yourself. The exam awards marks for correct syntax.
3. Learn the comparison tables in Sections 4 and 5. Direct "compare" questions come from there.
4. Practice the scenario drills in Section 9. Your repeat TA asks you to write queries for hospital, gaming, subscription, and smart-home cases.
5. Use Section 10 for last-minute revision and Section 11 for practice.

**Exam pattern signal:** Unit 2 appears as 4-mark and 3-mark questions under CO2 with verbs such as *write*, *execute*, *construct*, *demonstrate*, and *examine*. You must produce real MongoDB queries, not descriptions.

---

## 1. Introduction to MongoDB

### 1.1 Definition

**MongoDB** is an open-source, cross-platform, document-oriented NoSQL database designed for high scalability, flexibility, and performance.

Key points:

- Stores data in **BSON (Binary JSON)** format, a binary encoding of JSON-like documents.
- Handles dynamic, unstructured, and semi-structured data.
- Does not use the table-row-column relational model.
- Runs on Linux, Windows, and macOS.

### 1.2 Core building blocks

| Term | Meaning | RDBMS equivalent |
|---|---|---|
| Database | Container for collections; each database has its own files | Database |
| Collection | Group of documents; does not enforce a schema | Table |
| Document | Self-describing record of field-value pairs in BSON | Row |
| Field | Named value inside a document | Column |
| `_id` | Automatic unique identifier for each document | Primary key |

A simple document:

```javascript
{
  title: "MIT Art, Design and Technology University",
  by: "MAEER",
  url: "https://www.mituniversity.edu.in",
  type: "NoSQL"
}
```

### 1.3 Why use MongoDB

| Feature | What it means | Benefit |
|---|---|---|
| Document-oriented storage | Data stored as JSON documents | Natural fit for application objects |
| Index on any attribute | Searchable structures on selected fields | Faster queries |
| Replication and high availability | Replica sets keep multiple data copies | Fault tolerance, continuous availability |
| Auto-sharding | Automatic data distribution across servers | Horizontal scaling for large datasets |
| Big data and real-time support | Handles massive datasets and live updates | Suitable for analytics and IoT |
| Rich queries | Many operators for filtering and shaping data | Flexible retrieval |
| Fast in-place updates | Updates documents directly, less data movement | Lower write overhead |
| Professional support | Official MongoDB support and resources | Enterprise readiness |
| IoT suitability | Document model absorbs varied sensor formats | Easy ingestion |

### 1.4 Where to use MongoDB

- Mobile and social infrastructure
- Data hubs
- Big data applications
- User data management
- Content management and delivery

### 1.5 How MongoDB works

MongoDB works in two layers:

| Layer | Role |
|---|---|
| Application layer | Drivers and the shell send queries to the server |
| Data layer | Storage engine manages how data sits in memory and on disk |

Main parts:

- **Drivers:** language connectors for C, C++, C#, .NET, Go, Java, Node.js, Perl, PHP, Python, Ruby, Scala, Swift, and more.
- **MongoDB Shell:** interactive JavaScript interface for queries, updates, and administration. The modern shell is `mongosh`.
- **Storage Engine:** manages storage in memory and on disk. The default engine is **WiredTiger**, which handles reads, writes, and concurrency efficiently. MongoDB supports multiple engines.

---

## 2. NoSQL recap in the MongoDB context

### 2.1 Why NoSQL exists

Traditional relational databases follow **ACID** principles (Atomicity, Consistency, Isolation, Durability) and suit structured, strongly related data. Modern workloads added big data, real-time analytics, and distributed deployments. NoSQL responded with:

- **Scalability:** horizontal scaling by adding nodes.
- **Flexibility:** unstructured/semi-structured data without a rigid schema.
- **High performance:** fast read/write for large datasets.
- **Distributed architecture:** high availability and partition tolerance.

### 2.2 Four NoSQL types (with Unit 2 examples)

| Type | Storage model | Examples | Best for |
|---|---|---|---|
| Document | JSON/BSON/XML documents | MongoDB, CouchDB, Cloudant | Content management, user profiles, catalogs |
| Key-value | Key-value pairs | Redis, Memcached, Amazon DynamoDB | Caching, sessions, leaderboards |
| Column-family | Column-oriented storage | Cassandra, HBase, Bigtable | Time series, IoT, big data analytics |
| Graph | Nodes and edges | Neo4j, Amazon Neptune, ArangoDB | Social networks, fraud detection, recommendations |

MongoDB belongs to the **document** family, which is why the rest of this unit focuses on it.

---

## 3. JSON data format and working with documents

### 3.1 What JSON is

**JSON (JavaScript Object Notation)** is a lightweight, human-readable, language-independent data-interchange format.

- Objects use curly braces `{}` with key-value pairs.
- Arrays use square brackets `[]`.
- Keys are strings in double quotes.
- Values can be strings, numbers, booleans, null, objects, or arrays.

### 3.2 JSON example

```json
{
  "student_id": "S101",
  "name": "Aarav",
  "department": "CSE",
  "skills": ["Python", "SQL", "MongoDB"],
  "contact": {
    "email": "aarav@example.com",
    "phone": "9876543210",
    "city": "Pune"
  },
  "active": true,
  "backlog": null
}
```

### 3.3 Where JSON is used

| Usage | Example |
|---|---|
| Web APIs | Standard request/response format between systems |
| Configuration files | App settings stored as JSON |
| Data storage | NoSQL databases such as MongoDB |
| Data serialization | Convert structures for transmission or storage |

### 3.4 Working with JSON

| Activity | How it happens |
|---|---|
| Parsing | Built-in functions convert a JSON string into a data structure (dictionary/object) |
| Generating | Libraries serialize structures into JSON text |
| Viewing | Formatted display in editors, browsers, or GUI tools such as Compass |

### 3.5 JSON vs. BSON

| Point | JSON | BSON |
|---|---|---|
| Format | Text | Binary |
| Purpose | Human-readable interchange | Efficient storage and traversal inside MongoDB |
| Data types | Basic types | Adds types such as ObjectId, dates, decimal128 |
| Used by | APIs, config files | MongoDB internally |

---

## 4. MongoDB vs. RDBMS

This table feeds the repeat TA question: "Illustrate the differences between SQL and NoSQL in terms of schema, scalability, and use cases."

| Feature | RDBMS | MongoDB |
|---|---|---|
| Database type | Relational | Non-relational, document-oriented |
| Data storage | Tables with rows and columns | Flexible JSON-like documents (BSON) |
| Schema | Fixed, predefined | Schema-less, dynamic |
| Scalability | Vertical (more CPU/RAM on one server) | Horizontal (add more servers, auto-sharding) |
| Transactions | ACID-focused | CAP-focused; multi-document ACID support added from MongoDB 4.0 |
| Joins | Complex joins supported | No complex joins; use embedding or `$lookup` |
| Data format | Row-based | Document-based |
| Performance | Slower for very large datasets | Faster for large-scale document workloads |
| Security | Strong | Strong, though course notes call RDBMS more robust |
| Query language | SQL | MQL (JSON-like, with SQL-compatible connectors via BI tools) |
| Flexibility | Rigid for structure changes | Highly flexible, agile development |
| Indexing | Common index types | Extensive indexing on any field |
| Backup/recovery | Often manual | Automated options available |
| Deployment | On-premises or cloud | Cloud-native, multi-cloud |
| Suitability | Complex relationships, structured data | Large-scale, unstructured/semi-structured, high-scalability apps |

**Accuracy note:** Older material says MongoDB has "no ACID compliance." Since MongoDB 4.0 (2018), replica-set deployments support multi-document ACID transactions, and sharded clusters gained them in 4.2. In an exam, write the course line "limited multi-document transactions" and add the version nuance for extra credit.

---

## 5. MongoDB vs. MySQL

| Feature | MongoDB | MySQL |
|---|---|---|
| Database type | NoSQL, document-oriented | SQL, relational |
| Data model | Collections and documents | Tables and rows |
| Query language | MQL | SQL |
| Scalability | Horizontal via sharding | Vertical via replication/clustering |
| Performance | High with large datasets | Excellent for complex queries and joins |
| Data integrity | Eventual consistency (plus transactions since 4.0) | Strong ACID compliance |
| Schema | Flexible, no predefined schema | Fixed schema |
| Transactions | Multi-document support since 4.0, still lighter than MySQL | Full multi-row ACID transactions |
| Use cases | Big data, CMS, real-time analytics | Banking, e-commerce, enterprise apps |
| Replication | Replica sets | Master-slave replication |
| Indexing | Hashed, compound, and more | Primary, unique, full-text |

---

## 6. MongoDB Query Language (MQL) and CRUD operations

### 6.1 What MQL is

**MQL (MongoDB Query Language)** is the JSON/BSON-based syntax for all database work: create, read, update, and delete (CRUD).

Key characteristics:

- **BSON/JSON-based syntax:** queries look like the documents they match.
- **Expressive filtering:** operators build complex conditions.
- **Dynamic structure:** collections need no fixed schema.

### 6.2 Core query operators

| Operator | Description | Example |
|---|---|---|
| `$eq` | Equal to | `{ price: { $eq: 50000 } }` |
| `$gt` | Greater than | `{ price: { $gt: 50000 } }` |
| `$lt` | Less than | `{ price: { $lt: 80000 } }` |
| `$in` | Matches any value in an array | `{ brand: { $in: ["Dell", "HP"] } }` |
| `$and` | Logical AND | `{ $and: [ { price: { $gt: 50000 } }, { brand: "HP" } ] }` |
| `$or` | Logical OR | `{ $or: [ { brand: "HP" }, { brand: "Dell" } ] }` |

Additional operators worth knowing:

| Operator | Description | Example |
|---|---|---|
| `$ne` | Not equal | `{ status: { $ne: "cancelled" } }` |
| `$gte` / `$lte` | Greater/less than or equal | `{ marks: { $gte: 75 } }` |
| `$exists` | Field present or absent | `{ discount: { $exists: true } }` |
| `$set` | Set field values in updates | `{ $set: { status: "active" } }` |
| `$inc` | Increment a number | `{ $inc: { views: 1 } }` |
| `$push` | Append to an array | `{ $push: { skills: "Spark" } }` |
| `$unset` | Remove a field | `{ $unset: { temp: "" } }` |

### 6.3 CRUD method map

| Operation | Single document | Multiple documents | Notes |
|---|---|---|---|
| Create | `insertOne()` | `insertMany()` | Collection auto-created if missing |
| Read | `findOne()` | `find()` | Filters use MQL operators |
| Update | `updateOne()`, `replaceOne()` | `updateMany()` | All writes atomic per document |
| Delete | `deleteOne()` | `deleteMany()` | Filters use same syntax as reads |

### 6.4 Create operations

```javascript
// Insert one student
db.students.insertOne({
  student_id: "S101",
  name: "Aarav",
  department: "CSE",
  cgpa: 8.9,
  skills: ["Python", "MongoDB"],
  active: true
})

// Insert many students
db.students.insertMany([
  { student_id: "S102", name: "Isha", department: "CSE", cgpa: 9.1, skills: ["Java"], active: true },
  { student_id: "S103", name: "Rohan", department: "IT",  cgpa: 7.8, skills: ["Python", "SQL"], active: false }
])
```

If `students` does not exist, MongoDB creates it. Every write operation is **atomic at the single-document level**.

### 6.5 Read operations

```javascript
// All documents
db.students.find()

// Filter: CSE students with cgpa above 8
db.students.find({ department: "CSE", cgpa: { $gt: 8 } })

// One document
db.students.findOne({ student_id: "S101" })

// Projection: only name and cgpa (exclude _id)
db.students.find(
  { department: "CSE" },
  { name: 1, cgpa: 1, _id: 0 }
)

// Sorted results: top cgpa first, limit 5
db.students.find({ active: true })
  .sort({ cgpa: -1 })
  .limit(5)

// Count matching documents
db.students.countDocuments({ department: "CSE" })
```

**Repeat TA pattern (products collection):** targeted retrieval with filter + projection + sort:

```javascript
db.products.find(
  { category: "laptop", price: { $lt: 80000 } },   // filter
  { name: 1, brand: 1, price: 1, _id: 0 },          // projection
).sort({ price: 1 }).limit(10)                       // ascending price, first 10
```

### 6.6 Update operations

```javascript
// Update one document
db.students.updateOne(
  { student_id: "S101" },                 // filter (same syntax as read)
  { $set: { cgpa: 9.0, city: "Pune" } }   // change
)

// Update many documents
db.students.updateMany(
  { department: "IT" },
  { $set: { lab_access: true } }
)

// Replace an entire document (keeps _id)
db.students.replaceOne(
  { student_id: "S103" },
  { student_id: "S103", name: "Rohan K", department: "IT", cgpa: 8.0, active: true }
)

// Increment a counter
db.students.updateOne({ student_id: "S101" }, { $inc: { login_count: 1 } })

// Push into an array field
db.students.updateOne({ student_id: "S101" }, { $push: { skills: "Spark" } })
```

Update filters use the same syntax as read operations, and updates remain atomic per document.

### 6.7 Delete operations

```javascript
// Delete one document
db.students.deleteOne({ student_id: "S103" })

// Delete many documents
db.students.deleteMany({ active: false, cgpa: { $lt: 5 } })

// Delete all documents (keep the collection)
db.students.deleteMany({})
```

### 6.8 Full CRUD lifecycle: customer subscription

This answers the repeat TA scenario "implement the full lifecycle of a customer subscription."

```javascript
// 1. CREATE: customer starts a subscription
db.subscriptions.insertOne({
  customer_id: "C501",
  plan: "monthly",
  status: "active",
  start_date: new Date("2026-12-01"),
  price: 499
})

// 2. READ: check current subscription
db.subscriptions.findOne({ customer_id: "C501", status: "active" })

// 3. UPDATE: upgrade the plan
db.subscriptions.updateOne(
  { customer_id: "C501", status: "active" },
  { $set: { plan: "annual", price: 4999 } }
)

// 4. CANCEL: mark subscription cancelled
db.subscriptions.updateOne(
  { customer_id: "C501", status: "active" },
  { $set: { status: "cancelled", end_date: new Date() } }
)
```

### 6.9 Indexing

Indexes let MongoDB avoid scanning every document (collection scan) and instead jump to matching entries.

```javascript
// Single-field index
db.patient_visits.createIndex({ patient_id: 1 })

// Compound index: filter + sort together
db.patient_visits.createIndex({ patient_id: 1, visit_date: -1 })

// List and remove indexes
db.patient_visits.getIndexes()
db.patient_visits.dropIndex("patient_id_1_visit_date_-1")
```

Rules of thumb:

- Index fields used in filters, sorts, and joins.
- Every extra index slows writes slightly; index what you query, not everything.
- Compound index column order matters: equality fields first, then sort/range fields.

### 6.10 Aggregation pipeline

The aggregation pipeline processes documents through sequential stages. Each stage transforms the stream and passes results to the next.

| Stage | Purpose |
|---|---|
| `$match` | Filter documents (use early, ideally on an indexed field) |
| `$group` | Group by a key and compute sums, averages, counts |
| `$sort` | Order the results |
| `$project` | Reshape output; include/exclude/computed fields |
| `$count` | Count documents in the stream |
| `$limit` | Keep the first N documents |

**Hospital dashboard example** (repeat TA: fast patient-visit reporting):

```javascript
db.patient_visits.createIndex({ visit_date: 1, department: 1 })

db.patient_visits.aggregate([
  { $match: { visit_date: { $gte: new Date("2026-11-01") } } },  // filter first
  { $group: {
      _id: "$department",                 // group per department
      total_visits: { $sum: 1 },
      avg_wait_mins: { $avg: "$wait_minutes" }
  } },
  { $sort: { total_visits: -1 } },
  { $limit: 10 }
])
```

Why this is fast:

1. `$match` runs first against the index, so few documents flow onward.
2. `$group` computes counts/averages in one pass.
3. `$sort` operates on the already-reduced set.

### 6.11 Modeling one-to-many relationships: embedding

Repeat TA: "Demonstrate how to model a one-to-many relationship in MongoDB using embedding."

Embed the "many" side inside the "one" document when the nested data is bounded and queried together:

```javascript
// One customer, many orders (embedded)
db.customers.insertOne({
  _id: "C501",
  name: "Aarav",
  email: "aarav@example.com",
  orders: [
    { order_id: "O1", item: "Keyboard", amount: 1500, date: "2026-11-02" },
    { order_id: "O2", item: "Monitor",  amount: 9500, date: "2026-11-20" },
    { order_id: "O3", item: "USB hub",  amount: 700,   date: "2026-12-01" }
  ]
})
```

Why embedding works here:

- One read fetches the customer and all orders.
- The array is bounded (a few orders, not millions).
- Orders are always accessed with their customer, never independently.

When NOT to embed:

| Situation | Better approach |
|---|---|
| The "many" side grows unboundedly (millions) | Reference by ID in a separate collection |
| Nested data is queried on its own | Reference |
| Deep nesting (arrays inside arrays inside arrays) | Reference or restructure |

Referenced form:

```javascript
db.orders.insertOne({ order_id: "O1", customer_id: "C501", item: "Keyboard", amount: 1500 })
db.orders.find({ customer_id: "C501" })
```

### 6.12 Designing a document structure

Repeat TA: "A college wants to store student ID, name, department, skills, and contact details in MongoDB. Design a JSON document."

```javascript
db.students.insertOne({
  student_id: "S101",
  name: "Aarav Sharma",
  department: "CSE",
  skills: ["Python", "MongoDB", "Spark"],
  contact: {
    email: "aarav@example.com",
    phone: "9876543210",
    address: { city: "Pune", pincode: "411045" }
  },
  enrolled_year: 2024,
  active: true
})
```

Design choices to justify in the exam:

- `student_id` is a natural unique key (or rely on `_id`).
- `skills` is an array because a student has many skills.
- `contact` is a nested object because details travel together.
- New fields (e.g., `hostel: true`) can be added to later documents without changing existing ones.

---

## 7. MongoDB Compass

**MongoDB Compass** is the official GUI for MongoDB. It gives a visual environment for querying, analyzing, and optimizing data.

| Feature | What it does | Assignment scenario link |
|---|---|---|
| Visual data exploration | Browse databases, collections, documents | Inspect catalog data without writing queries |
| Visual query builder | Build MQL filters in the "Filter" bar | Construct product queries without code |
| Schema analysis | Shows field names, types, and coverage | Discover heterogeneous product attributes |
| Aggregation pipeline builder | Drag-and-drop stages with live previews | Prototype dashboards before deploying code |
| Index management | Create/remove indexes, view usage stats | Tune slow queries |
| Real-time performance monitoring | Watch operations as they happen | Spot slow queries under load |
| Document validation | Enforce rules on insert/update | Keep data quality high |
| Embedded shell | Run `mongosh` inside the GUI | Mix GUI and command-line work |
| Import/export | JSON and CSV support | Load catalog data from files |
| Free, cross-platform | Linux, macOS, Windows | Zero extra cost |

**Compass answer template (assignment Q5b):** for a product catalog, Compass helps in three phases:

1. **Schema exploration:** sample documents reveal which fields every product shares and which are optional.
2. **Query building:** the filter bar + projection + sort UI constructs and previews the exact MQL.
3. **Performance tuning:** index tabs show which indexes exist and which queries miss them; the explain plan exposes collection scans.

---

## 8. Why MongoDB suits high-ingestion workloads

Repeat TA: "A smart-home platform ingests sensor readings from millions of devices every minute."

| MongoDB feature | Why it helps here |
|---|---|
| Document model | Each reading/event is one self-describing document; sensor variants need no schema migration |
| Schema flexibility | Different device types store different fields in the same collection |
| Horizontal scaling (sharding) | Data distributes across shards by a shard key such as `device_id` |
| Replica sets | Ingestion continues during node failure; reads spread across secondaries |
| WiredTiger storage engine | Efficient in-memory caching, compression, and concurrency |
| Bulk inserts (`insertMany`) | Thousands of readings inserted in one round trip |
| Index on `device_id` + timestamp | Fast per-device history queries |
| TTL indexes | Old readings auto-expire without manual cleanup |
| Aggregation pipeline | Server-side downsampling/summaries (hourly averages) |

**TTL index example** (bonus points):

```javascript
db.sensor_readings.createIndex({ created_at: 1 }, { expireAfterSeconds: 604800 })  // 7 days
```

---

## 9. Scenario answer frameworks

### 9.1 Choosing MongoDB (vs. SQL)

```text
1. State the workload (volume, format variety, growth, latency).
2. Match to MongoDB strengths: flexible schema, horizontal scale, fast writes.
3. Name the mechanism: documents, sharding, replica sets, indexes.
4. Note the trade-off: strong multi-entity transactions still favor SQL.
```

### 9.2 Writing a CRUD answer (4 marks)

```text
1. One line: "CRUD = insertOne/insertMany, find/findOne, updateOne/updateMany, deleteOne/deleteMany."
2. Show create with a realistic document.
3. Show read with a filter (+ projection/sort if asked).
4. Show update with $set, then delete with a filter.
5. Mention atomicity per document and auto-created collections.
```

### 9.3 Writing a performance answer (indexing + aggregation)

```text
1. Identify the query pattern (filter fields, group keys, sort order).
2. Create a compound index on (filter, sort) fields.
3. Pipeline order: $match -> $group -> $sort -> $project/$limit.
4. Explain why: indexed match shrinks the stream early; group reduces rows; sort acts on less data.
```

### 9.4 Embedding vs. referencing

```text
Ask three questions:
1. Is the nested data bounded in size?
2. Is it always accessed together with the parent?
3. Does it change independently?
Yes, Yes, No  -> embed.
Otherwise     -> reference.
```

---

## 10. Rapid revision

### 10.1 One-line definitions

| Term | Definition |
|---|---|
| MongoDB | Open-source, cross-platform, document-oriented NoSQL database storing BSON documents |
| BSON | Binary JSON; MongoDB's internal storage encoding |
| Database | Container for collections with its own files |
| Collection | Schema-less group of documents (like a table) |
| Document | Self-describing field-value record (like a row) |
| MQL | JSON/BSON-based MongoDB Query Language for CRUD |
| CRUD | Create, Read, Update, Delete operations |
| Replica set | Group of MongoDB servers keeping identical data copies for availability |
| Sharding | Distributing data across servers for horizontal scaling |
| WiredTiger | MongoDB's default storage engine |
| Index | Structure that speeds up queries on chosen fields |
| Aggregation pipeline | Sequence of stages ($match, $group, $sort...) that transform documents |
| Embedding | Storing related data inside one document |
| Referencing | Storing related data in separate documents linked by ID |
| Compass | Official MongoDB GUI for queries, schema analysis, indexes, monitoring |
| TTL index | Index that automatically deletes documents after an age threshold |

### 10.2 Method cheat sheet

```text
Create : insertOne(doc), insertMany([docs])
Read   : find(filter, projection).sort().limit(), findOne(filter)
Update : updateOne(f, {$set}), updateMany(f, {$set}), replaceOne(f, doc)
Delete : deleteOne(filter), deleteMany(filter)
Index  : createIndex({field: 1}), getIndexes(), dropIndex(name)
```

### 10.3 Operator cheat sheet

```text
Compare : $eq $ne $gt $gte $lt $lte
Logic   : $and $or
Sets    : $in $nin
Fields  : $exists
Update  : $set $inc $push $unset
Stages  : $match $group $sort $project $count $limit
```

### 10.4 Mnemonics

- CRUD methods: **"Insert, Find, Update, Delete" maps to I-F-U-D; each comes in One/Many flavors.**
- Pipeline order: **Match first, group second, sort last** (M-G-S).
- Embedding test: **Bounded, Together, Independent-no** (three yes/no checks).

---

## 11. Practice questions

### 11.1 MCQs

1. MongoDB stores data in:
   - A) tables
   - B) BSON documents
   - C) key-value pairs only
   - D) graph edges

2. The RDBMS equivalent of a MongoDB collection is a:
   - A) row
   - B) column
   - C) table
   - D) schema

3. Which method inserts multiple documents?
   - A) `insert()`
   - B) `insertMany()`
   - C) `addMany()`
   - D) `bulkSave()`

4. `{ price: { $gt: 50000 } }` matches documents where price is:
   - A) exactly 50000
   - B) less than 50000
   - C) greater than 50000
   - D) not 50000

5. Which update operator sets a field value?
   - A) `$push`
   - B) `$inc`
   - C) `$set`
   - D) `$match`

6. MongoDB write operations are atomic at the level of:
   - A) the collection
   - B) the database
   - C) the single document
   - D) the shard

7. Which stage filters documents earliest in an aggregation pipeline?
   - A) `$group`
   - B) `$match`
   - C) `$sort`
   - D) `$project`

8. The default MongoDB storage engine is:
   - A) InnoDB
   - B) RocksDB
   - C) WiredTiger
   - D) LevelDB

9. Embedding is preferred when the nested data is:
   - A) unbounded and independently queried
   - B) bounded and accessed with its parent
   - C) shared by many parents
   - D) updated by other applications

10. In Compass, MQL filters are written in the:
   - A) Aggregation tab only
   - B) Filter bar
   - C) Index tab
   - D) Shell only

11. Which index auto-deletes expired documents?
   - A) compound index
   - B) hashed index
   - C) TTL index
   - D) text index

12. MongoDB scales horizontally mainly through:
   - A) bigger servers
   - B) sharding
   - C) denormalization
   - D) triggers

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | MongoDB stores BSON documents |
| 2 | C | Collection = table |
| 3 | B | `insertMany()` inserts an array of documents |
| 4 | C | `$gt` means strictly greater than |
| 5 | C | `$set` assigns field values |
| 6 | C | All writes are atomic per document |
| 7 | B | `$match` filters the stream; put it first |
| 8 | C | WiredTiger is the default engine |
| 9 | B | Bounded + co-accessed data embeds well |
| 10 | B | The Filter bar accepts MQL |
| 11 | C | TTL indexes expire documents by age |
| 12 | B | Auto-sharding adds servers horizontally |

---

### 11.2 Short-answer questions

**Q1. Define MongoDB and name its storage format.**

**Answer:** MongoDB is an open-source, cross-platform, document-oriented NoSQL database designed for scalability, flexibility, and performance. It stores data in BSON (Binary JSON) documents inside schema-less collections.

---

**Q2. List the four CRUD method pairs.**

**Answer:** Create: `insertOne()` / `insertMany()`. Read: `findOne()` / `find()`. Update: `updateOne()` / `updateMany()` (plus `replaceOne()`). Delete: `deleteOne()` / `deleteMany()`.

---

**Q3. What is BSON and how does it differ from JSON?**

**Answer:** BSON is the binary encoding of JSON-like documents used internally by MongoDB. JSON is human-readable text; BSON is binary, stores extra types (ObjectId, dates, decimal128), and traverses/stores more efficiently.

---

**Q4. What does schema-less mean for a collection?**

**Answer:** Documents in one collection may have different fields and structures. New fields appear in new documents without migrating or altering existing documents.

---

**Q5. Why put `$match` first in an aggregation pipeline?**

**Answer:** Filtering early reduces the number of documents flowing through later stages, and an indexed `$match` lets MongoDB use the index directly, so less work happens downstream.

---

**Q6. What is a replica set?**

**Answer:** A group of MongoDB servers holding the same data: one primary accepts writes, secondaries replicate the data, and automatic failover keeps the database available if the primary fails.

---

**Q7. Name four features of MongoDB Compass.**

**Answer:** Visual query builder, schema analysis, aggregation pipeline builder, index management (also: real-time performance monitoring, document validation, embedded shell, JSON/CSV import-export).

---

**Q8. When would you NOT embed related data?**

**Answer:** When the nested array grows unboundedly, when the nested data is queried independently, or when many parents share the same child data; then referencing by ID is better.

---

### 11.3 Long-answer/scenario questions

**Q1. Write MongoDB queries for the four CRUD operations on a students collection.**

**Model answer:**

```javascript
// CREATE
db.students.insertOne({ student_id: "S101", name: "Aarav", department: "CSE", cgpa: 8.9 })

// READ
db.students.find({ department: "CSE" }, { name: 1, cgpa: 1, _id: 0 })

// UPDATE
db.students.updateOne({ student_id: "S101" }, { $set: { cgpa: 9.0 } })

// DELETE
db.students.deleteOne({ student_id: "S101" })
```

Add: collections auto-create on first insert; every write is atomic per document; update/delete filters use read syntax.

---

**Q2. Construct an optimized MongoDB solution using indexing and aggregation for a hospital dashboard summarizing patient visits.**

**Model answer:**

```javascript
db.patient_visits.createIndex({ visit_date: 1, department: 1 })

db.patient_visits.aggregate([
  { $match: { visit_date: { $gte: new Date("2026-11-01") } } },
  { $group: { _id: "$department", total_visits: { $sum: 1 } } },
  { $sort: { total_visits: -1 } },
  { $limit: 10 }
])
```

Explanation: the compound index serves both the date filter and the grouping key; `$match` runs first so only recent visits stream onward; `$group` computes per-department totals in one pass; `$sort` + `$limit` act on the small grouped result. This keeps dashboard latency low even with thousands of visits.

---

**Q3. Execute a sequence of CRUD operations for the full lifecycle of a customer subscription.**

**Model answer:** (See Section 6.8.) Create with `insertOne`, read with `findOne`, update status/plan with `updateOne` + `$set`, cancel by setting `status: "cancelled"` and `end_date`. Mention per-document atomicity and that status filters prevent double-cancelling.

---

**Q4. Demonstrate `find()` with filter criteria, field projection, and sort on a products collection.**

**Model answer:**

```javascript
db.products.find(
  { category: "laptop", price: { $lt: 80000 } },
  { name: 1, brand: 1, price: 1, _id: 0 }
).sort({ price: 1 }).limit(10)
```

Explanation: the filter selects laptops under Rs. 80000; the projection returns only name, brand, price; `sort({price: 1})` orders cheapest first; `limit(10)` caps output.

---

**Q5. A smart-home platform ingests sensor readings from millions of devices every minute. Examine the MongoDB features that make it suitable.**

**Model answer:** (See Section 8.) Document model absorbs heterogeneous readings; schema flexibility handles device variations; sharding distributes load by `device_id`; replica sets keep ingestion alive through failures; WiredTiger handles concurrent writes; `insertMany` batches inserts; indexes on `device_id` + timestamp speed history queries; TTL indexes expire old readings; aggregation pipelines downsample hourly summaries.

---

**Q6. A travel platform stores hotels with widely differing amenities. Analyze why MongoDB's document model fits better than fixed relational tables.**

**Model answer:**

- Hotels differ wildly: pool, wifi, spa, airport shuttle, pet policy; a relational design forces sparse nullable columns or extra junction tables for every new amenity.
- In MongoDB each hotel document lists only the amenities it has:

```javascript
db.hotels.insertOne({
  hotel_id: "H101",
  name: "Pune Grand",
  city: "Pune",
  stars: 4,
  amenities: ["wifi", "pool", "spa"],
  contact: { phone: "9876500001", email: "stay@punegrand.com" }
})
```

- New amenity types appear in new documents with zero schema migration.
- Queries such as `db.hotels.find({ amenities: "pool" })` match array elements directly.
- Relational still wins if the platform needs multi-table ACID bookings; for a flexible catalog, documents win.

---

**Q7. A data engineer uses Compass while designing a product catalog. Analyze how Compass assists schema exploration, query building, and performance tuning.**

**Model answer:** (See Section 7 answer template.) Schema tab samples documents and reports field frequency/types, exposing which attributes are universal vs. optional. The filter bar builds MQL with projections and sorts interactively. The indexes tab creates/inspects indexes and the explain view reveals collection scans, so the engineer can add compound indexes before deployment.

---

## 12. Glossary

| Term | Meaning |
|---|---|
| `$lookup` | Aggregation stage performing a left outer join between collections |
| `_id` | Immutable unique document identifier, auto-generated ObjectId by default |
| Driver | Language library connecting applications to MongoDB |
| Explain plan | Compass/shell view showing how a query executes (index used vs. collection scan) |
| Mongo shell / mongosh | Interactive JavaScript interface to MongoDB |
| Projection | Specification of which fields a read returns |
| Shard key | Field(s) deciding how data distributes across shards |
| Single-document atomicity | Every write touches a document completely or not at all |
| Validation rules | Compass/schema rules enforcing document structure on writes |

---

## 13. Unit 2 checklist

You are ready for Unit 2 when you can do all of these:

- [ ] Define MongoDB, BSON, collection, and document.
- [ ] Explain why MongoDB suits big data and real-time workloads.
- [ ] Write all four CRUD operations with correct syntax.
- [ ] Use filters, projections, sort, and limit in `find()`.
- [ ] Build a `$match -> $group -> $sort` aggregation pipeline.
- [ ] Create single and compound indexes and justify their design.
- [ ] Decide embedding vs. referencing for a one-to-many case.
- [ ] Compare MongoDB vs. RDBMS/MySQL on schema, scalability, transactions, use cases.
- [ ] List Compass features and map them to a scenario.
- [ ] Argue why MongoDB fits high-ingestion IoT workloads.
- [ ] Design a JSON document for a given set of attributes.

---

**Next chapter when you are ready:** Unit 3 - Big Data Technologies and Distributed Computing.
