# Unit 3: IoT Communication Protocols

**Course:** 23CSE3013 - Internet of Things  
**Unit:** III - IoT Communication Protocols (9 hours) | **CO3 (Level 4): Discover IoT protocols and networking solutions for different applications**  
**Prepared from:** `Unit_3_IoT.pptx` (99 slides) - Prof. Ujjwala N. Salunkhe. Syllabus: Infrastructure protocols (IPv6, RPL, 6LoWPAN, CCN); Discovery protocols (Physical Web, mDNS, UPnP); Data protocols (MQTT, CoAP, AMQP, XMPP, REST, WebSocket); Identification protocols (EPC, URIs, uCode); Device management (TR-069, OMA-DM); Semantic protocols (JSON-LD, Web Thing model).

---

## 0. How to use these notes

1. Section 1 gives the **6-group classification** of IoT communication protocols - the opening question of this unit; every later section hangs off one group.
2. Sections 2-4 are the core: **IPv6/RPL/6LoWPAN/CCN**, **discovery**, and the **data protocols** (MQTT, CoAP, AMQP, XMPP, REST, WebSocket). The **MQTT vs CoAP table** (Section 4.4) is the single most exam-favoured table here.
3. Sections 5-7 (identification, device management, semantic) are short and purely definitional - easy marks.
4. Learn the **scenario frameworks** in Section 8: CO3 is a "discover/select for the application" outcome, so expect "which protocol for X?" questions.
5. Revise with Sections 10-11 and practise with Section 12.

---

## 1. Prerequisites and the protocol landscape

### 1.1 Why protocols, and where they sit

- The ever-expanding IoT network of heterogeneous devices and services forms a broad range of applications. The **Internet Protocol** is typically used to connect IoT devices to the Internet.
- **IoT protocols** are sets of rules suitable for IoT applications that ensure data sent from an IoT device is **read and understood** by another device - and that the exchanged information stays **secure**.
- The **application layer** is the interface between the user and the IoT device. A specific use case may require a specific application-layer data protocol and an IoT-centric communication stack.
- **Communication protocols** establish communication between IoT devices, networks, and remote infrastructures; they align with the **top three OSI layers: Application, Presentation, Session**.

### 1.2 The six groups (memorize)

| # | Group | Job | Examples |
|---|---|---|---|
| 1 | **Infrastructure** | Hugely dependent on the network/network infrastructure | IPv6, LOADng, RPL, 6LoWPAN, QUIC, uIP, nanoIP, CCN |
| 2 | **Discovery** | Discover services and logical addresses | Physical Web, mDNS, UPnP |
| 3 | **Data** | Access, storage, and distribution of data | MQTT, MQTT-SN, CoAP, AMQP, XMPP, REST, WebSocket |
| 4 | **Identification** | Unique, distinguishable identifiers for Things | EPC, uCode, URIs |
| 5 | **Device management** | Remote management of devices | TR-069, OMA-DM |
| 6 | **Semantic** | Meaning and logic behind data connectivity and formats | JSON-LD, Web Thing model |

**Why so many protocols?** Some are built for fast, reliable business transactions; some are optimized for data collection (sensor updates in constrained networks); some suit instant messaging and online presence detection. Each has pros and cons per IoT scenario - understanding the characteristics lets you choose the best-fit protocol for the use case.

---

## 2. Infrastructure protocols

### 2.1 IPv6

**IPv6** (Internet Protocol version 2 per the slides) was developed by the **IETF** to meet IoT's massive scalability and limited-resource needs that **IPv4** could not. It works at **OSI layer 3 (network layer)**: IPv4 is **32-bit** (~4,294,967,296 addresses) while IPv6 is **128-bit** with a massive logical address range. Because IPv6 was designed from scratch, it is **not backward compatible** - IPv4 applications cannot run on it directly.

**IPv6 features (10):**

| Feature | Meaning |
|---|---|
| **Larger addressing range** | ~4x more addressable bits than IPv4; accommodates any number of connected devices |
| **Simplified header structure** | Bigger than IPv4's header but simpler; the extra size is mostly addressing bits |
| **End-to-end connectivity** | Globally unique addresses at massive scale; packets reach the destination **without NAT** |
| **Auto-configuration** | **Stateless and stateful** methods; works **even without DHCP** servers (impossible in IPv4) |
| **Faster packet forwarding** | Seldom-used optional fields sit at the end of the packet; routers decide from the first few fields |
| **Inbuilt security (IPSec)** | Security supported directly (optional feature); IPv4 needed separate bolt-on mechanisms |
| **Anycast support** | Multiple interfaces share one global anycast address; routers deliver to the **nearest** destination |
| **Mobility support** | Mobile nodes **retain their IP addresses** while changing geographic areas - crucial for IoT |
| **Enhanced priority support** | **Traffic classes and flow labels** pick the most efficient routing paths (simpler than IPv4) |
| **Extensibility of headers** | The options field can grow without a fixed size limit |

### 2.2 RPL - Routing Protocol for Low-power and Lossy Networks

- RPL is an **IPv6 routing protocol** for **LLNs**, following a **distance-vector** mechanism.
- It aims to build a **DODAG: Destination-Oriented Directed Acyclic Graph**, formed based on an **objective function (OF)** plus a set of **network metrics** and **constraints**.
- The DODAG is a **logical routing topology built over the physical network**, using criteria set by network administrators.
- **Metrics** (minimized or maximized): expected transmission count (**ETX**), **path latency**, and others. **Constraints** (minimized): encrypted links, presence of battery-operated nodes, etc. The OF dictates the rules for DODAG formation.
- One node may have **multiple objective functions** (different traffic path-quality needs in the same mesh); a node can **join more than one RPL instance** simultaneously - enabling **QoS-aware and constraint-based routing** - and can hold **multiple roles** (leaf node, router, others).
- The **RPL border router** (also the **RPL root**) handles intra-mesh addressing.

**RPL instances:**

| Instance | Characteristics |
|---|---|
| **Global** | Coordinated behaviour; **more than one DODAG** possible; **long lifetime** |
| **Local** | **Single DODAG**; its root is associated directly with the **DODAG-ID** |

- The **RPL instance ID** is allocated collaboratively and unilaterally, divided between global and local instances. Control and data messages are **tagged with their RPL instance IDs** to avoid operational ambiguity.

### 2.3 6LoWPAN (recap from Unit 2, exam-level detail)

- **IPv6 over Low-Power Wireless Personal Area Networks**: a network-layer protocol over **WPANs**, a proposed standard from **IETF RFC 4944**, designed for **IEEE 802.15.4** chips and radios. Created to overcome conventional transmission methodologies; enables even the smallest devices (very limited processing) to use IPv6. Very low cost, short range, low memory usage, low bit rate.
- **Structure:** an **edge router** + **sensor nodes**; the smallest IoT devices join the network and transmit outward (e.g., **LED streetlights**).

**Basic requirements:** makes individual nodes **IP-enabled**; interacts with 802.15.4 devices and other IP-network devices (e.g., Wi-Fi); **AES-128 link-layer security** (AES block cipher, 128/192/256-bit keys, encrypts 128-bit blocks - defined in IEEE 802.15.4, provides authentication + encryption); **sleep mode** support for battery saving; **minimal memory**; **lowered routing overhead**.

**Features/advantages:** 802.15.4 in the **2.4 GHz band**; outdoor range **~200 m** max; data rate **200 kbps** max; **~100 nodes** max; a mesh that is **robust, scalable, and self-healing**; low-cost secure communication; **IPv6 means direct routing to cloud platforms**; **one-to-many and many-to-one** routing; leaf nodes sleep for long durations.

**Disadvantages:** less secure than Zigbee; less interference immunity than Wi-Fi and Bluetooth; short range without the mesh topology.

**Applications:** wireless sensor networks; **home automation**; **smart agriculture**; **industrial monitoring**; enabling IPv6 packet transmission on constrained power/reliability networks.

### 2.4 Content-Centric Networking (CCN)

- CCN is more commonly known as **information-centric networking (ICN)**; related names: **named data networking (NDN)** and **publish-subscribe networking (PSIRP)**.
- Communication happens by **uniquely named data** - unlike conventional networking, it is **independent of location, application, and storage requirements**.
- CCN is **anchorless** (enables mobility) and focuses on **in-network caching** - extending data/communication efficiency, scalability, and robustness even in constrained and challenged networks.
- Users access **cached content from multiple content-generating sources** via **trusted content servers**, which secure **the data (not the communication channel)**.

**Operation:**

1. A **forwarder** checks a named request through **hierarchical prefix matching** (typically **longest prefix match**, a binary comparison) against a **Forwarding Information Base (FIB)**.
2. The CCN request is a **hierarchical sequence of network path segments**; the FIB match forwards the request to the appropriate network/segment that can respond.
3. The forwarder also determines the **reverse path** from responder back to requester.
4. None of this binds a request to a specific network endpoint. Each CCN router's **FIB table** is updated by a routing mechanism; names and path segments are theoretically unbounded but practically limited by the routing protocol.

---

## 3. Discovery protocols

Discovery protocols focus on **discovering services and logical addresses**: Physical Web, mDNS, UPnP.

### 3.1 Physical Web

- Proposed by **Google**: the basic idea is to **tag real-world objects**. An object **broadcasts a list of URLs within a short radius**; anyone in range sees the URLs and interacts with them - the URL leads to a web page or web app.
- Built on **BLE**: content is broadcast as **beacons**; supporting beacons must implement the **Eddystone protocol specification**. BLE was chosen for **ubiquity, efficiency, and multi-year battery life**.
- URLs are a core web principle - flexible or decentralized - giving any object a **digital presence on the web**; the **web security model extends to the physical web** (secured login, **HTTPS**, domain obfuscation).
- **Typical listeners:** mobile phones. Interaction is **passive** (nearby beacon triggers a notification-bar message) or **active** (an app such as Google Search scans for nearby beacons and adds local results to indexed results).
- **Examples:** user-friendly buses alerting route information; smart home appliances teaching new users; self-diagnostic robots and industrial machinery; smart pet tags exposing owner/home-location info.
- Takeaway: seamless integration of standalone smart systems through the web to provide **information on demand**.

### 3.2 DNS prerequisite and mDNS

**DNS recap:** DNS servers map hostnames to IP addresses (a phone book for the Internet - "google.com" to an IP like 192.168.0.1); clients exchange messages with DNS servers to resolve names; **ARP/RARP** convert IP addresses to MAC addresses and back; DNS is a **distributed database in a hierarchy of name servers**.

**Multicast DNS (mDNS):**

- A joint effort of IETF participants from the **Zero Configuration Networking (zeroconf)** and **DNS Extensions (dnsext)** working groups.
- Enables **DNS-like operations within local networks without a traditional DNS server**; operates on **UDP port 5353**; lets devices discover each other and their services. **DNS Service Discovery (DNS-SD)** is used alongside to identify available services through standard DNS queries.

**Operation:**

1. Every client maintains its **own list of names and IP addresses**.
2. An unknown address triggers a **multicast** to many/all computers on the network.
3. Computers holding the requested information **reply to the client**.
4. The client multicasts the **best answer** it received; all computers **add the new entry to their local lists**.

**Key properties:** works at the **link-local level** (every node reachable without routing; **mDNS packets are never forwarded by routers**) vs conventional DNS at the global level. The IETF reserves the single top-level domain **".local."** for link-local names: devices generate names like **"Mycomputer.local."**; users can build hierarchical names like "c.printing.local."; any name ending in ".local." is processed by mDNS. Zeroconf needs **no manual operation and no DNS or DHCP server**; DNS-SD resolves named service instances and their types to hostnames via standard DNS query messages.

**Implementations:** Apple **Bonjour**; networked **printer discovery in Windows 10**. **Drawback:** hostname resolution reaches only **a top-level domain** (local scope).

### 3.3 Universal Plug and Play (UPnP)

- A service that lets devices on the **same local network** discover each other and **automatically connect** through standard networking protocols (**TCP/IP, HTTP, UDP, XML, DHCP**).
- Example devices: printers, gaming consoles, Wi-Fi devices, IP cameras, routers, mobile devices, Smart TVs. Targets **home, proximity, and small-business/commercial** networks.
- Enables data communication between any two devices under the command of any **control device** on the network; independent of OS, programming language, and network technology.
- **Zero-configuration:** no human authentication to connect; ports are **automatically forwarded** when a UPnP request arrives.
- **Security warning:** this liberal mechanism lets infected connections spiral - a UPnP service connecting to malware-infected devices makes **DDoS attacks possible**.

**What a UPnP device can do (zero-config architecture):**

- Dynamically **join** a network; **obtain an IP address**; **announce its name**
- **Convey its capabilities** on request; learn the **presence and capabilities** of other devices
- **Leave** smoothly and automatically **without leaving unwanted state** behind
- DHCP and DNS servers are **optional** - used only if present on the network

---

## 4. Data protocols

Data protocols relate directly to the **access, storage, and distribution** of data through the IoT network - between clients and servers, and between brokers and subscribers: MQTT, MQTT-SN, CoAP, AMQP, XMPP, REST, WebSocket.

### 4.1 MQTT (Message Queue Telemetry Transport)

**Definition:** an **open-standard, application-layer, client/server publish/subscribe messaging transport** protocol. Runs over **TCP/IP, WebSocket**, or any protocol providing **ordered, lossless, bi-directional** connections; data is sent and received **asynchronously**.

**Specification features:**

1. **Publish/subscribe** pattern giving **one-to-many distribution** and **decoupling** of applications.
2. Transport is **agnostic to the payload content**.
3. **Small transport overhead**; protocol exchanges minimized to reduce network traffic.
4. A mechanism to **notify interested parties on abnormal disconnection**.

**Basic terms:**

| Term | Meaning |
|---|---|
| **Broker** | The web service (also called "server") that accepts messages from clients and delivers them to interested clients; messages belong to a topic |
| **Client** | A device that publishes to a topic, subscribes to a topic, or both |
| **Topic** | A namespace (place) for messages on the broker |
| **Publish** | Client sends a message to the broker using a topic name |
| **Subscribe** | Client tells the broker which topics interest it; the broker then forwards matching messages (may send "missed" messages in some configurations); a client can subscribe to multiple topics |
| **Unsubscribe** | Tells the broker to stop sending messages on that topic |

**Post-office analogy:** the postal service is a message-brokering system on a **hub-and-spoke** model. Clients send letters (publish) or receive letters (subscribe); every letter must **go through the post office**, and the post office must **know the clients**. In MQTT the **broker is the post office/server**; a wireless thermometer publishes to `/sensors/temp`, a humidity sensor to `/sensors/humid`; remote clients subscribe and build applications (thermometer displays, earthquake monitors, weather stations).

**Working details:**

- MQTT defines a **binary protocol**; the **Application Message** is the data carried across the network, always with an associated **QoS** and **Topic Name**. The server sends a copy to each client with a matching subscription.
- **Server/broker duties:** accept network connections; accept published Application Messages; process subscribe/unsubscribe requests; forward Application Messages matching client subscriptions; **may persist messages** so they are delivered even if the subscriber is offline.
- **Client duties:** establish the network connection; publish; subscribe; unsubscribe; disconnect.
- A **Subscription** = a **Topic Filter** + a **maximum QoS**, attached to a single **Session** (a stateful interaction that may span multiple consecutive network connections). Each subscription in a session has a different topic filter. A topic filter may include **wildcard characters** to subscribe to multiple topics at once.
- The client-server interaction is controlled by **Control Packets**; the specification defines **fourteen types** (the comparison slide quotes "16 vs 4" message types - quote your class notes; CoAP's 4 are unambiguous). The **PUBLISH** packet carries Application Messages.
- **Topic levels:** the topic-level separator introduces structure into a Topic Name, dividing it into multiple levels.

**QoS levels (3):**

| Level | Guarantee | Use case |
|---|---|---|
| **At most once** | Best efforts; message loss possible | Ambient sensor data - the next reading comes soon |
| **At least once** | Assured arrival; **duplicates possible** | General telemetry |
| **Exactly once** | Assured arrival **exactly once** | Billing systems - duplicates or losses cause wrong charges |

**Keep Alive:** a 16-bit time interval in seconds - the maximum permitted gap between one Control Packet finishing transmission and the next starting. The **client** is responsible for not exceeding it.

### 4.2 CoAP (Constrained Application Protocol, RFC 7252)

**Motivation:** IoT devices have embedded processors, limited RAM/ROM, batteries that must last weeks/months/years, and they must communicate swiftly - small amounts of data over limited bandwidth. Bringing the web to such constrained devices needs a special protocol.

**Definition:** CoAP is a **specialized web transfer protocol for constrained nodes** (low-power sensors/actuators) **and constrained networks** (low-power, lossy), letting them talk to other constrained nodes over the Internet. Designed for **M2M** - smart energy, home automation, industrial applications.

**Architecture and operation:**

- Based on **RESTful architecture**: a **request/response** interaction model between application endpoints, with **built-in discovery** of services and resources. Like HTTP, **servers expose resources under URLs**; clients use **GET, PUT, POST, DELETE**.
- A **one-to-one protocol** for transferring state information between client and server - controlling your AC from a smartphone is a smart CoAP use. Think of it as **"HTTP for low-powered devices."**
- Its **strength is compatibility with HTTP** - easy to add to an existing web-service-based system.

**Features:**

1. M2M communication in constrained environments.
2. Security via **DTLS** (Datagram Transport Layer Security).
3. **Asynchronous** message exchange.
4. **Low header overhead and parsing complexity**; URL and content-type support.
5. **UDP binding with optional reliability**; supports **unicast and multicast** requests.

**Differences from HTTP:** CoAP sends messages over **UDP**; to compensate for UDP's unreliability it defines a **retransmission mechanism**, and it provides **resource discovery with resource descriptions**.

**RESTful model details:**

- CoAP **improves the HTTP request model with the observe flag**: with observe set on a GET, the server keeps replying after the initial document, **streaming state changes as they occur** (no repeated polling as in HTTP); either end can stop the observation.
- **Resource discovery:** servers list their resources with metadata at **/.well-known/core**.
- **QoS:** messages are **confirmable** (must be acknowledged) or **non-confirmable** ("fire and forget").

**When CoAP over MQTT:** if a M2M network must **publish from one node to multiple interested nodes, use MQTT**; if it must **send commands among nodes, use CoAP**. CoAP gets priority for: (1) QoS with confirmable messages, (2) multicast support, (3) very low overhead and simplicity.

### 4.3 MQTT vs CoAP (the exam table)

| Feature | MQTT | CoAP |
|---|---|---|
| Base protocol | **TCP** | **UDP** |
| Communication model | **Publish-Subscribe** | **Request-Response** |
| Number of message types | 16 (spec defines 14 control packets) | **4** (CON, NON, ACK, RST) |
| Header size | **2 bytes** | 4 bytes |
| Messaging mode | Asynchronous, event-based | Synchronous (or asynchronous with the **observe** extension) |
| RESTful | No | **Yes** |
| Command targets | **Topics** | **URIs** |
| Message queuing | Broker can queue for **disconnected subscribers** | None |
| Power consumption | Higher than CoAP | **Lower** than MQTT |
| Communication direction | **One-to-many** | **One-to-one** |
| Reliability | 3 QoS levels (0-2) | Confirmable / non-confirmable messages, acknowledgments, retransmissions |
| Implementation | Easy to implement | Few existing libraries and support; hard to add extensions |
| Secure connections | **TLS** + username/password (SASL support possible) | **DTLS** (TLS for UDP) |

### 4.4 AMQP (Advanced Message Queuing Protocol)

- Another **publish/subscribe** protocol that came out of the **financial services sector**; present in IT, limited presence in industry.
- Biggest benefit: a **robust communications model supporting transactions** - unlike MQTT, AMQP can **guarantee transactions complete** (useful, but not always required by IoT applications).
- Disadvantage: it is a **heavy protocol** - meant for **backend IT systems, not the network edge**.
- AMQP-IoT consists of fixed components that route and save messages within a **broker carrier**, plus policies for wiring them together.

**Three components:**

| Component | Role |
|---|---|
| **Exchange** | Receives messages from publisher applications and routes them to message queues |
| **Message Queue** | Stores messages until safely processed by the client software |
| **Binding** | States the connection between the message queue and the exchange |

### 4.5 XMPP (Extensible Messaging and Presence Protocol)

- Initially named **Jabber**; designed for **message-oriented middleware based on XML**. Developed for **instant messaging, contact maintenance, and network presence**; exchanges structured, extensible data between two networked nodes in **near real time**.
- Used in **VoIP presence signaling, video and file transfers, smart grid, social networks, publish-subscribe systems, IoT**.
- **Open source**, which drove many freeware and commercial messaging implementations.
- **Client-server architecture:** peers **cannot talk directly** - all communication routes through an **XMPP server**; yet the model is **decentralized** because **anyone can host** an XMPP server that clients subscribe to.

**Operational principle:**

- Every user gets a unique **Jabber ID (JID)** similar to an email address: **user@domain.com** (domain is mostly the IP of the hosting server).
- Users log in from **multiple devices via resources** (home, mobile, work, laptop) appended after a slash: **user@domain.com/resource**.
- **Resources are prioritized with numerical IDs**; a message arriving at the default JID goes to the **highest-priority (largest ID) resource**.
- JIDs **without usernames** carry control/system messages meant for the server.
- Using JIDs without explicit IP addresses lets XMPP work as an **overlay network over multiple underlay networks**.

**XMPP vs MQTT:**

| Aspect | MQTT | XMPP |
|---|---|---|
| Weight | Lightweight pub/sub - clear choice for **memory-constrained M2M** | Heavier, XML-based |
| Message format | **Not defined** | **Defined** - structured data, easier validation and handling |
| Device identity | Managed separately in broker implementations | Built into the protocol (**JID**) |
| Federation | No | **Yes** - devices from different manufacturers/platforms interoperate |
| QoS | **Multiple QoS levels** (flexibility) | No QoS provision |
| Scaling | Deployments hard to manage as device count grows | **Scales very easily** |

**Pros:** addressing scheme to recognize devices; client-server architecture; decentralised; flexible; open, formalised standards.  
**Cons:** text-based messaging with **no end-to-end encryption**; **no QoS provision**; data flow usually **>70% XMPP protocol overhead** (nearly 60% repeated) - heavy overhead to multiple recipients; **no binary data**; limited stability scope.

### 4.6 HTTP (REST/JSON)

- HTTP is a **connectionless client/server protocol** ubiquitous in IT and the web; countless open-source tools and per-language libraries make it very accessible.
- The IoT focus is **REST (Representational State Transfer)**: a **stateless model** where clients access server resources via requests. Stateless protocols and standards make RESTful systems **fast, reliable, and scalable**.
- In most cases a **resource is a device and the data it contains**; RESTful web services enable interoperability between Internet-connected devices.
- HTTP provides transport but **does not define data presentation** - requests can carry HTML, JavaScript, **JSON**, XML. IoT is standardizing around **JSON over HTTP**: JSON is like XML **without the overhead and schema validation** - lightweight, flexible, and supported by most tools and languages.

**The four methods:** **GET** (read-only access), **POST** (create a new resource), **PUT** (update an existing one or create), **DELETE** (remove).

**How REST works:** requests identify individual resources (devices); resources can be represented in HTML/XML/JSON, so services identify, modify, update, or delete them **from their representations**. REST messages carry enough information to direct a parser. REST clients **dynamically discover** all web resources and actions from an initial **URI** - no hard-coding of application structure.

**The six REST constraints (all strict; code-on-demand optional):**

| Constraint | Meaning |
|---|---|
| **Statelessness** | No client context stored on the server; each request is **self-sufficient**, carrying its session state and links for new state transitions; pending requests signal the client is in transition |
| **Uniform interface** | Each component evolves **independently** - decoupled architectures, simplified |
| **Cacheability** | Responses declare (implicitly or explicitly) whether they may be cached - fresh data for clients, fewer interactions, better performance and scalability |
| **Client-server** | UI interactions separated from data storage - portable UIs, independent component evolution, scalability across organizational domains |
| **Layered system** | Client cannot tell endpoint server from intermediary; intermediaries improve **load balancing, security, scalability** |
| **Code on demand** (optional) | Server can **extend client functionality** temporarily, e.g., transferring executable code |

### 4.7 WebSocket

- An **IETF-standardized full-duplex** communication protocol; an **OSI layer 7** protocol providing reliable full-duplex channels **over a single TCP connection** (relies on OSI layer 4 TCP).
- **Compatible with HTTP**: works over HTTP **ports 80 and 443**, so it passes through mechanisms like the **HTTP proxy** typical of firewalled organizational networks.
- Enables client-server interactions over the web: after connection establishment, **servers push content without client requests**; messages flow over the kept-open connection in a standardized format.
- Support exists in almost all modern browsers, but the **server must also implement WS**. Full-duplex is what HTTP lacks; WS also upgrades TCP's byte streams to **message streams**.
- Predecessor: **comet channels** achieved full duplex over port 80 but were complicated, overhead-heavy, and of limited use for constrained IoT scenarios.

**Operational principle (4 steps):**

1. The client initiates an **HTTP connection**.
2. **Handshake:** the client sends an HTTP **Upgrade request header** asking to switch from HTTP to WebSocket; the server replies with an **upgrade response** carrying special **"Upgrade"** and **"Connection"** headers - this is what keeps WS compatible with HTTP ports and proxies.
3. Both sides **exchange messages freely over the open, persistent connection** - no polling, no new HTTP requests. The **message-based model** wraps each message in a **WebSocket frame** carrying the payload plus frame type and length; message type (binary or text) depends on the application.
4. The connection stays open **until one side closes** the channel, ending the engagement.

---

## 5. Identification protocols

With billions of Things connecting over the Internet, securely identifying each device is hard; connected things rise exponentially, so unified global efforts produced protocols giving unique, distinguishable identifiers - commonly **EPC, uCode, and URIs**.

### 5.1 EPC - Electronic Product Code

- Designed as a **universal identifier** providing unique identities for **all physical objects in the world**.
- The open-standard, free **EPCglobal Tag Data Standard** defines the EPC structure; the official representation is a **URI - the "pure identity URI"** - used to refer to physical objects in communications, business systems, and application software.
- The standard also defines **tag-encoding URI formats** and **binary EPC storage formats**; in low-memory systems such as **passive RFIDs**, the **binary format is crucial**.
- **Encoding/decoding rules** let URI and binary formats be used interchangeably; the flexible framework supports external coding schemes such as **barcodes**.
- Currently supports **EPC identifiers, general identifiers, and seven types of identification keys from the GS1 Application Identifier system**.
- Not restricted to RFID data carriers - the **data-carrier-agnostic** behaviour is reinforced by the pure identity URI.

### 5.2 uCode (micro code)

- Designed to **uniquely identify real-world things** whose information is digitally associated with the uCode system; supported by the **uID Center in Japan**.
- Works with **any application, business process, and technology** (RFID, barcodes, matrix codes) - application- and technology-independent; uses **128-bit codes**, providing **3.4 x 10^38 unique codes**. A crucial enabling technology for IoT.

**Tag categories (5):** print tags, acoustic tags, active RF tags, active infrared tags, passive RFID tags.

**Ubiquitous ID architecture - five components:**

1. uCode, 2. uCode tags, 3. **ubiquitous communicators**, 4. **uCode resolution server**, 5. **uCode information server**.

**Reading operation:** tags are read with **mobile phone cameras**; an inquiry about the uCode goes over the Internet to the **resolution server**; the server returns information including the **source of the uCode information**; the **ubiquitous communicator** then acquires contents and service information from that source.

**Features:** identifies **individual objects**, not product types (existing vendor codes allow tag reuse - avoided in uCode); can also identify **places, concepts, and contents**; **application/business agnostic** so it spans industries and organizations; the ID is **pure numbers carrying no meaning** about the object - making cross-organization use and **tag reassignment robust and straightforward**; integrated with the **uTRON** ubiquitous security framework for security and **privacy protection**; **tag-agnostic** (RFIDs and barcodes can store uCode data) - highly ubiquitous and pervasive.

---

## 6. Device management protocols

Billions of connected Things need managing, and because IoT devices sit in remote locations, **manual setting changes are impossible** - hence protocols for **remote device management**.

### 6.1 TR-069

- The **Broadband Forum** defined Technical Report 069: an **application-layer protocol for managing CPE (customer premises equipment) over IP networks**.
- Focus: **auto-configuration of Internet-connected devices using Auto Configuration Servers (ACS)**.
- Within TR-069, the **CPE WAN Management Protocol (CWMP)** outlines the support functions: **software and firmware management, status and performance reporting, diagnostics, and auto-configuration**.
- **CWMP is a primarily SOAP/HTTP-based, bi-directional, text-based** protocol giving communication and management support between CPE and servers in a single framework. Scope: routers, gateways, and end devices such as **set-top boxes and VoIP devices**.

**Functionality (provisioning session flow):**

1. Commands between CPE and ACS run over **HTTP or HTTPS**; the **ACS is the server, the CPE are clients**; the provisioning session handles all communications and operations.
2. The **CPE initiates** the session with an **"inform" message**; the ACS signals readiness with an **"inform response"**.
3. The CPE transmits orders to the ACS, invoked with a **"transfer complete"** message; an **empty HTTP request** completes the CPE-to-ACS transmission.
4. In response, the ACS's HTTP response carries a **CWMP request**; an **empty HTTP response** signals all pending orders are complete.
5. **Security:** transmission security (login, password, etc.) via **HTTPS and ACS certificate verification**; **CPE authentication via a shared secret key** between CPE and ACS.
6. A **30-second time limit** applies to starting the provisioning session after device confirmation.

### 6.2 OMA-DM

- The **Open Mobile Alliance Device Management** protocol, specified by the OMA working group and the **Data Synchronization (DS)** working group for **remote management of mobile devices** (phones, tablets).
- Management functions: **provisioning, device configuration, software upgrades, fault management**, and more - any or all may be implemented on the device.
- Designed for **constrained devices** with limited **bandwidth, memory, storage, and processing**.
- Data exchanges use **SyncML, a subset of XML**; supports **wired and wireless transport** (USB, RS-232, GSM, CDMA, Bluetooth) over **WAP, HTTP, or OBEX**.

**Operation:** a **request-response** model. The OMA-DM **server asynchronously initiates** contact - typically a notification/alert via **WAP push or SMS**; the client executes the command and replies; **larger messages are chunked** before transmission. **Authentication is built in**: client and server cannot communicate until properly validated.

---

## 7. Semantic protocols

Semantic protocols - a rapidly upcoming domain - focus on the **meaning and logic behind data connectivity and formats**. Examples: **JSON-LD and the Web Thing model**; designed to be cross-operable and modular, they extend IoT's robustness and utility with the reach of the Web. Integrating JSON-LD with the Web Things model gives rise to the **Semantic Web**.

### 7.1 JSON-LD (JSON for Linked Data)

- A **lightweight protocol for JSON-based encoding of linked data**, seamlessly converting older JSON representations.
- Highly **human-understandable**; suited to **RESTful environments and unstructured web data**.
- Adds a **Resource Description Framework (RDF)** layer over the typical JSON model and is **built to be contextual** - enabling interoperability of JSON data across the Web.
- Contextual linking of object properties follows a **fixed ontology** (tagging with a language, or forcibly assigning values to predefined groups/bins). **Context embeddings** are direct or via separate file references using **HTTP link headers**.
- **Linked data** creates a web of **machine-readable, standardized data**: start at one piece of data and **traverse the embedded links**, potentially reaching across the Web.

### 7.2 Web of Things (WoT) / Web Thing model

- An **interoperability-driven initiative** for seamless **web-based uniformity** of IoT devices: a **unifying application-layer framework** that gives connected devices **URLs** - turning the "Web of **pages**" into the "Web of **Things**".
- Motivation: current web technologies and IoT integrations are **vendor-specific with proprietary formats**, so cross-utilization is seldom flawless. M2M paradigms push **complete technology replacement**, ignoring existing deployments; **WoT instead integrates the existing Web** with applications and systems already in place, fully using the installed infrastructure.
- **Major sub-components:**

| Component | Role |
|---|---|
| **Integration Patterns** | How Things connect to the Web - three schemes: **direct connectivity, gateway-based connectivity, cloud-based connectivity** |
| **Web Things (WT) Requirements** | Guidelines/recommendations for handling constraints and protocol implementations; a typical web server acting as a Web Thing must conform |
| **Web Thing Model** | Governs data exchange once compliant; outlines a **RESTful web protocol** with defined payload syntax, data models, and resources; a fully compliant model is the **Extended Web of Things model** |

---

## 8. Master comparison and scenario frameworks

### 8.1 Data-protocol quick-compare

| Protocol | Transport | Pattern | Security | Best for |
|---|---|---|---|---|
| MQTT | TCP | Pub/sub, one-to-many, broker queues | TLS + credentials (SASL) | Telemetry from constrained devices; disconnected subscribers |
| CoAP | UDP | Request-response, one-to-one, observe | DTLS | Commands among constrained nodes; multicast; lowest overhead |
| AMQP | Broker-based | Pub/sub **with transactions** | Protocol-level | Backend/financial-grade transactional messaging |
| XMPP | XML streams | Client-server (via server), presence | None end-to-end | IM, presence, federation across vendors |
| HTTP/REST | HTTP | Request-response, stateless | Web security model | Web-integrated devices; JSON standard |
| WebSocket | TCP (single conn.) | Full-duplex, persistent, message frames | HTTP ports/proxies | Real-time bidirectional web apps |

### 8.2 Scenario frameworks (CO3 = discover/select for the application)

```text
Publish one sensor's data to many interested nodes       -> MQTT
Send commands between constrained nodes, multicast       -> CoAP
Backend transactions that must complete guaranteed       -> AMQP
Instant messaging, presence, cross-vendor federation     -> XMPP
Web-connected devices, JSON APIs, interoperability       -> HTTP (REST/JSON)
Real-time two-way web communication, server push         -> WebSocket
IPv6 routing in a low-power lossy mesh                   -> RPL (DODAG)
IPv6 for tiny 802.15.4 nodes reaching the cloud          -> 6LoWPAN
Retrieve content by name, cache in the network           -> CCN/ICN
Discover nearby objects via URL beacons                  -> Physical Web (Eddystone/BLE)
Resolve names inside a LAN with no DNS server            -> mDNS + DNS-SD (.local.)
Auto-connect devices on a home LAN, zero-config          -> UPnP
Unique identity for every physical object (RFID/barcode) -> EPC / uCode
Remote management of routers/set-top boxes (CPE)         -> TR-069 (ACS/CWMP)
Remote management of constrained mobile devices          -> OMA-DM (SyncML)
Machine-readable linked data, RDF context                -> JSON-LD
Uniform web layer over existing IoT systems              -> WoT / Web Thing model
```

---

## 9. Common exam mistakes

1. Saying IPv6 is backward compatible with IPv4 - it is **not**; it was designed from scratch.
2. Calling the IPv6 header "smaller" - it is **bigger but simpler**; the size growth is mostly addressing bits.
3. Writing that RPL is link-state - RPL is **distance-vector** and builds a **DODAG** from an objective function.
4. Mixing RPL instances: **global = coordinated, multiple DODAGs, long lifetime; local = single DODAG tied to a DODAG-ID**.
5. Treating 6LoWPAN as a radio - it is an **adaptation layer over IEEE 802.15.4 (RFC 4944)** that carries IPv6.
6. Saying CCN secures the communication channel - trusted content servers secure **the data**, not the channel.
7. Quoting mDNS on port 53 - it uses **UDP 5353**, works **link-local**, and its packets are **never forwarded by routers**.
8. Confusing UPnP's zero-configuration with safety - auto-forwarded ports mean malware connections can enable **DDoS**.
9. MQTT QoS mix-ups: three levels - **0 at-most-once, 1 at-least-once (duplicates), 2 exactly-once (billing)**.
10. Swapping transports: MQTT runs over **TCP**, CoAP over **UDP** (hence **DTLS**, not TLS, for CoAP).
11. Command targets: MQTT addresses **topics**, CoAP addresses **URIs**.
12. Claiming XMPP peers talk directly - all traffic goes **through an XMPP server**; the JID is **user@domain.com/resource**.
13. Forgetting AMQP's three components (exchange, message queue, binding) or calling it lightweight - it is a **heavy backend** protocol.
14. Listing fewer than six REST constraints (statelessness, uniform interface, cacheability, client-server, layered system, code-on-demand - the last optional).
15. WebSocket: forgetting the **HTTP Upgrade handshake** (ports 80/443) and that both browser **and server** must support it.
16. uCode numbers: **128-bit**, **3.4 x 10^38** codes, **5 tag categories**, **5 architecture components**; EPC's official form is the **pure identity URI**.
17. TR-069 flow: the **CPE sends "inform"** (not the ACS); the **30-second** session-start limit; CWMP expands to **CPE WAN Management Protocol**.
18. OMA-DM data encoding is **SyncML (XML subset)** - not JSON.

---

## 10. Rapid revision

### 10.1 One-line definitions

| Term | Definition |
|---|---|
| IoT protocol | Rules ensuring data from an IoT device is read, understood, and secure end-to-end |
| Six protocol groups | Infrastructure, discovery, data, identification, device management, semantic (top 3 OSI layers) |
| IPv6 | 128-bit IETF network-layer protocol; 10 features incl. no-NAT end-to-end, auto-config, IPSec, mobility |
| RPL | Distance-vector IPv6 routing for LLNs building a DODAG from an objective function + metrics/constraints |
| DODAG | Destination-Oriented Directed Acyclic Graph - RPL's logical routing topology |
| RPL instances | Global (coordinated, multi-DODAG, long-lived) vs local (single DODAG, DODAG-ID root) |
| 6LoWPAN | RFC 4944 adaptation carrying IPv6 over IEEE 802.15.4; edge router + sensor nodes; AES-128 link security |
| CCN/ICN/NDN | Named-data networking: location-independent, anchorless, in-network caching; forwarder + FIB longest-prefix match |
| FIB | Forwarding Information Base - per-router table matching named requests (longest prefix) |
| Physical Web | Google initiative: BLE beacons (Eddystone) broadcasting URLs to nearby phones |
| mDNS | DNS-like link-local naming without a DNS server; UDP 5353; ".local."; with DNS-SD; Bonjour/Windows printers |
| UPnP | Zero-config LAN auto-discovery/connection over TCP/IP, HTTP, UDP, XML, DHCP; DDoS risk |
| MQTT | Open pub/sub messaging over TCP; broker, topics, 3 QoS levels, Keep Alive, 14 control packet types |
| MQTT broker | Server accepting published messages, processing subscriptions, forwarding/persisting messages |
| CoAP | RFC 7252 RESTful web transfer over UDP for constrained nodes; DTLS; observe; /.well-known/core |
| AMQP | Financial-sector pub/sub with transaction guarantees; exchange + message queue + binding; heavy |
| XMPP | XML-based (ex-Jabber) IM/presence middleware; client-server via XMPP server; JIDs; federation |
| JID | Jabber ID: user@domain.com/resource; resources prioritized numerically |
| REST | Stateless client-server model over HTTP; resources = devices + data; JSON standardizing |
| WebSocket | IETF full-duplex OSI-7 protocol over one TCP connection; HTTP upgrade handshake; frames |
| EPC | Universal electronic product code; EPCglobal Tag Data Standard; pure identity URI; binary form for passive RFID |
| uCode | Japanese (uID Center) 128-bit identifier; 3.4 x 10^38 codes; 5 tag categories; uTRON security |
| TR-069 | Broadband Forum CPE management via ACS; CWMP (SOAP/HTTP); inform/inform-response; 30 s limit |
| OMA-DM | Open Mobile Alliance device management for constrained mobiles; SyncML; WAP push/SMS initiation |
| JSON-LD | JSON encoding of linked data with RDF context; fixed ontology; HTTP link-header contexts |
| WoT | Web-of-Things: URLs for devices; integration patterns (direct/gateway/cloud); Web Thing Model |

### 10.2 Mnemonics

- Six groups: **"I Dress Data In Dark Suits"** = Infrastructure, Discovery, Data, Identification, Device mgmt, Semantic.
- IPv6's big five: **"All Addresses End Auto-Fast"** = Addressing, Simplified header, End-to-end, Auto-config, Faster forwarding.
- REST constraints: **"State Uniform Cache Client Layer Code"** (6, last one optional).
- MQTT QoS: **"0-maybe, 1-more (duplicates), 2-exactly."**
- MQTT vs CoAP core line: **"MQTT: TCP, topics, pub-sub, many-to-one broker; CoAP: UDP, URIs, request-response, one-to-one."**
- TR-069 flow: **"Inform -> InformResponse -> orders -> TransferComplete -> empty req -> CWMP req -> empty resp."**
- AMQP trio: **"Every Queue Binds"** = Exchange, Queue, Binding.
- uCode architecture: **"Code Tags Communicate, Resolve, Inform"** = uCode, tags, ubiquitous communicators, resolution server, information server.

### 10.3 Quick reference

```text
Groups    : Infrastructure | Discovery | Data | Identification | DeviceMgmt | Semantic
IPv6      : 128-bit | L3 | no NAT | stateless+stateful auto-config | IPSec | anycast
            | mobility | traffic class + flow label | extensible options | NOT IPv4-compatible
RPL       : distance-vector | DODAG | OF + metrics (ETX, latency) + constraints
            | global vs local instances | border router = root
6LoWPAN   : RFC 4944 | 802.15.4 2.4 GHz | ~200 m | 200 kbps | ~100 nodes | AES-128
CCN       : named data | anchorless | in-network cache | FIB longest-prefix | secures DATA
Physical  : Google | BLE + Eddystone | URL beacons | passive/active listeners
mDNS      : UDP 5353 | link-local | .local. | DNS-SD | Bonjour | no router forwarding
UPnP      : zero-config | auto port-forward | DDoS risk | DHCP/DNS optional
MQTT      : TCP | pub-sub | 1-to-many | QoS 0/1/2 | KeepAlive 16-bit | header 2 B
            | broker queues offline msgs | TLS
CoAP      : UDP | req-resp | 1-to-1 | DTLS | observe | /.well-known/core | header 4 B
            | CON/NON/ACK/RST | confirmable vs non-confirmable
AMQP      : financial | transactions | exchange+queue+binding | heavy, backend
XMPP      : XML | Jabber | JID user@domain/resource | client-server | federation | no QoS
REST      : stateless | GET/POST/PUT/DELETE | 6 constraints | JSON over HTTP
WebSocket : full-duplex | 1 TCP | ports 80/443 | upgrade handshake | frames | server push
EPC       : universal ID | pure identity URI | binary for passive RFID | GS1 keys (7)
uCode     : 128-bit | 3.4e38 | 5 tag cats | 5 arch components | uTRON
TR-069    : ACS | CWMP (SOAP/HTTP) | inform | 30 s | shared secret | HTTPS
OMA-DM    : SyncML | WAP push/SMS | chunked messages | built-in auth
Semantic  : JSON-LD (RDF context) | WoT (integration patterns, WT reqs, Web Thing Model)
```

---

## 11. Exam scenario frameworks (CO3 = "discover protocols for applications")

### 11.1 "Explain protocol group X" answer

```text
1. Place the group in the 6-group classification (Section 1.2).
2. Define the group's job in one line.
3. For each protocol: definition + 2-3 features + one use case.
4. Close with a comparison table row or a scenario line.
```

### 11.2 "Choose the protocol for this application" answer

```text
1. Extract requirements from the scenario: range? power? one-to-many vs
   one-to-one? transactions? web integration? discovery?
2. Shortlist two protocols (Section 8.2 framework).
3. Compare on transport, model, security, overhead (table in 4.3 or 8.1).
4. Pick one and justify with the slide's exact choice rule
   (e.g., "publish to multiple interested nodes -> MQTT").
```

### 11.3 "Explain the working of MQTT/CoAP/WebSocket" answer

```text
1. Definition + transport (TCP / UDP / single TCP connection).
2. Architecture terms (broker-client-topic / client-server-URL / handshake).
3. QoS or reliability story (3 levels / CON-NON-ACK-RST / frames).
4. One differentiator vs the sibling protocol (Section 4.3 table).
```

---

## 12. Practice questions

### 12.1 MCQs

1. IoT communication protocols align with which OSI layers?
   - A) Physical and data link
   - B) Application, presentation, session
   - C) Network and transport
   - D) All seven equally

2. The length of an IPv6 address is:
   - A) 32 bits
   - B) 64 bits
   - C) 128 bits
   - D) 256 bits

3. Which statement about IPv6 is TRUE?
   - A) It is backward compatible with IPv4
   - B) It supports auto-configuration without DHCP
   - C) It requires NAT for end-to-end connectivity
   - D) It has no security features

4. RPL builds which routing structure?
   - A) Spanning tree
   - B) DODAG
   - C) Ring
   - D) Full mesh

5. A local RPL instance is characterized by:
   - A) Multiple DODAGs and long lifetime
   - B) A single DODAG with root tied to the DODAG-ID
   - C) No objective function
   - D) Only battery nodes

6. 6LoWPAN is standardized in:
   - A) RFC 7252
   - B) RFC 4944
   - C) IEEE 802.15.4
   - D) ITU-T G.9959

7. In CCN, a forwarder matches named requests using:
   - A) ARP tables
   - B) Longest prefix match against the FIB
   - C) DNS lookups
   - D) MAC filtering

8. Physical Web beacons must support which specification?
   - A) Eddystone
   - B) iBeacon only
   - C) Zigbee
   - D) UPnP

9. mDNS operates on:
   - A) TCP port 53
   - B) UDP port 5353
   - C) UDP port 67
   - D) TCP port 443

10. In MQTT, "exactly once" delivery is QoS level:
    - A) 0
    - B) 1
    - C) 2
    - D) 3

11. Which pair matches MQTT vs CoAP correctly?
    - A) TCP vs UDP
    - B) UDP vs TCP
    - C) 4-byte header vs 2-byte header
    - D) One-to-one vs one-to-many

12. CoAP resource discovery is provided at:
    - A) /.well-known/core
    - B) /resources
    - C) /.mdns/core
    - D) /discovery

13. Which are AMQP's three components?
    - A) Broker, topic, binding
    - B) Exchange, message queue, binding
    - C) Publisher, subscriber, queue
    - D) ACS, CPE, CWMP

14. A typical XMPP JID looks like:
    - A) user#domain.com
    - B) user@domain.com/resource
    - C) user.resource@domain
    - D) domain.com/user

15. uCode uses:
    - A) 64-bit codes
    - B) 128-bit codes giving 3.4 x 10^38 unique values
    - C) 32-bit codes
    - D) variable-length text codes

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | Top three OSI layers |
| 2 | C | 128-bit vs IPv4's 32-bit |
| 3 | B | Stateless + stateful auto-config, works without DHCP |
| 4 | B | Destination-Oriented Directed Acyclic Graph |
| 5 | B | Local = single DODAG, DODAG-ID root |
| 6 | B | IETF RFC 4944 over 802.15.4 |
| 7 | B | Hierarchical/longest prefix match on the FIB |
| 8 | A | Eddystone protocol specification |
| 9 | B | UDP 5353, link-local |
| 10 | C | 0 = at most once, 1 = at least once, 2 = exactly once |
| 11 | A | MQTT/TCP vs CoAP/UDP |
| 12 | A | /.well-known/core with metadata |
| 13 | B | Exchange routes, queue stores, binding connects |
| 14 | B | Resource appended after a slash |
| 15 | B | 128-bit, 3.4 x 10^38 unique codes |

---

### 12.2 Short-answer questions

**Q1. What are IoT communication protocols? List the six groups with one example each.**

**Answer:** Rules ensuring data sent from an IoT device is read and understood by another device, with security, aligned to the top three OSI layers. Groups: infrastructure (IPv6, RPL, 6LoWPAN, CCN), discovery (Physical Web, mDNS, UPnP), data (MQTT, CoAP, AMQP, XMPP, REST, WebSocket), identification (EPC, uCode, URIs), device management (TR-069, OMA-DM), semantic (JSON-LD, Web Thing model).

---

**Q2. List five features of IPv6.**

**Answer:** Any five: larger addressing (128-bit); simplified header; end-to-end connectivity without NAT; auto-configuration (works without DHCP); faster packet forwarding; inbuilt IPSec; anycast support; mobility support; enhanced priority via traffic classes/flow labels; extensible headers.

---

**Q3. What is a DODAG? Differentiate global and local RPL instances.**

**Answer:** A Destination-Oriented Directed Acyclic Graph - the logical routing topology RPL builds over the physical LLN using an objective function, metrics (ETX, latency), and constraints. Global instances: coordinated behaviour, possibly multiple DODAGs, long lifetime. Local instances: a single DODAG whose root is tied to the DODAG-ID. Instance IDs tag control and data messages to avoid ambiguity.

---

**Q4. How does mDNS work?**

**Answer:** Each client keeps its own name-to-IP list; unknown names trigger a multicast to the network; holders reply; the client multicasts the best answer and everyone caches it. Runs on UDP 5353 at link-local scope (packets never routed), uses the ".local." domain (e.g., Mycomputer.local.), pairs with DNS-SD for service discovery; implementations include Apple Bonjour and Windows 10 printer discovery.

---

**Q5. Explain MQTT's post-office analogy and define broker, topic, publish, subscribe.**

**Answer:** The postal service is a hub-and-spoke broker: letters (messages) must go through the post office (broker), which knows its clients. Broker = server accepting and delivering messages; topic = namespace for messages; publish = client sends a message under a topic name; subscribe = client registers interest in topics, after which the broker forwards matching messages (possibly including missed ones).

---

**Q6. List CoAP's features. When is CoAP preferred over MQTT?**

**Answer:** Features: M2M in constrained environments; DTLS security; asynchronous exchange; low header overhead and parsing complexity; URL + content-type support; UDP binding with optional reliability, unicast and multicast. Preferred when commands must be sent among nodes (vs publishing to many nodes, which is MQTT), and for QoS with confirmable messages, multicast support, and very low overhead/simplicity.

---

**Q7. What is the EPC?**

**Answer:** The Electronic Product Code - a universal identifier giving unique identities to all physical objects, defined by the free EPCglobal Tag Data Standard. Official form: pure identity URI; also tag-encoding URIs and binary storage formats (crucial for low-memory passive RFIDs); URI/binary interchangeable via encoding rules; supports EPC and general identifiers plus seven GS1 Application Identifier key types; data-carrier-agnostic (RFID or barcodes).

---

**Q8. What are the functions of TR-069/CWMP?**

**Answer:** TR-069 (Broadband Forum) manages CPE over IP networks via ACS, focusing on auto-configuration. CWMP (CPE WAN Management Protocol) provides software/firmware management, status and performance reporting, diagnostics, and auto-configuration, as a SOAP/HTTP-based bi-directional text protocol for routers, gateways, set-top boxes, and VoIP devices. Sessions: CPE sends "inform", ACS replies "inform response", orders confirmed by "transfer complete"; HTTPS + certificate verification secure traffic; CPE authenticates by shared secret; 30-second session-start limit.

---

### 12.3 Long-answer questions

**Q1. Explain the need for IPv6 in IoT and describe its features.**

**Answer:** IETF developed IPv6 ("Internet version 2") for IoT's massive scalability and limited resources that IPv4 (32-bit, ~4.29 billion addresses) cannot meet; layer-3 protocol, 128-bit addresses, not backward compatible. Then the ten features table (Section 2.1): addressing, simplified header, end-to-end without NAT, auto-configuration (stateless + stateful, no DHCP needed), faster forwarding, IPSec, anycast, mobility, priority support, extensible headers.

---

**Q2. Explain RPL: routing mechanism, DODAG formation, objective functions, metrics, constraints, instances, and node roles.**

**Answer:** Distance-vector IPv6 routing for LLNs; DODAG built from an objective function + metrics (ETX, path latency - minimized or maximized) + constraints (encrypted links, battery nodes - minimized); logical topology over the physical network set by administrators; border router/root handles intra-mesh addressing. A node can hold multiple objective functions, join multiple instances (QoS-aware, constraint-based routing), and take multiple roles (leaf, router). Global vs local instances (Section 2.2 table) + instance-ID tagging.

---

**Q3. Explain MQTT: architecture, basic terms, server/client duties, QoS levels, and connection management.**

**Answer:** Open application-layer pub/sub transport over TCP (ordered, lossless, bi-directional); features (one-to-many + decoupling, payload-agnostic, small overhead, abnormal-disconnection notification); terms (broker/client/topic/publish/subscribe/unsubscribe); post-office analogy with /sensors/temp example; server duties (accept connections and publications, process subscriptions, forward, persist for offline subscribers) and client duties; binary protocol with QoS + Topic Name on every Application Message; subscriptions = topic filter + max QoS within sessions; 14 control packet types with PUBLISH carrying messages; three QoS levels with use cases; Keep Alive (16-bit seconds, client-enforced); topic levels and wildcards.

---

**Q4. Explain CoAP and compare it with MQTT.**

**Answer:** Constrained-device motivation; specialized web transfer protocol for constrained nodes/networks (M2M: smart energy, home automation, industrial); RESTful request/response with GET/PUT/POST/DELETE; observe extension streaming state changes; /.well-known/core discovery; confirmable vs non-confirmable QoS; DTLS; UDP binding with retransmission; features list; choice rule (publish-to-many = MQTT, commands = CoAP; CoAP priority factors) + the full comparison table (Section 4.3).

---

**Q5. Explain XMPP: architecture, JID structure, operation, comparison with MQTT, and pros/cons.**

**Answer:** Ex-Jabber, XML message-oriented middleware for IM/presence; uses (VoIP signaling, video/file transfer, smart grid, social networks, pub-sub, IoT); client-server (peers never talk directly) yet decentralized (anyone hosts); JID = user@domain.com/resource, resource priority by numerical ID, default-JID messages go to highest-priority resource, username-less JIDs for system messages, overlay over underlays; XMPP vs MQTT table (format, identity, federation, QoS, scaling); pros/cons including the >70% overhead line, no end-to-end encryption, no binary data.

---

**Q6. Explain REST over HTTP (with the six constraints) and WebSocket (with its operational principle).**

**Answer:** HTTP connectionless + ubiquitous tooling; REST stateless model; resource = device + data; JSON standard (XML without overhead/schema); four methods; dynamic discovery from a URI; six constraints table (statelessness, uniform interface, cacheability, client-server, layered system, optional code-on-demand). WebSocket: IETF, OSI-7, full-duplex over one TCP connection, HTTP compatibility on ports 80/443 and proxies, server push, browser+server support, vs comet channels; four-step handshake and framing (Section 4.7).

---

**Q7. Describe the identification protocols: EPC and uCode.**

**Answer:** Identification motivation (billions of devices, secure unique identities; EPC, uCode, URIs). EPC: universal identifier, EPCglobal Tag Data Standard, pure identity URI, binary formats for passive RFID, interchangeable encodings, barcode support, GS1 keys, carrier-agnostic. uCode: uID Center Japan, 128-bit, 3.4 x 10^38 codes, five tag categories, five architecture components, camera-read operation via resolution server, identifies individuals not product types, places/concepts/contents, no-meaning pure numbers, uTRON security, tag-agnostic.

---

**Q8. Explain device management protocols (TR-069, OMA-DM) and semantic protocols (JSON-LD, WoT).**

**Answer:** Remote-management motivation. TR-069: Broadband Forum, ACS auto-configuration, CWMP functions, SOAP/HTTP bi-directional, provisioning-session flow with inform/inform-response/transfer-complete, HTTPS + shared-secret security, 30-second limit. OMA-DM: OMA + DS groups, mobile/constrained devices, provisioning/configuration/upgrades/fault management, SyncML (XML subset), transports (USB, RS-232, GSM, CDMA, Bluetooth over WAP/HTTP/OBEX), request-response with WAP-push/SMS initiation, chunking, built-in authentication. Semantic: meaning/logic of data connectivity; JSON-LD (linked data, RDF, fixed ontology, HTTP link-header contexts, traversable machine-readable web); WoT (web-of-pages to web-of-things, integration patterns direct/gateway/cloud, WT requirements, Web Thing Model, Extended WoT).

---

## 13. Glossary

| Term | Meaning |
|---|---|
| LOADng | Lightweight On-demand Ad hoc Distance vector Routing Protocol - Next Generation (infrastructure group) |
| QUIC / uIP / nanoIP | Quick UDP Internet Connection / micro IP / nano IP (other infrastructure protocols) |
| MQTT-SN | MQTT for Sensor Networks (data-group variant) |
| LLN | Low-Power and Lossy Network (RPL's target) |
| ETX | Expected Transmission Count (RPL metric) |
| OF | Objective Function - rules dictating DODAG formation |
| DODAG-ID | Identifier tying a local RPL instance's root |
| RFC 4944 | IETF spec defining 6LoWPAN |
| FIB | Forwarding Information Base (CCN per-router table) |
| ICN / NDN / PSIRP | Information-Centric Networking / Named Data Networking / Publish-Subscribe Internet Routing Paradigm (CCN aliases) |
| Eddystone | BLE beacon protocol specification used by the Physical Web |
| zeroconf | Zero Configuration Networking - no manual setup, DNS, or DHCP |
| DNS-SD | DNS Service Discovery - finds named service instances alongside mDNS |
| Bonjour | Apple's mDNS implementation |
| JID | Jabber ID - XMPP address user@domain.com/resource |
| Federation | XMPP feature letting devices on different platforms/manufacturer networks interoperate |
| SASL | Simple Authentication and Security Layer (possible with MQTT) |
| DTLS | Datagram Transport Layer Security - TLS for UDP (CoAP) |
| CON / NON / ACK / RST | CoAP's four message types: Confirmable, Non-confirmable, Acknowledgement, Reset |
| SyncML | XML-subset data exchange format used by OMA-DM |
| OBEX | Object Exchange protocol (OMA-DM transport option) |
| CPE / ACS / CWMP | Customer Premises Equipment / Auto Configuration Server / CPE WAN Management Protocol |
| SOAP | Simple Object Access Protocol - CWMP's message format basis |
| RDF | Resource Description Framework - context layer added by JSON-LD |
| Ontology | Fixed scheme for contextual linking of JSON-LD object properties |
| uTRON | Ubiquitous security framework integrated with the uCode system |
| uID Center | Japanese centre supporting the uCode system |
| GS1 | Standards body whose Application Identifier keys EPC supports (7 types) |
| Extended WoT model | Fully Web-Thing-Model-compliant system |
| Keep Alive | MQTT 16-bit maximum interval between control packets (seconds) |

---

## 14. Unit 3 checklist

- [ ] Recite the six protocol groups with two examples each.
- [ ] List all ten IPv6 features; state 128-bit, no NAT, no backward compatibility.
- [ ] Explain RPL: distance vector, DODAG, objective function, metrics vs constraints.
- [ ] Differentiate global and local RPL instances.
- [ ] State 6LoWPAN's RFC, band, range, data rate, node count, and AES-128 link security.
- [ ] Explain CCN: named data, anchorless, caching, FIB longest-prefix matching, data-not-channel security.
- [ ] Describe the Physical Web (Google, BLE, Eddystone) with passive/active interaction.
- [ ] Walk through mDNS operation, UDP 5353, ".local.", DNS-SD, and implementations.
- [ ] List UPnP's capabilities and its DDoS security warning.
- [ ] Define MQTT's terms, post-office analogy, server/client duties, 3 QoS levels, Keep Alive.
- [ ] Recite the MQTT vs CoAP table (transport, model, message types, header size, targets, queuing, power, security).
- [ ] Explain AMQP's exchange/queue/binding and why it stays in the backend.
- [ ] Explain XMPP's JID, resource priority, federation, and the MQTT comparison.
- [ ] State REST's model, four methods, and all six constraints.
- [ ] Walk through WebSocket's four-step operational principle.
- [ ] Describe EPC (pure identity URI, binary formats, GS1) and uCode (128-bit, 3.4e38, 5+5 structure).
- [ ] Explain TR-069's provisioning flow and OMA-DM's SyncML-based operation.
- [ ] Describe JSON-LD (RDF, ontology, contexts) and the WoT sub-components.

---

**Next chapter when you are ready:** Unit 4 - IoT Hardware Platforms, gateways, and cloud services per constrained/non-constrained conditions (CO4).
