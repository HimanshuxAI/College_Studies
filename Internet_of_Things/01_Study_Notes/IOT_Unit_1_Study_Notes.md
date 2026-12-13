# Unit 1: Fundamentals of IoT

**Course:** 23CSE3013 - Internet of Things  
**Unit:** I - Fundamentals of IoT (9 hours) | **CO1 (Level 2): Understand IoT concepts, architecture, and applications**  
**Prepared from:** `Unit_1_IoT.pptx` (88 slides) - Prof. Ujjwala N. Salunkhe. Syllabus: IoT concept, objectives, architectures, M2M communication and comparison with IoT, Industrial IoT, IoT technology fundamentals (topologies, end devices and gateways, IoT boards), constrained nodes and networks, challenges, cloud platforms for IoT, edge computing and data analytics, applications.

---

## 0. How to use these notes

1. Section 1 is the **prerequisite layer** (OSI + TCP/IP) - short-answer questions often start here.
2. Sections 2-3 are the core theory: definitions, history, and the **five characteristics of IoT** - memorize them.
3. Sections 5-6 (M2M vs IoT, oneM2M) and Section 7 (IoTWF 7-layer model) are the classic comparison/diagram questions - learn the tables and draw the architectures.
4. Section 9 (constrained nodes) has the **protocol-stack comparison table** (conventional vs constrained) - a favourite exam table.
5. Use Section 13 for revision and Section 14 for practice.

---

## 1. Prerequisites: OSI and TCP/IP models

### 1.1 The OSI model (7 layers)

The **Open Systems Interconnection (OSI) model** is a traditional, conceptual architecture that standardizes communication into abstract layers, independent of the underlying technology.

| Layer | Function (slide wording) |
|---|---|
| 7. Application | Developers interact directly with the system; buffer between the user and the transmission/reception process |
| 6. Presentation | Buffer to the application layer; converts data into a form the application understands; responsible for compression |
| 5. Session | Controls the data between sender and receiver: making, managing, breaking the connection |
| 4. Transport | Reliable transfer sender -> receiver; fragmentation/defragmentation of bigger data; retransmission of corrupt data; end-to-end encryption |
| 3. Network | Interconnected nodes with unique addresses; transfers datagrams of different length between nodes |
| 2. Data Link | Links data between two connected nodes; error detection and correction; make/break of communication; contains **MAC + LLC** sublayers |
| 1. Physical | Defines the physical nature of transmission - wired or wireless |

### 1.2 The TCP/IP model

Not all OSI layers exist in TCP/IP, but the functionalities are distributed across **four layers** - each layer's function remains the same as in OSI.

| TCP/IP layer | Protocols (slide list) |
|---|---|
| Application | **FTP** (file exchange over the Internet), **DNS** (the Internet's phone book: names -> IP addresses), **Telnet** (bidirectional interactive text-oriented communication via virtual terminal), **SNMP** (collects/organizes information about managed devices on IP networks), **RIP** (oldest distance-vector routing protocol; hop-count metric; prevents routing loops with a hop limit) |
| Transport | **TCP** (establishes/maintains network conversations; works with IP), **UDP** (low-latency, loss-tolerating alternative to TCP), **SCTP** (reliable general-purpose transport combining TCP reliability fixes with useful UDP features) |
| Internet | **IP** (method by which data is sent from one computer to another; each computer has a unique identifiable address) |
| Physical/Link | **Ethernet** (formats data for transmission on a network segment), **WiFi** (wireless LAN technology in the 2.4 GHz band), **ARPANET** (early packet-switching network; first to implement TCP/IP), **RS-232** (serial data exchange between computer and peripherals) |

---

## 2. Introduction to IoT

### 2.1 History and definitions

- **1926:** Nikola Tesla envisioned a "connected world."
- **1999:** **Kevin Ashton** first used the term **Internet of Things** (Ashton, 2009) in the context of **supply-chain management with RFID-tagged or barcoded items (things)** offering greater efficiency and accountability.
- **Definition 1 (Wiki):** IoT, also called the Internet of Objects, refers to a **wireless network between objects**, usually wireless and self-configuring, such as household appliances.
- **Definition 2 (IoT 2008):** IoT describes technologies and research disciplines that **enable the Internet to reach out into the real world of physical objects** - "things having identities and virtual personalities operating in smart spaces using intelligent interfaces to connect and communicate within social, environmental, and user contexts."
- **Semantic origin:** *Internet* = the world-wide network of interconnected computer networks based on the TCP/IP suite; *Thing* = an object not precisely identifiable. Semantically: **"a world-wide network of interconnected objects, uniquely addressable, based on standard communication protocols."**

### 2.2 Core idea (slides 17, 22)

- IoT comprises **things with unique identities connected to the Internet**.
- The focus is on **configuration, control, and networking via the Internet** of devices traditionally NOT associated with the Internet - e.g., a **pump, utility meter, car engine**.
- From "any time, any place, connectivity for **anyone**" we now have connectivity for **anything - everything!**
- IoT lets things **communicate and exchange data (control and information)**; processing that data yields applications toward a common user/machine goal.

### 2.3 History timeline (slide 18)

| Year | Event |
|---|---|
| 1997 | "The Internet of Things" - ITU Internet Report (series launched 1997 as "Challenges to the Network") |
| 1999 | **Auto-ID Center founded at MIT** |
| 2003 | **EPC Global** founded at MIT (Electronic Product Code) |
| 2005 | Four important IoT technologies proposed at the **WSIS conference** |
| 2008 | **First international IoT conference (IoT 2008) held at Zurich** |

---

## 3. Characteristics of IoT (five - memorize)

| Characteristic | Meaning |
|---|---|
| **Dynamic and self-adapting** | Devices adapt dynamically to changing contexts and take actions based on operating conditions, user context, or the sensed environment |
| **Self-configuring** | Devices upgrade their software with minimal user participation; can set up the network and allow new devices to join an existing network; many devices work together to provide functionality |
| **Interoperable communication protocols** | Devices support a number of interoperable protocols and communicate with other devices and with the infrastructure |
| **Unique identity** | Each device has a unique identity/identifier (such as an IP address) |
| **Integrated into an information network** | Allows devices to communicate and exchange data with other devices, systems, and services |

---

## 4. IoT architectures

### 4.1 Generic architecture and the 5-layer model

The generic IoT architecture is commonly drawn as a **5-layer model**:

```text
+--------------------------------------+
| 5. Application layer                 |
| 4. Transport layer                   |
| 3. Network (processing) layer        |
| 2. Data Link layer                   |
| 1. Physical (perception) layer       |
+--------------------------------------+
```

A **4-layer model** also exists (business/processing/transport/perception groupings) - both appear in the deck; state which model you are using in an answer.

### 4.2 Data flow in the 5-layer model (encapsulation)

The information flows downward through each layer on the host machine; **each layer adds a header and footer** to carry out its functions:

1. **Application layer** generates the data the user wants to send.
2. **Transport layer** adds sequence number, source port, destination port.
3. **Network layer** adds source and destination **IP address**.
4. **Data Link layer** adds **MAC** information.
5. **Physical layer** adds data such as the **preamble**.

In some cases the whole data is rewritten (e.g., encryption) - each layer adds bulk. At the receiver the same interactions happen in **reverse order**: each layer sheds the information its transmitter-side counterpart added, using it to perform its duty; at the top, the application layer extracts and provides the user information.

### 4.3 Technologies and protocols across the layers

Each layer of the IoT 5-layer model maps to specific technologies and protocols (the slide shows the landscape - e.g., perception: sensors/RFID; transport: WiFi/BLE; processing: cloud/edge; application: MQTT/CoAP/HTTP - detailed in Units II-III).

### 4.4 Hardware, software, and cloud platforms (slides 36-38)

- **Hardware boards:** Arduino, Raspberry Pi (typical) - others include **Particle.io, Espressif ESP8266 boards, Intel IoT development boards, Adafruit range of development boards**.
- **Programming software:** **C and C++, Java, Python**, and more.
- **Cloud platforms for IoT (11 listed):** ThingWorx 8 (leading industrial IoT platform - easy device connectivity; build/deploy/extend industrial projects), Microsoft Azure IoT Suite, Google Cloud IoT Platform, IBM Watson IoT Platform, AWS IoT Platform, Cisco IoT Cloud Connect, Salesforce IoT Cloud, **Kaa (open source)**, Oracle IoT Platform, **ThingSpeak (open source)**, GE Predix.

### 4.5 IoT applications (slide 39)

Industrial and manufacturing IoT - Consumer IoT - Retail, financial, and marketing - **Healthcare** - Transportation and logistics - **Agricultural and environmental** - **Energy** - **Smart cities** - Government and military.

---

## 5. Machine-to-Machine (M2M) communication

### 5.1 Definition

**M2M communication** (also M2M/IoT) is a form of data communication involving one or more entities that **do not necessarily require human interaction or intervention**. In 3GPP it is named **Machine Type Communication (MTC)**. It includes serial connection, powerline connection (PLC), or wireless communication in the Industrial IoT. Switching to wireless made M2M much easier and enabled more applications; in general M2M refers to **cellular communication for embedded devices** - e.g., **vending machines sending inventory information** or **ATM machines getting authorization to dispense cash**.

### 5.2 M2M vs IoT (the classic exam table - 12 rows)

| Parameter | M2M | IoT |
|---|---|---|
| Devices | Machines | Sensors (things) |
| Communication | Machines with machines | Machines-machines, humans-machines, machines-humans |
| Direction | Often one-way communication | Back-and-forth communication |
| Purpose | Monitor and control | Multiple applications, multilevel communications |
| Trigger | Operates via triggered responses based on an action | Can, but does not have to, operate on triggered responses |
| Networking | Point-to-point communication, usually embedded in hardware | Devices use **IP networks** to communicate |
| Applications | **Vertical** applications | **Horizontal** applications |
| Data | Unstructured data | Structured and unstructured data |
| Protocols | Uses **non-IP** protocols | Uses **IP** protocols |
| Integration | Limited integration options | Unlimited integration options |

### 5.3 The oneM2M standardized architecture

- In **2008**, **ETSI** created the **M2M Technical Committee** to standardize fast-growing M2M communications - a common architecture to accelerate adoption; the scope later expanded to include IoT.
- **oneM2M's goal:** create a **common services layer** readily embedded in field devices, allowing communication with application servers. Focus: IoT **services, applications, and platforms** (smart metering, smart grid, smart city automation, e-health, connected vehicles).
- **The challenge it solves: heterogeneity** of devices, software, and access methods. The **horizontal platform architecture** allows interoperability at all levels of the IoT stack.
- **Example (HVAC):** wireless temperature sensors on **LoRaWAN** need to work with the **BACnet** building-management system - completely different systems with no natural connection point. oneM2M's horizontal framework and **RESTful APIs** let LoRaWAN interface with the BMS over an IoT network, consistently, however heterogeneous.

**Three domains of oneM2M:**

| Domain | Role |
|---|---|
| **Applications layer** | Connectivity between devices and their applications; application-layer protocols; standardizes **northbound API** definitions for interaction with business-intelligence (BI) systems. Applications are industry-specific with their own data models -> shown as **vertical entities** |
| **Services layer** | A **horizontal framework** across the vertical applications; includes the physical network, management protocols, and hardware (backhaul via cellular, MPLS, VPNs). On top rides the **common services layer** adding **APIs and middleware** supporting third-party services. Goal: a common M2M Service Layer embedded in various hardware/software nodes, connecting field-area devices to M2M application servers in a cloud/data centre |
| **Network layer** | The communication domain for IoT devices/endpoints: the devices themselves + the communications network (wireless mesh **IEEE 802.15.4**, point-to-multipoint **IEEE 802.11ah**, wired **IEEE 1901 powerline**). Includes the **gateway device**, which communicates up into the core network and is the **demarcation point** between device and network domains |

**M2M applications (slide 51):** security (surveillance, alarms, access control, car/driver security); tracking & tracing (fleet management, order management, pay-as-you-drive, asset tracking, navigation, traffic info, road tolling, traffic optimization); payment (POS, vending, gaming machines); health (vital-sign monitoring, supporting the aged/handicapped, telemedicine, remote diagnostics); remote maintenance/control (sensors, lighting, pumps, valves, elevators, vehicle diagnostics); metering (power, gas, water, heating, grid control, industrial); manufacturing (production-chain monitoring/automation); facility management (home/building/campus automation).

**Limitations of M2M (slide 52):**

| Limitation | Meaning |
|---|---|
| Low mobility | Devices do not move, move infrequently, or only within a region |
| Time controlled | Send/receive data only at pre-defined periods |
| Time tolerant | Data transfer can be delayed |
| Packet switched | Operator provides packet-switched service with or without an MSISDN |
| Small data transmissions | MTC devices frequently send/receive small amounts of data |
| Monitoring | Not intended to prevent theft/vandalism but to DETECT events |
| Low power consumption | Improves the system's ability to service M2M applications |
| Location-specific trigger | Trigger an M2M device in a particular area (e.g., wake it up) |

---

## 6. The IoT World Forum (IoTWF) 7-layer reference model

- In **2014** the IoTWF architectural committee (led by **Cisco, IBM, Rockwell Automation**, and others) published a **seven-layer IoT architectural reference model**.
- It offers a clean, simplified perspective including **edge computing, data storage, and access**; security encompasses the entire model.
- **Control flows from the centre** (cloud service or dedicated data centre) to the **edge** (sensors, devices, machines, intelligent end nodes); **data travels up the stack** from the edge, northbound to the centre.

**The seven layers:**

| Layer | Name | Function |
|---|---|---|
| 7 | Collaboration and Processes | Upper layer: business processes and collaboration (with Layer 6) |
| 6 | Application Layer | Data handling/processing by applications |
| 5 | Data Abstraction Layer | Storage/processing of the data from Layer 4 (abstraction of data) |
| 4 | Data Accumulation Layer | Storing the converted/filtered data from Layer 3 |
| 3 | **Edge Computing Layer** | **Data reduction** and converting network data flows into information ready for storage/processing; **filtering and aggregation**; reformatting/decoding; assessing data against **predefined thresholds** for alerts/actions |
| 2 | **Connectivity Layer** | **Reliable and timely transmission** of data between Layer 1 devices and the network, and between the network and Layer 3; encompasses last-mile, gateway, and backhaul networks without distinguishing them |
| 1 | **Physical Devices and Controllers** | Home of the "things": endpoint devices and sensors that send/receive information; size from **microscopic sensors to giant factory machines**; primary function: **generating data** and being **queryable/controllable over a network** |

**What the reference model achieves (slide 55):**

1. Decompose the IoT problem into smaller parts.
2. Identify different technologies at each layer and how they relate.
3. Define a system where different parts can come from different vendors.
4. Define interfaces leading to **interoperability**.
5. Define a **tiered security model** enforced at transition points between levels.

---

## 7. IoT data analytics

**Definition:** IoT data analytics evaluates data generated and gathered by IoT devices using a specific set of analytics tools and techniques. Goal: transform massive unstructured data from diverse devices across the heterogeneous IoT ecosystem into **meaningful, actionable insights** for smart business decisions; identify patterns in current/historical data to make predictions about future events.

**Five components:**

| Component | Role |
|---|---|
| Data collection | Sensors collect temperature, humidity, pressure, motion...; transmitted to a central server/cloud |
| Data storage | Massive data stored efficiently |
| Data processing | Cleansing, transformation, normalization - correct, consistent, analysis-ready |
| Data analysis | Statistical and machine-learning algorithms find patterns and trends |
| Data visualization | Dashboards, charts, graphs present insights for logical, practical decisions |

**Applications (slide 63-64):**

- **Predictive maintenance:** predict equipment failure from sensor patterns; schedule maintenance before failure -> less downtime.
- **Energy management:** analyze energy usage, temperature, occupancy -> reduce usage and carbon footprint.
- **Smart cities:** analyze traffic patterns, air quality, energy usage -> targeted improvements.
- **Supply-chain optimization:** inventory levels, routes, delivery times -> lower costs, better customer satisfaction.
- **Healthcare:** remote patient monitoring, vital-sign collection, personalized care; early intervention from data patterns; optimized resource allocation and reduced wait times.

---

## 8. Everything as a Service (XaaS)

**Definition:** XaaS means **anything can now be a service** with cloud computing and remote access - tools, technologies, and services delivered over the web. Before XaaS, companies bought licensed products, installed them, managed security on-site, and provided infrastructure; with XaaS, business is simplified - **pay for what you need**. Also called **Anything as a Service**.

**Varieties:** SaaS, PaaS, **DRaaS** (Disaster Recovery), IaaS, **CaaS** (Communication), **NaaS** (Network), **DBaaS** (Database), **DaaS** (Desktop), etc.

**Examples beyond the big three:**

| XaaS | Meaning |
|---|---|
| **HaaS** (Hardware) | MSPs provide and install hardware at the customer's site on demand; used per SLA - similar to IaaS |
| **CaaS** (Communication) | Hosted IM, VoIP, video conferencing from the provider's cloud - cost- and time-effective |
| **DaaS** (Desktop) | Provider manages storage, security, backup of user desktop data; client works on PCs via third-party servers |
| **Healthcare as a Service** | Via electronic medical records (EMR); online consultations, 24/7 health monitoring, doorstep services (lab sample collection from home) |
| **Transport as a Service** | Mobility/transport apps; convenient and ecological; e.g., Uber planning flying taxis and self-driving planes |

**Benefits (8):** cost saving (simplifies IT deployment); scalability (handles growing work); accessibility (as long as Internet exists); faster implementation; quick modification/updates; better security (configured to exact business requirements); boosts innovation (frees resources); flexibility (cloud + multiple advanced approaches).

**Disadvantages (4):** Internet breakage/reliability issues; **slowdown** when too many clients share resources; harder troubleshooting (multiple services, technologies, tools intertwined); provider changes/discontinued services impact users.

---

## 9. Constrained nodes and constrained networks

### 9.1 Definitions

- **Constrained devices:** small devices with limited **CPU, memory, and power** resources - often sensors/actuators, smart objects, smart devices - that can form a network, becoming **"constrained nodes"** in that network.
- Uses: gathering information in natural ecosystems, buildings, factories -> sent to single/multiple servers; remote control. Today diverse constrained devices (mobile personal gadgets, building-automation devices, cellular phones, M2M devices) interact with nearby things or with the Internet - making IoT real.
- **Constrained network:** a network where characteristics taken for granted in common Internet link layers are absent. Distinguish **"constrained networks"** from **"constrained-node networks"** (networks whose characteristics are influenced by being composed of a significant portion of constrained nodes - always also a constrained network, but possibly with additional constraints).

**Constraints may include:** low achievable bitrate/throughput (incl. duty-cycle limits); high and highly variable packet loss; highly asymmetric link characteristics; severe penalties for larger packets (link-layer fragmentation); limits on reachability over time (devices power off and periodically wake up); lack of (or severe constraints on) advanced services such as IP multicast.

**Characteristics of a constrained-node network:** low bit-rate/throughput; high and variable packet loss; highly asymmetric links; lack of advanced services (multicast). **Reasons:** cost; node constraints; physical constraints (power/environment); technology constraints (legacy technologies).

### 9.2 Building blocks of a constrained-node network

| Block | Role |
|---|---|
| Sensors | Measure physical properties, give electrical output (temperature, acceleration) |
| Actuators | Take an electronic input, give a physical output (e.g., motors) |
| Clusters | Groupings of sensors and actuators |
| Communication channels | Medium of data transfer (wired or wireless) |
| Aggregators | Aggregate data from sensors, sometimes command actuators - **gateway devices** |
| eUtility | Software/hardware/services supporting aggregators in feeding data and computing |
| Decision trigger | Software that does the computing and takes action if needed |

### 9.3 Protocol stack: conventional vs constrained-node network (exam table)

| Layer | Conventional network | Constrained-node network |
|---|---|---|
| Data Link | Ethernet, WiFi | **WirelessHART, Zigbee, BLE, Z-Wave, Thread, DASH7, HomePlug, G.9959, LTE-A, LoRaWAN, Weightless, DECT/ULE** |
| Adaptation | NA | To encapsulate IPv6 datagrams: **6LoWPAN, 6TiSCH, 6Lo, IPv6 over BLE** |
| Network | IPv4, IPv6, OSPF, RIP | **IPv6 chosen** (avoids address-exhaustion issues) |
| Transport | TCP, UDP | **UDP** (TCP is too big for constrained nodes) |
| Presentation | XML or JSON | **CBOR** (Concise Binary Object Representation) |
| Application | HTTP | **CoAP** (Constrained Application Protocol - designed for constrained nodes) |
| Interoperability | NA | Applications use CoAP features customly -> standards: **Dotdot, OpenWeave, LWM2M** |

### 9.4 Constrained-node technology comparison (slide table)

| Technology | Link layer/Std | Frequency | Max range | Max devices | Max data rate | Native IP | 6LoWPAN support |
|---|---|---|---|---|---|---|---|
| BLE | Bluetooth SIG | 2.4 GHz | 150 m | 32,000 | 1 Mbps | No | Yes |
| Thread | IEEE 802.15.4 | 2.4 GHz | 30 m | 250-300 | 250 Kbps | Yes | Yes |
| Z-Wave | Zensys | 800-900 MHz | 30 m | 232 | 100 Kbps | No | No |
| Zigbee | IEEE 802.15.4 | 900 MHz / 2.4 GHz | 100 m | 65,000 | 250 Kbps | Yes | Yes |

**LLN (Low-Power and Lossy Network):** many embedded devices with limited power, memory, and processing, interconnected by varied links (IEEE 802.15.4, low-power Wi-Fi). Application scope: industrial monitoring, building automation (HVAC, lighting, access control, fire), connected home, health care, environmental monitoring, urban sensor networks, energy management, asset tracking, refrigeration.

**LoWPAN / 6LoWPAN:** a constrained-network class inspired by the IEEE 802.15.4 working group (LR-WPANs); suggested for urban monitoring, control of large buildings, industrial control - so the "Personal" is only a vestige.

---

## 10. Challenges in IoT (slides 83-88)

| Challenge | Details |
|---|---|
| **Security** | As IoT grows, security concerns grow - hacking a household device vs **shutting down a power grid** causing outages across a large area. Backbone = data storage/sharing -> data security is the biggest question; enabling every object to share data can expose data to the external world. **Lack of encryption:** transmitted data can be intercepted and read (especially sensitive/personal data). **Privacy concerns:** users reluctant to adopt if personal data is at risk. **Authentication issues:** without encryption, authentication protocols are less secure -> network more vulnerable. **Network security:** unsecured devices become entry points into the network. **Access management:** developers leave **backdoors** for debugging - a hidden entry point bypassing normal authentication; dangerous in production. Engage security experts; regularly test the device-cloud communication stack and backend for vulnerabilities |
| **Connectivity** | Sensors only collect/transfer data when connectivity is strong - not always true, especially in remote areas. Multiple cloud servers + physical devices + applications must all connect; **local connectivity matters too** (Bluetooth does not perform well over long range). Majority of IoT devices use wireless (Wi-Fi, Bluetooth, LoRaWAN, Sigfox, Zigbee) - each with its own specs; **implementing multiple technology platforms is challenging** since information must be shared between devices and applications |
| **Power management** | Most IoT devices are battery powered - keeping them alive for long durations is a major challenge; users want extended battery life in smaller, lighter products |
| **Costs** | Infrastructure is expensive; **invisible costs** surprise people: updates, maintenance, design, replacing outdated devices, required technical skillsets. Development costs are high because infrastructure has not caught up with the technology, and finding the right team is hard (improving as more businesses invest) |
| **Ease of integration** | Ensuring the IoT application integrates with various platforms, OSes, cloud services, and **legacy systems** is one of the most complex parts; failure -> low-usability product that may not survive technology/business advances |
| **Development skillset** | Finding experts who understand IoT **and** security, hardware, and user requirements is extremely tough - multi-domain expertise with further specialization by industry and scale. Demand for IoT professionals is not at par with supply -> project costs rise; teams may lack the right skillset |

---

## 11. Exam scenario frameworks (CO1 is "understand" - theory questions)

### 11.1 Define IoT and its characteristics

```text
1. Definition: worldwide network of interconnected objects, uniquely
   addressable, based on standard communication protocols (semantic origin:
   Internet + Thing). Kevin Ashton coined the term in 1999 (RFID supply chains).
2. Core idea: things with unique identities connected to the Internet;
   configuration, control, networking of traditionally non-Internet devices.
3. The FIVE characteristics (Section 3), one line each.
4. Close with an application domain or example (pump, meter, car engine).
```

### 11.2 M2M vs IoT answer

```text
1. Define M2M (no human intervention; MTC in 3GPP; vending machine/ATM examples).
2. Give 4-6 rows of the comparison table (Section 5.2): machines vs sensors,
   one-way vs back-and-forth, non-IP vs IP, vertical vs horizontal,
   point-to-point vs networked, limited vs unlimited integration.
3. Mention oneM2M (ETSI 2008) as the standardization effort: common services
   layer, three domains (applications/services/network), horizontal framework
   + RESTful APIs solving heterogeneity (LoRaWAN-BACnet example).
```

### 11.3 Architecture answer

```text
1. Draw the 5-layer model (or the 7-layer IoTWF model - state which).
2. Explain data flow: each layer adds header/footer (transport -> ports,
   network -> IP, data link -> MAC, physical -> preamble); receiver sheds
   in reverse order.
3. For IoTWF: name the 7 layers, detail L1 (things generate data),
   L2 (reliable timely transmission), L3 (edge: data reduction, filtering,
   aggregation, threshold assessment), L4-7 upper processing layers.
4. Benefits of the reference model (5 points, Section 6).
```

### 11.4 Constrained networks answer

```text
1. Define constrained devices/nodes/networks (distinguish constrained-node
   networks from constrained networks).
2. Constraints: low bitrate, packet loss, asymmetry, reachability limits,
   no multicast.
3. Give the protocol-stack table (conventional vs constrained) - the strongest
   part of the answer.
4. Examples: LLN application areas; BLE/Thread/Z-Wave/Zigbee comparison rows.
```

---

## 12. Common exam mistakes

1. Forgetting Kevin Ashton (1999, RFID supply chains) as the term's originator - Tesla only *envisioned* a connected world in 1926.
2. Listing 4 characteristics - the deck gives exactly **five** (dynamic/self-adapting, self-configuring, interoperable protocols, unique identity, integrated into information network).
3. In M2M vs IoT, writing only 2-3 differences - the table has 10 rows; quote at least 5.
4. Saying M2M uses IP protocols - M2M traditionally uses **non-IP**, point-to-point; IoT uses IP networks.
5. Confusing oneM2M's three domains (applications/services/network) with the IoTWF seven layers.
6. Mislabelling the IoTWF layers - Layer 3 is **edge computing** (data reduction/filtering), not "network."
7. Forgetting that in the IoTWF model **security spans the entire model** and control flows from the CENTRE to the edge.
8. In the constrained-protocol table, writing TCP for constrained transport (it is **UDP** - TCP is too big) or XML/JSON for presentation (it is **CBOR**).
9. Claiming Z-Wave supports 6LoWPAN (it does not, per the table; BLE and Zigbee do; Thread and Zigbee have native IP... note per the table: Thread and Zigbee = Yes native IP, BLE = No but 6LoWPAN-capable, Z-Wave = No/No).
10. Mixing up constrained network vs constrained-node network definitions.
11. Omitting the OSI sublayers (MAC + LLC) in the data-link answer.
12. In XaaS answers, giving only SaaS/PaaS/IaaS - the slide adds DRaaS, CaaS, NaaS, DBaaS, DaaS, HaaS, Healthcare-aaS, Transport-aaS.
13. Forgetting the watchdog of IoT challenges: connectivity, power, security, scale, costs, integration, skillset - quote 5+ with one line each.

---

## 13. Rapid revision

### 13.1 One-line definitions

| Term | Definition |
|---|---|
| IoT | World-wide network of interconnected objects, uniquely addressable, based on standard protocols (Kevin Ashton, 1999) |
| Auto-ID Center | MIT centre founded 1999 (EPC Global spun out 2003) |
| Dynamic and self-adapting | Devices adapt to context/operating conditions/user context |
| Self-configuring | Software self-upgrade; network setup; new devices join |
| Unique identity | Every device has an identifier (e.g., IP address) |
| OSI model | 7-layer conceptual architecture: Physical, Data Link, Network, Transport, Session, Presentation, Application |
| MAC / LLC | Data-link sublayers: Medium Access Control / Logical Link Control |
| TCP / UDP / SCTP | Reliable transport / low-latency loss-tolerant transport / hybrid general-purpose transport |
| M2M | Data communication between entities without human intervention; MTC in 3GPP |
| oneM2M | ETSI-born (2008) standard: common M2M/IoT services layer; three domains (applications/services/network) |
| Northbound API | API letting a lower-level component communicate with a higher-level/central component |
| FAN | Field area network connecting devices to use-case-specific apps |
| IoTWF 7-layer model | 2014 reference model (Cisco/IBM/Rockwell): Physical devices, Connectivity, Edge computing, Data accumulation, Data abstraction, Application, Collaboration & processes |
| Edge computing (Layer 3) | Data reduction, filtering/aggregation, reformatting, threshold assessment |
| IoT data analytics | Evaluating IoT device data to convert unstructured mass data into actionable insights |
| XaaS | Everything/Anything as a Service - any capability delivered as a cloud service |
| HaaS / CaaS / DaaS | Hardware / Communication / Desktop as a Service |
| Constrained device | Small device with limited CPU, memory, power |
| Constrained network | Network lacking taken-for-granted Internet link characteristics |
| Constrained-node network | Network composed largely of constrained nodes |
| LLN | Low-Power and Lossy Network of embedded devices (802.15.4, low-power WiFi) |
| 6LoWPAN | IPv6 encapsulation/adaptation layer over 802.15.4 LoWPANs |
| CBOR | Concise Binary Object Representation - constrained presentation encoding |
| CoAP | Constrained Application Protocol for constrained nodes |
| LWM2M / Dotdot / OpenWeave | Interoperability standards over CoAP |

### 13.2 Mnemonics

- IoT characteristics: **"Dynamos Self-Configure Interoperable Unique Networks"** = Dynamic, Self-configuring, Interoperable, Unique identity, Network-integrated.
- OSI top-down: **"All People Seem To Need Data Processing."**
- IoTWF 7 layers bottom-up: **"Devices Connect, Edge Accumulates, Abstracts, Applies, Collaborates."**
- M2M vs IoT core line: **"M2M: machines, non-IP, vertical; IoT: things, IP, horizontal."**
- Constrained stack swaps: **Zigbee/BLE link, 6LoWPAN adapt, IPv6 net, UDP transport, CBOR presentation, CoAP application.**
- IoT challenges: **"Connectivity, Power, Security, Scale, Cost, Integration, Skills."**

### 13.3 Quick reference

```text
History  : Tesla 1926 | Ashton 1999 | Auto-ID 1999 | EPC 2003 | WSIS 2005 | IoT2008 Zurich
Chars    : Dynamic | Self-configuring | Interoperable | Unique ID | Network-integrated
5 layers : Application > Transport > Network > Data Link > Physical (headers each hop)
oneM2M   : Applications | Services (common layer, RESTful) | Network (gateway demarc)
IoTWF    : 1 Devices | 2 Connectivity | 3 Edge | 4 Accumulation | 5 Abstraction
           | 6 Application | 7 Collaboration  (security = whole model)
Constr.  : link Zigbee/BLE/Thread/Z-Wave | adaptation 6LoWPAN | IPv6 | UDP
           | CBOR | CoAP | LWM2M/Dotdot/OpenWeave
Numbers  : BLE 1 Mbps/150 m/32k devices | Zigbee 250 Kbps/100 m/65k devices
           | Thread 250 Kbps/30 m | Z-Wave 100 Kbps/30 m/232 devices
```

---

## 14. Practice questions

### 14.1 MCQs

1. The term "Internet of Things" was coined by:
   - A) Nikola Tesla
   - B) Kevin Ashton
   - C) John McCarthy
   - D) Tim Berners-Lee

2. Kevin Ashton used the term IoT in 1999 in the context of:
   - A) smart cities
   - B) supply-chain management with RFID
   - C) healthcare
   - D) connected vehicles

3. The Auto-ID Center was founded at MIT in:
   - A) 1997
   - B) 1998
   - C) 1999
   - D) 2003

4. Which IoT characteristic allows devices to upgrade software with minimal user participation?
   - A) dynamic and self-adapting
   - B) self-configuring
   - C) unique identity
   - D) interoperability

5. The first international IoT conference (IoT 2008) was held in:
   - A) Boston
   - B) Zurich
   - C) Tokyo
   - D) London

6. In the TCP/IP model, DNS operates at the:
   - A) transport layer
   - B) internet layer
   - C) application layer
   - D) link layer

7. Which transport protocol is low-latency and loss-tolerating?
   - A) TCP
   - B) SCTP
   - C) UDP
   - D) RIP

8. M2M communication is called ______ in 3GPP:
   - A) MTC
   - B) IoT
   - C) LWM2M
   - D) CoAP

9. Which is TRUE for IoT but NOT M2M?
   - A) one-way communication
   - B) non-IP protocols
   - C) vertical applications
   - D) IP-based back-and-forth communication

10. The oneM2M services layer is shown as:
    - A) a vertical stack
    - B) a horizontal framework across vertical applications
    - C) a gateway device
    - D) a routing protocol

11. In the IoTWF model, data reduction and filtering happen at:
    - A) Layer 1
    - B) Layer 2
    - C) Layer 3 (edge computing)
    - D) Layer 7

12. In the IoTWF model, control flows from:
    - A) edge to centre
    - B) the centre to the edge
    - C) layer 7 to layer 1 only
    - D) devices to devices

13. In constrained-node networks, the presentation-layer encoding is:
    - A) XML
    - B) JSON
    - C) CBOR
    - D) ASCII

14. Which constrained technology offers native IP support and 65,000 devices?
    - A) BLE
    - B) Z-Wave
    - C) Zigbee
    - D) Thread (250-300 devices)

15. A watchdog-style component that computes and takes action in a constrained-node network is the:
    - A) aggregator
    - B) eUtility
    - C) decision trigger
    - D) cluster

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | Kevin Ashton, 1999 |
| 2 | B | RFID supply-chain context |
| 3 | C | Auto-ID Center, 1999 |
| 4 | B | Self-configuring definition |
| 5 | B | IoT 2008, Zurich |
| 6 | C | DNS is application-layer |
| 7 | C | UDP = low latency, loss-tolerating |
| 8 | A | Machine Type Communication |
| 9 | D | IoT = IP, back-and-forth |
| 10 | B | Services layer = horizontal framework |
| 11 | C | Layer 3 = edge computing |
| 12 | B | Control flows centre -> edge |
| 13 | C | CBOR replaces XML/JSON |
| 14 | C | Zigbee: native IP, 65,000 devices |
| 15 | C | Decision trigger computes and acts |

---

### 14.2 Short-answer questions

**Q1. Define IoT with the semantic origin of the term.**

**Answer:** A world-wide network of interconnected objects, uniquely addressable, based on standard communication protocols (Internet = TCP/IP-based interconnected networks; Thing = an object not precisely identifiable). Coined by Kevin Ashton (1999) for RFID-based supply chains.

---

**Q2. List the five characteristics of IoT with one line each.**

**Answer:** Dynamic and self-adapting (adapt to context); self-configuring (self-upgrade, auto network setup); interoperable communication protocols; unique identity (e.g., IP address); integrated into an information network (exchange data with devices/systems/services).

---

**Q3. What is M2M communication? Give two examples.**

**Answer:** Data communication between entities that need no human intervention (MTC in 3GPP); typically cellular/embedded communication. Examples: vending machines sending inventory data; ATMs requesting cash-dispense authorization.

---

**Q4. Give any four differences between M2M and IoT.**

**Answer:** Machines vs sensors; one-way vs back-and-forth; non-IP point-to-point vs IP-networked; vertical vs horizontal applications; limited vs unlimited integration; unstructured vs structured+unstructured data.

---

**Q5. Name the three domains of the oneM2M architecture.**

**Answer:** Applications layer (northbound APIs to BI, vertical industry apps), services layer (horizontal common-services framework: physical network, management protocols, APIs/middleware), network layer (devices + communication network + gateway as demarcation point).

---

**Q6. What happens at Layer 3 (edge computing) of the IoTWF model?**

**Answer:** Data reduction; converting network data flows into information ready for storage/processing; filtering/aggregation before sending upward; reformatting/decoding; assessing data against predefined thresholds to trigger alerts/actions.

---

**Q7. Why do constrained-node networks use UDP and CBOR instead of TCP and XML/JSON?**

**Answer:** TCP is too large/heavy for constrained nodes, so UDP is used; presentation uses CBOR, a concise binary encoding cheaper than text-based XML/JSON for tiny payloads and lossy links.

---

**Q8. List four challenges of IoT with one line each.**

**Answer:** Security (encryption/privacy/authentication gaps, backdoors; grid-scale impact); connectivity (remote areas, multiple platforms); power management (battery life in smaller devices); costs, integration difficulty, and the IoT skills shortage (demand exceeds supply).

---

### 14.3 Long-answer questions

**Q1. Explain the characteristics of IoT with examples.**

**Answer:** Section 3's five characteristics, each with the slide example (EC2-style provisioning is Unit III; here use: devices adapt to environment; software self-upgrades; multiple protocols; IP identity; integrated information network). Close with the "anyone -> anything" connectivity line.

---

**Q2. Differentiate M2M and IoT in tabular form, and describe the oneM2M architecture.**

**Answer:** Section 5.2 table (quote at least six rows) + oneM2M: ETSI 2008 origin, common services layer goal, three domains table, and the LoRaWAN-BACnet heterogeneity example.

---

**Q3. Explain the IoT World Forum 7-layer reference model with a diagram.**

**Answer:** Draw the 7-layer stack; explain Layer 1 (things, generate data, queryable/controllable), Layer 2 (reliable timely transmission across last-mile/gateway/backhaul), Layer 3 (edge: reduction, filtering, aggregation, thresholds), Layers 4-7 (accumulation, abstraction, application, collaboration); control centre-to-edge, data edge-to-centre northbound; security across the whole model; the five achievements.

---

**Q4. Explain the OSI and TCP/IP reference models and their relevance to IoT.**

**Answer:** OSI 7 layers with slide definitions (incl. MAC/LLC sublayer); TCP/IP 4 layers mapping the same functions; protocols per layer (FTP/DNS/Telnet/SNMP/RIP; TCP/UDP/SCTP; IP; Ethernet/WiFi/ARPANET/RS-232). Relevance: IoT protocol stacks (Units II-III) build on these layers.

---

**Q5. What is IoT data analytics? Explain its components and applications.**

**Answer:** Definition; five components (collection, storage, processing, analysis, visualization); applications: predictive maintenance, energy management, smart cities, supply-chain optimization, healthcare (Section 7).

---

**Q6. Explain Everything as a Service (XaaS) with varieties, examples, benefits, and disadvantages.**

**Answer:** Definition (anything as a service); varieties list; HaaS/CaaS/DaaS/Healthcare-aaS/Transport-aaS examples; 8 benefits; 4 disadvantages (Section 8).

---

**Q7. Explain constrained nodes, constrained networks, and the constrained-node protocol stack.**

**Answer:** Definitions (device -> node -> network distinction); constraint lists; building blocks (sensors to decision trigger); the conventional-vs-constrained protocol-stack table; the BLE/Thread/Z-Wave/Zigbee comparison table; LLN and 6LoWPAN notes.

---

**Q8. Discuss the major challenges of IoT.**

**Answer:** Security (encryption, privacy, authentication, network entry points, backdoors), connectivity (remote areas, multi-platform), power management (battery), costs (invisible costs, skills), ease of integration (platforms/OS/legacy), development skillset (demand vs supply) - Section 10's table expanded.

---

## 15. Glossary

| Term | Meaning |
|---|---|
| Auto-ID Center | MIT research centre (1999) founding RFID-based IoT identity work |
| EPC Global | Electronic Product Code organization (MIT, 2003) |
| WSIS | World Summit on the Information Society (2005 - four key IoT technologies proposed) |
| MAC / LLC | Medium Access Control / Logical Link Control (data-link sublayers) |
| SCTP | Stream Control Transmission Protocol: reliable general-purpose transport |
| RS-232 | Serial communication standard for computer-peripheral links |
| MTC | Machine Type Communication (3GPP name for M2M) |
| MSISDN | Mobile station international subscriber directory number |
| BACnet | Building Automation and Control network protocol |
| BMS | Building Management System |
| MPLS | Multi-Protocol Label Switching (backhaul transport) |
| FAN | Field Area Network linking devices to use-case apps |
| 802.11ah | Wireless point-to-multipoint standard in the device domain |
| IEEE 1901 | Powerline communications standard |
| Northbound / southbound API | Lower-to-higher / higher-to-lower component interface |
| RE200B | (Unit III/IV related) pyroelectric IR element - not in this unit |
| CBOR | Concise Binary Object Representation |
| Dotdot / OpenWeave / LWM2M | Interoperability standards over CoAP for constrained devices |
| LLN | Low-Power and Lossy Network |
| WDT | (See Unit OS notes) watchdog timer - not in this unit |
| eUtility | Supporting software/hardware/services for aggregators |
| Decision trigger | Computing software that takes action when needed |
| PIR | Passive infrared sensor (appears later in applications) |
| DLP | Data loss prevention (data-security measure) |
| CCoE | Cloud Centre of Excellence (cloud-governance reference) |

---

## 16. Unit 1 checklist

- [ ] Quote the IoT definition and semantic origin (Internet + Thing).
- [ ] Give the history: Tesla 1926, Ashton 1999, Auto-ID 1999, EPC 2003, WSIS 2005, IoT 2008 Zurich.
- [ ] Recite the five characteristics with one example each.
- [ ] Explain OSI's 7 layers (incl. MAC/LLC) and the TCP/IP 4 layers with protocols.
- [ ] Explain data flow/encapsulation in the IoT 5-layer model.
- [ ] Name IoT hardware boards, programming languages, and 11 cloud platforms.
- [ ] Define M2M and fill the 10-row M2M vs IoT table.
- [ ] Explain oneM2M's three domains and the LoRaWAN-BACnet heterogeneity example.
- [ ] List the 8 M2M applications and the 8 M2M limitations.
- [ ] Draw the IoTWF 7-layer model and explain Layers 1-3 in detail.
- [ ] State the five achievements of the IoTWF reference model.
- [ ] Define IoT data analytics; list its five components and five applications.
- [ ] Define XaaS with varieties, examples (HaaS/CaaS/DaaS/Healthcare/Transport), 8 benefits, 4 disadvantages.
- [ ] Define constrained devices/nodes/networks and their constraints.
- [ ] Fill the conventional-vs-constrained protocol-stack table and the BLE/Thread/Z-Wave/Zigbee comparison.
- [ ] List the building blocks of a constrained-node network.
- [ ] Discuss IoT challenges: security (encryption/privacy/authentication/backdoors), connectivity, power, costs, integration, skillset.

---

**Next chapter when you are ready:** Unit 2 - Wireless Communication Technologies for IoT (classification by range, WiFi 802.11, BLE, ZigBee, Z-Wave, Thread, LTE-M, NB-IoT, LoRa, Sigfox, Wireless HART, DASH7, 4G & 5G).
