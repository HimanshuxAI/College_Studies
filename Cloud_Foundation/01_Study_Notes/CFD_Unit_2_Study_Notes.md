# Unit 2: Cloud Deployment Technologies and Service Management

**Course:** 23CSE3014 - Cloud Foundation and Deployment  
**Unit:** II - Deployment Technologies and Service Management (9 hours) | **CO2**  
**Prepared from:** `CFD UNIT-II Notes.pdf` (31 pages), `Unit II .pptx` (72 slides), Assignments 1-2, and the end-semester question paper.

**Syllabus (Unit II):** overview of cloud deployment technologies (bare metal to serverless) - Infrastructure as Code: concepts and tools (Ansible, Terraform) - assessing the fit of deployment technologies to business needs (cost, architectural fit, performance, compliance, elasticity, control, CSP lock-in, SLAs) - cloud resource provisioning and scaling (traditional vs cloud, run-time scaling, economics: right-sizing, tagging, reserved instances) - managing storage (object, block, file, database).

---

## 0. How to use these notes

1. Section 1's **deployment-technology spectrum table** is the core comparison - memorise start-up times, isolation, and billing rows.
2. Sections 2-3 (IaC concepts, Ansible, Terraform) feed write-the-code questions: practise both listings until you can reproduce them.
3. Section 4's **eight fit dimensions** and the **weighted scoring model** answer "assess the fit" questions; the SLA numericals are direct exam material.
4. Section 5's scaling numericals (target tracking, right-sizing, break-even) and Section 6's storage tiering numerical are 5-mark calculations.
5. The end-sem paper asks: **minimising demand-spike costs (Q3A)**, **spot instances (Q3B)**, **data-centre physical security (Q4A)**, **compliance frameworks (Q4B)** - Section 8 gives ready frameworks.

---

## 1. Cloud deployment technologies: bare metal to serverless

A **cloud deployment technology** is the mechanism used to package, host, and run an application on cloud infrastructure. The industry has moved along a spectrum - **bare metal -> virtual machines -> containers -> PaaS -> serverless** - and each step right raises abstraction: the customer manages fewer layers, deploys faster, pays at finer granularity, but gives up control and portability.

### 1.1 The five technologies

| Technology | What it is | Key points |
|---|---|---|
| **Bare metal** | Exclusive use of an entire physical server; no hypervisor between OS and hardware; provisioned via API (network boot PXE/IPMI) but slower than VMs. Examples: AWS m5.metal, Azure BareMetal, GCP Bare Metal Solution, Oracle Bare Metal, IBM Bare Metal | Best/predictable performance (no hypervisor overhead, no noisy neighbours); direct hardware access (GPUs, NVMe, SR-IOV); core-locked licences; strong compliance isolation. Downsides: slow provisioning/scaling, coarse billing, lower utilisation, higher cost. Uses: HPC, large in-memory/Oracle/SAP HANA databases, high-frequency trading, 5G core, running hypervisors/Kubernetes directly, game servers |
| **Virtual machines** | Software emulation of a computer; a **hypervisor** splits one host into isolated VMs with their own guest OS. Type-1 (bare-metal) hypervisors (ESXi, KVM, Xen, Hyper-V, AWS Nitro) run in clouds; Type-2 (VirtualBox) runs on desktops | Strong isolation, any OS, live migration, snapshots, consolidation. Downsides: guest-OS overhead, slower start (minutes, GBs), patching every OS, VM sprawl. Uses: lift-and-shift, legacy, multi-OS workloads |
| **Containers** | App + libraries + dependencies packaged into a lightweight portable unit sharing the **host kernel**; isolation via Linux **namespaces**, limits via **cgroups**; starts in seconds, megabytes in size. Platforms: Docker, Kubernetes, ECS/EKS, AKS, GKE (deep dive in Unit IV) | Middle ground between VMs and serverless; consistent laptop-to-production behaviour |
| **PaaS** | Managed runtime: deploy only code + configuration; platform handles servers, patching, LB, scaling, monitoring (App Service, Elastic Beanstalk, App Engine, Heroku) | Less ops effort; restricted runtimes; platform tie-in |
| **Serverless** | Functions or serverless containers (Lambda, Azure Functions, Cloud Run, Fargate) run on demand, scale automatically **even to zero**; billed per invocation + millisecond | Ideal for event-driven, spiky workloads; cold starts and execution limits apply |

**VM vs container picture (draw this):**

```text
VMs:            [App][Guest OS][Hypervisor][Host OS][Hardware]   x N guests
Containers:     [App][App][App] / Container engine / Host OS / Hardware
                (all containers SHARE the host kernel)
```

### 1.2 The spectrum comparison table (exam-ready - memorise)

| Parameter | Bare metal | VMs | Containers | PaaS | Serverless |
|---|---|---|---|---|---|
| Isolation | Physical | Strong (hypervisor) | Process-level (shared kernel) | Platform-managed | Platform-managed, per invocation |
| Start-up | Minutes to hours | Minutes | Seconds | Seconds-minutes | Milliseconds-seconds |
| Density/utilisation | Low | Medium | High | High | Very high |
| Operational effort | Very high | High | Medium | Low | Very low |
| Control | Full | High | Medium | Low | Minimal |
| Portability | Low | Medium (images) | High | Low-medium | Low |
| Billing | Per hour/month | Per second/hour | Per second | Per hour | Per ms + request |
| Best fit | HPC, big DBs, special hardware | Legacy/general workloads | Microservices, CI/CD, portable apps | Web apps, APIs | Event-driven, spiky tasks |
| Examples | AWS metal instances | EC2, Azure VM | Docker on EKS/AKS/GKE | App Service, Beanstalk | Lambda, Functions, Cloud Run |

**Industry examples:** a stock exchange runs its matching engine on bare metal (deterministic microsecond latency) while its market-data portal runs in containers; e-commerce runs product-search microservices on Kubernetes and nightly invoice generation as serverless functions; a hospital lifts its Windows legacy information system to VMs while building the new patient app on PaaS.

---

## 2. Infrastructure as Code (IaC) - concepts

**Definition:** IaC is the practice of defining, provisioning, and managing infrastructure (networks, servers, databases, permissions) through **machine-readable definition files** stored in version control, reviewed, tested, and executed by an automation engine - so environments are created repeatably and consistently.

**IaC workflow:** engineer writes code -> pushes to Git -> CI pipeline validates + produces an execution plan + policy checks -> approval -> IaC engine calls provider APIs -> results recorded in a **state store** -> periodic comparison detects **configuration drift** (manual changes) for correction.

### 2.1 Key concepts (definitions to quote)

| Concept | Meaning |
|---|---|
| Declarative vs imperative | Declarative (Terraform, CloudFormation) describes the desired END STATE; imperative (shell script, CLI) describes the STEPS. Ansible is largely declarative modules but executes tasks in written order |
| Idempotency | Running the same code repeatedly gives the same result; existing desired-state resources are left unchanged |
| Immutable vs mutable | Immutable: never patch servers - build a new image and replace them. Mutable: update in place |
| State and drift | Terraform keeps a state file mapping code to real resources; drift = difference between actual and declared configuration |
| Provisioning vs configuration management | Provisioning CREATES infrastructure (VPCs, VMs); configuration management INSTALLS/configures software. Terraform = provisioning; Ansible = configuration management; often used together |
| GitOps | Git is the single source of truth; agents (Argo CD, Flux) make live systems match the repository |

**Benefits:** speed, consistency, no manual errors, version history/audit trail, easy DR (rebuild environments from code), cost control (destroy environments after use), documentation as code.
**Challenges:** learning curve; state and secrets management; mistakes replicate at scale; code review/testing needed; tool differences across clouds.

**Manual vs IaC (exam table):**

| Parameter | Manual (console/scripts) | Infrastructure as Code |
|---|---|---|
| Speed | Slow, repetitive | Minutes for entire environments |
| Consistency | Dev/test/prod "snowflakes" | Identical environments from the same code |
| Auditability | Who changed what? | Git history + PR review |
| Rollback | Rebuild from memory | Re-apply previous code version |
| Scalability | Does not scale | Scales via loops and modules |
| Error rate | High | Low (validated and tested) |

---

## 3. Ansible (configuration management)

**Ansible** (Michael DeHaan; now Red Hat) is an open-source automation tool for configuration management, application deployment, and orchestration. Its defining feature: **agentless** - it connects to managed nodes over **SSH (Linux) or WinRM (Windows)**, runs small Python modules, and removes them after execution. Automation is written in human-readable **YAML playbooks**.

### 3.1 Components

| Component | Meaning |
|---|---|
| Control node | Machine where Ansible is installed and playbooks run (Linux/macOS, not Windows) |
| Managed nodes | Servers/devices/cloud endpoints being configured; no agent - only SSH + Python |
| Inventory | List of managed nodes grouped (static INI/YAML or dynamic from AWS/Azure/GCP) |
| Modules | Units of work (apt, yum, copy, template, service, user, ec2_instance) - each **idempotent** |
| Tasks / plays / playbooks | Task calls a module; play maps hosts to tasks; playbook = YAML file with one or more plays |
| Handlers | Tasks run only when notified of a change (restart a service only if its config changed) |
| Roles / collections | Reusable packages of tasks, templates, variables; Ansible Galaxy hosts shared roles |
| Variables + Jinja2 templates | Parameterise playbooks; generate configuration files |
| AWX / Ansible Automation Platform | Web UI, RBAC, scheduling, REST API for enterprise use |

### 3.2 Worked example: install and configure Nginx

**inventory.ini:**

```ini
[webservers]
web1 ansible_host=10.0.11.10
web2 ansible_host=10.0.12.10

[dbservers]
db1 ansible_host=10.0.21.10

[all:vars]
ansible_user=ec2-user
ansible_ssh_private_key_file=~/.ssh/demo-key.pem
```

**site.yml:**

```yaml
---
- name: Configure web tier
  hosts: webservers
  become: true
  vars:
    http_port: 80
  tasks:
    - name: Install nginx
      ansible.builtin.package:
        name: nginx
        state: present
    - name: Deploy site configuration from template
      ansible.builtin.template:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf
      notify: Restart nginx
    - name: Ensure nginx is running and enabled at boot
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
  handlers:
    - name: Restart nginx
      ansible.builtin.service:
        name: nginx
        state: restarted
```

**Running and expected output:**

```text
$ ansible webservers -i inventory.ini -m ping              # connectivity check -> "pong"
$ ansible-playbook -i inventory.ini site.yml --check       # dry run, applies nothing
$ ansible-playbook -i inventory.ini site.yml

PLAY [Configure web tier]
TASK [Install nginx]            changed: [web1]  changed: [web2]
TASK [Deploy site configuration] changed: [web1] changed: [web2]
RUNNING HANDLER [Restart nginx] changed: [web1]  changed: [web2]
PLAY RECAP
web1 : ok=5  changed=4  unreachable=0  failed=0
web2 : ok=5  changed=4  unreachable=0  failed=0
```

**Idempotency proof:** running the playbook a SECOND time reports every task `ok` with `changed=0` and no handler fires - the desired state already exists.

---

## 4. Terraform (provisioning)

**Terraform** (HashiCorp; open-source fork **OpenTofu** exists) is a **declarative, cloud-agnostic** IaC tool for provisioning. Infrastructure is described in **HCL** (HashiCorp Configuration Language); Terraform builds a **dependency graph** and creates resources in parallel where possible.

### 4.1 Workflow (five commands)

```text
1. Write .tf files defining resources.
2. terraform init    -> downloads provider plugins, configures the state backend
3. terraform plan    -> refreshes state, shows exactly what will be added (+),
                        changed (~) or destroyed (-)
4. terraform apply   -> after confirmation, calls provider APIs, updates state
5. terraform destroy -> removes everything the configuration manages
```

A **remote state backend** (S3 bucket + DynamoDB locking, Azure Storage, Terraform Cloud) lets teams share state safely; **state locking** prevents two simultaneous applies.

**Core components:** Terraform Core (reads config, builds graph, manages state), **providers** (plugins for AWS/Azure/GCP/Kubernetes/GitHub), **resources**, **data sources** (read-only lookups), variables, outputs, locals, **modules** (reusable packages), and **state**.

Advantages: multi-cloud; clear plan before change; large module ecosystem; declarative + idempotent; dependency handling.
Limitations: the state file is sensitive and must be protected; not for in-server configuration; provider coverage lags new features; licence change led to OpenTofu.

### 4.2 Worked example: VPC + subnet + two web servers

```hcl
terraform {
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
  }
}
provider "aws" { region = var.region }

variable "region"        { default = "ap-south-1" }
variable "instance_type" { default = "t3.micro" }

resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
  tags       = { Name = "demo-vpc", Environment = "dev" }
}
resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.1.0/24"
  map_public_ip_on_launch = true
}
data "aws_ami" "al2023" {
  most_recent = true
  owners      = ["amazon"]
  filter { name = "name", values = ["al2023-ami-*-x86_64"] }
}
resource "aws_instance" "web" {
  count         = 2
  ami           = data.aws_ami.al2023.id
  instance_type = var.instance_type
  subnet_id     = aws_subnet.public.id
  tags = { Name = "web-${count.index}", Environment = "dev",
           Owner = "cse-dept", CostCenter = "CC101" }
}
output "public_ips" { value = aws_instance.web[*].public_ip }
```

```text
$ terraform init
$ terraform fmt && terraform validate
$ terraform plan -out=tfplan      # Plan: 4 to add, 0 to change, 0 to destroy
$ terraform apply tfplan          # Apply complete! Resources: 4 added
$ terraform destroy
Outputs: public_ips = ["13.233.x.x", "13.126.x.x"]
```

Explanation: references like `aws_vpc.main.id` tell Terraform the subnet depends on the VPC (created first); `count = 2` builds two instances; the plan shows 4 additions; a second apply prints "No changes" (declared = real state); the tags feed cost allocation (Section 6).

### 4.3 Ansible vs Terraform vs CloudFormation (exam table)

| Parameter | Ansible | Terraform | AWS CloudFormation |
|---|---|---|---|
| Primary purpose | Configuration management, app deployment, orchestration | Infrastructure provisioning | AWS infrastructure provisioning |
| Language | YAML playbooks | HCL | JSON/YAML templates |
| Approach | Procedural tasks with declarative modules | Declarative | Declarative |
| Agent | Agentless (SSH/WinRM) | No agent; calls cloud APIs | Managed service in AWS |
| State | No state file; checks the live system | State file (local/remote), plan before apply | Stack state held by AWS |
| Multi-cloud | Yes (collections) | Yes (providers) | AWS only |
| Typical use | Install packages, patch servers, deploy apps | Create VPCs, VMs, DBs, K8s clusters | AWS stacks with native integration |
| Strength | Simple, no agents, strong OS configuration | Plan/apply workflow, module ecosystem | Deep AWS integration, rollback on failure |
| Limitation | Slower at scale; not a full cloud lifecycle | Not for in-server configuration; state handling | Vendor-specific |

**Case study - bank environment factory:** Terraform modules define a standard application environment (VPC, subnets, LB, database, IAM roles); app teams request environments via pull request; a pipeline applies the Terraform plan, then Ansible hardens the OS and installs agents. Environment creation falls from **three weeks to under an hour**, every environment meets the same security baseline, and unused test environments are destroyed nightly to save cost.

---

## 5. Assessing the fit to business needs (8 dimensions)

No single technology fits every workload. Architects evaluate **eight dimensions**: cost, architectural fit, performance, compliance, elasticity requirements, control requirements, CSP lock-in, SLAs. The decision flow: strict regulation -> private/hybrid/compliant regions; variable demand -> containers/serverless with autoscaling; steady demand -> reserved VMs/bare metal; OS/hardware control -> IaaS/bare metal; lock-in unacceptable -> open standards (Kubernetes, Terraform); validate with a cost model, performance tests, and SLA review before a pilot.

| Dimension | What to evaluate |
|---|---|
| **Cost** | Total Cost of Ownership: compute + storage + egress + licences + support + staff + migration + downtime. Cloud shifts CapEx -> OpEx. Pitfalls: ignoring data-transfer charges, over-provisioned instances, idle resources |
| **Architectural fit** | Monolithic/stateful/licence-bound legacy -> VMs or bare metal; stateless/modular -> containers/PaaS; event-driven short tasks -> serverless. Consider statefulness, coupling, OS/hardware dependencies, **data gravity** (large datasets are expensive to move), integration, refactoring effort |
| **Performance** | Latency, throughput, IOPS, start-up time, consistency. Bare metal = predictable; VMs = noisy-neighbour risk; serverless = cold starts. Benchmark with JMeter/k6/Locust in a pilot; choose near-user regions; add CDN/caching |
| **Compliance** | DPDP Act 2023 (India), RBI data-localisation for payment data, GDPR, HIPAA, PCI-DSS. Verify certifications (ISO 27001/27017/27018, SOC 1/2), in-jurisdiction regions, customer-managed key encryption, audit logs, right-to-audit. Strict cases -> private cloud, dedicated hosts, sovereign regions |
| **Elasticity** | Demand pattern: steady, cyclical, spiky, unpredictable. Variable -> autoscaling/containers/serverless; steady -> reserved capacity. Speed needed (seconds for flash sales vs hours for batch) and max scale |
| **Control** | Custom kernel, hypervisor settings, hardware tuning -> IaaS/bare metal (higher ops effort). Feature focus -> PaaS/serverless. Match control to team skills |
| **CSP lock-in** | Cost/difficulty of leaving a provider due to proprietary services, APIs, formats, egress fees. Managed DBs, serverless, proprietary AI increase lock-in; VMs/containers on open standards reduce it. **Mitigation:** Kubernetes, open-source DBs (PostgreSQL/MySQL), Terraform multi-cloud IaC, abstraction layers, portable formats, documented exit strategy, multi-cloud for critical workloads. Trade-off: avoiding lock-in means giving up managed convenience - decide by risk |
| **SLAs** | Contract defining promised levels (monthly uptime %), measurement, exclusions, **service credits**. Related: **SLI** (measured indicator), **SLO** (internal objective), **RTO** (recovery time objective), **RPO** (recovery point objective), support response times, durability |

**Three-year TCO numerical (solved):**

```text
On-premises: hardware 60 + data centre 18 + licences 12 + staff 45 = Rs 135 lakh
Cloud:       licences 12 + staff 24 + compute/storage 66 + transfer/support 9 = Rs 111 lakh
Saving = Rs 24 lakh (17.8%). Larger with variable demand; smaller with flat, high load.
```

**SLA downtime table (memorise):**

| Availability | Downtime / 30-day month | Downtime / year |
|---|---|---|
| 99% | 7.2 hours | 3.65 days |
| 99.9% ("three nines") | 43.2 minutes | 8.76 hours |
| 99.95% | 21.6 minutes | 4.38 hours |
| 99.99% ("four nines") | 4.32 minutes | 52.6 minutes |
| 99.999% ("five nines") | 25.9 seconds | 5.26 minutes |

**SLA numericals (solved):**

```text
1. Downtime at 99.9% for a 30-day month:
   30 x 24 x 60 = 43,200 minutes; allowed = 43,200 x 0.001 = 43.2 minutes.

2. Composite SLA (series): web 99.95% x database 99.95% x storage 99.9%
   = 0.9995 x 0.9995 x 0.999 = 0.99800 -> 99.80% (~86 min/month) -
   LOWER than any single component.

3. Redundancy (parallel): two 99% web servers behind an LB:
   1 - (0.01 x 0.01) = 99.99% - HIGHER than either alone.
```

**Weighted scoring model (payments API workload):**

| Criterion (weight) | Bare metal | VMs | Managed containers | Serverless |
|---|---|---|---|---|
| Cost (25) | 2 | 3 | 4 | 5 |
| Architectural fit (15) | 3 | 4 | 5 | 3 |
| Performance (15) | 5 | 4 | 4 | 3 |
| Compliance (20) | 4 | 4 | 4 | 3 |
| Elasticity (10) | 1 | 3 | 4 | 5 |
| Control (10) | 5 | 4 | 3 | 1 |
| Lock-in avoidance (5) | 5 | 4 | 4 | 2 |
| **Weighted total /5** | **3.35** | **3.65** | **4.05** | **3.45** |

Calculation for containers: (25x4 + 15x5 + 15x4 + 20x4 + 10x4 + 10x3 + 5x4)/100 = 405/100 = **4.05**; bare metal = 335/100 = 3.35. **Managed containers win** for this workload; changing weights (e.g., performance-heavy high-frequency trading) can flip the result.

**Hospital case study:** EHR (strict compliance, legacy) -> VMs in a compliant regional cloud with private link (hybrid); patient app (variable demand, stateless) -> managed containers with autoscaling; imaging archive (huge, rarely accessed) -> object storage with archive tiers + customer-managed-key encryption; contract: 99.95% SLA and RPO <= 15 minutes for the EHR.

---

## 6. Cloud resource provisioning and scaling

### 6.1 Scaling: traditional vs cloud

**Scaling** adjusts resources to workload. **Vertical (scale up/down)** changes one machine's size (more CPU/RAM - simple, restart usually needed, bounded by the largest machine; suits databases). **Horizontal (scale out/in)** changes the NUMBER of machines (near-linear growth + fault tolerance behind an LB; needs stateless/distributed design). Cloud adds **elastic scaling**: automatic, rapid, both directions.

| Parameter | Traditional data centre | Cloud |
|---|---|---|
| Time to add capacity | Weeks-months (procurement, racking) | Seconds-minutes |
| Capacity planning | Forecast peak 3-5 years ahead | Scale to current demand; forecast only commitments |
| Over-provisioning | Common (utilisation 10-30%) | Minimised by autoscaling |
| Under-provisioning risk | High at unexpected peaks | Low (quotas/design) |
| Scaling down | Hardware already paid; no saving | Immediate cost saving |
| Direction | Mostly up (bigger hardware) | Out and up; scale-in automatic |
| Cost model | CapEx, fixed | OpEx, variable |
| Granularity | Whole servers | Individual vCPUs, GBs, function executions |

(Demand graph insight: traditional capacity is bought for the peak - the shaded area is paid-but-idle; cloud capacity follows demand; a spike beyond the traditional limit causes outages, while the cloud adds capacity.)

### 6.2 Provisioning approaches and auto-scaling techniques

Provisioning: **static** (fixed in advance - simple, wasteful/risky), **dynamic/on-demand** (allocated as requests arrive, released after), **self-service via APIs/IaC** (console, CLI, Terraform), **purchase options** (on-demand; reserved/committed; **spot/preemptible** spare capacity at up to ~90% discount, reclaimable - chosen by workload tolerance), and **placement/scheduling** (bin-packing, affinity/anti-affinity, AZ spreading).

**Auto-scaling policy types:**

| Technique | How it works | Typical use |
|---|---|---|
| Manual | Admin changes desired capacity | Planned events, testing |
| Scheduled | Capacity changes at fixed times (9 am: +10 servers) | Predictable daily/weekly patterns, result days |
| Reactive/step | CPU > 70% for 5 min -> add 2; < 30% -> remove 1 | Simple workloads |
| **Target tracking** | Keep a metric near a target (avg CPU 50%); service computes capacity | Most web apps; easiest to manage |
| Predictive | ML forecasts load, pre-provisions | Recurring but fast-changing patterns |
| Event/queue-driven | Scale on queue length/events (KEDA, Lambda concurrency) | Batch, async workers |

**Auto Scaling Group architecture (draw this):** users -> load balancer (with health checks) -> instances publishing metrics (CPU, request count) to monitoring -> scaling policy evaluates alarms -> ASG uses the **launch template** (image, type, security group, start-up script) to add instances across AZs or remove surplus; a **cooldown period** (e.g., 300 s) prevents oscillation ("flapping"); unhealthy instances are auto-replaced (**self-healing**).

**Target-tracking numerical (solved):**

```text
Current: 4 instances at 80% average CPU; target = 50%.
Desired = ceil(current capacity x current metric / target)
        = ceil(4 x 80 / 50) = ceil(6.4) = 7 instances
Load falls to 20% on 7 instances:
Desired = ceil(7 x 20 / 50) = ceil(2.8) = 3 instances (minimum 2 respected)
(The Kubernetes Horizontal Pod Autoscaler uses the same formula - Unit IV.)
```

**AWS CLI - ASG with target tracking:**

```bash
aws autoscaling create-auto-scaling-group --auto-scaling-group-name web-asg \
  --launch-template LaunchTemplateName=web-lt,Version='$Latest' \
  --min-size 2 --max-size 10 --desired-capacity 4 \
  --vpc-zone-identifier "subnet-0aaa1111,subnet-0bbb2222" \
  --target-group-arns <TARGET_GROUP_ARN> --health-check-type ELB

aws autoscaling put-scaling-policy --auto-scaling-group-name web-asg \
  --policy-name cpu50 --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{
    "PredefinedMetricSpecification":
      {"PredefinedMetricType":"ASGAverageCPUUtilization"},
    "TargetValue": 50.0 }'
```

(CloudWatch creates the high/low alarms automatically; `describe-scaling-activities` shows "Launching a new EC2 instance ... Cause: alarm TargetTracking-... in state ALARM".)

**Flash-sale example:** scheduled scaling raises the minimum from 4 to 30 instances at 11:45 pm (warm servers), target tracking on requests/instance handles surprises, CDN caching absorbs reads; after the sale capacity returns to 4. Used by ticket-booking, exam-result, and tax-filing portals.

### 6.3 Economics of scaling: right-sizing, tagging, reserved instances

**FinOps** (Cloud Financial Operations) brings financial accountability to cloud spending. Three syllabus levers:

**Right-sizing** - match instance type/size to measured workload (2+ weeks of CPU/memory/network/disk data). Tools: AWS Compute Optimizer, Azure Advisor, GCP Recommender. Actions: downsize, change family (compute/memory/storage-optimised), terminate idle, move to burstable or ARM (Graviton).

**Right-sizing numerical (solved):** an 8-vCPU instance at $0.34/h runs at 12% average, 30% peak CPU. A 4-vCPU instance at $0.17/h peaks ~60% - acceptable. Monthly saving per instance = (0.34 - 0.17) x 730 h = **$124.1**; for 50 instances = **$6,205/month (~50%)**.

**Tagging** - key-value labels (Environment=prod, Owner=cse-dept, CostCenter=CC101, Project=ERP) enabling **cost allocation/chargeback, automation** (stop all Environment=dev at night), security policy, governance. Enforced via AWS Organizations tag policies / Azure Policy.

```bash
aws ec2 create-tags --resources i-0123456789abcdef0 \
  --tags Key=Environment,Value=dev Key=CostCenter,Value=CC101
aws resourcegroupstaggingapi get-resources \
  --tag-filters Key=Environment,Values=dev --query 'ResourceTagMappingList[].ResourceARN'
```

**Reserved instances, savings plans, spot:**

| Option | Description | Discount | Commitment | Best for |
|---|---|---|---|---|
| On-demand | Pay per second/hour, no commitment | None | None | Unpredictable, short-lived work |
| Reserved Instances / CUDs | Commit to capacity for 1/3 years | ~40-70% | 1-3 years | Steady workloads (DBs, core services) |
| Savings Plans | Commit to spend per hour, flexible across types | ~66-72% | 1-3 years | Steady spend, changing mix |
| **Spot / Preemptible** | Unused capacity, reclaimable at short notice | **Up to ~90%** | None | Fault-tolerant batch, CI builds, big-data jobs |
| Free tier / credits | Limited free usage | 100% (limited) | None | Learning, trials |

**Break-even graph insight:** on-demand cost rises linearly with hours; a 1-year reservation is a fixed amount. Break-even = 0.062 / 0.10 = **62% utilisation** (~5,431 h/year): above 62%, reserved wins; below, on-demand. Always-on year: on-demand $876 vs reserved $543.12 (**38% saving**).

Best practices: cover the baseline with reservations; handle peaks with on-demand/autoscaling; spot for tolerant jobs; set budgets and alerts; schedule non-production shutdown; delete unattached disks and old snapshots; use storage tiers; review monthly cost reports. Balance cost vs performance: scaling has diminishing returns (Amdahl's law) - define a performance target (e.g., p95 < 300 ms) and pick the cheapest configuration meeting it.

### 6.4 Exam scenario: minimising demand-spike costs (Q3A) and spot instances (Q3B)

**Q3A framework:**

```text
1. Forecast + scheduled scaling so capacity is warm before the spike.
2. Target-tracking autoscaling for surprises; scale-in after the spike.
3. Cover the baseline with reserved instances/savings plans; serve the
   spike with on-demand; run fault-tolerant spike work on SPOT (up to 90% off).
4. CDN caching + queues to flatten the load reaching servers.
5. Right-size + tag for visibility; budgets and alerts to catch runaway cost.
```

**Q3B framework (spot instances):**

```text
1. Definition: provider's unused capacity offered at up to ~90% discount,
   reclaimable on short notice (with a 2-minute warning on AWS).
2. Role in cost optimisation: batch processing, CI builds, big-dataanalytics,
   rendering, stateless workers - anything fault-tolerant and interruption-tolerant.
3. Design requirements: checkpointing, idempotent jobs, mixed instance pools,
   spot blocks/fleet diversification, graceful drain on reclamation.
4. Never for: stateful databases, latency-critical primary paths.
```

### 6.5 Exam scenario: physical security and compliance frameworks (Q4A/Q4B)

**Q4A (data-centre physical security) framework:**

```text
Layered controls providers maintain:
1. Perimeter: fencing, 24x7 guards, vehicle checks, surveillance.
2. Buildings: secure entries, biometrics + badge multi-factor mantraps.
3. Zones: cages/cages-in-cages; restricted access per zone, logged.
4. Environment: redundant power (UPS + generators), cooling, fire detection
   and suppression (FM-200), water leak detection.
5. Hardware: secure transport, locked cabinets, media destruction on disposal.
6. Monitoring: CCTV, access logs, regular audits and certifications.
7. Staff: background checks, least-privilege physical access, escort policies.
(Customer's view: certifications + audit reports prove these controls.)
```

**Q4B (compliance frameworks) framework:**

```text
1. Definition: published control sets that standardise security/privacy practices
   and are independently audited (certifications).
2. Examples: ISO 27001/27017/27018 (information security + cloud privacy),
   SOC 1/2/3 (service organisation controls), PCI-DSS (card payments),
   HIPAA (health data), GDPR (EU personal data), India's DPDP Act 2023,
   RBI localisation for payment data.
3. Significance: proves due diligence, shortens customer security reviews,
   is often contractually/regulatorily required, defines shared responsibility,
   and builds trust; providers publish compliance-ready regions and audit reports.
```

---

## 7. Managing storage (object, block, file, database)

### 7.1 The four storage types (comparison table - exam-ready)

| Parameter | Block | File | Object | Database |
|---|---|---|---|---|
| Data model | Fixed-size blocks in volumes | Hierarchical files/directories | Flat objects: data + metadata + unique key | Structured rows/tables, documents, key-value, graph |
| Access | Block protocols (iSCSI, NVMe) via OS file system | NFS, SMB | REST/HTTP APIs, SDKs | SQL, driver, API |
| Sharing | Normally one VM (limited multi-attach) | Many clients simultaneously | Unlimited clients over Internet | Many connections |
| Performance | Highest IOPS, lowest latency | Moderate, throughput scales | Higher latency, very high aggregate throughput | Tuned for queries/transactions |
| Scalability | Tens of TB per volume | Petabyte elastic | Virtually unlimited | Vertical + replicas/sharding |
| Cost | High | Medium | Lowest per GB | Highest (compute included) |
| AWS | EBS, instance store | EFS, FSx | S3, Glacier | RDS, Aurora, DynamoDB |
| Azure | Managed Disks | Azure Files, NetApp Files | Blob Storage | Azure SQL, Cosmos DB |
| GCP | Persistent Disk, Hyperdisk | Filestore | Cloud Storage | Cloud SQL, Spanner, Firestore |
| Typical use | Boot disks, databases, transactional apps | Shared content, home dirs, CMS | Backups, images, video, logs, data lakes, static sites | Transactional/analytical data |

### 7.2 Monitoring storage

Tools: CloudWatch, Azure Monitor, Google Cloud Monitoring, Prometheus/Grafana, storage analytics.

| Type | Key metrics | Why |
|---|---|---|
| Block | IOPS, throughput (MB/s), latency, queue length, burst balance, free space | High queue length/latency = bottleneck; exhausted burst credit throttles |
| File | Throughput utilisation, client connections, I/O limit %, free capacity, burst credits | Shared file systems throttle at limits |
| Object | Bucket size/object count, GET/PUT counts, 4xx/5xx errors, first-byte latency, replication lag, cost by class | Detects hot objects, unauthorised requests, cost growth |
| Database | CPU, connections, read/write latency, IOPS, free storage, replica lag, deadlocks, slow queries | Predicts saturation and failures |

```bash
aws cloudwatch get-metric-statistics --namespace AWS/EBS --metric-name VolumeQueueLength \
  --dimensions Name=VolumeId,Value=vol-0abc123def4567890 \
  --start-time 2026-11-03T00:00:00Z --end-time 2026-11-04T00:00:00Z \
  --period 300 --statistics Average

aws cloudwatch put-metric-alarm --alarm-name rds-free-storage-low \
  --namespace AWS/RDS --metric-name FreeStorageSpace \
  --dimensions Name=DBInstanceIdentifier,Value=orders-db \
  --statistic Average --period 300 --evaluation-periods 2 \
  --threshold 10737418240 --comparison-operator LessThanThreshold \
  --alarm-actions <SNS_TOPIC_ARN>
```

(Sustained EBS queue length above 1-2 per provisioned 1,000 IOPS suggests saturation; the alarm fires if the DB's free storage stays below 10 GiB for two periods.)

### 7.3 Block storage management

- Provisioning: **SSD** (gp3 general purpose, io2 provisioned IOPS) for transactional work; **HDD** (st1, sc1) for sequential throughput; size/IOPS/throughput often changeable online.
- **Snapshots:** point-in-time incremental backups in object storage; used for backup, cloning, DR; automated with lifecycle policies (Data Lifecycle Manager, Azure Backup).
- Encryption with provider- or customer-managed keys; attach only to authorised instances.
- Housekeeping: delete unattached volumes and old snapshots (silent cost).
- Example: a 500 GB gp3 volume at $0.08/GB-month = $40/month; **4 TB of unattached volumes = 4,096 x 0.08 = $327.7/month wasted**.

### 7.4 File storage management

Elastic file systems (**EFS, Azure Files, Filestore**) grow/shrink automatically and mount on many servers, containers, or functions at once. Choose performance modes (general purpose vs max I/O; bursting vs provisioned throughput) and classes (standard vs infrequent access). Tasks: POSIX/ACL permissions, encryption in transit/at rest, backup, lifecycle to cold tiers, quotas. Uses: CMS, shared dev environments, ML training data, NAS lift-and-shift.

```bash
sudo mkdir -p /mnt/shared
sudo mount -t nfs4 -o nfsvers=4.1 fs-0123abcd.efs.ap-south-1.amazonaws.com:/ /mnt/shared
df -h /mnt/shared     # elastic FS reports a huge nominal size (8.0E); pay only for stored data
```

### 7.5 Object storage management

- Objects = data + metadata + unique key, in **buckets**; durability typically **99.999999999% ("eleven nines")** via multi-device/multi-zone replication.
- **Tiers:** hot (Standard) -> Infrequent Access -> Archive (Glacier, Azure Archive, Coldline/Archive): cheaper per GB but with retrieval fees/delays.
- **Lifecycle policies** auto-transition or expire objects; **versioning, cross-region replication, object lock (WORM)** protect against deletion and support compliance; **security:** block public access by default, bucket policies/IAM, SSE-S3/SSE-KMS encryption, pre-signed URLs, access logging.

```json
{ "Rules": [{ "ID": "logs-tiering", "Status": "Enabled",
  "Filter": { "Prefix": "logs/" },
  "Transitions": [ { "Days": 30, "StorageClass": "STANDARD_IA" },
                   { "Days": 90, "StorageClass": "GLACIER" } ],
  "Expiration": { "Days": 365 } }] }
```

```bash
aws s3api put-bucket-lifecycle-configuration --bucket college-logs \
  --lifecycle-configuration file://lifecycle.json
aws s3 cp access.log s3://college-logs/logs/2026/11/access.log
```

**Storage-tiering numerical (solved):** hospital stores 100 TB (102,400 GB) of images; prices per GB-month: Standard $0.023, IA $0.0125, Archive $0.004.

```text
All Standard: 102,400 x 0.023 = $2,355/month
Tiered (10% Standard, 30% IA, 60% Archive):
  (10,240 x 0.023) + (30,720 x 0.0125) + (61,440 x 0.004)
  = 235.5 + 384.0 + 245.8 = $865/month  -> about 63% saving
```

### 7.6 Database storage management

- **Managed relational** (RDS/Aurora, Azure SQL, Cloud SQL): automated provisioning, patching, backups, replication, failover. **NoSQL** (DynamoDB, Cosmos DB, Firestore, Bigtable): horizontal scale for key-value/document/wide-column. **In-memory caches** (ElastiCache, Azure Cache for Redis) cut latency.
- **HA/DR:** Multi-AZ synchronous standby with automatic failover; cross-region read replicas; point-in-time recovery (RPO of minutes).
- **Scaling:** vertical (bigger class), read replicas, storage autoscaling, sharding; serverless DBs scale capacity automatically.
- **Monitoring/tuning:** CPU, memory, connections, replica lag, slow-query logs, Performance Insights; alarms on free storage.
- **Security:** private subnets, encryption at rest/in transit, IAM DB authentication, secrets vault, audit logging.

```bash
aws rds create-db-instance --db-instance-identifier orders-db --engine mysql \
  --db-instance-class db.t3.medium --allocated-storage 100 \
  --max-allocated-storage 500 --multi-az --storage-encrypted \
  --master-username admin --manage-master-user-password --backup-retention-period 7
aws rds create-db-instance-read-replica --db-instance-identifier orders-db-replica \
  --source-db-instance-identifier orders-db
```

**Case study - media/e-commerce storage design:** block (SSD) for transactional DB servers; file storage shared by web servers for product feeds; object storage for images (CDN-served), invoices, backups with lifecycle rules; managed relational DB Multi-AZ for orders + NoSQL for sessions/carts; alarms on DB free storage, volume queue length, S3 errors; tag-based monthly reports showed image storage as the largest cost -> tiering + compression cut storage cost ~40%.

---

## 8. Common exam mistakes

1. Saying containers have hypervisor-level isolation - they share the host kernel (namespaces/cgroups only).
2. Bare metal billed per month/hour with slow provisioning - not per millisecond.
3. Confusing Ansible (configuration management, agentless SSH) with Terraform (provisioning, state file, cloud APIs).
4. Forgetting Terraform's plan/apply/destroy workflow or that a second apply shows "No changes" (idempotency).
5. Quoting the composite SLA as higher than any component - series components MULTIPLY (99.95 x 99.95 x 99.9 = 99.80%, lower).
6. Parallel redundancy: 1 - (0.01 x 0.01) = 99.99%, not 99% + 99%.
7. Using ceil correctly in target tracking: 4 x 80/50 = 6.4 -> 7 instances (not 6).
8. Forgetting the cooldown period and self-healing in ASG answers.
9. Right-sizing without the utilisation evidence (12% average, 30% peak).
10. Spot instances for stateful databases - spot is only for interruption-tolerant work.
11. Mixing storage types: databases do NOT run on object storage; block gives the highest IOPS.
12. Forgetting the "11 nines" object durability and the retrieval fees/delays of archive tiers.
13. In tiering numericals, mis-splitting the percentages (10/30/60 of 102,400 GB).

---

## 9. Rapid revision

### 9.1 One-line definitions

| Term | Definition |
|---|---|
| Bare metal | Entire physical server, no hypervisor; predictable performance, slow provisioning |
| Hypervisor | Software splitting hardware into VMs (Type 1 bare-metal: ESXi/KVM/Hyper-V/Nitro; Type 2: VirtualBox) |
| Container | App + dependencies sharing the host kernel; namespaces isolate, cgroups limit |
| Serverless containers | Fargate/Cloud Run: containers billed per use, scale to zero |
| IaC | Managing infrastructure via version-controlled machine-readable definitions |
| Declarative vs imperative | Desired end state (Terraform) vs explicit steps (scripts) |
| Idempotency | Same code run twice -> same result; no duplicate changes |
| Immutable infrastructure | Replace servers with new images instead of patching |
| Configuration drift | Difference between declared (code) and actual infrastructure |
| Ansible | Agentless configuration management via YAML playbooks over SSH/WinRM |
| Playbook / play / task / handler | YAML file / hosts+tasks mapping / module call / change-triggered task |
| Terraform | Declarative multi-cloud provisioning in HCL with plan/apply/destroy and state |
| State file / drift | Code-to-resource map / live-vs-declared difference |
| TCO | Total cost of ownership: hardware, space, licences, staff, transfer, downtime |
| CSP lock-in | Cost/difficulty of leaving a provider (proprietary services, egress fees) |
| SLA / SLI / SLO | Contracted commitment / measured metric / internal objective |
| RTO / RPO | Recovery time objective / recovery point (data loss) objective |
| Composite SLA | Series components multiply: 0.9995 x 0.9995 x 0.999 = 99.80% |
| Vertical vs horizontal scaling | Bigger machine / more machines behind a balancer |
| Target tracking | Autoscaling to hold a metric at a target: ceil(capacity x metric / target) |
| Cooldown | Pause between scaling actions preventing flapping |
| FinOps | Financial accountability practice for cloud spending |
| Right-sizing | Matching instance size to measured utilisation |
| Reserved / Savings Plan / Spot | 1-3-year capacity commit (~40-70%) / spend commit (~66-72%) / reclaimable spare capacity (~90% off) |
| Block / file / object / DB storage | Volumes (EBS) / shared NFS-SMB (EFS) / buckets+keys (S3) / managed SQL-NoSQL (RDS/DynamoDB) |
| Eleven nines | 99.999999999% object-storage durability |
| Lifecycle policy | Auto-transition objects across tiers / expire them |
| Snapshot | Point-in-time incremental block-volume backup in object storage |
| Multi-AZ database | Synchronous standby + automatic failover |
| Read replica | Asynchronous copy offloading read queries |

### 9.2 Mnemonics

- Spectrum: **"Bare VMs Can Please Serverless"** (Bare metal, VMs, Containers, PaaS, Serverless) - abstraction and speed rise; control falls.
- IaC concepts: **"D-I-I-S-P-G"** = Declarative, Idempotent, Immutable, State, Provisioning-vs-config, GitOps.
- Fit dimensions: **C-A-P-C-E-C-L-S** = "Cost And Performance Come From Elasticity, Control, Lock-in, SLAs."
- Scaling policies: **M-S-R-T-P-E** = Manual, Scheduled, Reactive, Target-tracking, Predictive, Event-driven.
- Storage: **B-F-O-D** = "Block is Fast, File is Friendly, Object is Open, Database is Demanding."
- Purchase options: **"Reserve the base, scale the peak, spot the batch."**

### 9.3 Quick reference

```text
Spectrum   : bare metal (hours) -> VM (min) -> container (s) -> PaaS -> serverless (ms)
Ansible    : agentless SSH; YAML playbook; idempotent; handler on change
Terraform  : init -> plan (+ ~ -) -> apply -> destroy; state + locking; HCL
SLA nines  : 99% = 7.2 h/mo; 99.9 = 43.2 min; 99.99 = 4.32 min; 99.999 = 25.9 s
Composite  : multiply series components; parallel: 1 - product of failures
Scaling    : desired = ceil(capacity x metric / target)
Spot       : up to ~90% off, reclaimable; batch/CI only; checkpoint jobs
Storage    : block=highest IOPS | file=shared NFS | object=11 nines, cheapest/GB
Tiering    : hot -> IA -> archive with lifecycle; 10/30/60 split saved 63%
```

---

## 10. Practice questions

### 10.1 MCQs

1. Which technology gives exclusive use of an entire physical server?
   - A) containers
   - B) bare metal
   - C) PaaS
   - D) serverless

2. Containers isolate applications using:
   - A) hypervisors
   - B) namespaces and cgroups
   - C) separate guest OS
   - D) VLANs

3. Which IaC tool is agentless and uses YAML playbooks?
   - A) Terraform
   - B) CloudFormation
   - C) Ansible
   - D) Kubernetes

4. `terraform plan` shows:
   - A) cost report
   - B) what will be added/changed/destroyed
   - C) provider versions
   - D) application logs

5. Running an Ansible playbook a second time shows:
   - A) all tasks fail
   - B) changed=0 (idempotency)
   - C) duplicate resources
   - D) a new state file

6. Terraform stores the mapping of code to real resources in:
   - A) Git LFS
   - B) the state file
   - C) CloudWatch
   - D) the inventory

7. Composite SLA of 99.95%, 99.95%, and 99.9% in series is about:
   - A) 99.999%
   - B) 99.9%
   - C) 99.80%
   - D) 99.5%

8. Two independent 99% servers behind a load balancer give:
   - A) 99%
   - B) 98%
   - C) 99.99%
   - D) 100%

9. 4 instances at 80% CPU with a 50% target -> desired capacity:
   - A) 5
   - B) 6
   - C) 7
   - D) 8

10. Spot instances offer discounts up to about:
    - A) 30%
    - B) 50%
    - C) 70%
    - D) 90%

11. Right-sizing an 8-vCPU ($0.34/h) instance to 4 vCPU ($0.17/h) saves per instance per month (730 h):
    - A) $61.2
    - B) $124.1
    - C) $244
    - D) $17

12. Highest IOPS and lowest latency belong to:
    - A) object storage
    - B) file storage
    - C) block storage
    - D) archive storage

13. Object storage durability is typically:
    - A) 99.9%
    - B) 99.99%
    - C) 99.999%
    - D) 99.999999999%

14. The prescaler-style component that divides clock frequency for a timer relates to which storage type's monitoring? (Metadata: none - instead:) Which storage class has retrieval fees and delays?
    - A) Standard
    - B) Infrequent access
    - C) Archive
    - D) All tiers

15. Serverless billing is per:
    - A) VM-hour
    - B) invocation + GB-second
    - C) user/month
    - D) provisioned cluster

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | Bare metal = whole physical server |
| 2 | B | Namespaces isolate, cgroups limit |
| 3 | C | Ansible = agentless SSH + YAML |
| 4 | B | Plan previews +, ~, - changes |
| 5 | B | Second run: nothing to change |
| 6 | B | State file maps code to resources |
| 7 | C | Series multiply: 99.80% |
| 8 | C | 1 - (0.01 x 0.01) = 99.99% |
| 9 | C | ceil(4 x 80/50) = ceil(6.4) = 7 |
| 10 | D | Spot up to ~90% off |
| 11 | B | (0.34-0.17) x 730 = $124.1 |
| 12 | C | Block = highest IOPS |
| 13 | D | Eleven nines durability |
| 14 | C | Archive = retrieval fees + delay |
| 15 | B | FaaS billing model |

---

### 10.2 Short-answer questions

**Q1. Arrange bare metal, VMs, containers, PaaS, and serverless by start-up time and control.**

**Answer:** Start-up: bare metal (minutes-hours) -> VMs (minutes) -> PaaS (seconds-minutes) -> containers (seconds) -> serverless (ms-seconds). Control is the reverse: full on bare metal down to minimal (code only) on serverless.

---

**Q2. Differentiate declarative and imperative IaC with examples.**

**Answer:** Declarative describes the desired end state and the engine computes steps (Terraform, CloudFormation); imperative scripts the steps explicitly (shell, AWS CLI). Ansible is largely declarative modules but executes tasks in written order.

---

**Q3. What is idempotency, and how does Ansible demonstrate it?**

**Answer:** Re-running the same code yields the same result with no duplicate changes. In Ansible, a second playbook run reports every task ok/changed=0 and no handlers fire, because all resources already match the declared state.

---

**Q4. Why does Terraform need a state file, and what is drift?**

**Answer:** The state file maps configuration to real resources, enabling plan diffs, dependency graphs, and team sharing (remote backend + locking). Drift is any manual difference between live infrastructure and the code, which the next plan detects.

---

**Q5. Define SLI, SLO, SLA, RTO, and RPO.**

**Answer:** SLI = the measured indicator; SLO = the internal objective on that indicator; SLA = the contractual commitment with remedies (credits); RTO = maximum acceptable restoration time; RPO = maximum acceptable data loss window.

---

**Q6. Differentiate vertical and horizontal scaling.**

**Answer:** Vertical: resize one machine (simple, restart, capped by the largest instance - suits DBs). Horizontal: add/remove machines behind a load balancer (near-linear growth, fault tolerance, needs stateless design).

---

**Q7. When are spot instances appropriate and inappropriate?**

**Answer:** Appropriate: fault-tolerant, interruptible work - batch processing, CI builds, big-data analytics, rendering (up to ~90% discount, with checkpointing). Inappropriate: stateful databases and latency-critical primary paths, because capacity is reclaimable on short notice.

---

**Q8. Why does object storage offer eleven-nines durability?**

**Answer:** Data is redundantly replicated across multiple devices and availability zones, so simultaneous multi-device failures are astronomically unlikely; block and file storage do not replicate as widely.

---

### 10.3 Long-answer questions

**Q1. Compare bare metal, VMs, containers, PaaS, and serverless across isolation, start-up, density, effort, control, portability, billing, and best fit.**

**Answer:** Section 1.2 table + the VM-vs-container diagram + the three industry examples (exchange, e-commerce, hospital).

---

**Q2. Explain Infrastructure as Code: concepts, benefits, challenges, and the manual-vs-IaC comparison.**

**Answer:** Definition + workflow (Git -> CI -> plan -> apply -> state -> drift detection); key concepts (declarative/imperative, idempotency, immutable/mutable, state/drift, provisioning vs configuration, GitOps); benefits and challenges; Table in Section 2.1.

---

**Q3. Write an Ansible playbook to install and configure Nginx on two web servers, and explain idempotency from its output.**

**Answer:** inventory.ini + site.yml from Section 3.2 with handlers; the three run commands (ping, --check, apply); PLAY RECAP; second-run behaviour (changed=0, no handler).

---

**Q4. Write a Terraform configuration to create a VPC, a subnet, and two web servers; explain the workflow.**

**Answer:** main.tf from Section 4.2; init/fmt/validate/plan/apply/destroy; dependency ordering via references; count indexing and tags; outputs; "No changes" on re-apply.

---

**Q5. Assess the fit of deployment technologies to business needs across the eight dimensions.**

**Answer:** Section 5's dimension table (cost/TCO, architectural fit incl. data gravity, performance/benchmarks, compliance incl. DPDP-RBI-GDPR-HIPAA-PCI, elasticity patterns, control vs skills, lock-in + mitigations, SLAs); add the weighted scoring model and hospital case study.

---

**Q6. Compute SLA downtime and composite availability (three numericals).**

**Answer:** 99.9% -> 43.2 min/month; series composite 99.95 x 99.95 x 99.9 = 99.80% (~86 min); parallel 2 x 99% = 99.99%. Explain why series lowers and parallel raises availability.

---

**Q7. Explain traditional vs cloud scaling, auto-scaling policy types, and solve the target-tracking numerical.**

**Answer:** Section 6 tables; the ASG architecture (LB + health checks + launch template + cooldown + self-healing); the 4-at-80% -> 7-instances and 7-at-20% -> 3-instances calculations; flash-sale combination (scheduled + target tracking + CDN).

---

**Q8. Explain the economics of scaling: right-sizing, tagging, and purchase options with numericals.**

**Answer:** FinOps; right-sizing example ($124.1 per instance, $6,205 for 50); tagging + CLI + automation; purchase-option table; break-even at 62% utilisation (38% saving always-on); best-practice list.

---

**Q9. Compare block, file, object, and database storage and explain their management.**

**Answer:** Section 7.1 table; monitoring metrics + CloudWatch commands; block (SSD/HDD, snapshots, $327.7 waste example); file (EFS mount over NFS4.1); object (11 nines, tiers, lifecycle JSON, versioning/WORM, security); database (Multi-AZ + replica CLI, HA/DR, scaling, security); the tiering numerical ($2,355 -> $865, 63%); the media/e-commerce case study.

---

**Q10. A spike doubles your traffic for 6 hours daily. Design a cost-optimised scaling strategy.**

**Answer:** Scheduled scaling warms capacity before the spike; target tracking handles surprise; baseline covered by reservations; spike served on-demand (or spot for tolerant jobs); CDN caching flattens reads; queues buffer writes; tag-based reports verify; budgets/alerts guard against runaway cost.

---

## 11. Glossary

| Term | Meaning |
|---|---|
| Snowflake environment | Manually-built environment that differs from others |
| Noisy neighbour | Co-tenant whose load degrades your VM performance |
| VM sprawl | Uncontrolled proliferation of forgotten VMs |
| WinRM | Windows remote-management protocol used by Ansible |
| Jinja2 | Templating engine generating Ansible configuration files |
| Ansible Galaxy | Community repository of reusable roles |
| HCL | HashiCorp Configuration Language used by Terraform |
| Provider plugin | Terraform adapter for a cloud/Kubernetes/GitHub API |
| Module | Reusable Terraform package of resources |
| Launch template | ASG blueprint: image, type, security group, start-up script |
| Flapping | Rapid oscillation of scaling actions; prevented by cooldown |
| Self-healing | Automatic replacement of unhealthy instances |
| Graviton | AWS ARM-based instance family used in right-sizing |
| Savings Plan | Commitment to an hourly spend, flexible across instance types |
| Showback / chargeback | Reporting / billing costs back to owning teams via tags |
| Data gravity | The pull exerted by large datasets, making moves expensive |
| Burst balance | Credits governing gp2/EFS burst performance |
| WORM | Write-once-read-many retention for compliance (object lock) |
| SSE-KMS | Server-side encryption with customer-managed KMS keys |
| Sharding | Horizontal partitioning of database data across servers |

---

## 12. Unit 2 checklist

- [ ] Place all five technologies on the spectrum and recite the comparison table.
- [ ] Give each technology's working, advantages, disadvantages, and best-fit workloads.
- [ ] Define IaC and its key concepts (declarative, idempotent, immutable, state/drift, GitOps).
- [ ] Write and run an Ansible playbook (inventory, tasks, handlers) and prove idempotency.
- [ ] Write a Terraform config (VPC + subnet + instances) and walk init/plan/apply/destroy.
- [ ] Compare Ansible, Terraform, and CloudFormation.
- [ ] Assess the 8 fit dimensions with the TCO and hospital case studies.
- [ ] Solve SLA numericals: downtime per nines, composite (series), parallel redundancy.
- [ ] Build the weighted scoring model and justify the winning technology.
- [ ] Compare traditional vs cloud scaling; list the six auto-scaling policy types.
- [ ] Solve target-tracking capacity (ceil formula) and describe ASG architecture.
- [ ] Solve right-sizing and break-even numericals; explain tagging and its CLI.
- [ ] Compare block/file/object/database storage and their monitoring metrics.
- [ ] Manage each storage type: snapshots, NFS mounting, lifecycle tiers, Multi-AZ replicas.
- [ ] Solve the storage-tiering numerical (63% saving) and quote eleven-nines durability.
- [ ] Answer the exam scenarios: demand-spike costs, spot instances, physical security, compliance frameworks.

---

**Next chapter when you are ready:** Unit 3 - Cloud Security and Service Agreements (authentication vs authorization, CIA triad, infrastructure/data security, jurisdiction, IAM, CSAs/SLAs).
