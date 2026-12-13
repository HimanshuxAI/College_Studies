# Unit 5: Cloud-Fog-Edge Computing

**Course:** 23CSE3014 - Cloud Foundation and Deployment  
**Unit:** V - Cloud-Fog-Edge Computing (9 hours) | **CO5**  
**Prepared from:** `CFD UNIT-V Notes.pdf` (28 pages), `CFD_Unit5_Notes.docx` (214-paragraph topic-wise notes), `Unit V.pptx` (16 slides), and the end-semester question paper.

**Syllabus (Unit V):** fog computing: motivation, enablers, fog and IoT, challenges, advantages, security issues - resource management of cloud-fog-edge computing: challenges, approaches (architecture, infrastructure, algorithms) - service placement in fog and edge computing: problems, deployment (application placement), service and data offloading, hardware and software - case studies, best practices, emerging trends.

---

## 0. How to use these notes

1. Sections 1-2 give the continuum, comparison table, motivation, and the **bandwidth numerical** (99% reduction).
2. Section 5 and the **Q9/Q10 frameworks** in Section 14 are the highest-value part: the end-sem asks the **challenges of edge, fog, and cloud infrastructure** plus **fog advantages/disadvantages**.
3. Section 7's offloading formulas and the solved numerical (fog 0.61 s vs local 2.0 s vs cloud 0.92 s; break-even 4.475 MB) are 5-mark calculation material.
4. Use Section 16 for revision and Section 17 for practice.

---

## 1. The cloud-fog-edge continuum

### 1.1 Why fog exists

Cloud computing centralises processing in large remote data centres. With the explosive growth of IoT - tens of billions of sensors, cameras, vehicles, wearables - sending every byte to a distant cloud causes **delay, congestion, and privacy risk**. **Fog computing** (term introduced by **Cisco in 2012**) extends the cloud toward the network edge by placing compute, storage, and networking on **intermediate nodes** (routers, gateways, micro data centres, base stations). The **NIST definition (SP 500-325)**: "a horizontal, system-level architecture that distributes resources and services of computing, storage, control and networking anywhere along the continuum from cloud to things."

**Edge computing** processes data at or very near the source - on the device itself or its local gateway. Distinction: **edge = computation on the end device or immediate gateway; fog = a layered, distributed infrastructure of nodes between edge and cloud**, including orchestration and networking.

### 1.2 Three-tier architecture (draw this)

```text
 Latency: 1-10 ms        10-50 ms                50-150+ ms
+----------------+   +---------------------+   +---------------------------+
|   EDGE TIER    |   |      FOG TIER       |   |        CLOUD TIER         |
| gateways, smart|   | micro data centres, |   | hyperscale data centres   |
| cameras, vehicle|->| cloudlets, 5G MEC,  |-->| big-data analytics, ML    |
| PCs, phones    |   | industrial servers  |   | training, global coord.   |
+----------------+   +---------------------+   +---------------------------+
   things (sensors/actuators) generate data
   Data flows UP in reduced form; control decisions and models flow DOWN.
```

- **Edge tier:** quickest, simplest processing (1-10 ms).
- **Fog tier:** aggregates many edge devices, runs heavier analytics (10-50 ms).
- **Cloud tier:** practically unlimited storage/compute for big-data analytics, model training, global coordination - longest latency.

### 1.3 Cloud vs fog vs edge (exam comparison table)

| Parameter | Cloud | Fog | Edge |
|---|---|---|---|
| Processing location | Centralised remote data centres | Intermediate nodes between edge and cloud (LAN/MAN) | At or next to the data source |
| Typical latency | 50-150+ ms | **10-50 ms** | **1-10 ms** |
| Compute/storage | Virtually unlimited | Moderate | Limited |
| Bandwidth to cloud | High (raw data sent) | Reduced (filtered, aggregated) | Lowest (local processing) |
| Scope | Global | Regional/neighbourhood/campus | Single device or site |
| Scalability | Very high | High (add nodes) | Limited per node; scale by adding sites |
| Connectivity | Needs reliable Internet | Works with intermittent WAN | Can run offline |
| Security/privacy | Data leaves premises; centrally managed | Data stays local to region; many nodes to secure | Data on device; physical exposure risk |
| Management | Provider-managed, mature | Complex, emerging orchestration | Distributed, device-specific |
| Applications | Big-data analytics, ML training, SaaS | Smart cities, industrial IoT, video analytics, connected vehicles | Autonomous machines, wearables, smart cameras, on-device AI |
| Examples | AWS, Azure, GCP regions | Cisco IOx, AWS Outposts/Wavelength, Azure Stack Edge, 5G MEC | Raspberry Pi gateways, NVIDIA Jetson, AWS IoT Greengrass devices |

Key line: **edge = fastest but limited; cloud = scalable but slower; fog = the bridge.** No single layer is best for everything - real systems combine them.

---

## 2. Motivation for fog computing (+ solved numerical)

| Motivation | Explanation |
|---|---|
| Latency | Control loops (collision avoidance, industrial robots, AR) need responses in a few to tens of ms - a distant cloud cannot guarantee it |
| Bandwidth and cost | Raw sensor data are too voluminous/costly to upload |
| Intermittent connectivity | Ships, mines, farms, vehicles lose connection - local processing continues |
| Privacy, security, regulation | Sensitive data (patient vitals, faces) processed locally; only anonymised results sent - helps data-localisation compliance |
| Reliability/autonomy | Local decisions continue if the cloud or WAN fails |
| IoT scalability | Hierarchy avoids a central bottleneck as devices grow |
| Energy efficiency | Less long-distance transmission saves device and network energy |

**Bandwidth-saving numerical (solved):**

```text
1,000 surveillance cameras x 4 Mbps = 4,000 Mbps = 4 Gbps
                                   = 0.5 GB/s = 1.8 TB per hour (raw upload)
Fog nodes run object detection locally and forward only event clips +
metadata = 1% of data -> cloud receives 40 Mbps (~18 GB/hour)
= 99% reduction in WAN bandwidth (and storage/transfer bill).
```

---

## 3. Fog computing enablers

| Enabler | Role | Examples |
|---|---|---|
| Virtualisation and containers | Multiple isolated apps sharing small fog nodes; fast start, easy migration | Docker, containerd, **K3s, MicroK8s, KubeEdge**, unikernels |
| SDN and NFV | Programmable network control; virtual network functions; traffic steering, slicing | OpenFlow, ONOS, virtual firewalls/routers |
| 5G and advanced wireless | High bandwidth, ultra-low latency, massive connectivity | 5G URLLC/mMTC, Wi-Fi 6, LoRaWAN, NB-IoT, BLE |
| Multi-access Edge Computing (MEC) | Compute in/next to telecom base stations | ETSI MEC, AWS Wavelength, Azure Edge Zones |
| Lightweight IoT protocols | Efficient constrained-device communication | MQTT, CoAP, AMQP, LwM2M, OPC UA |
| Low-power capable hardware | Powerful yet efficient edge processors/accelerators | ARM SoCs, NVIDIA Jetson, Google Coral TPU, Intel NUC, FPGAs |
| Orchestration/service management | Deploy, monitor, update across thousands of nodes | K8s distributions, Azure IoT Edge, AWS IoT Greengrass, OpenFaaS |
| Edge AI frameworks | Run trained models locally | TensorFlow Lite, ONNX Runtime, OpenVINO, TensorRT |
| Cloud integration | Seamless data/model exchange | IoT hubs, message brokers, device twins |

---

## 4. Fog computing and IoT (data flow)

IoT systems = **things** (sensors/actuators) + connectivity + processing + applications; fog supplies the intermediate layer. Smart-traffic data flow (number the steps in exams):

```text
1. Cameras + air-quality sensors -> IoT gateway (protocol translation
   BLE/Zigbee/Modbus -> MQTT/HTTP; first-level filtering)
2. District fog node: filters, aggregates, runs AI inference (count vehicles,
   detect incidents), stores recent data in a local time-series DB
3. Control loop adjusts traffic signals in under 20 ms - no cloud involved
4. Only summaries + event clips go to the cloud (data lake, ML retraining)
5. Updated models are pushed back DOWN to the fog node
Closed loop: sense -> process locally -> act -> learn centrally.
```

**Edge gateway program (MQTT, local filtering):**

```python
import json, random, statistics, time
import paho.mqtt.client as mqtt

client = mqtt.Client()
client.connect("fog-node.local", 1883)

window, last_summary = [], time.time()
THRESHOLD = 75.0                                   # degrees C

while True:
    temp = random.gauss(60, 8)                     # stand-in sensor read
    window.append(temp)
    if temp > THRESHOLD:                           # urgent: send immediately
        client.publish("plant1/alerts",
                       json.dumps({"temp": round(temp, 1), "ts": time.time()}), qos=1)
    if time.time() - last_summary >= 60:           # routine: 1 summary/minute
        client.publish("plant1/summary", json.dumps({
            "mean": round(statistics.mean(window), 1),
            "max": round(max(window), 1), "n": len(window)}))
        window, last_summary = [], time.time()
    time.sleep(1)
```

Readings above 75 degrees C publish at once (QoS 1 = at-least-once delivery); normal readings collapse to one summary per minute (mean, max, count) - from 60 messages/minute to ~1 + rare alerts, a **~98% reduction**, while still reacting instantly. MQTT's publish/subscribe lets fog node and cloud subscribe independently.

---

## 5. Challenges of fog computing (exam Q9B)

1. **Heterogeneity:** nodes differ in hardware, OS, connectivity, capacity; many protocols.
2. **Resource constraints:** limited CPU, memory, storage, battery at the edge.
3. **Resource management/orchestration at scale:** discovery, placement, scheduling, migration across thousands of dynamic nodes.
4. **Mobility and dynamic topology:** users/vehicles move between fog nodes -> service migration and handover.
5. **Network reliability and QoS:** wireless links vary; guaranteeing latency/throughput is hard.
6. **Security and privacy:** large attack surface; physically exposed nodes (Section 1.7 of the notes = Section 7 here).
7. **Standardisation/interoperability:** competing platforms (OpenFog RA now in the Industry IoT Consortium, ETSI MEC, EdgeX) and APIs.
8. **Management cost and operations:** remote updates, monitoring, fault management, lifecycle of many sites.
9. **Business models and pricing:** who owns and bills for fog nodes (telecom, enterprise, cloud)?
10. **Energy consumption** of distributed nodes.

---

## 6. Advantages of fog computing (exam Q10B)

1. **Low latency** and real-time response for time-critical applications.
2. **Reduced bandwidth and cloud cost** through local filtering/aggregation.
3. **Improved reliability/availability:** local operation continues when WAN or cloud fails.
4. **Better privacy and compliance:** sensitive data processed locally, anonymised before leaving.
5. **Scalability** through hierarchical distribution.
6. **Context/location awareness:** services use local information.
7. **Energy saving** at devices by offloading heavy tasks to nearby fog nodes.

(Balanced view - disadvantages: heterogeneity and management complexity, resource constraints, security exposure of distributed nodes, immature standardisation, extra infrastructure cost - see Sections 5 and 7.)

---

## 7. Security issues in fog computing

Fog nodes are numerous, heterogeneous, often unattended, and outside protected data centres -> a **larger attack surface** than the cloud. Objectives remain CIA (Unit III) but with **lightweight mechanisms**.

| Threat | Description | Countermeasures |
|---|---|---|
| Device/node spoofing | Fake/cloned device or rogue fog node joins and collects/injects data | X.509 device identity, hardware root of trust (TPM/secure element), mutual TLS, attestation, certificate rotation |
| MITM/eavesdropping | Interception/modification over wireless links | TLS/DTLS, VPN/IPsec, message signing, lightweight encryption (AES-GCM, ECC) |
| Data tampering/poisoning | False sensor data or malicious model updates | Digital signatures, anomaly detection, secure aggregation, signed model updates |
| DoS/botnets | Compromised IoT devices flood nodes (Mirai-type) | Rate limiting, segmentation, intrusion detection, gateway DDoS protection |
| Privacy leakage | Location/identity inferred from data; cross-node linkage | Data minimisation, anonymisation, differential privacy, local processing, federated learning |
| Physical tampering/theft | Street-cabinet/factory nodes physically accessed | Tamper-evident enclosures, secure boot, encrypted storage, remote wipe |
| Malware/insecure firmware | Unpatched or default-password devices | Secure OTA updates, vulnerability scanning, no default credentials, SBOM |
| Insecure APIs/orchestration | Weak management interface deploys malicious containers | RBAC, API authentication, image signing/scanning, least privilege |
| Trust across domains | Many owners (telecom, enterprise, city), different policies | Zero-trust architecture, blockchain trust/reputation, inter-operator SLAs |

**Secure onboarding illustration:** a new sensor ships with a key pair in a secure element; on first boot it proves identity with a certificate to a provisioning service, receives short-lived credentials and a policy allowing publication only on its own MQTT topic; if compromised, its certificate is revoked and the fog node blocks it immediately - Unit III IAM and least privilege applied at the edge.

---

## 8. Resource management of the cloud-fog-edge continuum

Resource management decides **which** resources (CPU, memory, bandwidth, storage, energy) are allocated, **where** tasks run, and **when** - so applications meet QoS at low cost. Harder than a single data centre because of the continuum.

### 8.1 Challenges (exam Q9/Q10 material)

| Challenge | Explanation |
|---|---|
| Heterogeneity | Different processors, accelerators, OSes, capacities, networks must be modelled and used uniformly |
| Resource limitation | Small edge CPU/memory/battery budgets; over-commitment fails fast |
| Dynamics and mobility | Nodes join/leave, links fluctuate, users move; workload changes rapidly |
| Scale and geographic distribution | Thousands to millions of nodes make central optimisation too slow |
| Conflicting QoS goals | Latency, throughput, cost, energy, availability, privacy, fairness - multi-objective |
| Resource discovery/monitoring | Finding nodes and measuring state with low overhead |
| Network constraints | Limited/variable bandwidth, intermittent links, slicing needs |
| Security and trust | Unequal trust; privacy/regulatory constraints on placement |
| Interoperability/standards | Different vendors' orchestration and APIs |
| Energy/sustainability | Minimising total energy of devices + fog + data centres |

### 8.2 Architectural approaches

Reference architecture functions: **discovery** (find/register nodes), **monitoring/profiling** (load, bandwidth, energy), **decision making** (placement, scheduling, offloading via heuristics/ML/optimisation), **migration/scaling/fault recovery**; telemetry closes the loop.

| Architecture | Description | Advantages | Disadvantages |
|---|---|---|---|
| Centralised | One orchestrator (usually cloud) decides for all | Optimal decisions; simple | Single point of failure; decision latency; poor scaling |
| Distributed/decentralised | Each node/cluster decides locally with peer communication (P2P, gossip) | Scalable, robust, quick local reaction | Sub-optimal global decisions; coordination overhead |
| Hierarchical | Orchestrators per tier (edge cluster -> fog domain -> cloud) delegate and escalate | Balances scale and global view; matches the continuum | Complex inter-level policy design |
| Hybrid/federated | Federation among operators/domains | Cross-provider resources | Trust and billing issues |

### 8.3 Infrastructure approaches

- **Virtualisation/containerisation:** Docker + **K3s, MicroK8s, KubeEdge**; micro-VMs (Firecracker) and WebAssembly for strong isolation with fast start.
- **Kubernetes continuum orchestration:** KubeEdge, Open Cluster Management, Karmada; node labels/affinity express location constraints.
- **Serverless at the edge:** Cloudflare Workers, Lambda@Edge, OpenFaaS - scale to zero.
- **SDN and 5G network slicing** guarantee bandwidth/latency for critical flows.
- **Edge-to-cloud data management:** tiered storage, caching, pipelines deciding what stays local vs summarised vs moved.
- **Digital twins/simulators:** iFogSim, EdgeCloudSim, YAFS - evaluate strategies before deployment.

### 8.4 Algorithmic approaches

| Category | Examples | Strengths | Limitations |
|---|---|---|---|
| Simple heuristics | First-fit, best-fit, round-robin, greedy by latency/cost, bin-packing | Fast, easy | No optimality guarantee |
| Exact optimisation | ILP, MILP, constraint programming | Optimal for small-medium problems | NP-hard; slow at scale |
| Metaheuristics | Genetic algorithm, particle swarm, ant colony, simulated annealing | Good large-search solutions; multi-objective | Tuning; no guarantee; run time |
| Game theory/market | Auctions, Stackelberg/Nash games, pricing | Handles selfish multi-owner sharing | Complex modelling; convergence |
| Control/queue-based | Lyapunov optimisation, model predictive control | Stability/performance bounds under dynamics | Need accurate models |
| ML/RL | Deep Q-learning, multi-agent RL, LSTM load prediction | Adaptive to dynamic environments | Training cost; explainability; safety |

**Retail example:** in-store cameras for shelf-stock/queue analysis; edge server per store, fog clusters per region, cloud trains models; a K8s-based continuum orchestrator places video-analytics containers on store servers during opening hours, moves/pauses them at night, and runs model training on cloud spot capacity; policies ensure faces never leave the store - only counts upload.

---

## 9. Service placement in fog and edge computing

### 9.1 The problem

**Service placement** (application placement/deployment) decides **on which node** each application component (microservice, container, function, VNF) runs and how data flows between components, under resource and QoS constraints. Applications are graphs of services; infrastructure is a graph of heterogeneous nodes/links -> placement is a **graph-mapping problem**.

**Example mapping:** sensing + alert services (very low latency) -> edge node; video-analytics (needs 4 cores/8 GB) -> fog node; model training (no latency need, huge resources) -> cloud; links (20 Mbps, 100 Mbps) limit inter-service data flow.

**Formal statement:** let S = services, N = nodes, x(s,n) in {0,1} = 1 if service s runs on node n.

```text
Objective : minimise total cost = SUM x(s,n) x price(n) x demand(s)
            + SUM over pairs (data volume x link latency/cost)
            (or minimise average response time / energy)
Constraint: each service on exactly one node:   SUM_n x(s,n) = 1  for every s
Capacity  : SUM_s x(s,n) x cpu(s) <= CPU(n)  (similarly memory, storage, bandwidth)
Latency   : latency(user, n) <= Lmax(s) whenever x(s,n) = 1
Other     : privacy/location (stay in-country/trusted node), dependencies,
            security level, availability, energy budget
```

This is a variant of **Generalised Assignment / bin-packing** and is **NP-hard** - exact solutions only for small instances; heuristics in practice.

**Key placement difficulties:** heterogeneous limited resources (GPU/TPU/software support); latency AND bandwidth awareness (node-to-user plus inter-service links); dynamic workloads and mobility (migration cost: state transfer, downtime); multi-objective trade-offs (Pareto front); decision scalability (online decisions in seconds); failures/resilience (replicas, fallback); privacy/trust constraints; uncertainty in load/network predictions; multi-domain placement (different operators, prices, policies).

### 9.2 Deployment (application placement) - six phases

1. **Application modelling:** describe services, dependencies, resources, QoS (K8s manifests, Helm, TOSCA, Docker Compose).
2. **Infrastructure discovery/profiling:** node capacities, load, location, link quality, trust.
3. **Placement decision:** run the algorithm (heuristic, ILP, ML).
4. **Deployment/configuration:** pull images, configure networking/secrets/storage, start in dependency order.
5. **Monitoring/adaptation:** track QoS; trigger scaling, re-placement, migration on violations.
6. **Migration/update:** move services as users move or nodes fail; OTA updates + canary releases.

**Platforms:**

| Platform | Type | Key features |
|---|---|---|
| K3s / MicroK8s | Lightweight Kubernetes | ~100 MB single binary, low footprint; gateways/small servers |
| KubeEdge, OpenYurt | K8s extension for edge | Cloud control plane; edge nodes keep working when disconnected |
| AWS IoT Greengrass | Cloud-managed edge runtime | Runs Lambda functions, containers, ML models locally; syncs with AWS |
| Azure IoT Edge | Cloud-managed edge runtime | Deploys containerised modules from IoT Hub to devices |
| EdgeX Foundry | Open-source edge middleware | Vendor-neutral microservices for device connectivity |
| OpenFaaS, Knative | Serverless frameworks | Function-based deployment on edge K8s |
| AWS Outposts/Wavelength, Azure Stack Edge, Google Distributed Cloud | Provider-managed hybrid edge | Cloud hardware/software on customer premises/at base stations |

**K3s at the edge (with placement policy):**

```bash
# On the fog server (control plane)
$ curl -sfL https://get.k3s.io | sh -
$ sudo k3s kubectl get nodes
# Join an edge gateway (worker) with the server token
$ curl -sfL https://get.k3s.io | K3S_URL=https://fog-server:6443 K3S_TOKEN=<node-token> sh -
# Place a workload only on edge nodes via a label
$ kubectl label node edge-gw-1 tier=edge
$ kubectl create deployment mosquitto --image=eclipse-mosquitto:2
$ kubectl patch deployment mosquitto -p \
  '{"spec":{"template":{"spec":{"nodeSelector":{"tier":"edge"}}}}}'

NAME         STATUS  ROLES                  AGE  VERSION
fog-server   Ready   control-plane,master   2m   v1.30.x+k3s1
edge-gw-1    Ready   <none>                 40s  v1.30.x+k3s1
```

(nodeSelector implements simple placement; advanced placement uses affinity, taints/tolerations, topology-aware scheduling, custom schedulers.)

**Latency-aware greedy placement algorithm (with output):**

```python
nodes = {  # name: [free CPU, free RAM GB, latency to users ms, cost/h]
    "edge-1":  [2, 4,   5, 0.05],
    "fog-1":   [8, 16, 15, 0.10],
    "cloud-1": [64, 256, 90, 0.40],
}
services = [  # name, cpu, ram, max latency (ms)
    ("video-analytics", 4, 8, 20),
    ("alert-service",   1, 1, 10),
    ("data-aggregator", 2, 4, 50),
    ("ml-training",    16, 64, 500),
]
plan = {}
for name, cpu, ram, lat in sorted(services, key=lambda s: s[3]):   # tightest first
    cands = [(n, v) for n, v in nodes.items()
             if v[0] >= cpu and v[1] >= ram and v[2] <= lat]
    if not cands:
        plan[name] = "UNPLACED"; continue
    n, v = min(cands, key=lambda c: c[1][3])      # cheapest feasible
    v[0] -= cpu; v[1] -= ram; plan[name] = n
for s, n in plan.items():
    print(f"{s:16s} -> {n}")

# alert-service    -> edge-1
# video-analytics  -> fog-1
# data-aggregator  -> fog-1
# ml-training      -> cloud-1
```

Rule: **latency-sensitive and small first; heavy and tolerant last.** alert-service (10 ms limit) fits only the edge (5 ms); video-analytics (20 ms, 4 cores/8 GB) does not fit the edge (2 cores) -> fog (15 ms); the aggregator also fits fog; ML training (500 ms, 16 cores/64 GB) fits only the cloud. (A real system also models inter-service bandwidth.)

### 9.3 Service and data offloading

**Computation (service) offloading** transfers all/part of a computation from a resource-limited device to a more powerful node (fog, edge server, cloud). **Data offloading** moves data/traffic to other networks or storage tiers (cellular -> Wi-Fi, caching at fog nodes, archiving to cloud). Offloading is the run-time counterpart of placement.

**Decision flow:** estimate local execution time -> if it meets deadline and energy limits, run locally -> else check the nearest fog node (including transmission time) -> else the cloud (if not privacy-sensitive) -> else queue, degrade quality, or reject.

**Types of computation offloading:**

| Type | Description | Example |
|---|---|---|
| Binary (full) | Whole task runs locally OR remotely | Send an entire image to a fog server for recognition |
| Partial | Task divided; parts run locally and remotely | AR app tracks locally, offloads object recognition |
| Vertical | Between tiers: device -> edge -> fog -> cloud | Cloud takes over when fog is overloaded |
| Horizontal (collaborative) | Between peers on the same tier | Nearby vehicles or neighbouring fog nodes share load |
| Predictive/proactive | Uses forecasts of load/mobility/connectivity to offload early | Pre-fetching map data along a vehicle's route |

**Models and formulas (memorise):**

```text
Local time       : T_local = C / f_local              (C = cycles, f = frequency)
Offloaded time   : T_off  = D/B + RTT + C/f_remote + D_result/B_down
Offload if       : T_off < T_local (and the deadline is met)
Break-even size  : D* = (T_local - RTT - C/f_remote) x B
Local energy     : E_local = k x C x f^2              (k = chip constant)
Offload energy   : E_off   = P_tx x (D/B) + P_idle x (C/f_remote)
```

**Solved numerical:** device f_local = 1 GHz; task C = 2x10^9 cycles; input D = 1 MB. Fog: f = 10 GHz, uplink 20 Mbps, RTT 10 ms. Cloud: f = 50 GHz, uplink 10 Mbps, RTT 80 ms.

```text
Local : T = 2x10^9 / 1x10^9                    = 2.00 s
Fog   : transmission = 1 MB x 8 / 20 Mbps = 0.4 s
        computation = 2/10 = 0.2 s;  total = 0.4 + 0.01 + 0.2 = 0.61 s
Cloud : transmission = 8 / 10 = 0.8 s
        computation = 2/50 = 0.04 s; total = 0.8 + 0.08 + 0.04 = 0.92 s
Decision: FOG is fastest (3.3x faster than local).
Break-even size for fog: D* = (2.0 - 0.01 - 0.2) x 20 Mbps / 8 = 4.475 MB
  -> above this size, local execution is faster.
Energy: E_local = 10^-27 x 2x10^9 x (10^9)^2 = 2 J
        E_off(fog) = 0.8 W x 0.4 s + 0.1 W x 0.2 s = 0.34 J  (83% saving)
```

**offload.py - decide where to run a task (deadline 2.5 s):**

```python
tiers = {  # CPU speed (GHz), uplink (Mbps), round-trip (s)
    "local": dict(f=1.0,  bw=None, rtt=0.0),
    "fog":   dict(f=10.0, bw=20.0, rtt=0.010),
    "cloud": dict(f=50.0, bw=10.0, rtt=0.080),
}
def completion_time(cycles_g, data_mb, t):
    p = tiers[t]
    compute = cycles_g / p["f"]
    if t == "local":
        return compute
    return data_mb * 8 / p["bw"] + p["rtt"] + compute

def decide(cycles_g, data_mb, deadline_s):
    times = {t: completion_time(cycles_g, data_mb, t) for t in tiers}
    ok = {t: v for t, v in times.items() if v <= deadline_s}
    return times, (min(ok, key=ok.get) if ok else None)

for d in (0.5, 1, 5, 10):
    times, best = decide(2.0, d, 2.5)
    row = "  ".join(f"{k}={v:5.2f}s" for k, v in times.items())
    print(f"data={d:>4} MB  {row}  -> choose: {best}")

# data= 0.5 MB  local= 2.00s  fog= 0.41s  cloud= 0.52s  -> choose: fog
# data=   1 MB  local= 2.00s  fog= 0.61s  cloud= 0.92s  -> choose: fog
# data=   5 MB  local= 2.00s  fog= 2.21s  cloud= 4.12s  -> choose: local
# data=  10 MB  local= 2.00s  fog= 4.21s  cloud= 8.12s  -> choose: local
```

(Small inputs offload to fog; once transmission dominates past the break-even size, local execution wins - matching D* = 4.475 MB.)

**Data offloading and management:** filter/aggregate at the edge (send events + summaries); **caching/content placement** at fog nodes (videos, map tiles, firmware - the CDN principle); network offloading (cellular -> Wi-Fi, local breakout at MEC); **tiered storage** (hot on edge, warm on fog, cold archives in cloud); store-and-forward during disconnections + sync on return; **privacy-preserving offloading** (anonymisation, **federated learning** - send model updates, not raw data).

---

## 10. Hardware and software for fog and edge

### 10.1 Hardware classes

| Class | Examples | Capability | Use |
|---|---|---|---|
| Microcontrollers | ESP32, STM32, Arduino, Nordic nRF | MHz CPU, KB-MB memory, mW power | Sensors, simple control, TinyML |
| Single-board computers | Raspberry Pi, BeagleBone | 1-2 GHz quad-core, 1-8 GB RAM | Gateways, prototypes, light analytics |
| Edge AI accelerators | NVIDIA Jetson, Google Coral, Intel Movidius, Hailo | TOPS-class inference at 5-30 W | Smart cameras, robots, drones |
| Industrial/IoT gateways | Cisco IR, Dell Edge Gateway, Advantech | Rugged, Modbus/CAN/LTE | Factories, utilities, transport |
| Fog servers/micro data centres | Small racks, hyper-converged boxes, Azure Stack Edge, AWS Outposts | Tens of cores, GPUs, storage | District/campus analytics, MEC |
| Network equipment | SDN switches, 5G base stations with MEC | Programmable forwarding + compute | Telecom edge, network functions |
| Cloud data centres | Hyperscale servers, GPUs, TPUs | Practically unlimited | Training, big data |

### 10.2 Software stack and model optimisation

Stack layers (bottom-up): hardware + OS (Linux or RTOS) -> container runtime + orchestration (Docker, **K3s**) -> messaging/IoT middleware (MQTT brokers, EdgeX, Greengrass, Azure IoT Edge) -> applications with local AI frameworks. Cross-cutting: **secure boot, OTA updates, remote monitoring, device twins**.

Design considerations: small footprint; **offline-first**; containerised versioned deployment; secure update mechanism; multi-protocol support; lightweight observability. **Model optimisation for the edge:** quantisation (32-bit -> 8-bit), pruning, knowledge distillation - several-times smaller/faster models with small accuracy loss, in formats like TensorFlow Lite and ONNX.

---

## 11. Case studies (five)

**1. Smart traffic management:** problem = congestion + slow emergency response; uploading all video too costly/slow. Tech: cameras/sensors -> roadside edge gateways -> district fog nodes with GPU inference -> cloud analytics. Fog nodes count vehicles, detect accidents, adjust signals in real time; summaries upload for planning; models retrained in cloud and pushed back; faces/plates blurred locally. Benefits: **control loop < 20 ms, ~99% less uploaded video**, reduced travel times, operation survives WAN failure.

**2. Remote patient monitoring:** wearables (ECG/SpO2) -> phone as edge gateway (BLE->MQTT, local anomaly detection) -> hospital fog server (stream analytics, arrhythmia model, alert engine in < 1 s) -> cloud (EHR, long-term analytics, retraining on de-identified data). Benefits: rapid alerts, less bandwidth, privacy compliance (identifiable data stay in hospital), outage resilience, better cloud-learned models.

**3. Predictive maintenance (Industry 4.0):** vibration sensors sample thousands of times/second; industrial gateways (Greengrass/IoT Edge) compute features (FFT, RMS) locally, run anomaly-detection models, send only features/alerts; work orders auto-generate; the cloud retrains across factories (federated or centralised). Benefits: failures predicted days earlier, less downtime, lower data cost, protection even offline.

**4. Connected vehicles (V2X) and cloud gaming/AR:** 5G MEC servers at base stations (AWS Wavelength, Azure Edge Zones) host perception sharing, HD-map updates, game rendering, AR processing near the user -> **10-20 ms latency**, less core-network load, cooperative collision warnings and cloud gaming.

**5. Retail and agriculture:** retail - in-store edge servers for cashier-less checkout, stock alerts, queue management; only counts/exceptions upload. Agriculture - soil/weather/drone sensors over **LoRaWAN** feed a farm gateway deciding irrigation locally; summaries sync when connectivity allows (rural regions).

**Summary table:**

| Use case | Edge role | Fog role | Cloud role | Key requirement |
|---|---|---|---|---|
| Smart traffic | Capture, pre-filter | District analytics, signal control | Planning, training | Low latency, bandwidth saving |
| Patient monitoring | Phone anomaly detection | Hospital server: accurate model, alerts | EHR, retraining | Privacy, real-time alerts |
| Predictive maintenance | Feature extraction | Plant server inference | Fleet-wide learning | Offline operation, data reduction |
| V2X/AR gaming | On-board unit/headset | 5G MEC rendering, perception | Content, accounts | Ultra-low latency |
| Smart agriculture | Field sensors, LoRa GW | Farm server (optional) | Analytics, forecasts | Low power, intermittent link |

---

## 12. Best practices (11)

1. **Tiered design:** assign each function to edge/fog/cloud by latency, bandwidth, privacy, cost; keep training/archives/global coordination in the cloud.
2. **Process close to the source; reduce early:** filter, aggregate, compress at the edge; send events and summaries, not raw streams.
3. **Design for disconnection:** offline-first, local buffering, store-and-forward, idempotent sync.
4. **Containerise and standardise:** OCI containers, lightweight K8s (K3s, KubeEdge), declarative GitOps for thousands of sites.
5. **Security by design:** device identity + hardware roots of trust, mutual TLS, least privilege, signed images/updates, segmentation, zero trust.
6. **Automate updates and monitoring:** secure OTA, health checks, lightweight telemetry, automatic rollback.
7. **Adaptive resource management:** autoscaling, dynamic placement/offloading on live metrics; simulate first (iFogSim, EdgeCloudSim).
8. **Optimise AI models for the edge:** quantisation, pruning, accelerators; monitor model drift, retrain centrally.
9. **Plan cost and sustainability:** hardware + connectivity + field maintenance + energy; energy-aware scheduling.
10. **Respect regulations:** localise personal data on local nodes; anonymise before upload.
11. **Avoid lock-in:** open protocols (MQTT, OPC UA), open-source platforms, portable containers.

---

## 13. Emerging trends

| Trend | Description | Impact |
|---|---|---|
| 5G/6G and MEC | URLLC, network slicing, compute in the telecom network; 6G envisions sensing and AI-native networks | Guaranteed-latency edge services; telecom-cloud partnerships |
| Edge AI, TinyML, generative AI at the edge | Neural networks on MCUs and accelerators; compact language/vision models on devices | Privacy-preserving, instant, offline intelligence |
| Federated and split learning | Training across devices without centralising raw data | Better privacy, lower bandwidth |
| Computing continuum / swarm / osmotic computing | Self-organising use of device+edge+fog+cloud as one pool | Intent-based orchestration, automatic placement |
| Serverless + WebAssembly at the edge | Functions/Wasm modules near users, millisecond start | Simple edge development, high density and security |
| Digital twins | Real-time virtual replicas of machines/buildings/cities at the edge | Simulation, prediction, optimisation |
| Edge-native confidential computing | Hardware enclaves protecting data in use on untrusted nodes | Trust in multi-tenant remote nodes |
| Blockchain/decentralised trust | Ledgers for device identity, provenance, resource marketplaces | Trust among multiple operators |
| Green computing | Energy-aware placement, renewable edge sites, carbon-aware scheduling | Lower carbon footprint of IoT/AI |
| Satellite / non-terrestrial edge | LEO constellations connecting remote sites; compute on satellites/drones | Edge services in remote areas |
| AIOps | ML-driven self-healing, self-optimising infrastructure | Less manual management at scale |

**Looking ahead:** cloud, fog, and edge will blur into a single **computing continuum** - applications describe needs (latency, privacy, cost) and an AI-assisted orchestrator decides where each part runs, moves it as conditions change, and guarantees security end to end. Career directions: IoT platform engineering, edge AI, 5G application development, distributed-systems orchestration - building directly on Units I-V.

---

## 14. Exam scenario frameworks (end-sem CO5 questions)

### 14.1 Challenges of EDGE computing infrastructure (Q9A)

```text
1. Resource constraints: limited CPU, memory, storage, battery on devices.
2. Heterogeneity: many device/OS/protocol/hardware combinations to support.
3. Security and physical exposure: devices in the field can be stolen or
   tampered with; firmware updates and key management at scale are hard.
4. Connectivity variability: intermittent links; offline-first design and
   synchronisation are required.
5. Orchestration at scale: deploying and monitoring thousands of distributed
   sites; configuration drift; GitOps/lightweight K8s needed.
6. Data management: what to process locally vs store vs forward;
   storage tiering; consistency after disconnection.
7. Energy and thermal limits; total cost of distributed hardware and
   field maintenance; skills shortage.
(Structure: 6-8 challenges, one line of explanation each.)
```

### 14.2 Challenges of FOG computing infrastructure (Q9B)

```text
1. Heterogeneity of fog nodes (hardware, OS, capacity, protocols).
2. Resource constraints on intermediate nodes (smaller than cloud).
3. Orchestration at scale: discovery, placement, scheduling, migration
   across thousands of dynamic nodes.
4. Mobility and dynamic topology: service migration and handover.
5. Network reliability/QoS: variable wireless links; latency guarantees hard.
6. Security and privacy: large attack surface; unattended, physically
   exposed nodes; cross-domain trust (telecom/enterprise/city).
7. Standardisation and interoperability (OpenFog/IIConsortium, ETSI MEC,
   EdgeX APIs differ).
8. Management cost/operations (remote updates, monitoring, lifecycle),
   business models (who owns/bills fog nodes), and energy consumption.
```

### 14.3 Challenges of CLOUD computing infrastructure (Q10A)

```text
1. Security and privacy: misconfiguration, credential compromise,
   multi-tenancy risks (most breaches are customer-side).
2. Latency: centralised data centres cannot guarantee millisecond
   responses for real-time/IoT workloads.
3. Bandwidth and cost: raw data transfer at scale is expensive;
   egress charges surprise customers.
4. Compliance and data sovereignty: jurisdiction laws (GDPR, DPDP, RBI)
   restrict where data live.
5. Vendor lock-in: proprietary services/APIs make exit costly.
6. Downtime/reliability dependence: provider outages affect all customers;
   Internet connectivity required.
7. Skills and governance: migration, FinOps discipline, cost overruns
   without tagging/budgets; sustainability/energy of hyperscale DCs.
```

### 14.4 Advantages and disadvantages of fog computing (Q10B)

```text
Advantages: low latency/real-time response; reduced bandwidth and cloud
cost (99% video example); reliability/autonomy during WAN or cloud
failure; privacy and compliance (local processing + anonymisation);
hierarchical scalability; context/location awareness; device energy saving.
Disadvantages: heterogeneity and management complexity; resource
constraints on nodes; larger attack surface (physically exposed,
unattended nodes); immature standards/interoperability; extra
infrastructure and energy cost; business-model uncertainty.
(Structure: definition line by Cisco 2012 + NIST, then two lists, then a
one-line verdict: fog complements the cloud, it does not replace it.)
```

---

## 15. Common exam mistakes

1. Treating fog and edge as identical - edge = device/gateway processing; fog = the layered infrastructure between edge and cloud.
2. Quoting wrong latencies: edge 1-10 ms, fog 10-50 ms, cloud 50-150+ ms.
3. Forgetting the fog definition source: Cisco 2012, NIST SP 500-325.
4. Bandwidth numerical: forgetting to convert Mbps to GB (4 Gbps = 0.5 GB/s) or the 1% reduction conclusion.
5. Offloading formula errors: forgetting the divide-by-2 concept is for round trips (here the formula already includes RTT separately); mixing units (MB vs Mb).
6. Break-even: D* = (T_local - RTT - C/f_remote) x B - students often omit the RTT term.
7. Writing energy as k x C x f (it is k x C x f^2).
8. In the greedy placement, forgetting to sort by tightest latency first or to deduct reserved resources.
9. Saying fog replaces the cloud - it extends and complements it.
10. Confusing service placement (where components run) with offloading (runtime transfer of tasks/data).
11. Listing challenges without one-line explanations - each challenge needs its "why".
12. Mixing fog challenges with edge challenges; keep the two lists distinct (edge = device-side constraints; fog = intermediate-layer orchestration and trust).
13. Omitting security issues in fog answers (physical exposure, botnets, firmware) - they are a separate syllabus bullet.

---

## 16. Rapid revision

### 16.1 One-line definitions

| Term | Definition |
|---|---|
| Fog computing | Cisco-2012 term: horizontal architecture distributing compute/storage/control/networking along the cloud-to-things continuum (NIST SP 500-325) |
| Edge computing | Processing at or next to the data source (device/gateway) |
| Continuum | Three tiers: edge (1-10 ms) -> fog (10-50 ms) -> cloud (50-150+ ms) |
| Fog node | Intermediate compute node: gateway, micro data centre, cloudlet, 5G MEC server |
| MEC | Multi-access Edge Computing: compute at telecom base stations (ETSI; AWS Wavelength, Azure Edge Zones) |
| K3s / MicroK8s / KubeEdge | Lightweight/edge Kubernetes distributions for fog nodes |
| MQTT / CoAP | Lightweight IoT publish-subscribe / constrained-device protocols |
| TinyML | Neural networks running on microcontrollers |
| Federated learning | Training across devices sharing model updates, not raw data |
| Service placement | Deciding the node each application component runs on (graph mapping, NP-hard) |
| Offloading | Run-time transfer of computation (binary/partial/vertical/horizontal/predictive) or data |
| Break-even data size | D* = (T_local - RTT - C/f_remote) x B: beyond it, keep processing local |
| Prescaler of fog | (joke-free) - the tier that filters/aggregates edge data before the cloud |
| iFogSim / EdgeCloudSim / YAFS | Simulators evaluating fog/edge resource strategies |
| Digital twin | Real-time virtual replica of a machine/building/city |
| Osmotic computing | Workloads flowing fluidly between continuum layers |
| AIOps | ML-driven self-healing/optimising infrastructure |
| Data sovereignty | Data subject to the laws of the country where stored |

### 16.2 Mnemonics

- Latency ladder: **1-10-50** = edge 1-10 ms, fog 10-50 ms, cloud 50-150+ ms.
- Motivations: **L-B-I-P-R-S-E** = "Latency, Bandwidth, Intermittent links, Privacy, Reliability, Scale, Energy."
- Fog challenges: **H-R-O-M-N-S-S-M-B-E** = "Heterogeneous, Resource-limited, Orchestrated at scale, Mobile, Network-variable, Secure-hard, Standards-missing, Managed-costly, Business-unclear, Energy-hungry."
- Offloading types: **B-P-V-H-P** = Binary, Partial, Vertical, Horizontal, Predictive.
- Placement phases: **"Model, Discover, Decide, Deploy, Monitor, Migrate."**
- Enablers: **V-S-5-M-P-H-O-A-C** = Virtualisation, SDN/NFV, 5G, MEC, Protocols, Hardware, Orchestration, AI frameworks, Cloud integration.

### 16.3 Quick reference

```text
Tiers      : edge 1-10 ms | fog 10-50 ms | cloud 50-150+ ms
Bandwidth  : 1000 cams x 4 Mbps = 1.8 TB/h raw -> 99% saved by fog filtering
Placement  : NP-hard graph mapping; greedy = tightest-latency-first, cheapest fit
K3s        : curl get.k3s.io | sh (server); K3S_URL + token (agent);
             nodeSelector tier=edge for placement
Offload    : T_off = D/B + RTT + C/f_remote; offload if < T_local
Example    : local 2.0 s | fog 0.61 s | cloud 0.92 s; D* = 4.475 MB
Energy     : E_local = k C f^2 = 2 J; E_off(fog) = 0.34 J (83% saving)
Hardware   : MCU -> SBC -> edge AI (Jetson/Coral) -> gateway -> fog server -> cloud
```

---

## 17. Practice questions

### 17.1 MCQs

1. Fog computing was introduced by:
   - A) AWS
   - B) Cisco (2012)
   - C) Google
   - D) Microsoft

2. Typical fog-tier latency is:
   - A) 1-10 ms
   - B) 10-50 ms
   - C) 50-150 ms
   - D) 1 s

3. Edge computing processes data:
   - A) in a regional data centre
   - B) at or next to the source
   - C) only in hyperscale DCs
   - D) in containers only

4. 1,000 cameras x 4 Mbps with fog filtering to 1% uploads:
   - A) 40 Mbps
   - B) 400 Mbps
   - C) 4 Gbps
   - D) 18 GB/s

5. Which is a fog computing enabler?
   - A) K3s/KubeEdge
   - B) COBOL
   - C) VT100 terminals
   - D) Fax

6. MQTT is best described as:
   - A) block protocol
   - B) lightweight IoT publish/subscribe protocol
   - C) routing protocol
   - D) database engine

7. 5G MEC places compute:
   - A) in the cloud
   - B) at base stations/aggregation points
   - C) on end devices only
   - D) in home routers

8. Fog node resources are generally:
   - A) unlimited
   - B) moderate and constrained
   - C) zero
   - D) equal to the cloud

9. Service placement is fundamentally a:
   - A) sorting problem
   - B) graph-mapping (bin-packing) problem, NP-hard
   - C) hashing problem
   - D) compression problem

10. In the greedy placement example, video-analytics (20 ms limit, 4 cores) lands on:
    - A) edge-1
    - B) fog-1
    - C) cloud-1
    - D) unplaced

11. Offloading time formula includes:
    - A) D/B + RTT + C/f_remote
    - B) C x f only
    - C) D x B only
    - D) RTT / D

12. With local 2.0 s, fog RTT 10 ms and compute 0.2 s, the fog break-even data size (20 Mbps) is:
    - A) 0.475 MB
    - B) 4.475 MB
    - C) 44.75 MB
    - D) 447.5 MB

13. E_local for C = 2x10^9, f = 10^9, k = 10^-27 is:
    - A) 0.2 J
    - B) 2 J
    - C) 20 J
    - D) 200 J

14. Which trend trains models without centralising raw data?
    - A) digital twins
    - B) federated learning
    - C) edge caching
    - D) SDN

15. Fog nodes' security posture is weaker than the cloud mainly because nodes are:
    - A) too fast
    - B) numerous, heterogeneous, unattended, physically exposed
    - C) always online
    - D) centrally managed

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | Cisco, 2012 |
| 2 | B | Fog tier = 10-50 ms |
| 3 | B | Edge = at/near the source |
| 4 | A | 1% of 4 Gbps = 40 Mbps |
| 5 | A | Lightweight K8s for fog nodes |
| 6 | B | MQTT pub/sub for constrained devices |
| 7 | B | MEC definition |
| 8 | B | Moderate, constrained capacity |
| 9 | B | Graph mapping, NP-hard |
| 10 | B | Needs 4 cores/8 GB + 20 ms -> fog |
| 11 | A | Transmission + RTT + remote compute |
| 12 | B | (2.0-0.01-0.2) x 2.5 = 4.475 MB |
| 13 | B | k C f^2 = 10^-27 x 2e9 x 1e18 = 2 J |
| 14 | B | Federated learning shares model updates |
| 15 | B | Distributed, unattended, exposed |

---

### 17.2 Short-answer questions

**Q1. Define fog computing and distinguish it from edge computing.**

**Answer:** Fog (Cisco 2012; NIST SP 500-325) distributes compute/storage/control/networking along the cloud-to-things continuum via intermediate nodes; edge computing processes data at or next to the source. Edge = device/immediate gateway; fog = the layered infrastructure between edge and cloud with orchestration.

---

**Q2. Give four motivations for fog computing.**

**Answer:** Latency (ms control loops), bandwidth/cost (raw data too voluminous), intermittent connectivity (offline operation), privacy/regulation (local processing, anonymisation) - also reliability/autonomy, IoT scalability, energy efficiency.

---

**Q3. List four fog computing enablers with examples.**

**Answer:** Containers/lightweight K8s (K3s, KubeEdge); SDN/NFV (OpenFlow); 5G/MEC (Wavelength); lightweight protocols (MQTT, CoAP) - also edge hardware (Jetson/Coral), orchestration (Greengrass, IoT Edge), edge AI (TFLite, ONNX), cloud integration (IoT hubs, device twins).

---

**Q4. State four challenges of fog computing.**

**Answer:** Heterogeneity, resource constraints, orchestration at scale (thousands of dynamic nodes), mobility/handover - also QoS on variable networks, security of exposed nodes, standardisation gaps, management cost, business models, energy.

---

**Q5. Name the components of a timer-based IoT data flow in a fog application.**

**Answer:** Sensors -> gateway (protocol translation + filtering) -> fog node (aggregation + AI inference + local time-series DB) -> actuator control loop (< 20 ms) -> cloud (summaries/event clips -> retraining -> models pushed down).

---

**Q6. List six resource-management challenges in the continuum.**

**Answer:** Heterogeneity, resource limitation, dynamics/mobility, scale and geographic distribution, conflicting multi-objective QoS goals, discovery/monitoring overhead (also network constraints, security/trust, interoperability, energy).

---

**Q7. Differentiate binary, partial, and vertical offloading.**

**Answer:** Binary: whole task local or remote. Partial: task split across device and remote node. Vertical: across tiers (device -> edge -> fog -> cloud); horizontal offloads between peers on the same tier.

---

**Q8. What is federated learning and why does it suit fog/edge?**

**Answer:** Devices train models locally and share only model updates with an aggregator - raw data never leaves the device/site - giving privacy, lower bandwidth, and regulatory compliance for distributed IoT data.

---

### 17.3 Long-answer questions

**Q1. Explain the cloud-fog-edge continuum with the three-tier architecture, latency ranges, and the full comparison table.**

**Answer:** Section 1: definitions (Cisco 2012, NIST), the three-tier diagram with data flows (up reduced, down models/decisions), the 11-row comparison table, and the closing line (edge fastest-limited, cloud scalable-slower, fog bridges).

---

**Q2. Discuss the motivation for fog computing and solve the bandwidth-saving numerical.**

**Answer:** Seven motivations (Section 2 table) + the calculation: 1,000 x 4 Mbps = 4 Gbps = 1.8 TB/h raw; fog object detection forwards 1% -> 40 Mbps (~18 GB/h); 99% WAN reduction.

---

**Q3. Explain the challenges and security issues of fog computing.**

**Answer:** Section 5's ten challenges + Section 7's threat/countermeasure table (spoofing, MITM, poisoning, botnets, privacy, tampering, malware, insecure APIs, cross-domain trust) + the secure-onboarding illustration.

---

**Q4. Explain resource-management challenges and the architectural, infrastructure, and algorithmic approaches.**

**Answer:** Section 8: the 10-challenge table; four architecture models (centralised/distributed/hierarchical/hybrid); infrastructure levers (K3s/KubeEdge, serverless edge, SDN slicing, tiered data, simulators); the six algorithm categories with strengths/limitations; the retail orchestrator example.

---

**Q5. What is service placement? Formulate the problem and explain a latency-aware greedy placement algorithm with its output.**

**Answer:** Definition + graph-mapping framing; the formal objective/constraints (x(s,n), capacity, latency); the difficulty table; the six deployment phases; the greedy algorithm and its four placements (Section 9.2); note NP-hardness and that real systems model inter-service bandwidth.

---

**Q6. Explain computation offloading: types, formulas, and the solved numerical with the break-even data size.**

**Answer:** Definition + decision flow; the five offloading types; T_local/T_off/break-even/energy formulas; the worked example (local 2.0 s, fog 0.61 s, cloud 0.92 s; D* = 4.475 MB; energy 2 J vs 0.34 J = 83% saving); the offload.py decision output.

---

**Q7. Describe the hardware and software ecosystem of the cloud-fog-edge continuum.**

**Answer:** Hardware classes table (MCU to hyperscale); the software stack (OS -> containers/K3s -> IoT middleware -> AI frameworks) with cross-cutting secure boot/OTA/twins; design considerations (offline-first, footprint, observability); model optimisation (quantisation, pruning, TFLite/ONNX).

---

**Q8. Present two fog/edge case studies in detail and list the best practices for fog deployments.**

**Answer:** Smart traffic (< 20 ms loop, 99% bandwidth saving, offline resilience) and remote patient monitoring (phone edge gateway -> hospital fog -> cloud EHR; privacy compliance); then the 11 best practices (Section 12) condensed.

---

## 18. Glossary

| Term | Meaning |
|---|---|
| Continuum | The cloud-fog-edge spectrum treated as one computing pool |
| Cloudlet | Small cloud-style data centre at the edge/fog tier |
| Cloudlet / micro data centre | Compact server cluster deployed near users |
| 5G MEC | Multi-access Edge Computing inside the telecom network |
| URLLC / mMTC | 5G ultra-reliable low-latency / massive machine-type communication |
| NB-IoT / LoRaWAN | Low-power wide-area IoT radio technologies |
| OPC UA | Industrial interoperability protocol |
| Device twin | Cloud-side digital representation of a device's state |
| Secure element / TPM | Tamper-resistant hardware storing cryptographic keys |
| Attestation | Cryptographic proof of a device's software integrity |
| QoS | Quality of service: latency/throughput/availability guarantees |
| Pareto front | Set of solutions where no objective improves without worsening another |
| ILP / MILP | (Mixed) integer linear programming - exact placement optimisation |
| Lyapunov optimisation | Control-theoretic method for stable dynamic scheduling |
| Data gravity | Large datasets attracting computation to their location |
| Store-and-forward | Buffering data during disconnection, syncing on reconnection |
| Crypto-shredding | Destroying data by destroying its encryption keys |
| Osmotic computing | Services/data migrating fluidly between continuum layers |
| TinyML | Machine learning on microcontroller-class devices |
| Carbon-aware scheduling | Running workloads when/where energy is cleanest |

---

## 19. Unit 5 checklist

- [ ] Define fog (Cisco 2012, NIST SP 500-325) and distinguish fog vs edge vs cloud.
- [ ] Draw the three-tier continuum with latency ranges and data-flow directions.
- [ ] Recite the 11-row comparison table.
- [ ] Solve the bandwidth-saving numerical (99% reduction).
- [ ] List the enablers with examples (K3s/KubeEdge, SDN/NFV, 5G MEC, MQTT, Jetson/Coral).
- [ ] Walk the 5-step IoT fog data flow (smart traffic) and explain the MQTT gateway program.
- [ ] List the 10 fog challenges and 7 advantages - and the separate edge/cloud challenge lists for Q9/Q10.
- [ ] Tabulate fog security threats and countermeasures; explain secure device onboarding.
- [ ] Give the 10 resource-management challenges and the four architectural approaches.
- [ ] Name the six algorithm categories with one example each.
- [ ] Formulate service placement (objective + constraints) and run the greedy placement example.
- [ ] Describe the six deployment phases and the placement platforms (K3s, KubeEdge, Greengrass...).
- [ ] Apply the offloading formulas: T_local, T_off, break-even D*, E_local/E_off (solve the 0.61 s numerical).
- [ ] Tabulate the five offloading types and data-offloading strategies.
- [ ] Match hardware classes to continuum tiers; describe the edge software stack.
- [ ] Present the five case studies and the 11 best practices.
- [ ] List the emerging trends (TinyML, federated learning, 6G/MEC, digital twins, AIOps, green computing).

---

## 20. Full-course checklist (CFD Units 1-5)

- [ ] **U1:** NIST definition, characteristics, traditional-vs-cloud, deployment models + bursting, roadmap + 6 Rs, VPC/subnet/CIDR numericals, CDN numerical, NLB vs ALB, IaaS/PaaS/SaaS/FaaS comparison, serverless cost, DevOps CI/CD pipeline + strategies.
- [ ] **U2:** deployment spectrum (bare metal to serverless), IaC concepts, Ansible playbook, Terraform workflow, 8 fit dimensions + TCO/SLA numericals + scoring model, scaling (vertical/horizontal, target tracking), right-sizing/tagging/reserved/spot, storage types + tiering numerical.
- [ ] **U3:** shared responsibility, AuthN vs AuthZ (401/403), CIA triad, ALE numerical, SG vs NACL, hardening, OWASP/SQL injection, data protection + envelope encryption, jurisdiction (GDPR/DPDP/RBI), IAM models + JWT, CSA elements + SLA credits, FinOps + chargeback, monitoring (golden signals, MTBF) + troubleshooting.
- [ ] **U4:** VMs vs containers + density numerical, Dockerfile + commands, K8s architecture + objects + manifests + kubectl, HPA/VPA/Cluster Autoscaler numericals, microservices patterns (Saga, circuit breaker), FaaS/serverless break-even, pros/cons + when-to-choose.
- [ ] **U5:** continuum + comparison table, motivations + bandwidth numerical, enablers, fog challenges/advantages/security, resource-management approaches, service placement (greedy algorithm), offloading formulas + numerical, hardware/software, five case studies, best practices, emerging trends.

---

**Congratulations: the CFD course is complete!** All five units now live in `College_Studies/Cloud_Foundation/01_Study_Notes/`, joining your Data Engineering, Operating System, and Processor Architecture sets in `College_Studies/`.
