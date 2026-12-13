# Unit 4: Containerization and Orchestration

**Course:** 23CSE3014 - Cloud Foundation and Deployment  
**Unit:** IV - Containerization and Orchestration (9 hours) | **CO4**  
**Prepared from:** `CFD UNIT-IV Notes.pdf` (23 pages), `Unit IV.pptx` (26 slides), Assignment 2, and the end-semester question paper.

**Syllabus (Unit IV):** introduction to virtualisation (containers): what are containers (Docker, Kubernetes), benefits of containerization, creating and managing containers - container orchestration with Kubernetes: introduction, deploying and managing applications, scaling applications - microservices and serverless: microservices architecture, FaaS and serverless computing, pros and cons.

---

## 0. How to use these notes

1. The **VM vs container table** and the **containerization process** (write -> Dockerfile -> build -> push -> deploy) are the core exam questions (Q7A/Q7B).
2. Learn the **Kubernetes architecture** (control plane + worker node components) and the **deployment.yaml/service/ingress relationship** - draw them.
3. The **HPA formula** and the **node-capacity numerical** are 5-mark calculations.
4. The end-sem asks: **containerization process (Q7A)**, **container images vs VM images (Q7B)**, **industry use cases (Q8A)**, **scalability and resource efficiency (Q8B)** - Section 9 gives ready frameworks, plus the container-vs-VM security comparison from Assignment 2.
5. Use Section 12 for revision and Section 13 for practice.

---

## 1. From virtual machines to containers

**Virtualisation** abstracts physical hardware so several isolated environments share it:

- **Hardware virtualisation (VMs):** a **hypervisor** emulates a complete computer for each **guest OS**.
- **Operating-system-level virtualisation (containerisation):** partitions a single OS kernel into isolated user-space instances called **containers**. No separate guest OS -> lighter, faster to start, higher density.

### 1.1 How containers achieve isolation (four mechanisms - quote all)

| Mechanism | What it does |
|---|---|
| **Namespaces** (isolation) | Each container gets its own view of process IDs (PID), network interfaces (NET), mount points (MNT), hostname (UTS), inter-process communication (IPC), and users (USER) |
| **Control groups (cgroups)** | Limit and account CPU, memory, disk I/O, and network per container - "noisy neighbour" control |
| **Union/layered file systems (OverlayFS)** | An image is a stack of read-only layers; a thin writable layer is added at run time; layers are shared between images/containers, saving space and download time |
| **Security features** | Capabilities, seccomp profiles, AppArmor/SELinux, and rootless mode reduce the shared-kernel attack surface |

**VM vs container stacks:**

```text
VMs:        [App][App]      each with [Guest OS] on [Hypervisor] on [Host OS/Hardware]
Containers: [App][App][App] on [Container engine] on [Host OS] on [Hardware]
            (ALL containers SHARE the host kernel - no guest OS)
```

### 1.2 VMs vs containers (exam table)

| Parameter | Virtual machine | Container |
|---|---|---|
| Virtualisation level | Hardware (hypervisor) | Operating system (shared kernel) |
| Size | Gigabytes (full guest OS) | Megabytes (app + libraries) |
| Start-up time | Tens of seconds to minutes | Milliseconds to seconds |
| Isolation | Strong; separate kernels | Process-level; shared kernel (weaker boundary) |
| OS support | Any guest OS | Same kernel family as host (Linux containers on Linux; Windows on Windows) |
| Density per host | Tens | Hundreds |
| Portability | Image format differs between hypervisors | **OCI** image runs on any compliant runtime |
| Typical use | Legacy apps, multi-OS, strong isolation | Microservices, CI/CD, cloud-native apps |

**Density numerical (solved):** host with 64 GB RAM, 4 GB reserved for the host; each app instance needs 2 GB.

```text
As VMs:  +1 GB guest-OS overhead -> 3 GB per instance -> (64-4)/3 = 20 VMs
As containers: +0.1 GB overhead   -> 2.1 GB per instance -> (64-4)/2.1 = 28 containers
= 40% more instances on the same hardware.
```

### 1.3 Docker and Kubernetes relationship

- A **container image** is a read-only template with the app and everything to run it (code, runtime, libraries, env vars, config); a **container** is a running instance of an image. The **Open Container Initiative (OCI)** standardises image/runtime formats so images built with one tool run on others.
- **Docker (2013)** popularised containers: write a Dockerfile -> build an image -> push to a registry -> run anywhere. Other tools: Podman, containerd, CRI-O, LXC/LXD, Buildah.
- **Kubernetes (K8s)** - open-sourced by Google in 2014, now under the CNCF; the name is Greek for "helmsman" - is the standard **orchestrator** that deploys, scales, heals, and networks containers across a cluster.
- **Relationship:** Docker runs ONE container on ONE host; Kubernetes manages THOUSANDS across many hosts.

**Docker architecture (client -> daemon -> containerd/runc -> registry):** the Docker client sends commands to the Docker daemon (REST API); the daemon builds/stores images, manages networks and volumes, and uses containerd + runc to create containers (setting up namespaces and cgroups); images are pulled/pushed to registries (Docker Hub, Amazon ECR, Azure Container Registry, Google Artifact Registry); many containers instantiate from one image.

### 1.4 Benefits and limitations of containerization

Benefits: **portability/consistency** ("build once, run anywhere" - kills "works on my machine"); **efficiency/density** (shared kernel + layers); **speed** (seconds to start -> rapid scaling, fast CI/CD, quick rollback); **dependency isolation** (different library versions co-exist on one host); **microservices enabler**; **immutable infrastructure + versioning** (images tagged, never modified - deployment = replacing containers with a new image); **DevOps automation** (image = CI artefact promoted through environments); **cost saving** (better VM utilisation).

Limitations: **weaker isolation than VMs** (shared kernel); stateful data need **persistent volumes**; orchestration adds **complexity**; image **vulnerabilities/supply-chain risks** need scanning; monitoring many short-lived containers is harder.

---

## 2. Creating and managing containers (the containerization process - exam Q7A)

### 2.1 Step 1 - write the application

```python
# app.py - a small Flask web service
from flask import Flask, jsonify
import os, socket

app = Flask(__name__)

@app.route("/")
def home():
    return jsonify(message="Hello from the cloud",
                   host=socket.gethostname(),
                   version=os.getenv("APP_VERSION", "1.0"))

@app.route("/health")
def health():
    return "OK", 200

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

```text
requirements.txt:
flask==3.0.3
gunicorn==22.0.0
```

### 2.2 Step 2 - write the Dockerfile

```dockerfile
FROM python:3.11-slim                # small base image
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt   # cached layer
COPY app.py .
ENV APP_VERSION=1.0
RUN useradd -m appuser && chown -R appuser /app
USER appuser                         # do not run as root
EXPOSE 5000
HEALTHCHECK CMD python -c "import urllib.request as u;u.urlopen('http://localhost:5000/health')"
CMD ["gunicorn", "-b", "0.0.0.0:5000", "app:app"]
```

**Dockerfile explanation (quote in the exam):** each instruction creates a **layer**. Copying requirements.txt and installing dependencies BEFORE copying the source means the dependency layer is **cached and reused** when only app.py changes - faster builds. **USER** runs the process as non-root (security best practice); **EXPOSE** documents the port; **HEALTHCHECK** lets Docker mark the container healthy/unhealthy; **CMD** specifies the start command (gunicorn = production web server).

### 2.3 Step 3 - build, run, and manage

```bash
$ docker build -t myrepo/hello:1.0 .          # build image
$ docker images                               # list images
$ docker run -d --name web -p 8080:5000 -e APP_VERSION=1.1 myrepo/hello:1.0
$ docker ps                                   # running containers
$ curl http://localhost:8080/
$ docker logs -f web                          # follow logs
$ docker exec -it web sh                      # shell inside the container
$ docker stats --no-stream                    # CPU/memory usage
$ docker stop web && docker rm web            # stop and remove
$ docker login && docker push myrepo/hello:1.0
```

```text
$ docker ps
CONTAINER ID  IMAGE             COMMAND                STATUS       PORTS
3f9c1a2b7d10  myrepo/hello:1.0  "gunicorn -b 0.0.0.0…" Up 12 seconds 0.0.0.0:8080->5000/tcp
$ curl http://localhost:8080/
{"host":"3f9c1a2b7d10","message":"Hello from the cloud","version":"1.1"}
```

(`-d` = background; `-p 8080:5000` maps host to container port; `-e` sets an env variable; the container ID appears as the hostname, proving the code runs inside the container.)

### 2.4 Lifecycle, data, networking, multi-container apps

- **Lifecycle:** Dockerfile -> build -> immutable image -> push/pull registry -> container (states: created -> running -> paused -> stopped -> removed). Containers are disposable - persistent data goes in a **volume** or external service.
- **Volumes/bind mounts:** `docker run -v dbdata:/var/lib/mysql mysql:8` persists data beyond the container's life.
- **Networks:** containers on the same user-defined bridge network resolve each other by name; ports are published for external access.
- **Resource limits:** `--memory 512m --cpus 1.5` (cgroups).
- **Docker Compose** defines multi-container apps in one YAML file:

```yaml
services:
  web:
    build: .
    ports: ["8080:5000"]
    environment: { DB_HOST: db }
    depends_on: [db]
  db:
    image: mysql:8
    environment: { MYSQL_ROOT_PASSWORD_FILE: /run/secrets/dbpass }
    volumes: [ "dbdata:/var/lib/mysql" ]
volumes:
  dbdata:
```

(`docker compose up -d` starts both containers on a private network; the web service reaches the DB at hostname "db"; the named volume keeps data across recreations.)

### 2.5 Image management and security best practices

- Small official base images (slim/alpine/**distroless**) + **multi-stage builds** (keep compilers out of the final image).
- Pin versions; avoid `latest` in production; tag with the Git commit or semantic version.
- **Scan** images (Trivy, ECR scanning, Defender) and **sign** them (Cosign); private registries.
- Run as non-root, drop capabilities, read-only file systems; **never bake secrets into images**.
- One process per container; log to standard output.

**CI/CD example:** a fintech start-up builds a Docker image on every commit (GitHub Actions), scans it, pushes to ECR, deploys the SAME image to test and production - environment-difference defects largely disappear, and a bad release is rolled back by redeploying the previous image tag within minutes.

---

## 3. Container orchestration with Kubernetes

Running a few containers by hand is simple; running hundreds across many servers is not. **Container orchestration** automates deployment, scheduling, networking, scaling, health management, and updates. **Kubernetes** provides: automatic scheduling, **self-healing** (restart failed containers, replace nodes), service discovery + load balancing, horizontal scaling, **rolling updates and rollbacks**, configuration/secret management, and storage orchestration.

### 3.1 Cluster architecture (draw this)

```text
CONTROL PLANE                          WORKER NODES
+-------------------------------+      +--------------------------------+
| kube-apiserver (entry point)  |      | kubelet (node agent, runs pods)|
| etcd (cluster state store)    | <--> | kube-proxy (Service networking)|
| kube-scheduler (assign pods)  |      | container runtime              |
| kube-controller-manager       |      |   (containerd / CRI-O)         |
| cloud-controller-manager      |      | [Pod][Pod][Pod]                |
+-------------------------------+      +--------------------------------+
```

| Component | Role |
|---|---|
| **kube-apiserver** | REST front end of the control plane; validates and stores objects; the only entry point (kubectl, CI/CD) |
| **etcd** | Distributed key-value store holding the entire cluster state |
| **kube-scheduler** | Chooses a node for each unscheduled pod (CPU/memory/constraints) |
| **kube-controller-manager** | Runs reconciliation loops (replica, node, endpoint, job) comparing desired vs actual state |
| **cloud-controller-manager** | Integrates with cloud APIs (load balancers, disks, routes) |
| **kubelet** | Node agent: runs and monitors the pods assigned to its node |
| **kube-proxy** | Implements Service networking (iptables/IPVS) |

### 3.2 Kubernetes objects (concepts table)

| Object | Role |
|---|---|
| **Pod** | Smallest deployable unit: one or more containers sharing network and storage |
| **ReplicaSet / Deployment** | Keep the desired number of identical pods; Deployment adds rolling updates and rollbacks |
| StatefulSet / DaemonSet / Job / CronJob | Stateful apps; one pod per node; run-to-completion and scheduled tasks |
| **Service** | Stable virtual IP + DNS name load-balancing over pods (ClusterIP, NodePort, LoadBalancer) |
| **Ingress** | HTTP/HTTPS routing and TLS termination to Services |
| ConfigMap / Secret | External configuration and sensitive data |
| PersistentVolume / PersistentVolumeClaim | Durable storage requested by pods |
| Namespace | Virtual cluster partition for teams/environments, with quotas and RBAC |

### 3.3 Managed Kubernetes and container services

| Option | AWS | Azure | Google | Characteristics |
|---|---|---|---|---|
| Managed Kubernetes | **EKS** | **AKS** | **GKE** | Provider runs the control plane; customer manages node pools |
| Serverless containers on K8s | EKS on Fargate | AKS virtual nodes | GKE Autopilot | No node management; pay per pod resources |
| Serverless containers (no K8s API) | ECS on Fargate, App Runner | Azure Container Apps | Cloud Run | Scale-to-zero; Knative under the hood |
| Registry | ECR | Azure Container Registry | Artifact Registry | Private image storage with scanning |

**Azure Container Apps (self-study):** serverless container platform running microservices and jobs WITHOUT managing Kubernetes; HTTP + event-driven autoscaling (**KEDA**) including scale-to-zero; revisions with traffic splitting (blue-green/canary); Dapr integration; managed environment (VNet). Less control than AKS but much lower ops effort; unlike Azure Functions it runs any container and long-running services.

**Decision flow:** short event-driven code -> **functions**; need the full K8s API/operators/custom networking/portability -> **managed Kubernetes**; container or web API with minimal ops -> **serverless containers**; conventional web app without containers -> **PaaS**.

---

## 4. Deploying and managing applications with Kubernetes

Kubernetes uses a **declarative model**: you submit YAML manifests describing the DESIRED state; controllers continuously make the real state match.

### 4.1 deployment.yaml (3 replicas, probes, limits)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: hello, labels: { app: hello } }
spec:
  replicas: 3
  selector: { matchLabels: { app: hello } }
  strategy:
    type: RollingUpdate
    rollingUpdate: { maxSurge: 1, maxUnavailable: 0 }
  template:
    metadata: { labels: { app: hello } }
    spec:
      containers:
      - name: hello
        image: myrepo/hello:1.0
        ports: [{ containerPort: 5000 }]
        env:
        - name: APP_VERSION
          valueFrom: { configMapKeyRef: { name: hello-config, key: version } }
        resources:
          requests: { cpu: "250m", memory: "128Mi" }
          limits:   { cpu: "500m", memory: "256Mi" }
        readinessProbe: { httpGet: { path: /health, port: 5000 }, initialDelaySeconds: 3 }
        livenessProbe:  { httpGet: { path: /health, port: 5000 }, initialDelaySeconds: 10 }
```

### 4.2 service.yaml and ingress.yaml

```yaml
apiVersion: v1
kind: Service
metadata: { name: hello-svc }
spec:
  selector: { app: hello }
  ports: [{ port: 80, targetPort: 5000 }]
  type: ClusterIP
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata: { name: hello-ing }
spec:
  rules:
  - host: hello.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend: { service: { name: hello-svc, port: { number: 80 } } }
```

**How the objects relate (draw this):** Ingress -> Service -> (label selector app=hello) -> Pods created by the ReplicaSet of the Deployment. The Service keeps a stable DNS name (hello-svc) even as pods are replaced. **Requests/limits** tell the scheduler the pod's needs (250 millicores = 0.25 vCPU) and maximum. The **readiness probe** controls whether a pod receives traffic; the **liveness probe** restarts a hung container. **Rolling update** maxSurge 1 / maxUnavailable 0 = one extra pod created, no ready pod removed before its replacement is ready -> **zero downtime**.

### 4.3 kubectl commands (with expected output)

```bash
$ kubectl create configmap hello-config --from-literal=version=1.0
$ kubectl apply -f deployment.yaml -f service.yaml
$ kubectl get pods -o wide
$ kubectl describe deployment hello
$ kubectl logs deploy/hello --tail=20
$ kubectl set image deployment/hello hello=myrepo/hello:2.0   # rolling update
$ kubectl rollout status deployment/hello
$ kubectl rollout undo deployment/hello                       # rollback
$ kubectl delete pod hello-6d8f7c9b5-abcde                    # test self-healing

NAME                   READY  STATUS   RESTARTS  AGE  NODE
hello-6d8f7c9b5-abcde  1/1    Running  0        2m   node-1
hello-6d8f7c9b5-fgh12  1/1    Running  0        2m   node-2
hello-6d8f7c9b5-ijk34  1/1    Running  0        2m   node-2

$ kubectl rollout status deployment/hello
deployment "hello" successfully rolled out
```

Explanation: `apply` submits desired state; pods spread across nodes; `set image` triggers a rolling update (new pods pass readiness, old pods terminate one by one); `rollout undo` returns to the previous ReplicaSet; deleting a pod makes the ReplicaSet controller create a replacement immediately - **self-healing**.

### 4.4 Other management features

- **Helm:** the package manager for Kubernetes - bundles manifests as **charts** with templated values (`helm install shop ./chart -f prod-values.yaml`).
- **ConfigMaps/Secrets:** non-sensitive settings vs credentials (Secrets preferably integrated with a cloud key vault, encrypted at rest).
- **Storage:** PersistentVolumeClaims bind to cloud disks (EBS, Azure Disk, Persistent Disk) via **CSI drivers**; StatefulSets give stable identity to databases.
- **Security:** RBAC, namespaces, NetworkPolicies, Pod Security Standards, image scanning, secrets encryption.
- **GitOps:** Argo CD or Flux continuously sync cluster state with Git.
- **Observability:** Prometheus + Grafana (metrics), Fluent Bit/Loki (logs), OpenTelemetry (traces).

---

## 5. Scaling applications in a Kubernetes cluster

Scaling happens at **three levels**: pods (count), pod size (requests/limits), and nodes.

| Mechanism | What scales | Trigger | Notes |
|---|---|---|---|
| Manual scaling | Deployment replicas | `kubectl scale deploy/hello --replicas=6` | Simple, no automation |
| **Horizontal Pod Autoscaler (HPA)** | Number of pod replicas | CPU, memory, custom/external metrics | Most common; needs resource requests + metrics server |
| Vertical Pod Autoscaler (VPA) | Pod CPU/memory requests | Observed usage | Restarts pods on resize; do not combine with HPA on the same metric |
| Cluster Autoscaler / Karpenter | Number of worker nodes | Pending pods (no node capacity); underutilised nodes | Cloud integration (EKS/AKS/GKE) |
| KEDA (event-driven) | Replicas, incl. scale to zero | Queue length, Kafka lag, cron, HTTP | Used by Azure Container Apps |

**HPA + Cluster Autoscaler together (draw):** pods publish usage to the metrics service; every **15 seconds** the HPA compares observed vs target and changes the replica count; unschedulable (Pending) pods trigger the **Cluster Autoscaler** to add nodes; when load falls, pods then idle nodes are removed.

**HPA formula:**

```text
desiredReplicas = ceil( currentReplicas x currentMetricValue / targetMetricValue )
bounded by minReplicas and maxReplicas
```

**hpa.yaml - keep CPU near 60%, 3-10 replicas:**

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: hello-hpa }
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: hello }
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource: { name: cpu, target: { type: Utilization, averageUtilization: 60 } }
  behavior:
    scaleDown: { stabilizationWindowSeconds: 300 }
```

```text
$ kubectl get hpa hello-hpa --watch
NAME        REFERENCE          TARGETS   MINPODS  MAXPODS  REPLICAS
hello-hpa   Deployment/hello   18%/60%   3        10       3
hello-hpa   Deployment/hello   95%/60%   3        10       3
hello-hpa   Deployment/hello   95%/60%   3        10       5
hello-hpa   Deployment/hello   58%/60%   3        10       5
```

**Numericals (solved):**

```text
1. HPA: 3 replicas at 95% CPU vs target 60%:
   desired = ceil(3 x 95 / 60) = ceil(4.75) = 5 replicas
   Later 5 replicas at 20%: desired = ceil(5 x 20 / 60) = ceil(1.67) = 2,
   but minReplicas = 3 -> result is 3.

2. Node capacity: node allocatable = 3.8 vCPU, 14 GiB; each pod requests
   0.5 vCPU and 1 GiB. CPU allows floor(3.8/0.5) = 7 pods; memory allows 14
   -> limit = 7 pods per node.
   To run 50 pods: ceil(50 / 7) = 8 nodes (Cluster Autoscaler adds them).
```

**Industry example (ticket booking):** a booking platform runs search/booking services on managed Kubernetes; a promotion scales the search service from 10 to **80 pods** in minutes on a requests-per-second custom metric, the Cluster Autoscaler adds nodes, overnight it returns to 10; rolling updates ship features without a maintenance window.

---

## 6. Microservices and serverless

### 6.1 Microservices architecture

A **microservices architecture** structures an application as small, autonomous services aligned to business capabilities (Catalogue, Cart, Orders, Payments), independently deployable, each **owning its data**, communicating over well-defined APIs or events - typically containers on Kubernetes.

**Reference architecture (draw):** clients -> **API gateway** (authenticates, rate-limits, routes) -> services, each with containers and its **own database** ("database per service": SQL for orders, NoSQL for catalogue); synchronous REST/gRPC when an immediate answer is needed; **asynchronous events** (Order service publishes OrderPlaced, consumed by Payment and Inventory) for decoupling; plus service discovery, central config/secrets, and observability (metrics, logs, distributed tracing).

**Principles and patterns:**

| Principle/pattern | Meaning |
|---|---|
| Single responsibility / bounded context (DDD) | Each service owns one business capability and its data |
| Decentralised data + **Saga pattern** | No shared database; cross-service consistency via sequences of local transactions with compensating actions |
| API gateway + BFF | Single entry point per client type |
| Service discovery + LB | Services find each other by name (Kubernetes DNS, Consul) |
| Resilience patterns | Timeouts, retries with exponential back-off, **circuit breaker**, bulkhead, fallbacks |
| Service mesh (Istio, Linkerd) | Sidecar proxies giving mutual TLS, traffic management, retries, telemetry - without code changes |
| Event-driven + CQRS | For scalability |
| DevOps culture | Each team "builds it and runs it" with an independent CI/CD pipeline |

**Circuit breaker (simplified Python):**

```python
import time, requests

class CircuitBreaker:
    def __init__(self, max_failures=3, reset_after=30):
        self.max_failures, self.reset_after = max_failures, reset_after
        self.failures, self.opened_at = 0, None

    def call(self, url):
        if self.opened_at and time.time() - self.opened_at < self.reset_after:
            raise RuntimeError("circuit open: failing fast")   # OPEN state
        try:
            r = requests.get(url, timeout=2)
            r.raise_for_status()
            self.failures, self.opened_at = 0, None            # CLOSED again
            return r.json()
        except Exception:
            self.failures += 1
            if self.failures >= self.max_failures:
                self.opened_at = time.time()                   # trip breaker
            raise

payment = CircuitBreaker()
```

After 3 consecutive failures the breaker **opens** and calls fail immediately for 30 s - preventing a failing Payment service from exhausting Order-service threads (**cascading failure**). After reset, a trial call closes the circuit if it succeeds.

**Communication styles:**

| Style | Examples | Advantages | Disadvantages |
|---|---|---|---|
| Synchronous request/response | REST/HTTP, gRPC | Simple, immediate answer | Tight temporal coupling; cascading failures |
| Asynchronous messaging | Kafka, RabbitMQ, SQS/SNS, Service Bus | Loose coupling, buffers spikes, retry | Eventual consistency; harder debugging |
| Event streaming | Kafka, Kinesis, Event Hubs | Replayable history, real-time analytics | Operational complexity |

Examples: Netflix runs hundreds of microservices with circuit breakers and chaos testing; Amazon moved to services owned by "two-pizza teams"; a bank separates Accounts/Payments/Cards/Notifications so a notifications failure never blocks payments.

### 6.2 FaaS and serverless computing

**Serverless** = run code without provisioning servers: the platform allocates resources on demand, scales automatically, charges only for execution. **FaaS** is its compute part (small stateless event-triggered functions); **BaaS** covers managed backends (DynamoDB/Cosmos/Firestore, Cognito/Entra External ID, storage, messaging). **Serverless containers** (Cloud Run, Azure Container Apps, Fargate) bring the model to container workloads.

**Execution model:** (1) trigger arrives (HTTP, queue, DB change, timer); (2) warm environment found or created (**cold start**); (3) handler runs up to the configured limit (15 min on AWS Lambda); (4) result returned; environment frozen for reuse; (5) concurrent events -> parallel instances; idle ones reclaimed. Functions must be **stateless**.

**Cold vs warm start (with mitigations):** a cold start creates the sandbox, downloads the package, starts the runtime, initialises libraries - here **~750 ms vs ~50 ms** warm. Mitigations: provisioned concurrency/minimum instances, smaller packages, lighter runtimes (Go, Node.js, Python over a big JVM), lazy imports, snapshot technology (Lambda SnapStart).

**Azure Function (Python, HTTP trigger):**

```python
import azure.functions as func
import json

app = func.FunctionApp()

@app.route(route="grade", auth_level=func.AuthLevel.FUNCTION)
def grade(req: func.HttpRequest) -> func.HttpResponse:
    try:
        marks = float(req.params.get("marks", ""))
    except ValueError:
        return func.HttpResponse("marks must be a number", status_code=400)
    g = "A" if marks >= 80 else "B" if marks >= 60 else "C"
    return func.HttpResponse(json.dumps({"marks": marks, "grade": g}),
                             mimetype="application/json")
```

```bash
$ func azure functionapp publish collegefuncs
$ curl "https://collegefuncs.azurewebsites.net/api/grade?marks=72&code=<key>"
{"marks": 72.0, "grade": "B"}
```

No server, OS, or scaling configuration written; the first request after idle may include a cold start. (AWS equivalent: the Lambda handler in Unit I.)

**Serverless offerings across clouds:**

| Capability | AWS | Azure | Google |
|---|---|---|---|
| Functions (FaaS) | Lambda | Azure Functions | Cloud Run functions |
| Serverless containers | Fargate, App Runner | Container Apps | Cloud Run |
| API front door | API Gateway | API Management | API Gateway / Apigee |
| Event bus/messaging | EventBridge, SNS, SQS | Event Grid, Service Bus | Eventarc, Pub/Sub |
| Workflows | Step Functions | Logic Apps, Durable Functions | Workflows |
| Serverless database | DynamoDB, Aurora Serverless | Cosmos DB serverless, SQL serverless | Firestore, BigQuery |

**Serverless vs always-on numerical (solved):** function with 512 MB, 200 ms duration:

```text
Per million requests: 1,000,000 x 0.2 s x 0.5 GB = 100,000 GB-s
  x $0.0000166667 = $1.67  +  $0.20 requests  =  $1.87
Always-on small container service: ~$30/month regardless of traffic.
Break-even = 30 / 1.87 = ~16 million requests/month.
Below it serverless is cheaper; at sustained high volume the container wins.
```

### 6.3 Pros and cons of microservices and serverless (exam table)

| Aspect | Microservices | Serverless (FaaS) |
|---|---|---|
| Scalability | Scale each service independently | Automatic per event, to zero |
| Agility | Independent teams/releases; technology freedom | Very fast to build small event-driven features |
| Resilience | Fault isolation with resilience patterns | Provider-managed availability across zones |
| Cost | Pay for running containers/VMs incl. idle; platform ops cost | Pay per execution; no idle cost; expensive at constant high load |
| Operational effort | High: orchestration, networking, observability, security of many services | Very low server management; many small functions to manage |
| Complexity | Distributed issues: latency, eventual consistency, testing, versioning | Debugging/local testing harder; function sprawl |
| Performance | Network hops add latency; steady performance | Cold starts; time and memory limits |
| Portability/lock-in | Containers portable (Kubernetes) | Higher lock-in to provider event/trigger models |
| Best for | Large, complex, evolving systems, multiple teams | Spiky/infrequent workloads, glue code, data processing, variable APIs |

**When to choose which:**

| Situation | Recommended approach |
|---|---|
| Small team, new product, uncertain requirements | Well-structured monolith first; split later |
| Large system, many teams, different scaling per component | Microservices on Kubernetes or serverless containers |
| Sporadic/unpredictable events, file processing, scheduled jobs, IoT ingestion | Serverless functions + managed backends |
| Constant high-throughput, latency-critical, long-running | Containers or VMs (not FaaS) |
| Strict portability requirement | Containers + Kubernetes + open-source components |

**Movie-ticket platform case study (hybrid):** Catalogue, Seat-Booking, Payments, Notifications run as containers on managed Kubernetes with HPA (steady traffic, low predictable latency); poster image resizing, SMS/email confirmations, and nightly reports run as serverless functions triggered by uploads/queue messages (bursty); a message broker connects the two. Result: features ship several times a week, automatic scaling during big releases, near-zero idle cost for batch tasks; trade-offs: distributed tracing, a service mesh for mutual TLS, Kubernetes skills.

---

## 7. Common exam mistakes

1. Saying containers have hypervisor-level or "strong kernel" isolation - it is process-level on a SHARED kernel.
2. Confusing image (read-only template) with container (running instance).
3. Forgetting the four isolation mechanisms (namespaces, cgroups, OverlayFS, security features) - quote all four.
4. Density numerical: forgetting the guest-OS overhead per VM (3 GB) vs container overhead (2.1 GB).
5. Kubernetes: calling a Deployment the smallest unit - the **Pod** is; the Deployment manages ReplicaSets that manage Pods.
6. Mixing up kubelet (node agent) and kube-proxy (Service networking).
7. Confusing readiness (receives traffic?) with liveness (restart if hung?) probes.
8. HPA maths: forgetting ceil(), forgetting min/max bounds, or using 15 s as the answer interval detail incorrectly.
9. Node-capacity numerical: dividing memory when CPU is the binding constraint (take the MINIMUM of the two ratios).
10. Saying FaaS keeps state between invocations - functions are stateless; state lives in external services.
11. In the serverless break-even, forgetting the per-request charge (add $0.20 per million).
12. Writing "serverless = no servers" - servers exist; the customer never provisions them.
13. Omitting the Saga pattern or circuit breaker in microservices resilience answers.

---

## 8. Rapid revision

### 8.1 One-line definitions

| Term | Definition |
|---|---|
| Container | Isolated user-space instance sharing the host kernel (namespaces + cgroups + OverlayFS) |
| Image / container | Read-only template / its running instance |
| OCI | Open Container Initiative: standard image and runtime formats |
| Docker | Container platform: Dockerfile -> build -> registry -> run (daemon + containerd + runc) |
| Kubernetes | CNCF container orchestrator: scheduling, self-healing, discovery, scaling, updates |
| Namespace / cgroup | Kernel isolation view / resource limits per container |
| OverlayFS | Layered file system: read-only image layers + writable container layer |
| Multi-stage build | Dockerfile pattern keeping compilers out of the final image |
| Volume | Persistent storage outliving the container |
| Docker Compose | YAML definition of multi-container local applications |
| Pod | Smallest K8s unit: one or more containers sharing network/storage |
| Deployment / ReplicaSet | Desired pods + rolling updates / keeps the replica count |
| Service / Ingress | Stable virtual IP+DNS over pods / HTTP(S) routing + TLS |
| ConfigMap / Secret | Non-sensitive config / sensitive data |
| PV / PVC | Durable storage / a pod's claim on it |
| kube-apiserver / etcd / scheduler / controller-manager | Control-plane entry point / state store / pod placement / reconciliation loops |
| kubelet / kube-proxy | Node agent / Service networking |
| Helm | Kubernetes package manager (charts) |
| GitOps | Argo CD/Flux syncing cluster state from Git |
| HPA / VPA / Cluster Autoscaler / KEDA | Scale pod count / pod size / nodes / event-driven to zero |
| HPA formula | desired = ceil(current x metric / target), bounded by min/max |
| Microservice | Independently deployable service owning one capability and its data |
| Saga | Distributed transaction as local transactions + compensating actions |
| Circuit breaker | Fails fast after repeated failures to stop cascading failure |
| Service mesh (Istio/Linkerd) | Sidecar proxies for mTLS, traffic management, telemetry |
| FaaS / BaaS | Event-triggered functions / managed backends |
| Cold start | First-invocation latency creating a fresh execution environment |
| Scale to zero | Billing and capacity drop to nothing with no traffic |

### 8.2 Mnemonics

- Isolation quartet: **N-C-O-S** = Namespaces, cgroups, OverlayFS, Security features.
- VM vs container: **"GBs and minutes vs MBs and seconds."**
- K8s control plane: **"API stores, schedules, controls"** = apiserver, etcd, scheduler, controller-manager (+ cloud-controller).
- Worker node: **"Kubelet runs, proxy routes, runtime works."**
- K8s scaling trio: **HPA (pods), VPA (size), Cluster Autoscaler (nodes)** + KEDA for events.
- Resilience patterns: **T-R-C-B-F** = Timeouts, Retries, Circuit breaker, Bulkhead, Fallbacks.
- Serverless mitigations: **"Warm it, shrink it, lighten it, snapshot it."**

### 8.3 Quick reference

```text
Image     : FROM -> COPY -> RUN -> USER -> EXPOSE -> HEALTHCHECK -> CMD
Docker    : build -t | run -d -p -e | ps | logs | exec | stats | push
K8s flow  : Ingress -> Service -> ReplicaSet -> Pods (label selector)
Probes    : readiness = receive traffic | liveness = restart if hung
Rolling   : maxSurge 1, maxUnavailable 0 -> zero downtime
HPA       : desired = ceil(replicas x metric / target); 3@95%/60% -> 5
Nodes     : min(CPU ratio, mem ratio) pods per node; ceil(50/7) = 8 nodes
FaaS      : stateless; <= 15 min Lambda; cold ~750 ms vs warm ~50 ms
Break-even: serverless $1.87/M req vs $30/mo container -> ~16 M req/mo
```

---

## 9. Exam scenario frameworks

### 9.1 The containerization process (Q7A: building, packaging, deploying)

```text
1. BUILD: write the app; write a Dockerfile (base image, cached dependency
   layer, non-root USER, EXPOSE, HEALTHCHECK, CMD); docker build -> image.
2. PACKAGE: tag with commit/version; scan (Trivy) + sign (Cosign);
   push to a private registry (ECR/ACR/Artifact Registry).
3. DEPLOY: Kubernetes Deployment YAML (replicas, probes, resources)
   + Service + Ingress; rolling update (maxSurge 1, maxUnavailable 0);
   kubectl set image for releases; rollout undo for rollback.
4. Note: the same image moves test -> production (environment consistency).
```

### 9.2 Container images vs VM images (Q7B + Assignment Q4/Q6)

```text
1. Contents: image = app + libs on the HOST kernel (MBs) vs VM image =
   app + full guest OS on a hypervisor (GBs).
2. Start: seconds/ms vs tens of seconds-minutes.
3. Isolation: process-level (shared kernel; namespaces/cgroups) vs strong
   (separate kernels).
4. Portability: OCI runs on any compliant runtime vs hypervisor-specific formats.
5. Density: hundreds vs tens per host (density numerical: 28 vs 20).
6. Security trade-off: containers = smaller attack surface but shared kernel
   (mitigate: non-root, seccomp, scanning, signed images); VMs = stronger
   isolation boundary, slower patching of every guest OS.
7. Benefits of containers: consistency, speed, density, cost, microservices fit.
```

### 9.3 Use cases and industries (Q8A - pick two, e.g., fintech + e-commerce)

```text
1. Fintech: CI/CD-built container images deployed to clusters; bare-metal
   matching engines beside containerised market-data portals; fast rollbacks.
2. E-commerce: microservices (search, cart, payments) on Kubernetes with HPA
   for festival spikes; serverless functions for invoices/reports.
3. Others: media streaming (microservices + CDN), healthcare (legacy on VMs,
   new patient apps on PaaS/containers), telecom 5G cores on bare metal.
```

### 9.4 Scalability and resource efficiency (Q8B)

```text
1. Density: containers share the kernel -> 28 vs 20 instances on one host (+40%).
2. Horizontal scaling: HPA adds pods in seconds; Cluster Autoscaler adds nodes
   for Pending pods; scale-to-zero (KEDA/Cloud Run) removes idle cost.
3. Efficiency: only busy services scale (microservices); rolling updates give
   zero downtime; immutable images enable instant rollback.
4. Numbers to quote: 3@95%/60% -> 5 replicas; 50 pods -> 8 nodes;
   serverless break-even ~16M requests/month.
```

---

## 10. Common exam mistakes (continued)

14. Saying Kubernetes schedules containers directly - it schedules **Pods**.
15. Confusing Deployment (manages ReplicaSets + rolling updates) with ReplicaSet (keeps count only).
16. Quoting `maxSurge: 1, maxUnavailable: 0` as causing downtime - that combination is zero-downtime.
17. Forgetting that VPA restarts pods and must not share a metric with HPA.
18. In the node-capacity numerical, using total RAM instead of allocatable, or ignoring that CPU may bind first.
19. Writing that microservices share one database - each owns its data (Saga for consistency).
20. Confusing the circuit breaker (stops calling a failing service) with a bulkhead (isolates resource pools).
21. Claiming serverless has no cold starts or no execution limits.
22. Missing BaaS in the serverless definition (FaaS + BaaS = serverless architecture).

---

## 11. Rapid revision

### 11.1 One-line definitions

| Term | Definition |
|---|---|
| Containerisation | OS-level virtualisation partitioning one kernel into isolated user-space instances |
| Namespace | Kernel feature giving containers private PID/NET/MNT/UTS/IPC/USER views |
| cgroup | Kernel feature limiting CPU/memory/IO per container |
| OverlayFS | Layered file system: read-only image layers + writable top layer |
| OCI | Open Container Initiative standard for images/runtimes |
| Dockerfile | Build recipe; each instruction = one layer |
| Registry | Storage for images (Docker Hub, ECR, ACR, Artifact Registry) |
| Docker Compose | Multi-container YAML for local development |
| Kubernetes | Container orchestrator (Greek: helmsman), CNCF since 2014 |
| Pod | Smallest deployable unit (1+ containers sharing network/storage) |
| Deployment | Declarative pods + ReplicaSet + rolling updates/rollbacks |
| Service | Stable VIP/DNS load-balancing pods (ClusterIP/NodePort/LoadBalancer) |
| Ingress | HTTP(S) routing + TLS to Services |
| kubelet / kube-proxy | Node agent / Service networking |
| etcd | Cluster state key-value store |
| HPA / VPA / CA / KEDA | Pod-count / pod-size / node / event-driven autoscalers |
| Rolling update (maxSurge 1, maxUnavailable 0) | Zero-downtime deployment strategy |
| Microservice | Single-capability, independently deployable service owning its data |
| Saga | Local transactions + compensating actions across services |
| Circuit breaker | Fails fast after N failures; half-open trial after reset |
| Service mesh | Sidecar layer (Istio/Linkerd): mTLS, traffic control, telemetry |
| FaaS / BaaS | Event functions / managed backends = serverless |
| Cold start / warm start | Fresh sandbox ~750 ms / reused environment ~50 ms |
| Provisioned concurrency | Pre-warmed function instances against cold starts |

### 11.2 Mnemonics

- Isolation: **N-C-O-S** ("Noisy Containers Need Orderly Systems").
- K8s control plane: **API-etcd-Scheduler-Controllers** = "All Engineers Ship Code" (+ cloud-controller).
- Objects: **P-R-S-I-C-P-N** = Pods, ReplicaSets, Services, Ingress, ConfigMaps/Secrets, PVs, Namespaces.
- Scaling: **H-V-C-K** = "Happy Vehicles Carry Kargil" (HPA, VPA, Cluster Autoscaler, KEDA).
- Resilience: **T-R-C-B-F** = Timeouts, Retries, Circuit breaker, Bulkhead, Fallback.
- Microservices data: **"Database per service; Saga for consistency."**

### 11.3 Quick reference

```text
Dockerfile : FROM slim | copy reqs first (cache) | USER non-root | HEALTHCHECK | CMD
K8s deploy : replicas 3 | RollingUpdate maxSurge 1/maxUnavailable 0
             requests 250m/128Mi | limits 500m/256Mi | probes /health
kubectl    : apply | get pods -o wide | set image | rollout status/undo
HPA        : ceil(3 x 95/60) = 5 | ceil(5 x 20/60) = 2 -> min 3
Nodes      : floor(3.8/0.5) = 7 pods/node | ceil(50/7) = 8 nodes
FaaS       : stateless; 15-min cap; cold 750 ms vs warm 50 ms
Break-even : $1.87 per M req vs $30/mo container -> ~16 M req/mo
```

---

## 12. Practice questions

### 12.1 MCQs

1. Containers isolate workloads using:
   - A) guest operating systems
   - B) namespaces and cgroups
   - C) hypervisors
   - D) VLANs only

2. A container image is typically:
   - A) gigabytes, minutes to start
   - B) megabytes, seconds to start
   - C) terabytes
   - D) a running process

3. Which is the smallest deployable unit in Kubernetes?
   - A) container
   - B) pod
   - C) deployment
   - D) node

4. The Kubernetes component storing cluster state is:
   - A) kubelet
   - B) etcd
   - C) kube-proxy
   - D) Ingress

5. The node agent that runs pods is:
   - A) kube-scheduler
   - B) kubelet
   - C) kube-apiserver
   - D) controller-manager

6. A readiness probe decides:
   - A) whether to restart the container
   - B) whether the pod receives traffic
   - C) the pod's CPU limit
   - D) the image tag

7. 3 replicas at 95% CPU with a 60% target scale to:
   - A) 4
   - B) 5
   - C) 6
   - D) 10

8. A node with 3.8 allocatable vCPU and pods requesting 0.5 vCPU fits:
   - A) 6 pods
   - B) 7 pods
   - C) 8 pods
   - D) 14 pods

9. To run 50 pods on 7-pod nodes, the cluster needs:
   - A) 7 nodes
   - B) 8 nodes
   - C) 50 nodes
   - D) 10 nodes

10. KEDA enables scaling:
    - A) nodes only
    - B) to zero on events
    - C) memory limits
    - D) etcd size

11. The Saga pattern handles:
    - A) caching
    - B) distributed transactions with compensating actions
    - C) container images
    - D) TLS

12. A circuit breaker prevents:
    - A) data loss
    - B) cascading failures
    - C) cold starts
    - D) image bloat

13. AWS's serverless container service (no K8s API) is:
    - A) EKS
    - B) ECS on Fargate
    - C) EC2
    - D) EBS

14. In a 16-bit... (metadata) - the correct serverless cold-start mitigation is:
    - A) larger deployment packages
    - B) provisioned concurrency
    - C) more idle time
    - D) JVM-first design

15. Azure Container Apps scales on events using:
    - A) Terraform
    - B) KEDA
    - C) Helm
    - D) Ansible

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | Namespaces + cgroups on a shared kernel |
| 2 | B | MBs, seconds |
| 3 | B | Pod = smallest deployable unit |
| 4 | B | etcd holds cluster state |
| 5 | B | kubelet is the node agent |
| 6 | B | Readiness gates traffic |
| 7 | B | ceil(4.75) = 5 |
| 8 | B | floor(3.8/0.5) = 7 |
| 9 | B | ceil(50/7) = 8 |
| 10 | B | KEDA = event-driven, scale to zero |
| 11 | B | Saga = local transactions + compensation |
| 12 | B | Fail fast stops cascading failure |
| 13 | B | ECS on Fargate (no Kubernetes API) |
| 14 | B | Provisioned concurrency pre-warms |
| 15 | B | Container Apps uses KEDA |

---

### 12.2 Short-answer questions

**Q1. How do containers achieve isolation without a hypervisor?**

**Answer:** Four kernel/platform mechanisms: namespaces (private PID/NET/MNT/UTS/IPC/USER views), cgroups (CPU/memory/IO limits), union file systems (OverlayFS layers), and security features (capabilities, seccomp, AppArmor/SELinux, rootless mode).

---

**Q2. Why do containers start faster and pack denser than VMs?**

**Answer:** No guest OS: an image carries only the app + libraries (MBs vs GBs), so start-up is milliseconds-seconds vs minutes, and per-instance overhead is ~0.1 GB vs ~1 GB - e.g., 28 containers vs 20 VMs on a 60 GB host.

---

**Q3. What is the OCI, and why does it matter?**

**Answer:** The Open Container Initiative standardises image and runtime formats so an image built with one tool (Docker) runs on any compliant runtime (containerd, CRI-O, Podman) - portability across engines and clouds.

---

**Q4. Name four Kubernetes objects beyond Deployment and their purposes.**

**Answer:** Service (stable VIP/DNS over pods), Ingress (HTTP(S) routing/TLS), ConfigMap/Secret (config and credentials), PersistentVolume/Claim (durable storage) - also StatefulSet/DaemonSet/Job/CronJob and Namespace.

---

**Q5. What do readiness and liveness probes do?**

**Answer:** Readiness decides whether a pod receives traffic (not ready = removed from Service endpoints); liveness restarts a hung container. Together they give zero-downtime rolling updates and self-healing.

---

**Q6. Differentiate HPA, VPA, and Cluster Autoscaler.**

**Answer:** HPA changes the NUMBER of pod replicas on metrics; VPA changes pod resource requests/limits (restarts pods; do not combine with HPA on the same metric); Cluster Autoscaler changes the NUMBER of worker nodes when pods stay Pending or nodes idle.

---

**Q7. What is the Saga pattern?**

**Answer:** A distributed-transaction pattern: a sequence of local transactions across services, each publishing an event; if one step fails, previously completed steps run COMPENSATING actions (e.g., refund the payment) - avoiding a shared database in microservices.

---

**Q8. When is serverless cheaper than an always-on container, and when not?**

**Answer:** Below ~16 million requests/month (with $1.87 per million vs $30/month container) serverless wins; at sustained high volume the fixed-cost container is cheaper - and FaaS also carries cold starts and time limits.

---

### 12.3 Long-answer questions

**Q1. Compare virtual machines and containers across all parameters and compute the density example.**

**Answer:** Section 1.2 table + the stacks diagram + the density numerical (20 VMs vs 28 containers, +40%).

---

**Q2. Describe the containerization process: building, packaging, and deploying a containerised application (exam Q7A).**

**Answer:** Follow Section 2: Flask app -> Dockerfile (explain each instruction and layer caching) -> build/run commands with output -> push to registry -> Kubernetes Deployment/Service/Ingress manifests -> rolling update + rollback via kubectl. Close with the CI/CD fintech example (same image to test and prod).

---

**Q3. Explain how container images differ from VM images and the benefits this offers (exam Q7B).**

**Answer:** Contents (MBs app+libs on shared kernel vs GBs with guest OS), start-up, isolation trade-off, OCI portability, density numerical, then benefits: consistency, speed, density/cost, microservices fit - plus the security trade-off and mitigations (Section 9.2).

---

**Q4. Explain the Kubernetes cluster architecture and the role of each component.**

**Answer:** Draw the control plane + worker nodes; tabulate apiserver/etcd/scheduler/controller-manager/cloud-controller-manager/kubelet/kube-proxy (Section 3.1); add the object table (Pod to Namespace).

---

**Q5. Explain how to deploy and manage an application on Kubernetes using manifests and kubectl.**

**Answer:** deployment.yaml (replicas, RollingUpdate, resources, probes, ConfigMap env) + Service + Ingress; the object-relationship explanation; the kubectl command sequence with expected outputs incl. rolling update, rollback, and self-healing; finish with Helm/GitOps/observability features.

---

**Q6. Explain scaling in Kubernetes across the three levels with the HPA formula and numericals.**

**Answer:** Mechanisms table (manual/HPA/VPA/CA/KEDA); HPA + Cluster Autoscaler interplay (Pending pods -> nodes); hpa.yaml; the two numericals (3@95% -> 5 replicas with min 3; 50 pods -> 8 nodes); the ticket-booking example.

---

**Q7. Explain the microservices reference architecture, key patterns, and the circuit breaker with code.**

**Answer:** API gateway + database-per-service + sync/async communication; principles table (DDD, Saga, BFF, discovery, resilience patterns, service mesh, CQRS, DevOps culture); the Python CircuitBreaker listing with OPEN/CLOSED behaviour; communication-styles table; Netflix/Amazon/bank examples.

---

**Q8. Explain FaaS/serverless execution, cold starts, and compare microservices vs serverless pros and cons with the when-to-choose table.**

**Answer:** Execution model (trigger -> warm/cold -> handler -> freeze); cold-start timings and mitigations; the Azure grade-function example; offerings table; the serverless-vs-always-on break-even numerical (~16M requests); the pros/cons table, the when-to-choose table, and the movie-ticket hybrid case study.

---

## 13. Glossary

| Term | Meaning |
|---|---|
| Hypervisor | Software emulating computers for guest OSes (Type 1/Type 2) |
| Rootless mode | Containers running without root privileges on the host |
| Distroless | Base image containing only the app and runtime, no shell/package manager |
| Containerd / CRI-O / runc | Container runtime components executing OCI images |
| ReplicaSet | Controller maintaining a set number of identical pods |
| Rolling update | Progressive pod replacement (maxSurge/maxUnavailable) |
| ClusterIP / NodePort / LoadBalancer | Service types: internal VIP / node port / cloud LB |
| CSI | Container Storage Interface driver binding PVCs to cloud disks |
| Karpenter | Node provisioning autoscaler (AWS) |
| KEDA | Kubernetes Event-driven Autoscaler (queues, cron, scale to zero) |
| Dapr | Distributed application runtime (service invocation, state, pub/sub) |
| BFF | Backend-for-Frontend: one API gateway per client type |
| Bulkhead | Isolating resource pools so one failure cannot exhaust everything |
| Two-pizza team | Small autonomous team owning a service end to end |
| Knative | Kubernetes-based serverless runtime behind Cloud Run/Container Apps |

---

## 14. Unit 4 checklist

- [ ] Explain hardware vs OS-level virtualisation and the four container isolation mechanisms.
- [ ] Recite the VM vs container table (size, start-up, isolation, OS support, density, portability).
- [ ] Solve the density numerical (20 VMs vs 28 containers).
- [ ] Explain image vs container, OCI, and the Docker architecture.
- [ ] List 8 benefits and 5 limitations of containerization.
- [ ] Write the Flask app + Dockerfile and explain every instruction (layer caching, USER, HEALTHCHECK).
- [ ] Run the Docker command set and interpret `docker ps` output.
- [ ] Explain the container lifecycle, volumes, networks, Compose, and image-security practices.
- [ ] Draw the Kubernetes cluster architecture and tabulate all components/objects.
- [ ] Compare managed K8s (EKS/AKS/GKE), serverless containers, and Azure Container Apps.
- [ ] Write Deployment/Service/Ingress manifests and explain their relationship.
- [ ] Demonstrate kubectl deployment, rolling update, rollback, and self-healing.
- [ ] Tabulate HPA/VPA/Cluster Autoscaler/KEDA and apply the HPA formula (5 replicas example).
- [ ] Solve the node-capacity numerical (7 pods/node; 50 pods -> 8 nodes).
- [ ] Draw the microservices reference architecture; explain Saga, circuit breaker (code), service mesh.
- [ ] Explain the FaaS execution model, cold starts + mitigations, and the Azure grade function.
- [ ] Solve the serverless-vs-always-on break-even (~16M requests).
- [ ] Recite the pros/cons and when-to-choose tables; tell the movie-ticket hybrid case study.

---

**Next chapter when you are ready:** Unit 5 - Fog Computing and Edge Computing (the cloud-fog-edge continuum, resource management, service placement and offloading, case studies and emerging trends).
