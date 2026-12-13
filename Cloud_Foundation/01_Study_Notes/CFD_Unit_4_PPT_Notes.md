# Unit 4: Containerization and Orchestration (PPT-based notes)

**Course:** 23CSE3014 - Cloud Foundation and Deployment  
**Unit:** IV - Containerization and Orchestration (9 hours) | **CO4**  
**Source:** `Unit IV.pptx` (26 slides) ONLY - OCR-reconstructed from the professor's slides.

> **Note:** This version deliberately follows the PPT only. The deck is compact (26 slides). Slides 10, 12 and 14 are diagram slides rebuilt from image OCR - their step flows are reconstructed, and any unclear bits are marked. The deck contains **no CLI commands, no Dockerfiles and no YAML**; slide 6 is a video-link slide. Slide 26 lists the professor's own review questions, folded into Sections 6 and 9.

---

## 0. How to use these notes

The end-sem paper's CO4 questions and what the PPT actually gives you:

1. **Q7A - The containerization process (building, packaging, deploying):** PARTLY covered. The deck gives the skeleton: what a container is (slide 3), the ecosystem you build in - building images, storing them in registries/repositories, data volumes, integrated networking (slide 5) - and the topic line "creating and managing containers" (slide 6) plus the review questions "Describe the process of creating and managing containers" and "Explain the steps involved in deploying applications within a containerized environment" (slide 26, Q3 and Q6). Build your answer framework from Sections 2.3 and 6. The deck itself shows **no commands**, so the step-by-step mechanics must come from lab work - say so, and anchor every step to the PPT terms.
2. **Q7B - Container images vs VM images + benefits:** PARTLY covered. Benefits are solid (slide 4: efficient distribution of compute power and memory; efficient CPU/memory consumption **compared to virtual machines**; lightweight with lower resource requirements). The containers-vs-VMs comparison is *asked* (slide 26 Q2 and Q4) but the deck gives **no point-by-point images-vs-images table** - say so explicitly and answer with the slide 4 benefits plus the "isolated, controlled, predictable, repeatable" properties of slide 3.
3. **Q8A - Notable use cases / industries (any two):** ASKED but NOT itemized. Slide 26 Q7 says "Provide examples of scenarios where containerization would be advantageous" - the deck names **no specific industries**. Use the PPT-anchored scenario framework in Section 6 (Q7 row): dev-vs-production consistency (slide 3), efficient compute/memory distribution (slide 4), K8s anywhere on on-premises/hybrid/public cloud (slide 8), independent microservices (slides 16-17), web/mobile backends (slide 24).
4. **Q8B - How containers contribute to scalability and resource efficiency:** STRONGLY covered. Resource efficiency = slide 4; scaling machinery = slides 9, 10, 11 (HPA), 13 (VPA), 14, 15 (Cluster Autoscaler); microservices "scale better" = slide 21; FaaS "more efficient and scalable" = slide 25; review question = slide 26 Q8. Full framework in Section 9.3 (Q4).

How to read:

- Sections 1-5 follow the deck slide by slide (syllabus -> containers -> Kubernetes -> microservices -> serverless).
- Section 6 maps slide 26's ten review questions to sections and to the end-sem Q7A/Q7B/Q8A/Q8B.
- Sections 7-11: mistakes, rapid revision, practice, glossary, checklist.

---

## 1. Unit IV at a glance (slides 1-2)

Slide 1: 23CSE3014 - Cloud Foundation & Deployment, Class T.Y. AIEC (SEM-I), Unit IV "CONTAINERIZATION AND ORCHESTRATION", MIT Art Design and Technology University, MIT School of Computing, Pune, AY 2026-2027 SEM-I, Prof. Rupesh Hushangabade.

Slide 2 - the syllabus in three blocks (9 hours):

| Block | What the syllabus (slide 2) says |
|---|---|
| **Virtualization (Containers)** | Introduction to containers (e.g., Docker, Kubernetes); benefits of containerization; creating and managing containers; achieving **cost efficiency, agility, scalability and reliability** using containers |
| **Kubernetes** | Deploying and managing applications with Kubernetes; scaling applications in a Kubernetes cluster; container orchestration |
| **Microservices and Serverless** | Microservices architecture; Function as a Service (FaaS) and serverless computing; **pros and cons** of microservices and serverless; design strategies and best practices |

Note: "design strategies and best practices" appears in the syllabus line but the deck adds no dedicated slide for it - do not invent content there.

---

## 2. Introduction to containers (slides 3-6)

### 2.1 What is a container? (slide 3)

- A **container is a unit of software that packages code with its required dependencies** in order to run in an **isolated, controlled environment**.
- This lets you run an application in a way that is **predictable, repeatable**, and without the uncertainty of **inconsistent code execution across diverse development and production environments**.
- A container **will always start up and run code the same way, regardless of what machine it exists on**.

Three memory hooks from the slide: *packages code + dependencies*, *isolated and controlled*, *same behavior on every machine*.

### 2.2 Benefits of containers (slide 4)

| Slide 4 benefit | Meaning |
|---|---|
| **Efficient distribution of compute power and memory** | In terms of physical allocation of resources, containers distribute compute and memory efficiently |
| **Efficient resource consumption vs VMs** | Containers are efficient with CPU compute power and memory compared to options such as **virtual machines** |
| **Lightweight** | Containers are comparatively lightweight, with **lower resource requirements** |

### 2.3 The container ecosystem (slide 5)

Container technology has fostered a **rich ecosystem** to support container-centered development, including:

1. **Building of container images.**
2. **Storing images in registries and repositories.**
3. **Persistence of data through data volumes.**
4. **Integrated networking solutions.**

This four-item list is the backbone for any "containerization process" answer (end-sem Q7A).

### 2.4 Creating and managing containers (slide 6)

Slide 6 repeats the syllabus topic - "Creating and managing containers, achieving **cost efficiency, agility, scalability and reliability** using containers" - and is a **video-link slide** ([slide 6: only a resource link on the slide; no further text]).

Mnemonic **CARS**: **C**ost efficiency, **A**gility, **R**eliability, **S**calability - the four outcomes the syllabus (and slide 6) attach to containers.

---

## 3. Kubernetes (slides 7-15)

### 3.1 What is Kubernetes? (slide 7)

**Kubernetes, also known as K8s, is an open-source system for automating deployment, scaling, and management of containerized applications.**

Three verbs to remember: **automating deployment - scaling - management** of containerized applications.

### 3.2 Run K8s anywhere (slide 8)

- Kubernetes is **open source**, giving you the freedom to take advantage of **on-premises, hybrid, or public cloud** infrastructure.
- This lets you **effortlessly move workloads to where it matters to you**.

Run-anywhere trio: **on-premises - hybrid - public cloud**.

### 3.3 Autoscaling in Kubernetes (slide 9)

- **Autoscaling** is when you configure your application to **automatically adjust the number of pods** based on **current demand and resource availability**.
- If **too few pods** are running, the system can automatically **create more pods** to meet demand; if **too many pods**, you can also **scale down**.
- **There are three types of autoscaling in Kubernetes:**
  1. **Horizontal Pod Autoscaler (HPA)**
  2. **Vertical Pod Autoscaler (VPA)**
  3. **Cluster Autoscaler**

### 3.4 How the HPA works - diagram (slide 10) [reconstructed from OCR]

The slide is a diagram of the Horizontal Pod Autoscaler loop inside a Kubernetes cluster:

1. The HPA **queries the Metrics Server** for metrics (step 1: "Query for Metrics").
2. It **calculates the desired replicas** (step 2: "Calculate the Replica's"; pods shown as pod-1, pod-2 ... pod-N).
3. This **control loop is executed every 15 seconds**.
4. It **scales the app to the desired replicas** (step 3), across the application's pods in the Kubernetes cluster.

Memorize the number: **15 seconds**.

### 3.5 HPA (Horizontal Pod Autoscaler) (slide 11)

- **HPA enables automatic scaling of the number of pods** in a particular **replication controller** or **deployment**.
- A **replication controller** is a **logical group of pods created together and treated as a single unit**.
- A **deployment** is a **logical group of pods created as one or more pods**.
- HPA is **configured as a Kubernetes resource**, and its **state is managed as a separate resource**.
- **When new pods are created, the HPA updates the state to reflect the current situation.**

### 3.6 How the VPA works - diagram (slide 12) [reconstructed from OCR]

The slide is a VPA diagram: the VPA **gets metrics for resource utilization** and **gives recommendations based on metrics and utilization**; it is tied to a container ("Container 1") through a **VPA Resource Policy**.

### 3.7 VPA (Vertical Pod Autoscaler) (slide 13)

- **VPA enables automatic scaling of the CPU and memory resource limits of a particular pod type** (based on the name in the type field).
- The VPA resource has a **scale (or autoscale) field** and a **target (or target utilization) field**:

| VPA field | What it determines (slide 13) |
|---|---|
| **scale (autoscale)** | The **maximum number of pods of that type allowed in the cluster** |
| **target (target utilization)** | The **percentage of resource utilization relative to the limit** |

- Slide example: you have one type of pods consuming **10% of the CPU**. A VPA with **target utilization set to 10%** will **scale that type of pods up to match their CPU usage to the maximum amount allowed by the VPA (100%)**.

### 3.8 How the Cluster Autoscaler works - diagram (slide 14) [reconstructed from OCR]

The slide is a four-step diagram:

1. **Pods are in a pending state.**
2. **Cluster Autoscaler requests a node.**
3. **A new node is provisioned.**
4. **Pods are scheduled on the new node.**

### 3.9 Cluster Autoscaler (slide 15)

- The **cluster autoscaler scales the number of pods in a cluster based on observed resource utilization and user-defined metrics** (slide wording).
- It is designed to **scale up or down based on metrics such as CPU utilization in a particular namespace**.
- It is **configured as a Kubernetes resource with a scale (maximum number of pods) and metrics (user-defined metrics)**.
- **As new pods are created or deleted, the autoscaler updates the state to reflect the current situation.**

Note the two views the deck itself gives: the slide 14 diagram shows the trigger as **pending pods** and the remedy as **provisioning a new node**, while the slide 15 text describes scaling **based on utilization and metrics in a namespace**. Quote both together.

### 3.10 The three autoscalers - comparison table

| Autoscaler | Scales what (per the deck) | Configured as | Key facts from slides |
|---|---|---|---|
| **HPA (Horizontal Pod Autoscaler)** | The **number of pods** in a replication controller or deployment | Kubernetes resource; state managed as a separate resource | Loop runs **every 15 seconds**; queries the Metrics Server; calculates replicas; scales app to desired replicas (slides 10-11) |
| **VPA (Vertical Pod Autoscaler)** | **CPU and memory resource limits of a pod type** | Kubernetes resource with **scale** and **target utilization** fields | Scale = max pods of that type; target utilization = % utilization relative to the limit; gives recommendations from utilization metrics (slides 12-13) |
| **Cluster Autoscaler** | Scales based on **observed resource utilization and user-defined metrics** (e.g., CPU utilization in a namespace) | Kubernetes resource with **scale (max pods)** and **metrics** | Trigger shown in the diagram: **pods pending -> request node -> node provisioned -> pods scheduled** (slides 14-15) |

### 3.11 Container orchestration

The syllabus block (slide 2) lists "Container Orchestration" under Kubernetes; slide 26 Q9 asks to "Analyze the role of container orchestration in managing complex containerized applications". The deck's orchestration content is exactly the Kubernetes block above: K8s **automates deployment, scaling, and management** (slide 7) of containerized applications, anywhere (slide 8), with the three autoscalers (slides 9-15). Anchor every orchestration answer to those lines.

---

## 4. Microservices (slides 16-21)

### 4.1 What are microservices? (slide 16)

- **Microservices is further named "Microservice Architecture"** as it represents a **software application development architecture**.
- It is used to create software systems which initiate a focus on **structuring single-function** services.
- Each can **run in an independent environment**.
- In microservice architecture **each function operates independently** and **interacts with other functions/services as required**, so **each service operates as an independent service**.

### 4.2 Microservices and SOA (slide 17)

- Microservices **obeys the rules of SOA (Service-Oriented Architecture)** as it allows the user to **create new applications and run various apps independently in a similar system**.
- In this architecture **each service operates independently** and **uses APIs and communication protocols for interaction** between them.
- It allows **as many users as needed to develop an app which can be finished in a short period of time** (fast time-to-market).

### 4.3 Types of microservices (slide 18)

There are two types:

1. **Stateless Microservices**
2. **Stateful Microservices**

### 4.4 Stateless microservices (slide 19)

- A stateless microservice **never keeps any existing data with it**.
- **Every time** you use the system, **you get a new interface in which you have to add new data**.
- It **takes a request, processes it, and sends a response back without persisting any state information**.

### 4.5 Stateful microservices (slide 20)

- A stateful microservice **always maintains a record in a database**, which makes it **easier for the user to program with it very efficiently**.
- Rather than store this state **internally**, a microservice should store **state information externally, in some type of data store**, i.e., a **relational database management system (RDBMS)** or a **NoSQL database**, etc.

### 4.6 Stateless vs stateful - comparison table

| Aspect | Stateless microservices (slide 19) | Stateful microservices (slide 20) |
|---|---|---|
| Data kept with the service | **Never keeps any existing data** | **Always maintains a record in a database** |
| What a user sees | A **new interface every time**; new data must be added again | Record available, **easier to program with efficiently** |
| Request handling | Takes a request, **processes it, sends a response without persisting any state** | State is preserved between interactions |
| Where state lives | Nowhere (not persisted) | **Externally, in a data store: RDBMS, NoSQL database, etc.** (not stored internally) |

### 4.7 Advantages and disadvantages of microservices (slide 21)

| Advantages (slide 21) | Disadvantages (slide 21) |
|---|---|
| Develop and deploy **each microservice on a different platform**, using **different programming languages and developer tools** | **Each team has to cover the whole microservice lifecycle**, so it needs **more collaboration** |
| Applications composed of microservices **scale better** - better **scalability** | **Difficult to test and monitor** because of the **complexity of the architecture** |
| **Reduces time to market** and **speeds up your CI/CD pipeline** | **Poorer performance**, as it needs to communicate (like messages, processing, etc.) |
| **Faster development cycles** (easier deployment and debugging) | **Harder to maintain the network** - it has **less fault tolerance** and **needs more load balancing**, etc. |
| **Platform and language agnostic** services | |

This two-column table is the fastest way to answer any "pros and cons of microservices" question - give both sides for balance.

---

## 5. Serverless (slides 22-25)

### 5.1 What is serverless? (slide 22)

- **Serverless is a type of cloud computing model which provides backend services on a "preowned" basis** (slide wording) - it gives the user an area to **write and execute code without any difficulties about the primary infrastructure**.
- **To execute each line of code, the cloud provider allocates compute, storage and the assets.**
- **The service provider maintains all the framework** - there is **no need to worry about backend processes**.
- For coders, there is **no need to worry about the servers**.
- **Serverless computing manages all the services, i.e.:**
  1. The **effective machine and container management**.
  2. **Hardware assigning**.
  3. **Particular tasks built into the code, like multithreading**.

Key line for exams: serverless does NOT mean no servers - it means the **provider** runs and manages them.

### 5.2 Types of serverless (slide 23)

There are mainly **two types of serverless computing**:

1. **Backend-as-a-Service (BaaS)**
2. **Function-as-a-Service (FaaS)**

### 5.3 Backend-as-a-Service (BaaS) (slide 24)

- BaaS is **basically used to evolve (develop) applications for web and mobiles**.
- It **requires a third party** so the user can **concentrate on the frontend of an app**.
- **The slide's stated best example for BaaS is AWS Lambda.**

### 5.4 Function-as-a-Service (FaaS) (slide 25)

- FaaS **allows the user to implement a little bit of code on the network edge**.
- With FaaS the user can **create a modular architecture**, which will be **more efficient and scalable without using as many resources for maintaining the backend process**.
- **The slide's stated example for FaaS is Cloudflare Workers.**

### 5.5 BaaS vs FaaS - comparison table

| Aspect | BaaS (slide 24) | FaaS (slide 25) |
|---|---|---|
| Target apps | **Web and mobile** applications | **A little bit of code**, deployed **on the network edge** |
| Who does the work | A **third party** provides the backend | The user's **functions** run as modular pieces |
| Developer focus | User **concentrates on the frontend** of an app | **Modular architecture**; no effort on maintaining backend processes |
| Outcome | Faster app development for web/mobile | **More efficient and scalable** without using as many resources |
| Slide's example | **AWS Lambda** | **Cloudflare Workers** |

---

## 6. The professor's review questions (slide 26) and exam mapping

Slide 26 lists ten questions. Here is each with where the PPT answer lives:

| # | Slide 26 question | Where the answer lives in this deck |
|---|---|---|
| 1 | Define containers in the context of virtualization | Section 2.1 (slide 3 definition) |
| 2 | Compare and contrast containers with traditional virtualization methods | Sections 2.1-2.2 (slides 3-4): isolated/controlled vs diverse environments; lightweight vs VMs. Partial support only - see Q7B note in Section 0 |
| 3 | Describe the process of creating and managing containers | Sections 2.3-2.4 (slides 5-6) - the ecosystem list is the process skeleton (end-sem **Q7A**) |
| 4 | Differentiate between containerization and virtual machine (VM) technology | Section 2.2 (slide 4): resource consumption vs VMs, lightweight, lower resource requirements (**Q7B**) |
| 5 | Demonstrate how to create a simple container using Docker | Docker is named only as an example (slide 2); **the deck shows no commands** - revise mechanics from lab material |
| 6 | Explain the steps involved in deploying applications within a containerized environment | Slide 5 ecosystem (build image -> registry -> volumes/networking) + Kubernetes deployment/scaling block (slides 7-15) (**Q7A**) |
| 7 | Provide examples of scenarios where containerization would be advantageous | PPT-anchored framework only - the deck names no industries (**Q8A**): dev/prod consistency (slide 3), efficient compute/memory distribution (slide 4), K8s on on-prem/hybrid/public cloud (slide 8), independent microservices (slides 16-17), web/mobile backends (slide 24) |
| 8 | Evaluate the scalability benefits of using containers in a virtualized environment | Sections 2.2, 3.3-3.10, 4.7, 5.4 (slides 4, 9-15, 21, 25) (**Q8B**) |
| 9 | Analyze the role of container orchestration in managing complex containerized applications | Section 3.11 (slides 7-15): K8s automates deployment/scaling/management; three autoscalers |
| 10 | Compare the security implications of containers versus traditional virtual machines | **Not covered in this deck** - no slide addresses security; say so and answer from course/security material if asked |

---

## 7. Common exam mistakes (Unit 4, PPT scope)

1. Writing "Docker and Kubernetes are containers" - they are container **tools** (slide 2 lists them as examples); a **container** is a unit of software packaging code with its dependencies (slide 3).
2. Dropping the exact definition words: *packages code with its required dependencies*, *isolated, controlled environment*, *predictable, repeatable* (slide 3).
3. Claiming containers are heavy like VMs - slide 4 says the opposite: **comparatively lightweight, lower resource requirements, efficient CPU/memory consumption vs VMs**.
4. Forgetting the four ecosystem elements (slide 5): **building images, registries/repositories, data volumes, integrated networking** - these four are the Q7A skeleton.
5. Confusing the three autoscalers' targets: **HPA = number of pods; VPA = CPU/memory limits of a pod type; Cluster Autoscaler = utilization/metrics-driven (adds a node when pods are pending, per the slide 14 diagram)**.
6. Forgetting the HPA control loop runs **every 15 seconds** (slide 10).
7. Mixing up the VPA fields: **scale = maximum number of pods of that type**; **target utilization = percentage of resource utilization relative to the limit** (slide 13).
8. Misreading the VPA example: pods at 10% CPU with target utilization 10% are scaled **up to the maximum allowed (100%)** (slide 13).
9. Saying microservices **are** SOA - slide 17 says they **obey the rules of SOA**.
10. Swapping stateless/stateful behavior: **stateless never keeps data and returns a fresh interface every time; stateful maintains records externally in an RDBMS/NoSQL data store** (slides 19-20).
11. Listing only advantages of microservices - slide 21 pairs them with disadvantages (more collaboration, hard to test/monitor, poorer performance, harder network maintenance/less fault tolerance/more load balancing). Give BOTH sides.
12. Writing "serverless means there are no servers" - slide 22: the **provider maintains all the framework** (machine/container management, hardware assigning, tasks like multithreading); you simply stop worrying about servers.
13. Swapping the slide's examples: slide 24 gives **AWS Lambda for BaaS** and slide 25 gives **Cloudflare Workers for FaaS** - quote the deck as marked, and describe each type by its role (BaaS = web/mobile backends, frontend focus; FaaS = small code at the network edge, modular architecture).
14. Forgetting that Kubernetes = **K8s**, is **open source**, and automates **deployment, scaling, and management** (slide 7) - the three verbs.
15. In Q8A-style answers, inventing industry case studies that are not in the deck - anchor your scenarios to slides 3, 4, 8, 16-17 and 24 instead, and note the deck names no industries.
16. Saying the Cluster Autoscaler only "adds pods" - the slide 14 diagram shows the full chain: **pending pods -> autoscaler requests node -> node provisioned -> pods scheduled**.
17. Confusing replication controller vs deployment (slide 11): replication controller = logical group of pods **created together and treated as a single unit**; deployment = logical group of pods **created as one or more pods**.
18. Adding Docker commands or YAML to PPT-based answers - the deck contains none; if you add mechanics, label them as lab knowledge, not slide content.

---

## 8. Rapid revision

### 8.1 One-line definitions (PPT scope)

| Term | Slide definition |
|---|---|
| Container | Unit of software packaging code with its required dependencies to run in an isolated, controlled environment (slide 3) |
| Container benefit | Efficient compute/memory distribution and consumption vs VMs; lightweight, lower resource requirements (slide 4) |
| Container ecosystem | Building images; registries/repositories; data volumes for persistence; integrated networking (slide 5) |
| CARS outcomes | Cost efficiency, agility, reliability, scalability using containers (slides 2, 6) |
| Kubernetes (K8s) | Open-source system automating deployment, scaling, and management of containerized applications (slide 7) |
| Run K8s anywhere | On-premises, hybrid, or public cloud; move workloads where it matters (slide 8) |
| Autoscaling | Automatically adjusting the number of pods based on current demand and resource availability (slide 9) |
| HPA | Automatic scaling of the NUMBER of pods in a replication controller or deployment; loop every 15 seconds (slides 10-11) |
| Replication controller | Logical group of pods created together and treated as a single unit (slide 11) |
| Deployment | Logical group of pods created as one or more pods (slide 11) |
| VPA | Automatic scaling of CPU and memory resource limits of a pod type; scale + target utilization fields (slides 12-13) |
| Cluster Autoscaler | Scales based on observed resource utilization and user-defined metrics (e.g., CPU in a namespace); pending pods trigger node provisioning (slides 14-15) |
| Microservices / Microservice Architecture | Development architecture structuring single-function services that run independently and interact as required (slide 16) |
| SOA relation | Microservices obey the rules of SOA; services use APIs and communication protocols (slide 17) |
| Stateless microservice | Never keeps data; request -> process -> respond without persisting state (slide 19) |
| Stateful microservice | Maintains records; stores state externally in an RDBMS/NoSQL data store (slide 20) |
| Microservices pros | Polyglot platforms/tools, better scalability, lower time to market, faster CI/CD, easier debugging, language agnostic (slide 21) |
| Microservices cons | More collaboration, hard to test/monitor, poorer performance (messaging), network maintenance/less fault tolerance/more load balancing (slide 21) |
| Serverless | Cloud computing model providing backend services; write and execute code without worrying about infrastructure; provider maintains the framework (slide 22) |
| Serverless manages | Machine/container management, hardware assigning, in-code tasks like multithreading (slide 22) |
| BaaS | Backend services for web/mobile apps via a third party; user focuses on the frontend; slide example: AWS Lambda (slide 24) |
| FaaS | Implement a little code on the network edge; modular, efficient, scalable architecture; slide example: Cloudflare Workers (slide 25) |

### 8.2 Mnemonics

- **CARS** = the four container outcomes: **C**ost efficiency, **A**gility, **R**eliability, **S**calability (slides 2, 6).
- Ecosystem: **"Build, Registry, Volume, Network"** = images, registries/repositories, data volumes, integrated networking (slide 5).
- Autoscalers: **"H-V-C: Horizontal = how MANY pods, Vertical = how BIG pods, Cluster = the whole CLUSTER"** (slides 9-15).
- HPA loop: **"Query -> Calculate -> Scale, every 15 seconds"** (slide 10).
- Cluster Autoscaler chain: **"Pending -> Request -> Provision -> Schedule"** (slide 14).
- K8s anywhere: **"O-H-P"** = On-premises, Hybrid, Public cloud (slide 8).
- K8s verbs: **"Deploy, Scale, Manage"** (slide 7).
- Serverless types: **"B before F: Backend then Function"** (slide 23).

### 8.3 Quick-reference sheet (the deck shows no commands or YAML - this block is a memory sheet of its lists)

```text
UNIT IV MAP (26 slides)
1  Title            2  Syllabus (3 blocks, 9 hours)
3-6 Containers: definition | benefits | ecosystem | create/manage + CARS
7-15 Kubernetes: K8s intro | anywhere | autoscaling + 3 types
     HPA (slides 10-11): metrics -> replicas, every 15 s
     VPA (slides 12-13): CPU/mem limits, scale + target fields
     Cluster Autoscaler (slides 14-15): pending pods -> new node
16-21 Microservices: definition | SOA | types | stateless | stateful | pros/cons
22-25 Serverless: definition | BaaS, FaaS | BaaS (Lambda per slide) | FaaS (Cloudflare Workers)
26  Review questions (10)

HPA loop:      1 Query Metrics Server -> 2 Calculate replicas -> 3 Scale
               (control loop every 15 seconds; pods pod-1..pod-N)
VPA fields:    scale = max pods of type | target utilization = % of limit
Cluster:       pods pending -> autoscaler requests node -> node provisioned
               -> pods scheduled; scales on utilization + user metrics
Stateless:     no data kept; new interface each use
Stateful:      state EXTERNAL: RDBMS / NoSQL
BaaS vs FaaS:  web-mobile backends, frontend focus  |  edge code, modular
```

---

## 9. Practice questions

### 9.1 MCQs

1. A container is a unit of software that packages code with:
   - A) its required dependencies
   - B) a full guest operating system
   - C) the host kernel configuration
   - D) a hypervisor

2. Per the deck, a container will always:
   - A) start up and run code the same way regardless of the machine
   - B) behave differently on each machine
   - C) need recompilation per host
   - D) share state with other containers

3. Compared to virtual machines, containers are:
   - A) heavier with more resource requirements
   - B) comparatively lightweight with lower resource requirements
   - C) slower to distribute compute
   - D) unable to limit memory

4. Which is NOT one of the slide 5 ecosystem elements?
   - A) building container images
   - B) storing images in registries and repositories
   - C) persistence through data volumes
   - D) manual per-server installation

5. Kubernetes is also known as:
   - A) K9s
   - B) K8s
   - C) Kube-S
   - D) KTS

6. Kubernetes automates:
   - A) only deployment
   - B) deployment, scaling, and management of containerized applications
   - C) only monitoring
   - D) hardware provisioning

7. Kubernetes can run on:
   - A) public cloud only
   - B) on-premises only
   - C) on-premises, hybrid, or public cloud
   - D) laptops only

8. How many types of autoscaling does the deck list for Kubernetes?
   - A) 2
   - B) 3
   - C) 4
   - D) 5

9. The HPA control loop is executed every:
   - A) 5 seconds
   - B) 15 seconds
   - C) 60 seconds
   - D) 15 minutes

10. HPA scales:
    - A) the number of pods in a replication controller or deployment
    - B) CPU limits of a pod type
    - C) the number of clusters
    - D) node disk size

11. In a VPA, the "target utilization" field determines:
    - A) the maximum number of pods of that type
    - B) the percentage of resource utilization relative to the limit
    - C) the node count
    - D) the namespace quota

12. Microservices obey the rules of:
    - A) monolithic architecture
    - B) SOA (Service-Oriented Architecture)
    - C) client-server architecture
    - D) peer-to-peer architecture

13. A stateless microservice:
    - A) always stores records in an RDBMS
    - B) never keeps existing data; request -> process -> respond without persisting state
    - C) stores state internally
    - D) requires a NoSQL database

14. The slide's stated example of FaaS is:
    - A) AWS Lambda
    - B) Cloudflare Workers
    - C) Azure Blob Storage
    - D) Google Sheets

15. Serverless computing manages all the services EXCEPT:
    - A) machine and container management
    - B) hardware assigning
    - C) in-code tasks like multithreading
    - D) writing the business logic for you

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | A | Slide 3: "packages code with its required dependencies" |
| 2 | A | Slide 3: same startup/behavior on any machine |
| 3 | B | Slide 4: lightweight, lower resource requirements vs VMs |
| 4 | D | Slide 5 lists images, registries/repositories, volumes, networking |
| 5 | B | Slide 7: "also known as K8s" |
| 6 | B | Slide 7: deployment + scaling + management |
| 7 | C | Slide 8: on-premises, hybrid, or public cloud |
| 8 | B | Slide 9: HPA, VPA, Cluster Autoscaler |
| 9 | B | Slide 10: "executed every 15 seconds" |
| 10 | A | Slide 11: number of pods in replication controller/deployment |
| 11 | B | Slide 13: % of resource utilization relative to the limit |
| 12 | B | Slide 17: obeys the rules of SOA |
| 13 | B | Slide 19: never keeps data, no persisted state |
| 14 | B | Slide 25: FaaS example is Cloudflare Workers (Lambda is the slide's BaaS example) |
| 15 | D | Slide 22 lists A-C; writing your business logic stays with you |

### 9.2 Short-answer questions (with answers)

**S1. Define a container (slide 3).**  
A unit of software that packages code with its required dependencies to run in an isolated, controlled environment; it runs predictably and repeatably, and always starts and runs code the same way regardless of the machine.

**S2. List any three benefits of containerization (slide 4).**  
Efficient distribution of compute power and memory; efficient consumption of resources such as CPU and memory compared to VMs; lightweight with lower resource requirements.

**S3. What is Kubernetes and what does it automate? (slide 7).**  
Kubernetes (K8s) is an open-source system for automating deployment, scaling, and management of containerized applications.

**S4. Name the three types of autoscaling in Kubernetes (slide 9).**  
Horizontal Pod Autoscaler (HPA), Vertical Pod Autoscaler (VPA), and Cluster Autoscaler.

**S5. Differentiate stateless and stateful microservices (slides 19-20).**  
Stateless never keeps existing data - it takes a request, processes it, responds, and persists no state (fresh interface every use). Stateful maintains records and stores state externally in a data store such as an RDBMS or NoSQL database.

**S6. Define serverless computing (slide 22).**  
A cloud computing model that provides backend services so users can write and execute code without worrying about the primary infrastructure; the provider allocates compute/storage per execution and maintains the framework (machine/container management, hardware assigning, in-code tasks like multithreading).

**S7. What does serverless computing manage on the coder's behalf? (slide 22).**  
Effective machine and container management; hardware assigning; particular tasks built into the code like multithreading.

**S8. Give two advantages and two disadvantages of microservices (slide 21).**  
Advantages: each microservice can use a different platform/language/toolset; better scalability (also: reduced time to market, faster CI/CD, easier debugging, language agnostic). Disadvantages: needs more collaboration across the whole lifecycle; difficult to test and monitor due to architectural complexity (also: poorer performance from messaging; harder network maintenance with less fault tolerance and more load balancing).

### 9.3 Long-answer questions (with answer pointers)

**Q1 (end-sem Q7A). Describe the process of creating and managing containers, covering building, packaging, and deploying.**  
**Answer pointers:** Start with the slide 3 definition (package code + dependencies; isolated, controlled; predictable/repeatable across dev and production). Present the slide 5 ecosystem as the process skeleton: (1) build the container image (code + dependencies packaged), (2) store the image in registries/repositories for distribution, (3) attach data volumes for persistence, (4) use integrated networking to connect containers. Then cover "managing" with the Kubernetes block: K8s automates deployment, scaling, management (slide 7), anywhere on on-prem/hybrid/public cloud (slide 8), with autoscaling adjusting pods to demand (slide 9). Close with the CARS outcomes (slides 2, 6). State honestly that the deck shows no CLI commands - mechanics beyond this framework come from lab work.

---

**Q2 (end-sem Q7B). Differentiate containerization from VM technology and explain the benefits of container images.**  
**Answer pointers:** The deck contains no point-by-point images-vs-images table - say so, then give what it does provide. Containers: unit of software packaging code + dependencies (slide 3); lightweight, lower resource requirements; efficient CPU/memory consumption **compared to virtual machines** (slide 4); same behavior on every machine. VMs appear in the deck only as the comparison baseline for resource consumption. Benefits of the image pipeline: images are built once and stored in registries/repositories (slide 5), which is what makes execution predictable and repeatable across diverse development and production environments (slide 3). If the paper insists on a table, build it from these PPT points only (packaging scope, resource footprint, portability/predictability) and mark any extra rows as outside-the-deck knowledge.

---

**Q3 (end-sem Q8A). Provide examples of scenarios where containerization would be advantageous (any two).**  
**Answer pointers:** The deck asks this (slide 26 Q7) but names no industries - anchor each scenario to a slide. Scenario 1: inconsistent environments - an app must run identically across diverse development and production environments; containers remove that uncertainty (slide 3). Scenario 2: constrained resources - fleets need efficient distribution and consumption of compute/memory, where containers beat VM options (slide 4). Scenario 3: multi-cloud portability - workloads must move across on-premises, hybrid, and public cloud (slide 8). Scenario 4: independently deployable functions structured as single-function microservices (slides 16-17). Scenario 5: web/mobile apps that need third-party backends so developers focus on the frontend (slide 24). Pick any two and tie each to its slide.

---

**Q4 (end-sem Q8B). Evaluate how containers contribute to scalability and resource efficiency.**  
**Answer pointers:** Resource efficiency first: containers distribute compute power and memory efficiently and consume less CPU/memory than VMs, being lightweight (slide 4). Then the scaling machinery: autoscaling adjusts pod counts to demand - up when too few pods, down when too many (slide 9). HPA scales the NUMBER of pods via a 15-second metrics loop (slides 10-11); VPA scales the CPU/memory LIMITS of a pod type using scale and target-utilization fields - the 10%-CPU example scales up to the 100% limit (slides 12-13); the Cluster Autoscaler reacts to pending pods by provisioning a node and scales on utilization/user-defined metrics such as CPU in a namespace (slides 14-15). Add architecture-level scaling: microservices scale better and speed CI/CD (slide 21); FaaS is "more efficient and scalable without using as many resources" (slide 25). Conclude with CARS (slide 6).

---

**Q5. Explain the three types of autoscaling in Kubernetes with their mechanisms (slides 9-15).**  
**Answer pointers:** Define autoscaling (slide 9). HPA: scales pod count of a replication controller/deployment; Metrics Server query -> replica calculation -> scale, every 15 seconds; HPA state managed as a separate Kubernetes resource (slides 10-11). VPA: scales CPU/memory limits of a pod type; scale = max pods of type, target utilization = % of limit; recommendations from utilization metrics; the 10%->100% example (slides 12-13). Cluster Autoscaler: pending pods -> node request -> node provisioned -> pods scheduled; scales on observed utilization and user-defined metrics (e.g., CPU in a namespace) (slides 14-15). Finish with the three-row comparison table (Section 3.10).

---

**Q6. Explain the microservices architecture, its SOA relation, and its types (slides 16-20).**  
**Answer pointers:** Definition: "Microservice Architecture" - structuring single-function services that run in independent environments and interact as required (slide 16). SOA: microservices obey SOA rules; services interact via APIs and communication protocols; apps can be finished in a short period (slide 17). Types: stateless (never keeps data; request -> process -> respond; new interface each use) vs stateful (maintains records; state stored externally in RDBMS/NoSQL) (slides 18-20).

---

**Q7. Discuss the advantages and disadvantages of microservices (slide 21).**  
**Answer pointers:** Use the two-column table: advantages - per-service platforms/languages/tools, better scalability, reduced time to market and faster CI/CD, faster development cycles (easier deployment and debugging), platform/language agnostic; disadvantages - whole-lifecycle ownership needs more collaboration, testing/monitoring difficulty from architectural complexity, poorer performance due to messaging/processing overhead, harder network maintenance with less fault tolerance and more load balancing. Always give both sides.

---

**Q8. Explain serverless computing and differentiate BaaS from FaaS with examples (slides 22-25).**  
**Answer pointers:** Definition: cloud model providing backend services; write/execute code without infrastructure worries; provider allocates compute/storage per execution and maintains the framework (machine/container management, hardware assigning, multithreading-type tasks) (slide 22). Types: BaaS and FaaS (slide 23). BaaS: for web/mobile apps; a third party runs the backend so the user concentrates on the frontend; slide's example: AWS Lambda (slide 24). FaaS: run a little code at the network edge; modular, efficient, scalable architecture without heavy backend maintenance; slide's example: Cloudflare Workers (slide 25). Note for the examiner: quote the slide's example mapping as printed.

---

## 10. Glossary (PPT scope)

| Term | Meaning |
|---|---|
| Container | Unit of software packaging code + required dependencies; runs isolated, controlled, predictably, repeatably |
| Container image | The built, packaged artifact of code + dependencies (slide 5) |
| Registry / repository | Where built container images are stored (slide 5) |
| Data volume | Mechanism for persisting data beyond a container's life (slide 5) |
| Integrated networking | Networking solutions bundled with the container ecosystem (slide 5) |
| Kubernetes (K8s) | Open-source system automating deployment, scaling, and management of containerized applications |
| Container orchestration | Automating deployment/scaling/management of containers (the deck's Kubernetes block) |
| Pod | The unit whose count autoscaling adjusts (slides 9-11) |
| Autoscaling | Automatic pod-count adjustment based on demand and resource availability |
| HPA | Horizontal Pod Autoscaler - scales the number of pods; 15-second control loop |
| Metrics Server | Component the HPA queries for metrics (slide 10 diagram) |
| Replication controller | Logical group of pods created together, treated as a single unit |
| Deployment | Logical group of pods created as one or more pods |
| VPA | Vertical Pod Autoscaler - scales CPU/memory limits of a pod type; scale + target utilization fields |
| Cluster Autoscaler | Scales on observed utilization and user-defined metrics; provisions nodes for pending pods |
| Namespace | Scope in which the Cluster Autoscaler watches metrics such as CPU utilization (slide 15) |
| Microservices / Microservice Architecture | Development architecture of independent single-function services interacting as required |
| SOA | Service-Oriented Architecture, whose rules microservices obey |
| Stateless microservice | Service that persists no state; fresh interface every use |
| Stateful microservice | Service that maintains records; stores state externally (RDBMS/NoSQL) |
| RDBMS / NoSQL | Relational / non-relational external data stores for stateful services |
| Serverless | Cloud model where the provider runs the backend; you write and execute code only |
| BaaS | Backend-as-a-Service - third-party backends for web/mobile apps; frontend focus |
| FaaS | Function-as-a-Service - small code at the network edge; modular, scalable |
| CI/CD pipeline | Continuous integration/delivery flow that microservices speed up (slide 21) |
| Time to market | How fast an app reaches users; reduced by microservices (slide 21) |

---

## 11. Unit 4 checklist (PPT scope)

- [ ] Quote the container definition: code + required dependencies, isolated and controlled, predictable and repeatable (slide 3).
- [ ] List the slide 4 benefits: efficient compute/memory distribution, efficient consumption vs VMs, lightweight.
- [ ] Recite the four ecosystem elements: build images, registries/repositories, data volumes, integrated networking (slide 5).
- [ ] Expand CARS: cost efficiency, agility, reliability, scalability (slides 2, 6).
- [ ] Define Kubernetes/K8s and its three verbs: deployment, scaling, management (slide 7).
- [ ] State the run-anywhere trio: on-premises, hybrid, public cloud (slide 8).
- [ ] Define autoscaling and name the three types (slide 9).
- [ ] Walk the HPA loop: query Metrics Server -> calculate replicas -> scale, every 15 seconds (slides 10-11).
- [ ] Define replication controller vs deployment (slide 11).
- [ ] State both VPA fields and reproduce the 10% -> 100% example (slide 13).
- [ ] Walk the Cluster Autoscaler chain: pending -> request -> provision -> schedule (slides 14-15).
- [ ] Compare all three autoscalers in one table (Section 3.10).
- [ ] Define microservices, their SOA relation, and APIs/protocols for interaction (slides 16-17).
- [ ] Contrast stateless vs stateful microservices, including external RDBMS/NoSQL state (slides 18-20).
- [ ] Give BOTH advantages and disadvantages of microservices (slide 21).
- [ ] Define serverless and list the three things it manages (slide 22).
- [ ] Differentiate BaaS and FaaS with the slide's examples (Lambda for BaaS, Cloudflare Workers for FaaS) (slides 23-25).
- [ ] Know which review questions the deck does NOT fully support: Docker commands (Q5) and containers-vs-VM security (Q10).
- [ ] Map slide 26's questions to end-sem Q7A/Q7B/Q8A/Q8B (Section 6).

---

**Next:** say **"unit 5 ppt"** to build the Unit 5 notes the same way from the professor's deck.
