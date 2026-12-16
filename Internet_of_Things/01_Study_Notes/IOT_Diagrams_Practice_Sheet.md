# IoT Diagrams Practice Sheet

**Course:** 23CSE3013 - Internet of Things  
**Purpose:** One page per must-draw diagram - drawing order, labels, and the 2-3 explanation lines that earn marks.  
**Source:** Extracted from your Unit 1-5 notes (IoT_Unit_1 through IoT_Unit_5).  
**How to use:** Print this, set a 3-minute timer per diagram, draw on blank A4, compare with the "Target" below. Tick the checkbox when you can reproduce it in 3 minutes with all labels.

---

## 00. Quick-start checklist (same for every diagram)

- [ ] Title + unit number at top (e.g., "Unit 1 - IoT 5-Layer Architecture")
- [ ] Draw the skeleton first (boxes/lines), then add labels
- [ ] Arrows show data/control flow direction
- [ ] 2-3 explanation lines in the margin (the "why" examiners want)
- [ ] 3 minutes max per diagram under exam conditions

---

## 01. Unit 1: IoT 5-Layer Architecture

**Draw time:** 90 seconds  
**Skeleton:**
```
+-----------------+
| 5. Application  |   <- user data generated
+-----------------+
| 4. Transport    |   <- seq #, src/dst ports
+-----------------+
| 3. Network      |   <- src/dst IP
+-----------------+
| 2. Data Link    |   <- MAC, LLC
+-----------------+
| 1. Physical     |   <- preamble
+-----------------+
```

**Labels to add:**
- Layer numbers 5→1 on left
- Encapsulation arrows: down (↓) with "add header+footer"
- De-encapsulation arrows: up (↑) with "strip header+footer"
- Reverse order note: "receiver strips in reverse order"

**Margin lines (2-3):**
> "Each layer adds a header+footer: Transport adds ports, Network adds IP, Data Link adds MAC, Physical adds preamble. Receiver strips in reverse order."

---

## 02. Unit 1: Data Flow Through 5 Layers (Encapsulation)

**Draw time:** 2 minutes  
**Skeleton:**
```
SENDER                              RECEIVER
[App Data]                          [App Data]
    |                                   ^
    v                                   |
[Transport: +ports]                   [strip ports]
    v                                   |
[Network: +src/dst IP]                [strip IP]
    v                                   |
[Data Link: +MAC]                     [strip MAC]
    v                                   |
[Physical: +preamble]                 [strip preamble]
    v                                   |
   --- wire / air ---                --- wire / air ---
```

**Labels to add:**
- "Encapsulation" arrow down on sender side
- "De-encapsulation" arrow up on receiver side
- Each layer: "adds H+F" / "strips H+F"
- Reverse order note

**Margin lines:**
> "Encapsulation: each layer adds header+footer. De-encapsulation: receiver strips in reverse order. Data link adds MAC+LLC; physical adds preamble."

---

## 03. Unit 1: IoTWF 7-Layer Reference Model

**Draw time:** 2 minutes  
**Skeleton:**
```
+------------------------------+
| 7. Collaboration & Processes |  <- business processes
+------------------------------+
| 6. Application               |  <- data handling
+------------------------------+
| 5. Data Abstraction          |  <- abstraction/storage
+------------------------------+
| 4. Data Accumulation         |  <- store converted data
+------------------------------+
| 3. Edge Computing            |  <- data reduction, filter, aggregate, threshold
+------------------------------+
| 2. Connectivity              |  <- reliable timely transmission
+------------------------------+
| 1. Physical Devices          |  <- sensors, generate data, queryable
+------------------------------+
```

**Labels to add:**
- Layer numbers 1-7 on left
- Two vertical arrows:
  - **Control**: centre → edge (right side, label "control centre→edge")
  - **Data**: edge → centre (left side, label "data edge→centre northbound")
- Security wrapper around entire stack: "security spans entire model"

**Margin lines:**
> "Control flows from centre (cloud) to edge; data flows northbound from edge to centre. Security spans all layers. Layer 3 (edge) does data reduction, filtering, aggregation, threshold assessment."

---

## 04. Unit 1: oneM2M Three-Domain Architecture

**Draw time:** 2 minutes  
**Skeleton:**
```
+-----------------------------------+
|       APPLICATIONS DOMAIN         |  <- vertical apps (smart metering, e-health)
|   (northbound APIs to BI)         |
+-----------------------------------+
|           SERVICES DOMAIN         |  <- horizontal common-services layer
|  (physical net + mgmt protocols   |     RESTful APIs, middleware
|   + common services layer)        |
+-----------------------------------+
|           NETWORK DOMAIN          |  <- devices + comms net + gateway
|  (gateway = demarcation point)    |
+-----------------------------------+
```

**Labels to add:**
- Domain names on left
- Horizontal line separating domains = "interoperability boundary"
- Arrow from LoRaWAN sensor box (bottom) → horizontal services → BACnet BMS box (top) labeled "RESTful APIs bridge heterogeneity"
- "gateway = demarcation point" note on network domain

**Margin lines:**
> "oneM2M solves heterogeneity: vertical applications cross the horizontal common-services layer via RESTful APIs. Gateway is the demarcation point between device and network domains. LoRaWAN ↔ BACnet bridge example."

---

## 05. Unit 2: IoT Range Classification (PAN/LAN/LPWAN/WAN)

**Draw time:** 60 seconds  
**Skeleton:**
```
RANGE
  |
  +-- PAN  (<= 100 m)     -> Bluetooth, ZigBee, Z-Wave, Thread, NFC
  |
  +-- LAN  (<= 100 m)     -> Ethernet, WiFi
  |
  +-- LPWAN (100 m - 10 km+) -> LoRaWAN, Sigfox, LTE-M, NB-IoT
  |
  +-- WAN  (cellular)     -> 3G / 4G / 5G
```

**Labels to add:**
- Distance brackets on right
- Technology names on right
- "100 m" / "10 km+" boundaries

**Margin lines:**
> "Four classes by range: PAN/LAN up to 100 m, LPWAN 100 m–10 km+, WAN cellular. Selection depends on coverage, cost, power, density, bandwidth, security."

---

## 06. Unit 2: Bluetooth Piconet & Scatternet

**Draw time:** 2 minutes  
**Skeleton (Piconet):**
```
        [MASTER]
        (3-bit addr -> 7 slaves max)
       /   |   \
  [S1] [S2] [S3] ... [S7]
   SB  SB  SB      SB
   (standby)  (parked up to 255)
```

**Draw time:** +60 sec for Scatternet:
```
[Piconet A]       [Piconet B]
  MA                    MA
  |  \                  / |
  S   S---BRIDGE---S    S
 (slave acts as master in B)
```

**Labels to add:**
- Master (M) and Slaves (S)
- 3-bit address -> 7 slaves max (BR/EDR)
- Scatternet: bridge node = slave in one, master in another
- BLE note: "24-bit addressing -> millions of slaves, each pair unique channel"

**Margin lines:**
> "BR/EDR: 3-bit addr = 7 slaves max. Scatternet: bridge node joins two piconets. BLE uses 24-bit addressing -> millions of slaves, each pair on unique channel."

---

## 07. Unit 2: Zigbee Topologies (Star / Cluster-Tree / Mesh)

**Draw time:** 2 minutes  
**Skeleton (Star):**
```
        [ZC]
      /  |  \
    ZED ZED ZED
```

**Skeleton (Cluster-Tree):**
```
        [ZC]
       / | \
     ZR  ZR
    / |   | \
  ZED ZED ZED ZED
```

**Skeleton (Mesh):**
```
      [ZC]---[ZR]---[ZR]
       |     |     |
     ZED   ZED   ZED
       \   / \   /
        [ZR]---[ZR]
```

**Labels to add:**
- ZC (one per network), ZR (router), ZED (end device)
- Trade-offs: Star = single point of failure; Mesh = redundant paths, unpredictable latency
- "65,536 ZEDs max" note

**Margin lines:**
> "Star: 2 hops max, ZC single point of failure. Cluster-tree: multi-hop, beaconing. Mesh: dynamic paths, redundant, 65k ZEDs. ZC/ZR must be powered always."

---

## 08. Unit 2: LoRaWAN Star-of-Stars

**Draw time:** 2 minutes  
**Skeleton:**
```
[Node]   [Node]   [Node]
   \      |      /
    \     |     /
   [GW1] [GW2] [GW3]   <- multiple gateways
      \    |    /
        [Network Server]
             |
        (dedup, security, routing, ACK)
```

**Labels to add:**
- "Node can associate with >1 gateway" arrow
- "Network service: dedup, security, routing, ACK"
- "1% duty cycle; 140 msgs x 12 B / day uplink"
- "5-10x fewer base stations than 4G"

**Margin lines:**
> "Star-of-stars: nodes talk to multiple gateways; network service handles dedup, security, routing, ACK. 1% duty cycle, 140 uplink msgs x 12 B/day. 5-10x fewer base stations than 4G."

---

## 09. Unit 2: IEEE 802.15.4 Star vs Peer-to-Peer

**Draw time:** 90 seconds  
**Skeleton (Star):**
```
        [PAN Coordinator (FFD)]
       /    |    \
   [RFD] [RFD] [FFD]
```

**Skeleton (Peer-to-Peer / Mesh):**
```
[FFD]---[FFD]---[FFD]
 |       |       |
[RFD]   [RFD]   [FFD]
```

**Labels to add:**
- FFD = full function (can be coordinator); RFD = reduced function (star only)
- PAN Coordinator = always FFD, wall power, beacons
- Broadcast address = 0xFFFF
- "RFD star-only; FFD any topology"

**Margin lines:**
> "Star: all via PAN coordinator (single point of failure). Peer-to-peer: direct neighbour comms, mesh. FFD can coordinate; RFD star-only. PAN ID 0xFFFF = broadcast."

---

## 10. Unit 3: IoT 6-Group Protocol Classification

**Draw time:** 90 seconds  
**Skeleton:**
```
           IoT COMMUNICATION PROTOCOLS
                     |
   +---------+---------+---------+---------+---------+---------+
   |Infra    |Discovery|  Data   | ID      |Device   |Semantic |
   |structure|         |         |         |Mgmt     |         |
   |IPv6,RPL |Physical |MQTT,    |EPC,     |TR-069,  |JSON-LD, |
   |6LoWPAN  |Web,mDNS |CoAP,    |uCode,   |OMA-DM   |Web Thing|
   |CCN      |UPnP     |AMQP,    |URIs     |         |         |
   +---------+---------+---------+---------+---------+---------+
```

**Labels to add:**
- Top 3 OSI layers label (App, Pres, Session)
- Example protocols per group (as above)
- "I Dress Data In Dark Suits" mnemonic

**Margin lines:**
> "Six groups aligned to top 3 OSI layers. Each handles a different concern: infrastructure routing, service discovery, data transport, device identity, remote mgmt, semantic meaning."

---

## 11. Unit 3: RPL DODAG

**Draw time:** 2 minutes  
**Skeleton:**
```
        [Border Router / RPL Root]
               /    |    \
            [R1]  [R2]  [R3]
            /  \      /  \
          [L1] [L2] [L3] [L4]
```
- DODAG = Destination-Oriented Directed Acyclic Graph
- Objective Function + metrics (ETX, latency) -> best path
- Multiple instances (global/local) with Instance IDs

**Labels to add:**
- "DODAG = Destination-Oriented Directed Acyclic Graph"
- "Root = border router"
- "Objective Function + ETX/latency -> best path"
- "Global vs Local instances; Instance IDs tag messages"

**Margin lines:**
> "RPL builds a DODAG (Destination-Oriented Directed Acyclic Graph) from an Objective Function + metrics (ETX, latency). Border router = root. Global instances = multi-DODAG, long-lived; Local = single DODAG."

---

## 12. Unit 3: MQTT Publish/Subscribe Broker Model

**Draw time:** 2 minutes  
**Skeleton:**
```
[Publisher: temp sensor]
        |
        v
  [BROKER]  <-- topic: /sensors/temp
        |
   +----+----+
   |         |
[Sub: app] [Sub: logger]
```

**Labels to add:**
- Topic names on arrows: "/sensors/temp", "/sensors/humid"
- QoS levels: 0/1/2 on publisher->broker, broker->subscriber
- "Broker queues for offline subscribers" note
- "Keep Alive: 16-bit seconds"

**Margin lines:**
> "Publisher sends to topic; broker forwards to all matching subscribers. Broker queues messages for offline subscribers (MQTT). QoS 0=at most once, 1=at least once, 2=exactly once. Keep Alive = 16-bit max interval between control packets."

---

## 13. Unit 3: CCN Operation (Named Data Networking)

**Draw time:** 2 minutes  
**Skeleton:**
```
[Consumer] --Interest (name)--> [Forwarder] --FIB longest-prefix--> [Producer]
     ^                                |                              |
     |                                |                              |
     +-----------Data (name+payload)---+                              |
     |        reverse path established                               |
     +----------------------------------------------------------------+
```

**Labels to add:**
- Interest packet (name) goes toward producer via FIB longest-prefix match
- Data packet (name + payload) follows reverse path
- "Content stored in in-network caches"
- "Trusted content servers secure THE DATA, not the channel"

**Margin lines:**
> "CCN/ICN: named data, not location. Interest routed by FIB longest-prefix match; Data returns via reverse path. In-network caching. Trusted content servers secure DATA, not the channel."

---

## 14. Unit 3: DNS vs mDNS Naming Trees

**Draw time:** 90 seconds  
**Skeleton (DNS - Global):**
```
         . (root)
          |
       .com
        |
    example.com
```

**Skeleton (mDNS - Link-local):**
```
        .local.
       /     \
  mypc.local  printer.local
```

**Labels to add:**
- DNS: hierarchical, global, needs DNS server
- mDNS: flat `.local.`, link-local, no server, multicast UDP 5353
- "mDNS packets never forwarded by routers"
- "DNS-SD for service discovery"

**Margin lines:**
> "DNS = global hierarchy, needs server. mDNS = link-local .local., no server, UDP 5353, packets never routed. DNS-SD discovers services. Bonjour / Windows 10 printer discovery."

---

## 15. Unit 4: SPI Connection (Master/Slave)

**Draw time:** 2 minutes  
**Skeleton:**
```
[MASTER]                          [SLAVE]
SCLK  -------->  SCLK              (clock)
MOSI  -------->  MOSI              (master out slave in)
MISO  <--------  MISO              (master in slave out)
CS    -------->  CS (active low)   (chip select)
```

**Labels to add:**
- Four lines: SCLK, MOSI, MISO, CS/SS
- CS active-low (0 selects)
- Full duplex: MOSI+MISO simultaneous
- Four SPI modes (CPOL/CPHA)
- "Master dictates clock; waits if slave needs time (e.g., ADC conversion)"

**Margin lines:**
> "SPI: synchronous, full duplex, master clocks, CS active-low. Four modes from CPOL/CPHA. Master may wait for slave (ADC). Needs more pins than I2C; no hardware slave ACK."

---

## 16. Unit 4: I2C Bus (with Pull-Up Resistors)

**Draw time:** 2 minutes  
**Skeleton:**
```
VCC
  |
  +---[R_pullup]---+--- SDA
  |                |
[MASTER]-----------+---[SLAVE 1]
  |                |
  +---[R_pullup]---+--- SCL
  |                |
[SLAVE 2]...........
```

**Labels to add:**
- Two wires: SDA (data), SCL (clock)
- Open-drain -> pull-up resistors REQUIRED on both lines
- Master controls SCL; SDA bidirectional
- 7-bit or 10-bit addressing; ACK after each byte
- "ACK-based; multi-master; 100 kHz–3.4 Mbps"

**Margin lines:**
> "I2C: two wires SDA/SCL, open-drain -> pull-ups required. Master controls clock; slave ACKs each byte. 7/10-bit addressing. Multi-master, 100 kHz–3.4 Mbps (commonly 400 kHz)."

---

## 17. Unit 4: Servo PWM Waveform

**Draw time:** 90 seconds  
**Skeleton:**
```
50 Hz period = 20 ms

  ____                ________                ______
 |    |              |        |              |     |
 |    |              |        |              |     |
-+    +--------------+        +--------------+     +--> time
   1ms     2ms           1.5ms     2ms        2ms
  (5%)                (7.5%)             (10%)
  -90°                 0°                +90°
   Left               Neutral             Right
```

**Labels to add:**
- Period = 20 ms (50 Hz)
- Pulse widths: 1 ms (5%), 1.5 ms (7.5%), 2 ms (10%)
- Angles: -90°, 0°, +90°
- SG90 = 180° range; MG996R = 120° range
- "GPIO.PWM(pin, 50) -> ChangeDutyCycle(5/7.5/10)"

**Margin lines:**
> "50 Hz PWM: period 20 ms. Duty: 1 ms = 5% = -90°; 1.5 ms = 7.5% = 0°; 2 ms = 10% = +90°. SG90 = 180°; MG996R = 120°. ChangeDutyCycle(5/7.5/10)."

---

## 18. Unit 4: RPi 40-Pin J8 GPIO Header (Key Pins)

**Draw time:** 2 minutes  
**Skeleton (condensed - show only key pins):**
```
Pin 1  3V3              |  Pin 2  5V
Pin 3  GPIO2  (SDA)     |  Pin 4  5V
Pin 5  GPIO3  (SCL)     |  Pin 6  GND
Pin 7  GPIO4            |  Pin 8  GPIO14 (TX)
Pin 9  GND              |  Pin 10 GPIO15 (RX)
Pin 11 GPIO17           |  Pin 12 GPIO18 (HW PWM)
Pin 13 GPIO27           |  Pin 14 GND
Pin 15 GPIO22           |  Pin 16 GPIO23
Pin 16 3V3              |  Pin 18 GPIO24
Pin 19 GPIO10 (MOSI)    |  Pin 20 GND
Pin 21 GPIO9 (MISO)     |  Pin 22 GPIO25
Pin 23 GPIO11 (SCLK)    |  Pin 24 GPIO8  (CE0)
Pin 25 GND              |  Pin 26 GPIO7  (CE1)
... (show SPI0/SPI1, I2C, UART, HW PWM pins)
```

**Labels to add:**
- Physical pin numbers 1-40 (BOARD numbering)
- GPIO numbers (BCM numbering) for key pins
- Highlight: HW PWM on GPIO12/13/18/19; I2C on GPIO2/3; SPI0 on 10/9/11/8/7; UART on 14/15
- "Pin 40 (BOARD) = GPIO21 (BCM)"

**Margin lines:**
> "J8 header = 40 pins, 28 GPIO. BCM vs BOARD numbering (Pin 40 = GPIO21). HW PWM only on GPIO12/13/18/19. I2C=GPIO2/3; SPI0=10/9/11/8/7; UART=TX14/RX15."

---

## 19. Unit 4: Ultrasonic Sensor Timing (HC-SR04)

**Draw time:** 90 seconds  
**Skeleton:**
```
TRIG (from RPi)    ____---____
                   | 10 µs  |

ECHO (to RPi)      ________________---________________
                   |<------- pulse duration ----->|

distance = (pulse_duration × 34300) / 2   [cm]
           = pulse_duration × 17150
```

**Labels to add:**
- TRIG pulse: 10 µs HIGH
- ECHO pulse: HIGH duration = round-trip time
- Formula: distance = duration × 34300 / 2
- Shortcut: × 17150
- Pins: TRIG=GPIO11, ECHO=GPIO18 (BCM)

**Margin lines:**
> "TRIG 10 µs pulse; measure ECHO pulse duration. Distance = t × 34300 / 2 cm (round trip /2). Shortcut: × 17150. TRIG=GPIO11, ECHO=GPIO18 (BCM)."

---

## 19. Unit 5: NTP Stratum Hierarchy

**Draw time:** 90 seconds  
**Skeleton:**
```
Stratum 0: [Atomic Clock / GPS Satellite]
                 |
Stratum 1: [Primary Server]  (direct from source)
                 |
Stratum 2: [Secondary Server]  (from Stratum 1)
                 |
      ...         |
Stratum 16: [Max]  (unreachable)
```

**Labels to add:**
- Stratum 0 = atomic clock/GPS
- Stratum 1 = direct from source
- Stratum N = from Stratum N-1
- Max = 16 (unreachable)
- "NTP: UDP 123; David Mills 1981; microsecond accuracy"

**Margin lines:**
> "Stratum = hops from reference clock. 0 = atomic/GPS, 1 = direct, 16 = max/unreachable. NTP = UDP 123, stateless request-response, microsecond accuracy. 5 reasons: logging, security (IPsec/TLS certs), compliance, time-based ACLs, automation."

---

## 20. Unit 5: Containers vs VMs (Two Stacks)

**Draw time:** 2 minutes  
**Skeleton (VM):**
```
+-------------------------+
| Guest OS                |
| App + Dependencies      |
+-------------------------+
| Hypervisor              |
+-------------------------+
| Host OS                 |
+-------------------------+
| Infrastructure (HW)     |
+-------------------------+
```

**Skeleton (Container):**
```
+-------------------------+
| App + Dependencies      |  (Container Image - read-only, OCI)
+-------------------------+
| Container Engine        |  (Docker)
+-------------------------+
| Host OS                 |  (Linux namespaces)
+-------------------------+
| Infrastructure (HW)     |
+-------------------------+
```

**Labels to add:**
- VM: virtualizes whole machine, guest OS, heavy, boots in minutes
- Container: virtualizes app only, shares host kernel, lightweight, starts in seconds
- "Docker = container runtime; Kubernetes = orchestrator (declarative)"

**Margin lines:**
> "VM virtualizes whole machine (guest OS) -> heavy, minutes to boot. Container virtualizes app only, shares host kernel -> lightweight, seconds to start. Docker runtime; Kubernetes declarative orchestrator."

---

## 21. Unit 5: ESP32 → LAMP Data Flow

**Draw time:** 2 minutes  
**Skeleton:**
```
[BME280] --I2C--> [ESP32/ESP8266] --WiFi + HTTP POST (30 s)-->
                                          |
                                          v
                               [RPi: Apache/PHP]
                                          |
                               [PHP: post-esp-data.php]
                                          |
                                          v
                                    [MySQL: esp_data.SensorData]
                                          |
                               [Web: esp-data.php] <-- refresh
                                          |
                                  [phpMyAdmin] (manage)
```

**Labels to add:**
- BME280 on I2C (SDA/SCL)
- ESP HTTP POST every 30 s: api_key + sensor + location + value1/2/3
- Content-Type: application/x-www-form-urlencoded
- phpMyAdmin manages SensorData table
- "esp_data DB, utf8mb4_general_ci; SensorData table"

**Margin lines:**
> "BME280 I2C -> ESP32/8266 -> HTTP POST every 30 s (form-urlencoded: api_key, sensor, location, value1-3) -> Apache/PHP -> MySQL esp_data.SensorData -> esp-data.php web page + phpMyAdmin."

---

## 22. Unit 5: Docker hello-world Flow

**Draw time:** 90 seconds  
**Skeleton:**
```
[docker run hello-world]
         |
         v
  [Docker Daemon] --pulls from registry--> [hello-world image]
         |
         v
    [Container starts] --> prints message --> exits
         |
         v
   [Image removed from cache? no, stays for reuse]
```

**Labels to add:**
- Client -> Daemon -> Registry -> Image -> Container
- `curl -sSL https://get.docker.com | sh` install
- `usermod -aG docker $USER` + re-login
- `docker run hello-world` test

**Margin lines:**
> "Docker: bundle app+deps into read-only OCI image. Daemon pulls image from registry, creates container. hello-world test confirms install. usermod -aG docker $USER for non-root access."

---

## 23. ACID Properties (Transaction Reliability)

**Draw time:** 90 seconds  
**Skeleton:**
```
        ATOMICITY           CONSISTENCY
    All-or-nothing        DB rules preserved
    (commit/abort)        (constraints)

        ISOLATION           DURABILITY
    Concurrent = serial    Committed = permanent
    (locks, MVCC)          (WAL, fsync)

+--------------------------+
|       A C I D            |
|  All 4 must hold for     |
|  a correct transaction   |
+--------------------------+
```

**Labels to add:**
- Four boxes: Atomicity, Consistency, Isolation, Durability
- One-liner per box (see above)
- "All 4 must hold for a correct transaction" banner
- "WAL = Write-Ahead Logging" note

**Margin lines:**
> "ACID = Atomicity (all-or-nothing), Consistency (DB rules preserved), Isolation (concurrent = serial), Durability (committed = permanent). WAL + fsync for durability; locks/MVCC for isolation."

---

## 24. Master checklist (tick when fluent)

- [ ] 01  IoT 5-Layer Architecture
- [ ] 02  Data Flow / Encapsulation
- [ ] 03  IoTWF 7-Layer Model
- [ ] 04  oneM2M Three Domains
- [ ] 05  Range Classification (PAN/LAN/LPWAN/WAN)
- [ ] 06  Bluetooth Piconet & Scatternet
- [ ] 07  Zigbee Topologies (Star/Cluster/Mesh)
- [ ] 08  LoRaWAN Star-of-Stars
- [ ] 09  IEEE 802.15.4 Star vs Peer-to-Peer
- [ ] 10  6-Group Protocol Classification
- [ ] 11  RPL DODAG
- [ ] 12  MQTT Pub/Sub Broker
- [ ] 13  CCN Operation
- [ ] 14  DNS vs mDNS Naming
- [ ] 15  SPI Master/Slave
- [ ] 16  I2C Bus (pull-ups)
- [ ] 17  Servo PWM Waveform
- [ ] 18  RPi GPIO Header (key pins)
- [ ] 19  Ultrasonic Timing
- [ ] 20  NTP Stratum
- [ ] 21  Containers vs VMs
- [ ] 22  ESP → LAMP Data Flow
- [ ] 23  Docker hello-world
- [ ] 24  ACID Properties

**Total: 24 diagrams. Target: 3 min each = 72 minutes for full set.**

---

**Print note:** This Markdown prints cleanly to A4 from any Markdown viewer (VS Code, Typora, Obsidian, pandoc → PDF). For a clean PDF:
```bash
pandoc IOT_Diagrams_Practice_Sheet.md -o IOT_Diagrams_Practice_Sheet.pdf -V geometry:a4paper,margin=2cm
```

---

**Good luck.** Three minutes per diagram. Draw the skeleton first, then labels, then the two margin lines. You've got this.