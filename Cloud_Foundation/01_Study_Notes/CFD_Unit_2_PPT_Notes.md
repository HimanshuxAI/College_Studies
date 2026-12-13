# Unit 2: Cloud Deployment Technologies and Service Management (PPT-based notes)

**Course:** 23CSE3014 - Cloud Foundation and Deployment  
**Unit:** II - Cloud Deployment Technologies and Service Management (8 hours) | **CO2**  
**Source:** `Unit II .pptx` (72 slides) ONLY - OCR-reconstructed from the professor's slides.

> **Note:** This version deliberately follows the PPT only. The deck is image-heavy; diagram slides (4, 5, 8, 13, 16-19, 23, 26-27, 36, 58-62, 68-69) were recovered by OCR and a few diagram labels are approximations. The professor's 18 review questions (slide 72) are folded into the practice section; questions the deck does not teach are flagged so you know to supplement them.

---

## 0. How to use these notes

1. Sections 1-2 = the "Bare Metal to Serverless" block (slides 3-13): the four technology options and the FaaS/PaaS comparison.
2. Sections 3-5 = the **IaC block** (slides 14-50): CloudFormation in depth, then Ansible vs Terraform with the two code examples.
3. Section 6 = choosing a CSP to fit business needs (slides 51-53) - this is where SLAs and CSP lock-in appear.
4. Sections 7-8 = provisioning, scaling, and the economics (slides 54-69): traditional vs cloud table, auto scaling, right-sizing, tagging, reserved instances.
5. Section 9 = storage types: EBS vs S3 vs EFS (slides 70-71).
6. Use Sections 10-14 for revision and practice.

### End-sem CO2 question coverage (checked against this PPT)

| End-sem question | Covered in this deck? | Where / what to do |
|---|---|---|
| **Q3A - Minimising demand-spike costs** | YES (strong support) | Build the framework from slides 57-66: auto scaling out/in on CloudWatch metrics (scale in when demand subsides to save money), Elastic Load Balancing, right-sizing underutilized instances, Reserved Instances for the steady baseline, pay-per-use billing. Framework given in Long Answer Q8. |
| **Q3B - Spot instances** | **NO - not covered** | The deck never mentions Spot instances. Closest PPT topics: RI vs On-Demand usage balancing (slide 66) and pay-per-use (slide 52). Supplement Spot pricing/interruption behaviour from other sources before the exam. |
| **Q4A - Data-centre physical security** | **NO - not covered** | The deck teaches no physical-security controls (no CCTV/biometrics/power/cooling content). Closest: the Security characteristic of slide 53 (confidentiality, integrity, availability, compliance certifications) and the "Data Center Control" row of slide 56. Supplement separately. |
| **Q4B - Compliance frameworks** | PARTIAL only | Slide 53 says providers "offer various compliance certifications to ensure that their services adhere to industry standards and regulations" and slide 51 asks "Do they follow Cloud security measures?" - but no framework is named (no ISO/SOC/GDPR detail). Quote the slide's sentence, then supplement framework names from other sources. |

---

## 1. Cloud deployment technology - the NIST baseline and the big picture (slides 1-5)

### 1.1 The NIST starting point (slide 3)

Cloud deployment is traditionally defined in terms of **service models** and **deployment models**. The "classic" definition comes from **NIST Special Publication 800-145**, which defines:

- **Three service models:** Infrastructure as a Service (IaaS), Platform as a Service (PaaS), Software as a Service (SaaS)
- **Four deployment models:** Private cloud, Community cloud, Public cloud, Hybrid cloud

### 1.2 The strategic-tactical picture (slide 4 - OCR-reconstructed diagram)

The slide stacks three layers that connect business intent to technology choice:

| Layer | Options | Nature |
|---|---|---|
| Cloud Deployment Model | {Public, Private, Hybrid, Multi} | **Strategic** |
| Service Model | {IaaS, PaaS, SaaS} | (middle layer) |
| Cloud Deployment Technologies | {Bare Metal -> Serverless} | **Tactical** |

Reading of the diagram: service models may be deployed in several forms (deployment models); workloads and services are implemented in the cloud using cloud deployment technologies.

### 1.3 The service-model stack (slide 5 - OCR-reconstructed diagram)

The "Definition of Cloud Deployment Technologies" slide draws the provider stack from base to top:

- **Infrastructure as a Service (IaaS)** - the base layer
- **Platform as a Service (PaaS)**
- **Container-as-a-Service (CaaS)**
- **FaaS/Serverless** - the top layer

### 1.4 Four technology options (slide 6)

Currently there are **four technology options: bare metal, VMs, unikernels, and containers.**

- **Unikernels**, while viable, apply to a **narrow set of data-centre use cases** and have **not attained wide adoption**.
- Cloud service providers offer the other three options (bare metal, VMs, containers) in various service models: **IaaS, CaaS (Container as a Service), PaaS, FaaS/Serverless**.

---

## 2. The deployment technologies in detail (slides 7-13)

### 2.1 Bare metal (slides 7-8)

- A **"bare-metal server" is a high-performance cloud server composed of a single-tenant physical server.**
- The operating system can be installed **directly on the server without the use of a hypervisor**, **eliminating layers and delivering better performance**.
- These servers may run any amount of work for the customer, or may have multiple simultaneous users, but they are **dedicated entirely to the customer**.
- Slide 8 contrasts a bare-metal server **with a hypervisor** (hypervisor between hardware and OS/VMs) and **without a hypervisor** (OS directly on the server). [slide 8: diagram - OCR unclear; reconstructed from the slide title and slide 7 text]

### 2.2 Virtual machines - VMs (slide 9)

- VMs utilize software such as **hypervisors** to enable **multiple servers to operate on the same physical system**.
- The **hypervisor** is a software component that allows multiple **"guest" VMs** to be installed and run **while maintaining isolation**. Each VM has its **own operating system, kernel, and allocation of resources** (e.g., CPU and memory).
- VMs enable cloud customers to run multiple servers on a single physical computer, thereby **maximizing utilization of resources and reducing cost**.

### 2.3 Unikernels (slide 10)

- Unikernels reduce the **server footprint** needed to support applications.
- They are **specialized, single-purpose machine images** constructed using a **dedicated kernel with only the libraries needed** to run the application.
- The kernel architecture was originally introduced as **MirageOS**.
- Unikernels are built by **compiling high-level languages directly into specialized machine images** that run directly on a hypervisor, such as **Xen**, or on bare metal.
- **Minimal overhead and very fast startup - sometimes in milliseconds.** That makes them:
  - **faster than containers**, which usually take at least a few seconds to spin up, and
  - **much faster than VMs**, which can take minutes.
- Some consider unikernels **more secure due to their smaller attack surface**.

### 2.4 Containers (slide 11)

- Containers are **NOT a virtualization technology**; they are a **standard way of packaging code, configuration, and dependencies into a single deployable image**.
- This makes the image **portable across different operating systems** and enables it to run in an **isolated working environment**.
- Isolation makes it possible to run **many containers on a single bare-metal or VM** without interference between them - reducing the number of compute instances needed.
- Containers with different base OS can run on the same server that may run a different operating system.
- **All containers on a host share the same kernel**, and that kernel manages service isolation such as separate process lists, users, or network interfaces.

### 2.5 FaaS / Serverless (slide 12)

**FaaS and Serverless computing are synonymous.** FaaS/Serverless enables customers to run server-side software in **ephemeral, stateless containers** without the need to manage the underlying servers.

Basic characteristics (learn all three):

1. **Event-based architecture** - code runs in response to some event; the code may initiate other events, which could trigger further code to run.
2. **The unit of deployment is the code and configuration** to run in a managed environment.
3. **Functions running in FaaS are stateless.**

The FaaS/Serverless solution **monitors load and automatically scales the underlying infrastructure** to satisfy demand. Customers must be aware that **providers place limits on the resources available to functions, processing time, and concurrency of event processing** - these constraints must be assessed to ensure the user experience is not degraded.

### 2.6 FaaS/Serverless vs PaaS (slide 13 - OCR-reconstructed table)

| Aspect | FaaS/Serverless | PaaS |
|---|---|---|
| Developer focus - scaling | Environment **automatically scales** to satisfy requests | Scaling **requires planning and configuration** |
| Cost | **Better control over cost** | **Limited control over cost** |
| Execution | Application is **executed when called** | Application **constantly running** |
| Development environment | **Limited control** over application development environment | **Better control** over application development environment |

---

## 3. Infrastructure as Code - the motivation (slide 14)

- As of now, we have deployed many resources in AWS, **but manually**.
- It becomes difficult to reproduce the same set of resources:
  - in a **different region**,
  - in a **different AWS account**.
- "Wouldn't it be great, if all our infrastructure was... **code**?"
- That code would be **deployed and create / update / delete our infrastructure**.

---

## 4. AWS CloudFormation (slides 15-39)

### 4.1 What is CloudFormation? (slide 15)

- Helps you **model and set up your AWS resources**, so that you can spend less time managing those resources and more time focusing on your **applications that run in AWS**.
- **What we do:** just create a **template (file)** that describes all the AWS resources that you want.
- **What CloudFormation does:** takes care of **provisioning and configuring** those resources for you.

### 4.2 The four benefit slides (slides 16-19)

| Benefit (slide) | Points |
|---|---|
| **Templated resource provisioning** (16) | Create templates to describe the AWS resources used to run your application; provision **identical copies of a stack** |
| **Infrastructure as code** (17) | Templates can be **stored in a source control system**; **track all changes** made to your infrastructure stack; **modify and update resources in a controlled and predictable way** |
| **Declarative and flexible** (18) | Just **choose the resources and configurations** you need; **customize your template through parameters** |
| **Easy to use** (19) | Access through **console, CLI, or SDKs**; start with one of the many **sample templates**; integrate with your **development and management tools** |

### 4.3 How CloudFormation helps (slides 20-22)

- **Simplify infrastructure management** (slide 20): when you use that template to create an AWS CloudFormation **stack**, CloudFormation provisions the **EC2, S3 buckets, RDS etc.** After the stack has been successfully created, your AWS resources are up and running. **You can delete the stack just as easily, which deletes all the resources in the stack.**
- **Quickly replicate your infrastructure** (slide 21): reuse your template to set up resources **consistently and repeatedly in different regions**.
- **Easily control and track changes** (slide 21): use a **version control system** with your templates so you know exactly **what changes were made, who made them, and when**. To reverse changes, use a **previous version of your template**.
- Summary (slide 22): create templates of the infrastructure and applications you want to run on AWS; CloudFormation **automatically provisions the required AWS resources and their relationships** from the templates; easily **version, replicate, or update** infrastructure and applications using the templates; **integrates with other development, CI/CD, and management tools**.

### 4.4 Common use cases (slide 23)

Stack replication | Infrastructure scale-out | Blue/green deployments | Infrastructure as code

### 4.5 Pricing (slide 24)

- **No additional charge for CloudFormation** itself.
- Customers pay **only for the AWS resources** (e.g., EC2 instances, EBS volumes, RDS instances etc.) that are created using CloudFormation.

### 4.6 Supported services (slide 25)

CloudFormation supports a wide range of AWS services, including: Auto Scaling, Amazon Kinesis, Amazon CloudFront, AWS OpsWorks, AWS CloudTrail, Amazon RDS, Amazon CloudWatch, Amazon Redshift, Amazon DynamoDB, Amazon Route 53, Amazon EC2, Amazon S3, AWS Elastic Beanstalk, Amazon SNS, Amazon ElastiCache, Amazon SQS, Elastic Load Balancing, Amazon VPC, AWS Identity and Access Management (IAM).

### 4.7 Terminology and basics (slides 26-27)

- Terminology chips (slide 26): **Stacks, Templates, Parameters, Policies**.
- **Template** (slide 27): a **JSON or YAML formatted text file** which is a **blueprint of your AWS resources**.
- **Stack** (slide 27): in CloudFormation you **manage resources as a single unit called a Stack**; all resources in a stack are defined by the stack's template.
- Flow shown (slide 27): 1) create or use an existing template -> 2) save locally / in S3 bucket -> 3) create a stack based on your template -> CloudFormation **configures your stack resources**.

### 4.8 The CF template (slide 28)

- A template is a **JSON or YAML formatted text file that describes what resources are contained in the Stack**. It contains information about **each resource, its configuration, and how it may be connected or dependent on other resources**.
- A template can be developed using two methods:
  1. **UI Designer** (drag-and-drop; not the preferred method),
  2. **Script format - JSON/YAML editor**.

### 4.9 YAML basics (slides 29-30)

YAML rules (slide 29):

- YAML is **case sensitive**.
- Files should have **.yaml** as the extension.
- YAML **does not allow tabs**; **spaces** are used instead.
- **Conventional Block Format:** uses **hyphen + space** to begin a new item in a specified list.
- **Inline Format:** delimited with **comma and space**.
- **Folded Text:** converts newlines to spaces and removes the leading whitespace.

Synopsis of basic elements (slide 30):

- Comments begin with the **(#)** character.
- **Indentation of whitespace denotes structure**; tabs are not valid indentation.
- **List members** are denoted by a leading **hyphen (-)**, or enclosed in **square brackets** separated by commas.
- **Multiple documents** in a single stream are separated with **3 hyphens (---)**.
- **Repeated nodes**: initially denoted by an **ampersand (&)** (anchor) and later by an **asterisk (*)** (reference).
- YAML always requires **colons and commas used as list separators followed by space** with scalar values.
- Nodes should be labelled with an **exclamation mark (!) or double exclamation mark (!!)**, followed by a string which can be expanded into a URI or URL.

### 4.10 CF template sections (slides 31-32, 39)

| Section | Required? | Purpose (slide wording) |
|---|---|---|
| **AWSTemplateFormatVersion** | optional | Identifies the capabilities of the template. The **latest template format version is 2010-09-09** and is currently the **only valid value** |
| **Description** | optional | Describes the purpose and use case of this particular template |
| **Metadata** | optional | Describes each resource used in the template; some CloudFormation features retrieve settings or configuration information you define from the Metadata section |
| **Parameters** | optional | Section to **customize your templates**; enables you to input custom values each time you create or update a stack |
| **Mappings** | optional | **Matches a key to a corresponding set of named values** |
| **Conditions** | optional | Statements that define **when a resource is created or when a property is defined** (e.g., compare whether a value equals another value and conditionally create resources) |
| **Transform** | optional | Set of transforms (appears in the slide 39 skeleton) |
| **Resources** | **REQUIRED** | The **only mandatory section**; contains the AWS resources to be created and configured |
| **Outputs** | optional | Set of outputs (appears in the slide 39 skeleton) |

Template skeleton in YAML (slide 39):

```yaml
AWSTemplateFormatVersion: "version date"
Description: String
Metadata: template metadata
Parameters: set of parameters
Mappings: set of mappings
Conditions: set of conditions
Transform: set of transforms
Resources: set of resources
Outputs: set of outputs
```

### 4.11 CloudFormation Resources (slides 33-34)

- Resources are the **core of your CloudFormation template (MANDATORY)**.
- They represent the different **AWS components that will be created and configured**.
- Resources are declared and **can reference each other**.
- CloudFormation has **over 224 types of resources**.
- **AWS resource type identifiers are of the form: `AWS::aws-service-name::data-type-name`** - e.g., `AWS::EC2::Instance` declares an EC2 instance.
- In the Resources section (slide 34):
  - **Logical ID:** logical name of the resource, used **inside the template** to refer to other parts of the template.
  - **Type:** identifies the type of resource you are declaring (e.g., `AWS::EC2::Instance`).

### 4.12 Steps to be followed (slide 35)

1. Create or use an existing template.
2. Upload a template to CloudFormation.
3. Specify parameter values.
4. Set up policies, tags or notification options.
5. Review and create.

### 4.13 Application deployment as code (slide 36 - OCR-reconstructed diagram)

Two tracks shown side by side:

- **Infrastructure Provisioning:** templatize, replicate software/infrastructure (SQS, SNS and similar resources appear in the diagram).
- **Application Deployment:** download packages, install software, restart apps.

### 4.14 CloudFormation best practices (slide 37)

**Organizing stacks:**

- **Organize your stacks by lifecycle and ownership.**
- Use **cross-stack references** to export shared resources.
- **Reuse templates to replicate stacks in multiple environments.**
- **Verify quotas for all resource types.**

**Creating templates:**

- **Do not embed credentials in your templates.**
- Use **AWS-specific parameter types**.
- Use **parameter constraints**.
- **Validate templates before using them.**

### 4.15 VS Code plugins for CloudFormation (slide 38)

- Enable the CF plugin in Visual Studio Code: marketplace item `aws-scripting-guy.cform` (View > Extensions > search "Cloudformation").
- **1) CloudFormation by aws-scripting-guy** - usage: install the extension; create a new file; set syntax to JSON or YAML; **type `start` and press tab** to populate a basic template skeleton; **start typing a desired resource name and hit tab**.
- **2) aws-cloudformation-yaml by Daniel Thielking.**
- **3) CloudFormation YAML Snippets for VS Code by Danny Steenman.**
- Note: **multi-line comment in YAML using VS Code:** select the block and use **"CTRL + /"**.

---

## 5. Ansible and Terraform (slides 40-50)

### 5.1 Ansible (slide 40)

**Ansible is a suite of software tools that enables infrastructure as code.** It is **open-source**, and the suite includes **software provisioning, configuration management, and application-deployment functionality**.

### 5.2 Terraform (slide 41)

**Terraform is an open-source tool developed by HashiCorp.** It is specifically designed to **manage and provision infrastructure resources**. Terraform uses a domain language called **HashiCorp Configuration Language (HCL)** to define infrastructure as code.

Key features (learn all four):

1. **Declarative syntax** - infrastructure is described in a configuration file specifying **which resources should exist and how they are interconnected**.
2. **Resource graph** - Terraform constructs a **dependency graph** of resources, ensuring they are **provisioned in the correct sequence**.
3. **Providers** - support for cloud providers (**AWS, Azure, Google Cloud**) and services through **provider plugins**.
4. **State management** - Terraform maintains a **state file** to keep track of the current state of infrastructure; this enables **updates and resource destruction**.

### 5.3 Comparative analysis: Terraform vs Ansible (slides 42-48)

| # | Aspect | Terraform | Ansible |
|---|---|---|---|
| 1 | **Declarative vs Imperative** | **Declarative**: you define the **desired end state**; Terraform works out how to achieve it | **Imperative**: you specify a **sequence of steps**; playbooks describe **"how"** to configure the infrastructure |
| 2 | **Resource abstraction** | Uses its own **Domain Specific Language (DSL)** - **HCL** - to describe machines, networks, databases | Uses **YAML** for tasks, roles, playbooks; directly interacts with **system-level resources**; typically requires **modules for cloud resource management** |
| 3 | **Ease of learning** | Declarative approach easier for those with **infrastructure concepts**; **HCL syntax is relatively straightforward** | **YAML playbooks easily readable and uncomplicated**; sysadmin-background people find Ansible intuitive |
| 4 | **Agent vs Agentless** | **Agentless** - communicates with cloud providers' **APIs** to provision resources | Also **agentless** - requires **SSH or PowerShell access** to target machines for configuration management |
| 5 | **Community and ecosystem** | Active community with provider support; **Terraform Registry** provides built modules | Large community; extensive **roles and modules on Ansible Galaxy**; renowned for **configuration-management coverage** |
| 6 | **Use cases** | Excels at **provisioning and managing cloud infrastructure** - networks, databases, other complex cloud resources | Excels at **managing configurations, deploying applications, orchestrating tasks**; can do IaC but commonly used for automation |
| 7 | **Updates and drift** | Changes in infrastructure **can be detected and updates applied**; keeps track of state using a **state file** | Ensures desired state by being **idempotent**, but **does not inherently handle infrastructure drift** |

### 5.4 The two code examples (slides 49-50)

Terraform - create an AWS EC2 instance (slide 49):

```hcl
provider "aws" {
  region = "us-west-2"
}

resource "aws_instance" "example" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
}
```

Ansible - install Nginx on a remote server (slide 50):

```yaml
- hosts: web_servers
  tasks:
    - name: Install Nginx
      become: yes
      apt:
        name: nginx
        state: present
```

---

## 6. Assess the fit for cloud deployment technologies to business needs (slides 51-53)

### 6.1 The CSP selection questions (slide 51)

The deck frames three headline questions - **WHAT are Cloud Service Providers (CSP)? WHY do you need a CSP? WHAT factors help you choose the best-fit CSP for your business?** - and then lists the checkpoint questions:

1. Does your CSP have **container capabilities**?
2. Do they follow **cloud security measures**?
3. Do the provider's platform and technology **align with your current cloud objectives**?
4. How can you incorporate the provider's **architecture for now and in the future**?
5. Does the provider's **roadmap of service development** fit your needs in the long term?
6. Will the provider's **pricing structure** match with your business?
7. Does the provider have a **strong vendor relationship**?
8. Does the provider have **formal and comprehensive cloud SLAs**?
9. Is your provider involved with any **service dependencies and subcontractors**?
10. Is the provider offering a **vendor-agnostic feature with no lock-in**?

Note for the syllabus: **SLAs** and **CSP lock-in** appear exactly here - as questions 8 and 10 of the checklist. The deck poses them as selection criteria but does not define SLA mechanics or lock-in mitigation techniques.

### 6.2 What the cloud gives the business (slides 52-53)

| Characteristic | Slide wording |
|---|---|
| **Self-service provisioning** | End users can **spin up compute resources for almost any workload on demand** - server time and network storage - eliminating the traditional need for IT administrators to provision and manage compute resources |
| **Elasticity** | Companies can freely **scale up** as computing needs increase and **scale down** as demands decrease - eliminating massive investments in local infrastructure which might not remain active |
| **Pay per use** | Compute resources are **measured at a granular level**, letting users **pay only for the resources and workloads they use** |
| **Workload resilience** | CSPs often deploy **redundant resources** to ensure resilient storage and keep important workloads running - often **across multiple global regions** |
| **Migration flexibility** | Organizations can **move certain workloads to or from the cloud, or to different cloud platforms**, automatically |
| **Broad network access** | A user can **access or upload cloud data from anywhere** with an internet connection, using any device |
| **Multi-tenancy and resource pooling** | Multi-tenancy lets **several customers share the same physical infrastructure or applications** while retaining privacy and security over their own data; with resource pooling, providers service numerous customers from the same physical resources - the pools should be **large and flexible enough** for multiple customers |
| **Security** | Security is **integral** in cloud computing; providers prioritize security measures to ensure **confidentiality, integrity and availability (CIA)** of data hosted on their platforms; providers also offer various **compliance certifications** to ensure services adhere to industry standards and regulations |

---

## 7. Cloud resource provisioning and scaling (slides 54-64)

### 7.1 Provisioning (slide 54)

- **Provisioning = the process of allocating resources such as storage, compute, and network to a user or application in a cloud environment.**
- It involves setting up the necessary infrastructure to meet requirements - **creating virtual machines, configuring network settings, and assigning appropriate security permissions**.
- Provisioning can be done **manually or automatically**, depending on the cloud service provider and the user's needs.

### 7.2 Scaling (slide 55)

- **Scaling = the ability of a system or application to handle increased workload or demand without a decline in performance.**
- In cloud computing, scalability is achieved through **elastic resources** - additional resources can be **provisioned as needed** to meet demand.
- **Elasticity** allows users to **scale up or down** their infrastructure in response to changes in traffic, **without worrying about hardware limitations or downtime**.

### 7.3 Comparing scaling: traditional vs cloud (slide 56)

| Aspect | Traditional Scaling | Cloud Scaling |
|---|---|---|
| Infrastructure ownership | Organizations own physical hardware | Third-party cloud service provider owns hardware |
| Initial investment | Significant upfront investment in hardware | Minimal upfront investment; pay-as-you-go model |
| Resource provisioning | Predictive provisioning; may lead to over/under provisioning | On-demand and dynamic provisioning for scalability |
| Scalability and flexibility | Limited scalability; scaling involves acquiring new hardware | High scalability and flexibility; quick resource scaling |
| Management and maintenance | Organizations manage hardware, updates, and security | Cloud provider handles maintenance, updates, and security |
| Geographical reach | Limited to the physical location of data centres | Global reach with data centres in multiple regions |
| Cost model | Capital expenditure (CapEx) with upfront costs | Operational expenditure (OpEx) with pay-as-you-go pricing |
| Speed of deployment | Longer deployment timelines for physical infrastructure | Rapid deployment with virtualized resources |
| Redundancy and reliability | High availability may require additional investments | Built-in redundancy and failover options for improved reliability |
| Data-centre control | Full control over the data-centre environment | Limited control as infrastructure is managed by the cloud provider |
| Scaling downtime | Downtime may occur during scaling operations | Minimal to no downtime during scaling operations |
| Skill requirements | Requires expertise in hardware management | Emphasizes application and service-level expertise |
| Customization | Highly customizable hardware configurations | Limited customization of underlying infrastructure |
| Examples of providers | Self-hosted data centres, colocation services | Amazon Web Services (AWS), Microsoft Azure, Google Cloud |

### 7.4 Auto scaling - allocating resources and run-time scaling (slide 57)

- **Auto scaling is part of the horizontal scaling strategy**, wherein we scale the instances based on **scaling policies**.
- These scaling policies are **derived over any of the CloudWatch metrics** - e.g., **scale the instances if CPU utilization goes beyond 50%**.
- Policies can be configured for **scaling in** as well as **scaling out** actions.

### 7.5 AWS Auto Scaling (slides 58-60)

- Slide 58 (diagram): capacity can be **closely aligned with load requirements to save costs** - the diagram shows actual demand vs the virtualized infrastructure capacity following it over time.
- What Amazon Auto Scaling can do (slide 59):
  - Handle all the 3 load scenarios (candidates).
  - **Scale out Amazon EC2 instances seamlessly and automatically when demand increases.**
  - **Scale down unwanted Amazon EC2 instances automatically and save money when demand subsides.**
  - **Decide the scaling based on AWS CloudWatch metrics.**
  - **Auto scale your web servers (Amazon EC2) in combination with AWS Elastic Load Balancing.**
- Cost (slide 60): **cost for using the AWS Auto Scaling service = 0; value = PRICELESS.** Note: AWS Auto Scaling needs the **Amazon CloudWatch monitoring service** to function, and **CloudWatch is billed on a usage basis**.

### 7.6 Auto scaling concepts (slides 61-62)

| Concept | Definition (slide wording) |
|---|---|
| **Auto Scaling group** | Logical grouping of multiple Amazon EC2 instances for easy scaling and management |
| **Health check** | Calls to check on the health status of each Amazon EC2 instance in an Auto Scaling group |
| **Launch configuration** | Captures the **parameters necessary to create new EC2 instances** in Auto Scaling mode |
| **Triggers** | A **CloudWatch alarm** plus an Auto Scaling policy describing the actions when the alarm threshold is crossed; **two triggers - scaling out and scaling down - need to be created** |
| **Policy** | Set of instructions for Auto Scaling that tells the service **how to respond to AWS CloudWatch alarm messages** |

### 7.7 Risks involved in AWS Auto Scaling (slide 63)

1. **Risk 1 - launch delay:** AWS Auto Scaling takes **between 30 and 180 seconds** sometimes to launch new instance(s); this intermediate time may cause **impaired performance for customers**.
2. **Risk 2 - malicious traffic:** Auto Scaling **cannot differentiate valid vs malicious traffic**; it can **scale out servers even for malicious traffic** (wasting money).

### 7.8 The two worked MCQs inside the deck (slide 64)

**MCQ 1:** How will you change the instance type for instances running in your application tier and using Auto Scaling?
Options: (A) Auto Scaling policy configuration, (B) Auto Scaling group, (C) Auto Scaling tags configuration, (D) Auto Scaling launch configuration.
**Answer: D.** Explanation from the slide: tags configuration is used to attach metadata to instances; **to change the instance type you have to use the Auto Scaling launch configuration**.

**MCQ 2:** A content management system on an Amazon EC2 instance is approaching 100% CPU utilization. Which option will reduce load on the instance?
Options: (A) Create a load balancer and register the instance with it, (B) Create a CloudFront distribution with the instance as origin, (C) Create an Auto Scaling group from the instance, (D) Create a launch configuration from the instance.
**Answer: A.** Explanation from the slide: an Auto Scaling group alone will not solve the issue **until you attach a load balancer** - the load balancer efficiently distributes load among all instances. **CloudFront is a CDN - a data-transfer tool - so it will not help reduce load**; a launch configuration is only a template and has no connection with reducing load.

---

## 8. Economics of scaling: right-sizing, tagging, reserved instances (slides 65-69)

### 8.1 Right-sizing (slide 65)

- The **rightsizing recommendations feature in Cost Explorer** helps identify **cost-saving opportunities by downsizing or terminating instances** in Amazon EC2.
- Rightsizing recommendations **analyze your EC2 resources and usage** to show opportunities to **lower spending**.
- You can see **all underutilized EC2 instances across member accounts in a single view** to immediately identify savings; after identifying recommendations, **take action on the EC2 console**.

### 8.2 Reserved Instances (slide 66)

- **Balancing your Reserved Instance (RI) usage and your On-Demand Instance usage** can help achieve better efficiency.
- Cost Explorer provides tools to understand **where your greatest RI costs are** and how you could lower costs.
- Cost Explorer gives an **overview of current reservations**, shows **RI utilization and coverage**, and **calculates recommended RIs** that could save money if purchased.

### 8.3 Cost allocation tagging (slide 67)

- A **tag is a label that you or AWS assigns to an AWS resource**.
- Each tag consists of a **key and a value**. For each resource, **each tag key must be unique**, and each tag key can have **only one value**.
- Use tags to **organize your resources**, and **cost allocation tags to track AWS costs on a detailed level**.
- After you **activate cost allocation tags**, AWS uses them to **organize your resource costs on your cost allocation report**, making it easier to categorize and track costs.
- AWS provides **two types of cost allocation tags: AWS-generated tags and user-defined tags**.

### 8.4 Tag examples and the cost allocation report (slides 68-69)

- Example tags on two resources (slide 68): `aws:createdBy = Root 123456789`, `user:Cost Center = 78925`, `user:Stack = Test` on one resource and `user:Stack = Production` on another.
- The **cost allocation report** (slide 69) has columns: **Total Cost, user:Owner, user:Stack, user:Cost Center, user:Application** - sample rows pair owners (DbAdmin, DpAdmin, SysEng) with stacks (Test/Prod), cost centres (50432, 78925) and applications (Widget, Widget2, Portal), so costs can be grouped by any of these tags.

**Exam framework - Q3A style (minimising demand-spike costs), built only from deck content:**
1. Keep the steady baseline on **Reserved Instances** (slide 66) and let **auto scaling** add/remove capacity for spikes (slides 57-59).
2. Configure **scale-in as well as scale-out policies** so instances are removed "to save money when demand subsides" (slides 57, 59).
3. **Right-size** underutilized instances using Cost Explorer recommendations (slide 65).
4. **Tag** everything and activate cost allocation tags so spend is visible per cost centre/application (slides 67-69).
5. Remember pay-per-use granularity (slide 52) and that Auto Scaling itself is free while CloudWatch is billed on usage (slide 60).

---

## 9. Managing storage: object, block, file (slides 70-71)

Slide 70 names the three storage types to monitor and manage: **Block, Object, File storage**.

(The syllabus line also lists "Database" - the deck covers it only as an EBS **use case** ("ideal for databases"), not as a separate fourth column.)

### 9.1 EBS vs S3 vs EFS (slide 71)

| Aspect | Amazon Elastic Block Store (EBS) | Amazon Simple Storage Service (S3) | Amazon Elastic File System (EFS) |
|---|---|---|---|
| Data unit | Divided into **fixed-sized blocks** | Stores data as **objects with metadata** | Organized into **files and folders** |
| Access method | Direct access via **block-level protocols (e.g., iSCSI)** | Access through **RESTful APIs (HTTP/HTTPS)** | Network protocols like **NFS** for shared access |
| Use cases | Ideal for **databases**, applications requiring block-level access | Best for **backups, archives, web-scale applications** | Commonly used in **shared file systems** |
| Scalability | Scalable, but managing at block level can be complex | **Highly scalable**; handles massive amounts of data | Scalable for large amounts of data in a **hierarchical structure** |
| Metadata | **Limited metadata**; focus on raw storage blocks | **Rich metadata** associated with each object | File metadata includes **permissions, timestamps** |
| Data transfer type | Data transferred in **fixed-sized blocks** | **Bulk transfer of entire objects** | Data transferred in **larger chunks (files)** |
| Consistency and durability | Data consistency through **block-level operations** | **High durability** through redundancy and distributed architecture | Consistency managed at the **file level** |
| Performance | **High performance** for I/O-intensive applications | Generally **slower** compared to block storage | Depends on **file system and protocol** used |
| Hierarchical structure | Typically **not** structured hierarchically | **Flat structure; no nested directories** | **Hierarchical directory structure** |
| Cost efficiency | Efficient for applications requiring **low-level access** to data | **Cost-effective for large amounts of unstructured data** | **Balanced cost** for shared access and hierarchical organization |
| AWS service | Amazon EBS | Amazon S3 | Amazon EFS |

---

## 10. Common exam mistakes (Unit 2, PPT scope)

1. Saying containers are a virtualization technology - slide 11 says the opposite: containers are **not** virtualization; they package code, configuration, and dependencies into a single deployable image.
2. Claiming unikernels are widely adopted - slide 6 states they apply to a **narrow set** of use cases and have **not attained wide adoption**.
3. Mixing the hypervisor story: bare metal installs the OS **without** a hypervisor (that is why it performs better); VMs **require** a hypervisor for guest isolation.
4. Speed-order mix-up: unikernels start in **milliseconds**, containers in **seconds**, VMs in **minutes**.
5. Saying FaaS functions are stateful or long-running - they are **stateless** and run in **ephemeral** containers, and providers **limit resources, processing time, and concurrency**.
6. Mixing the FaaS vs PaaS rows: FaaS = auto-scales, executed **when called**, better cost control, **limited** control over the dev environment; PaaS = scaling needs planning, **constantly running**, limited cost control, **better** control over the dev environment.
7. Saying CloudFormation charges for itself - there is **no additional charge**; you pay only for the **resources created** (EC2, EBS, RDS...).
8. Marking Parameters or Mappings as required - **Resources is the only REQUIRED section** of a CF template.
9. Writing any version other than **2010-09-09** as the template format version - it is the only valid value.
10. Allowing tabs in YAML answers - YAML forbids tabs; **whitespace indentation denotes structure**, and comments start with **#**.
11. Swapping Terraform and Ansible styles: Terraform = **declarative** (end state, HCL, state file, resource graph); Ansible = **imperative** (sequence of steps, YAML playbooks).
12. Claiming either tool needs an agent - **both are agentless**; Ansible needs **SSH or PowerShell** access, Terraform talks to **provider APIs**.
13. Forgetting Terraform's **state file** (enables updates and resource destruction) and that Ansible is **idempotent but does not inherently handle drift**.
14. Answering "tags configuration" or "policy" for changing an Auto Scaling instance type - the answer is the **launch configuration** (slide 64, MCQ 1).
15. Choosing CloudFront or an Auto Scaling group alone to cut CPU load - attach a **load balancer** to the instances/ASG; CloudFront is a CDN, not a load reducer (slide 64, MCQ 2).
16. Forgetting the two auto-scaling **risks**: 30-180 second launch lag (impaired performance) and scaling out for **malicious traffic**.
17. Tag rules: **key unique per resource, one value per key**, and two tag types - **AWS-generated** and **user-defined**.
18. Storage mix-ups: EBS = fixed-size **blocks**, iSCSI, databases, no hierarchy; S3 = **objects** with rich metadata, REST/HTTP, **flat** structure, backups; EFS = **files/folders**, NFS, shared, hierarchical.
19. Inventing a "database storage" column in the storage table - the deck's table has only EBS/S3/EFS; databases appear as an EBS use case.
20. Quoting NIST with four service models - NIST SP 800-145 defines **three** service models (IaaS, PaaS, SaaS) and **four** deployment models; CaaS and FaaS come from the later deck slides, not NIST.

---

## 11. Rapid revision

### 11.1 One-line definitions (PPT scope)

| Term | One-line definition |
|---|---|
| Bare-metal server | High-performance, single-tenant physical cloud server; OS installed without a hypervisor; dedicated entirely to the customer |
| Hypervisor | Software allowing multiple guest VMs on one physical machine while maintaining isolation |
| VM | Guest machine with its own OS, kernel, and resource allocation, enabled by a hypervisor |
| Unikernel | Specialized single-purpose machine image with a dedicated kernel of only needed libraries; starts in milliseconds (origin: MirageOS; runs on Xen or bare metal) |
| Container | Packaging of code, configuration, and dependencies into one portable, isolated image; containers share the host kernel; NOT virtualization |
| FaaS / Serverless | Running server-side software in ephemeral, stateless containers managed by the provider; synonymous terms |
| IaC | All infrastructure expressed as code that creates / updates / deletes resources, so it can be reproduced in any region or account |
| CloudFormation template | JSON or YAML blueprint of AWS resources |
| CloudFormation stack | The single unit in which CloudFormation manages resources; deleting the stack deletes all its resources |
| Resources section | The only REQUIRED template section; types look like AWS::EC2::Instance; 224+ resource types |
| Parameters | Optional template section for inputting custom values at create/update time |
| Mappings | Optional section matching a key to a set of named values |
| Conditions | Optional section deciding when a resource is created or a property is defined |
| Ansible | Open-source suite of software tools enabling IaC: provisioning, configuration management, application deployment |
| Terraform | Open-source HashiCorp tool for provisioning infrastructure; uses HCL; declarative; resource graph; providers; state file |
| HCL | HashiCorp Configuration Language - Terraform's DSL |
| State file | Terraform's record of current infrastructure state; enables updates and destruction |
| Idempotent | Re-running produces the same desired state (Ansible's guarantee; does not handle drift) |
| Agentless | No software installed on managed targets - Terraform uses provider APIs; Ansible uses SSH/PowerShell |
| CSP | Cloud Service Provider - the company whose platform, pricing, SLAs, security, and roadmap you assess for fit |
| SLA | Service Level Agreement - slide 51 criterion: the provider must have "formal and comprehensive cloud SLAs" |
| CSP lock-in | Dependency on one provider; slide 51 criterion: prefer "vendor-agnostic feature with no lock-in" |
| Provisioning | Allocating storage, compute, and network to a user/application; manual or automatic |
| Scaling | Handling increased workload without performance decline; achieved with elastic resources |
| Auto scaling | Horizontal scaling driven by policies derived from CloudWatch metrics (e.g., CPU > 50%); scale-in and scale-out |
| Auto Scaling group | Logical grouping of multiple EC2 instances for easy scaling and management |
| Launch configuration | Captures parameters needed to create new EC2 instances in Auto Scaling mode |
| Trigger | CloudWatch alarm + policy describing actions when the threshold is crossed |
| Right-sizing | Cost Explorer recommendations to downsize or terminate underutilized EC2 instances |
| Reserved Instance (RI) | Purchase commitment; balance RI vs On-Demand usage; Cost Explorer shows utilization, coverage, and recommended RIs |
| Cost allocation tag | Key-value label (AWS-generated or user-defined) used to organize resource costs on the cost allocation report |
| Block storage | Fixed-sized blocks, block-level protocols (iSCSI), high I/O performance - Amazon EBS |
| Object storage | Objects with rich metadata, REST/HTTP APIs, flat structure - Amazon S3 |
| File storage | Files and folders in a hierarchy, NFS shared access - Amazon EFS |

### 11.2 Mnemonics

- Technology options: **"B-V-U-C" - Bare metal, VMs, Unikernels, Containers** (unikernels = the odd one out, low adoption).
- Start-up speed ladder: **"U-C-V: milli, seconds, minutes"** (Unikernels, Containers, VMs).
- FaaS characteristics: **"E-D-S" - Event-based, Deployment unit is code+config, Stateless.**
- CF template sections in order: **"V-D-M-P-M-C-T-R-O"** (Version, Description, Metadata, Parameters, Mappings, Conditions, Transform, Resources, Outputs) - only **R** is required.
- Terraform features: **"D-R-P-S" - Declarative, Resource graph, Providers, State management.**
- Scaling economics: **"R-T-R - Right-size, Tag, Reserve."**
- Auto scaling concepts: **"G-H-L-T-P" - Group, Health check, Launch configuration, Triggers, Policy.**
- CSP fit checks: **"Containers, Security, Alignment, Architecture, Roadmap, Pricing, Relationship, SLAs, Dependencies, Lock-in."**

### 11.3 Quick-reference code block

```text
TERRAFORM (slide 49)                 ANSIBLE (slide 50)
provider "aws" {                     - hosts: web_servers
  region = "us-west-2"                 tasks:
}                                        - name: Install Nginx
resource "aws_instance" "example" {        become: yes
  ami           = "ami-0c55b159cbfafe1f0"  apt:
  instance_type = "t2.micro"                name: nginx
}                                           state: present

CF TEMPLATE SECTIONS: Version, Description, Metadata, Parameters,
Mappings, Conditions, Transform, Resources (REQUIRED), Outputs
RESOURCE TYPE: AWS::EC2::Instance   |  VERSION: 2010-09-09 only
YAML RULES: case-sensitive, .yaml, NO tabs, "-" list items,
# comments, --- document separator, & anchor / * alias
```

---

## 12. Practice questions

### 12.1 MCQs (deck-scope)

1. NIST SP 800-145 defines how many service models and deployment models?
   - A) 3 and 4
   - B) 4 and 3
   - C) 3 and 3
   - D) 4 and 4

2. Which technology option "has not attained wide adoption"?
   - A) bare metal
   - B) VMs
   - C) unikernels
   - D) containers

3. A bare-metal server is best described as:
   - A) a multi-tenant virtual server
   - B) a high-performance single-tenant physical server
   - C) a container image
   - D) a serverless function

4. Unikernels typically start in:
   - A) minutes
   - B) several seconds
   - C) milliseconds
   - D) hours

5. All containers on a host:
   - A) run separate kernels
   - B) share the same kernel
   - C) each need a hypervisor
   - D) cannot be isolated

6. Functions running in FaaS are:
   - A) stateful
   - B) stateless
   - C) persistent
   - D) manually scaled

7. CloudFormation pricing:
   - A) charged per template
   - B) charged per stack
   - C) no additional charge; pay only for resources created
   - D) free only for 12 months

8. The only REQUIRED section of a CloudFormation template is:
   - A) Parameters
   - B) Mappings
   - C) Resources
   - D) Outputs

9. The latest (and only valid) template format version is:
   - A) 2006-03-01
   - B) 2010-09-09
   - C) 2015-12-31
   - D) 2020-01-01

10. YAML file indentation must use:
    - A) tabs only
    - B) spaces (tabs are not allowed)
    - C) either tabs or spaces
    - D) no indentation

11. Terraform was developed by __________ and uses __________:
    - A) Red Hat / YAML
    - B) HashiCorp / HCL
    - C) AWS / JSON
    - D) Microsoft / ARM

12. Regarding agents, Terraform and Ansible are respectively:
    - A) agent-based, agentless
    - B) agentless, agent-based
    - C) both agentless
    - D) both agent-based

13. To change the instance type of instances in an Auto Scaling group, you modify the:
    - A) Auto Scaling policy
    - B) Auto Scaling group
    - C) Auto Scaling tags configuration
    - D) Auto Scaling launch configuration

14. An EC2-hosted CMS is approaching 100% CPU. The deck's recommended fix is:
    - A) create a load balancer and register the instance with it
    - B) create a CloudFront distribution
    - C) create a launch configuration
    - D) upgrade to bare metal

15. The two types of AWS cost allocation tags are:
    - A) free tags and paid tags
    - B) AWS-generated tags and user-defined tags
    - C) system tags and encrypted tags
    - D) public tags and private tags

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | A | Slide 3: 3 service models (IaaS/PaaS/SaaS), 4 deployment models |
| 2 | C | Slide 6: unikernels = narrow use cases, not wide adoption |
| 3 | B | Slide 7 definition |
| 4 | C | Slide 10: milliseconds; containers seconds; VMs minutes |
| 5 | B | Slide 11: all containers share the same kernel |
| 6 | B | Slide 12 characteristic 3 |
| 7 | C | Slide 24: no additional charge for CloudFormation |
| 8 | C | Slides 32-33: Resources is mandatory; all others optional |
| 9 | B | Slide 31: 2010-09-09 is the only valid value |
| 10 | B | Slide 29: tabs not allowed; spaces instead |
| 11 | B | Slide 41: HashiCorp; HashiCorp Configuration Language |
| 12 | C | Slides 45: both agentless (APIs vs SSH/PowerShell) |
| 13 | D | Slide 64 MCQ 1, answer D |
| 14 | A | Slide 64 MCQ 2, answer A |
| 15 | B | Slide 67: AWS-generated and user-defined |

### 12.2 Short-answer questions (with answers)

**Q1. Define Infrastructure as Code and state the manual-deployment problem it solves. (slide 14)**  
Answer: IaC means expressing all infrastructure as code that can create / update / delete resources. Problem: resources deployed manually in AWS are difficult to reproduce in a different region or a different AWS account; code makes deployment repeatable.

**Q2. Distinguish a CloudFormation template from a stack. (slide 27)**  
Answer: Template = JSON or YAML text file, the blueprint of your AWS resources. Stack = the single unit in which CloudFormation manages resources; all resources in a stack are defined by the stack's template. Creating the stack provisions the resources; deleting the stack deletes them.

**Q3. List any six YAML basic rules from the deck. (slides 29-30)**  
Answer: any six of: case sensitive; .yaml extension; no tabs (spaces only); block format uses hyphen + space for list items; inline format delimited by comma + space; comments start with #; indentation denotes structure; --- separates multiple documents; & anchor and * reference for repeated nodes; colons/commas followed by space; ! or !! tags.

**Q4. Explain the concept of virtualization in cloud computing (professor's question 4). (slide 9)**  
Answer: Virtualization uses a hypervisor to let multiple guest VMs run on one physical machine, each with its own OS, kernel, and resource allocation (CPU, memory), while maintaining isolation - maximizing utilization and reducing cost.

**Q5. Why are containers said to be "not a virtualization technology"? (slide 11)**  
Answer: Containers do not virtualize hardware; they package code, configuration, and dependencies into a single deployable image that runs in an isolated working environment. All containers on a host share the same kernel, which manages isolation of processes, users, and network interfaces - so many containers can run on one bare-metal server or VM without interference.

**Q6. What are cost allocation tags and what are the two types? (slide 67)**  
Answer: A tag is a label (key + value) that you or AWS assign to a resource; keys are unique per resource with one value per key. After activation, AWS organizes resource costs on the cost allocation report using them. Two types: AWS-generated tags (e.g., aws:createdBy) and user-defined tags (e.g., user:Cost Center, user:Stack).

**Q7. Define Auto Scaling group, health check, and launch configuration. (slide 61)**  
Answer: Auto Scaling group = logical grouping of multiple EC2 instances for easy scaling and management. Health check = calls to check the health status of each instance in the group. Launch configuration = captures the parameters necessary to create new EC2 instances in Auto Scaling mode.

**Q8. State the two risks of AWS Auto Scaling. (slide 63)**  
Answer: (1) Launching new instances can take 30-180 seconds, and this gap may cause impaired performance for customers; (2) Auto Scaling cannot differentiate valid from malicious traffic, so it may scale out - and spend money - even for malicious traffic.

### 12.3 Long-answer questions (with answer pointers)

**Q1. Define bare-metal deployment and explain its characteristics, advantages/disadvantages, and when a business would choose it over virtualized solutions (professor's questions 1-3). (slides 7-8)**  
Pointer: define it (high-performance single-tenant physical cloud server, OS directly on hardware without a hypervisor, dedicated entirely to the customer even with multiple simultaneous users); characteristics = no hypervisor layers, better performance, full dedication; advantages = performance by eliminating layers, dedicated resources; trade-off to mention = you forgo the consolidation that hypervisors give (slide 9's benefit of VMs: many servers on one machine, maximized utilization, reduced cost); choose bare metal for high-performance workloads that need dedicated hardware - contrast with virtualized solutions where utilization and cost matter more.

**Q2. Explain the "Bare Metal to Serverless" spectrum: the four technology options and how providers offer them through service models. (slides 4-6)**  
Pointer: strategic layer (deployment models: Public/Private/Hybrid/Multi), service models (IaaS/PaaS/SaaS per NIST SP 800-145), tactical layer = deployment technologies; four options (bare metal, VMs, unikernels, containers) with unikernels = narrow adoption; providers offer bare metal/VMs/containers via IaaS, CaaS, PaaS, FaaS/Serverless; then one definition each from slides 7-11.

**Q3. Explain FaaS/Serverless and compare it with PaaS. (slides 12-13)**  
Pointer: synonymous terms; ephemeral stateless containers; three characteristics (event-based architecture, deployment unit = code + configuration, stateless functions); automatic scaling with provider limits on resources, processing time, concurrency; then the four-row comparison table from Section 2.6 (scaling, cost, execution, development-environment control).

**Q4. Describe AWS CloudFormation: concept, template anatomy, stack lifecycle, benefits, use cases, and best practices. (slides 15-39)**  
Pointer: template (JSON/YAML blueprint) -> upload -> stack creation provisions resources -> delete stack removes them; the template-section table (only Resources required; version 2010-09-09); logical ID + type with AWS::EC2::Instance; benefits (identical stack copies, source control, declarative, console/CLI/SDK); use cases (stack replication, infrastructure scale-out, blue/green, IaC); pricing (no charge for CF itself); best practices (organize by lifecycle/ownership, cross-stack references, reuse templates, verify quotas, no credentials in templates, AWS-specific parameter types, constraints, validate first).

**Q5. Compare Terraform and Ansible across all seven aspects, and show the two code examples. (slides 40-50)**  
Pointer: definitions (Ansible = open-source IaC suite: provisioning, config management, app deployment; Terraform = HashiCorp tool, HCL, four features); the seven-row table (declarative vs imperative; HCL DSL vs YAML + modules; learning curve; both agentless - APIs vs SSH/PowerShell; Terraform Registry vs Ansible Galaxy; infrastructure provisioning vs configuration/orchestration; state file + drift detection vs idempotence without drift handling); close with the EC2 Terraform snippet and the Nginx playbook.

**Q6. "Assess the fit of cloud deployment technologies to business needs" - list the CSP selection factors and the business characteristics of cloud. (slides 51-53)**  
Pointer: the three framing questions (what/why/factors); the ten checkpoint questions, highlighting container capabilities, security measures, alignment, architecture now/future, roadmap, pricing, vendor relationship, formal and comprehensive SLAs, dependencies/subcontractors, vendor-agnostic no lock-in; then the eight characteristics table (self-service provisioning, elasticity, pay per use, workload resilience, migration flexibility, broad network access, multi-tenancy/resource pooling, security with CIA and compliance certifications).

**Q7. Compare traditional and cloud scaling, and explain auto scaling: concept, components, and risks. (slides 54-64)**  
Pointer: definitions of provisioning and scaling; any six rows of the 14-row traditional-vs-cloud table (ownership, CapEx vs OpEx, predictive vs on-demand provisioning, downtime, control, examples); auto scaling = horizontal scaling via policies from CloudWatch metrics (CPU > 50% example), scale-in and scale-out; components (group, health check, launch configuration, triggers, policy); free service but CloudWatch billed by usage; risks (30-180 s lag; malicious traffic); finish with the two worked MCQs of slide 64 (launch configuration for instance type; load balancer for CPU load).

**Q8. Exam framework - Q3A style: how would you minimise costs while handling demand spikes, using right-sizing, tagging, and Reserved Instances? (slides 57-69)**  
Pointer: baseline capacity on Reserved Instances (Cost Explorer shows utilization/coverage and recommended RIs); handle spikes with auto scaling scale-out and, crucially, configure scale-in so unwanted instances are removed "to save money when demand subsides"; decide thresholds from CloudWatch metrics (e.g., CPU 50%); right-size or terminate underutilized instances using Cost Explorer recommendations across member accounts; activate cost allocation tags (AWS-generated + user-defined) so the cost allocation report can group spend by owner/stack/cost centre/application; note pay-per-use granularity (slide 52) and that Auto Scaling costs nothing while CloudWatch is usage-billed. (Spot instances are NOT in the deck - if the exam expects them, add from supplementary sources.)

**Flagged professor's questions with NO answer in this deck (slide 72):** Ansible inventory and dynamic inventories (Q5); Ansible idempotence mechanics (Q6 - the deck only names the property); Ansible roles, Galaxy, facts, and sensitive-data security (Q7-10); CSP lock-in definition, contributing factors, mitigation, interoperability standards, and containerization/abstraction strategies (Q12-17). Prepare these from supplementary material; the deck supports only Q1-4 and Q11 from that list.

---

## 13. Glossary (PPT scope)

| Term | Meaning |
|---|---|
| Bare metal | Single-tenant physical server; OS without hypervisor; better performance |
| Hypervisor | Software enabling multiple isolated guest VMs on one physical host |
| Unikernel | Specialized single-purpose machine image; dedicated kernel; MirageOS origin; ms startup |
| Container image | Portable package of code + configuration + dependencies; isolated; shared host kernel |
| CaaS | Container as a Service - service model for containers (slide 5) |
| FaaS/Serverless | Event-driven, stateless, ephemeral compute managed end-to-end by the provider |
| NIST SP 800-145 | The standard defining 3 service models and 4 deployment models |
| IaC | Infrastructure expressed as code: create / update / delete resources reproducibly |
| Template | JSON/YAML blueprint of AWS resources (CF) |
| Stack | Single unit of managed CF resources, defined by its template |
| Logical ID | Template-internal name used to reference a resource within the template |
| Resource type | Identifier of form AWS::service-name::data-type-name (e.g., AWS::EC2::Instance) |
| Parameter | Custom value supplied each time a stack is created or updated |
| Mapping | Key matched to a corresponding set of named values |
| Condition | Statement controlling when a resource/property is created |
| HCL | HashiCorp Configuration Language - Terraform's DSL |
| Resource graph | Terraform's dependency graph ensuring correct provisioning sequence |
| Provider plugin | Terraform connector to AWS/Azure/GCP services |
| State file | Terraform's record of current infrastructure state |
| Idempotent | Repeated runs converge to the same desired state (Ansible) |
| Drift | Difference between declared and actual infrastructure (Terraform detects; Ansible does not inherently) |
| Agentless | Tooling without software agents on targets (both Terraform and Ansible) |
| Ansible Galaxy | Community repository of Ansible roles and modules |
| Terraform Registry | Community source of built Terraform modules |
| CSP | Cloud Service Provider |
| SLA | Formal Service Level Agreement (a slide 51 selection criterion) |
| Lock-in | Dependency on one provider; slide 51 prefers "vendor-agnostic, no lock-in" |
| Multi-tenancy | Several customers sharing the same physical infrastructure/apps with data privacy retained |
| Resource pooling | Provider serving numerous customers from the same physical resources |
| Pay per use | Granular metering; pay only for resources and workloads used |
| Elasticity | Scale up/down freely as demand changes |
| CIA | Confidentiality, Integrity, Availability - the security triad of slide 53 |
| Provisioning | Allocating storage, compute, network to a user/application |
| Scaling policy | Rule derived from a CloudWatch metric (e.g., CPU > 50%) triggering scale-out/in |
| Launch configuration | Parameter set for creating new EC2 instances in Auto Scaling mode |
| Trigger | CloudWatch alarm + policy action when a threshold is crossed |
| Right-sizing | Downsize/terminate underutilized EC2 per Cost Explorer recommendations |
| Reserved Instance | Purchased capacity commitment balanced against On-Demand usage |
| Cost allocation tag | AWS-generated or user-defined key/value label organizing the cost report |
| EBS | Amazon Elastic Block Store - fixed-size blocks, iSCSI, databases |
| S3 | Amazon Simple Storage Service - objects with metadata, REST/HTTP, flat |
| EFS | Amazon Elastic File System - files/folders, NFS, shared, hierarchical |

---

## 14. Unit 2 checklist (PPT scope)

- [ ] Recite NIST SP 800-145: 3 service models + 4 deployment models.
- [ ] Draw the strategic (deployment model) -> service model -> tactical (deployment technologies) stack of slide 4.
- [ ] Name the four technology options and say why unikernels lag in adoption.
- [ ] Define bare metal, VM, unikernel, container with the hypervisor/kernel details.
- [ ] State the start-up speed ladder: unikernels (ms) < containers (s) < VMs (min).
- [ ] Explain why containers are NOT virtualization and share the host kernel.
- [ ] Give the three FaaS/Serverless characteristics and the provider limits (resources, processing time, concurrency).
- [ ] Reproduce the four-row FaaS vs PaaS table.
- [ ] Argue the IaC motivation: reproduce resources across regions/accounts; create/update/delete via code.
- [ ] Explain CloudFormation: template vs stack, section list (Resources = required), resource type syntax, 2010-09-09, 224+ resource types.
- [ ] List the 5 steps to create a stack and the 8 best practices (no credentials in templates!).
- [ ] State CloudFormation pricing: no charge for CF; pay for resources created.
- [ ] Write the YAML rules (case, tabs, #, -, [], ---, &, *, !) and the slide 39 template skeleton.
- [ ] Define Ansible and Terraform; give Terraform's four features (declarative, resource graph, providers, state file).
- [ ] Answer all seven Terraform-vs-Ansible rows, including "both agentless".
- [ ] Write the Terraform EC2 snippet and the Ansible Nginx playbook from memory.
- [ ] List the ten CSP-selection questions (SLAs and lock-in included) and the eight cloud business characteristics.
- [ ] Define provisioning and scaling; quote at least six traditional-vs-cloud rows (CapEx vs OpEx!).
- [ ] Explain auto scaling: policies from CloudWatch metrics, scale-in/out, group/health check/launch configuration/trigger/policy, free service + CloudWatch billing.
- [ ] State both auto-scaling risks (30-180 s lag; malicious traffic) and both slide 64 MCQ answers.
- [ ] Explain right-sizing (Cost Explorer), RI balancing (utilization/coverage/recommendations), and cost allocation tags (key/value, two types, activation, report).
- [ ] Compare EBS vs S3 vs EFS across all nine aspects (blocks/objects/files, iSCSI/HTTP/NFS, hierarchy).
- [ ] Attempt the professor's 18 review questions; supplement the flagged ones (Ansible internals, CSP lock-in) from other sources.

---

**Companion notes:** CFD_Unit_2_Study_Notes.md (syllabus-wide version) covers the topics this deck omits (spot instances, data-centre physical security, named compliance frameworks, Ansible internals, CSP lock-in mitigation).
