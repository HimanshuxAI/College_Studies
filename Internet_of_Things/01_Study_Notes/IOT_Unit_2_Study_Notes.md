# Unit 2: Wireless Communication Technologies for IoT

**Course:** 23CSE3013 - Internet of Things  
**Unit:** II - Wireless Communication Technologies for IoT (Physical & Network Layer, 9 hours) | **CO2 (Level 3): Select appropriate IoT communication technologies and networking protocols**  
**Prepared from:** `Unit_2_IoT.pptx` (93 slides) - Prof. Ujjwala N. Salunkhe. Syllabus: classification of technologies by range, WiFi (IEEE 802.11), BLE, ZigBee, Z-Wave, Thread, LTE-M, NB-IoT, LoRa, Sigfox, Wireless HART, DASH7, cellular 4G & 5G.

---

## 0. How to use these notes

1. Section 1's **range-based classification** (PAN/LAN/LPWAN/WAN) is the opening question of this unit - memorize which technology belongs to which class.
2. The **Bluetooth Classic vs BLE table** (Section 2.5) and the **technology comparison tables** are the highest-value exam material.
3. Sections 6-7 (LPWANs and 6LoWPAN) carry the "select the right technology for the application" questions - practise the scenario frameworks in Section 14.
4. Use Section 16 for revision and Section 17 for practice.

---

## 1. IoT data-link communication protocols and classification by range

### 1.1 IoT networks and the selection problem

An **IoT network** is a network of physically interconnected objects embedded with sensors/smart devices that connect and exchange data with other devices and systems **without human intervention**. With cloud and edge computing, businesses collect new insights from devices - bridging the digital and physical worlds, monitoring environmental, geolocation, and atmospheric conditions in real time; paired with automation, businesses react instantly (less downtime, better insights, improved efficiency).

**Selection problem:** many options exist for transmitting data between IoT sensors and a web/mobile application through an IoT platform - **there is no universal solution**. Classification shortlists networks per application. Selection depends on: **coverage area, cost, device environment, density of devices, power consumption, nature of M2M communication, required bandwidth, security**, etc.

### 1.2 Classification by range (four classes)

| Class | Range | Examples |
|---|---|---|
| **PAN** (Personal Area Network) | Up to 100 m | Bluetooth, RFID, ZigBee, Z-Wave, Thread, NFC |
| **LAN** (Local Area Network) | Wired & wireless, up to 100 m | Ethernet, WiFi |
| **LPWAN** (Low Power Wide Area Network) | 100 m - 10 km+ | LoRaWAN, Sigfox, LTE-M, NB-IoT |
| **WAN** (Wide Area Network) | 100 m - 10 km+ (cellular) | Cellular: 3G / 4G / 5G |

(Range may change with new developments/updates in technology.)

**Topologies for IoT networks:** star, mesh, peer-to-peer, point-to-point, and combinations (per the Wikipedia figure slide) - each technology below uses one or more of these.

---

## 2. Personal Area Networks: Bluetooth and BLE (IEEE 802.15.1)

### 2.1 PAN/LAN overview (slides 11-12)

PANs and LANs cover fairly short distances, are cost-effective, but data transfer can sometimes be unreliable. Common IoT choices: **WiFi** and **Bluetooth**. WiFi suits local or distributed settings (multiple access points); downside: works only near a strong access point and is **more power-hungry than people think** (mitigation: connect periodically, then sleep). **BLE** is more energy-efficient - with no constant data reception a single battery can last **up to 5 years** - but slower and more limited in data volume than WiFi. Both are easy to connect; WiFi has security challenges that are hard to overcome.

Data-link protocols supporting PAN formation (1-150 m, Kbps-Mbps): **Bluetooth/BLE; IEEE 802.15.4 family (Thread, WirelessHART, ZigBee); ANT+; DASH7**.

### 2.2 Bluetooth basics (slide 13)

**Bluetooth Classic (Basic Rate BR/EDR)** and **Bluetooth Low Energy (BLE)** are short-range wireless technologies (IEEE 802.15.1) intended to **replace cables** connecting portable/fixed electronic devices. BLE targets **consumer IoT**; supports point-to-point AND point-to-multipoint. The **Bluetooth Mesh** specification increased BLE network scalability. Low power enables **Bluetooth beacon networks** in retail: in-store navigation, personalization, content delivery.

### 2.3 Roles and events (slide 14)

Roles: **advertiser** (transmits advertising packets), **scanner** (receives them without intent to connect), **initiator** (attempts to form a connection).

Bluetooth events:

1. **Advertising:** broadcasting to scanning devices to announce pairing intent or relay a message.
2. **Connecting/Paging:** pairing a device and a host.
3. **Periodic advertising (Bluetooth 5):** advertise periodically over the **37 non-primary channels**, hopping at intervals of **7.5 ms to 81.91875 s**.
4. **Extended advertising (Bluetooth 5):** extended PDUs supporting advertisement chaining and large payloads (audio/multimedia use cases).

### 2.4 Bluetooth Classic (BR/EDR) topologies (slides 15-17)

- Point-to-point or point-to-multipoint; in practice **single-slave/multi-slave** dominate (e.g., phone + headset).
- **Piconet:** one **master** (holds the master clock) with **up to 7 slaves** (3-bit addressing in BR/EDR).
- **Scatternet:** piconets sharing slaves (or a master acting as a slave in another piconet); a **slave/master bridge node** connects two piconets; a second master manages the secondary network.
- BR/EDR: same frequency-hopping schedule - all nodes guaranteed on the same channel at a given time.
- **BLE mode:** **24-bit addressing** -> masters can associate **millions** of slaves; each master-slave pair is its own piconet on a unique channel (in practice BLE piconets are much smaller).
- Node states in a piconet: master (M), slave (S), **standby (SB)** - default low-power state, **parked (P)**; up to **255 devices** in SB/P per piconet.

### 2.5 BR/EDR operation (slides 18-20)

Classic Bluetooth is **connection-oriented**: the link is maintained even with no data flowing. A device must be **discoverable** to answer channel scans and respond with its device address; it must be **connectable** to monitor its page scan.

**Connection process (3 steps):**

1. **Inquiry:** devices that have never associated discover each other; a listening device responds with its **BD_ADDR**.
2. **Connecting/Paging:** forms the connection; each device now knows the other's BD_ADDR.
3. **Connection** - four sub-modes:
   - **Active:** normal transmit/receive or waiting for the next slot.
   - **Sniff:** power-saving; asleep but listens in programmable slots (e.g., every 50 ms).
   - **Hold:** temporary low-power mode initiated by master or slave; ignores ACL packets; very quick return to connected.
   - **Park:** removed in Bluetooth 5.

### 2.6 BLE link states and operation (slides 21-23)

**BLE has five link states:**

1. **Advertising:** transmits advertising packets on the advertising channels.
2. **Scanning:** receives advertising without intent to connect - **active scanning** (may request more information from the advertiser) or **passive scanning** (listen only, transmission disabled).
3. **Initiating:** listens for connectable advertising packets and sends a connect packet.
4. **Connected:** master-slave relationship - the **initiator becomes the central** device; the **advertiser becomes the peripheral**.
5. **Standby:** unconnected state.

**BLE operation:** communication can complete entirely on the advertising channel, or the devices formally connect: the initiator listens for connectable advertising; if the advertiser issues a connectable advertising event, the initiator sends a connect request on the same PHY channel; if accepted, the initiator becomes the **master**, the advertiser the **slave** - a **piconet**; connection events start on the same channel, then **frequency hopping** picks a new channel per event.

**Directed advertisement:** a general advertisement invites any device; a **directed advertisement** invites a SPECIFIC peer (contains both addresses) as fast as possible - sent every **3.75 ms, but only for 1.28 seconds**.

### 2.7 Bluetooth Classic vs BLE comparison (exam table)

| Parameter | Bluetooth Classic | Bluetooth Low Energy |
|---|---|---|
| Power consumption | 1 W | 0.01 - 0.5 W |
| Physical data rate | 1-3 Mbit/s | 1 Mbit/s |
| Application throughput | 2.1 Mbit/s | 0.3 Mbit/s |
| Latency (from non-connected) | 100 ms | **6 ms** |
| Voice capable | No | Yes |
| Range (theoretical max) | 10 m | < 150 m |
| Pairing mandatory | Yes | No |
| Active slaves | Up to 7 | Undefined, implementation dependent |
| Security | 56/128-bit + application layer | **128-bit AES** + application layer |
| Topology | Piconet, scatternet, point-to-point | Point-to-point, **broadcast, mesh** |
| Frequency channels | 79 | 40 |
| Min time to send data (battery driver) | 100 ms | **3 ms** |

---

## 3. IEEE 802.15.4 (slides 26-28)

- A **wireless personal area network** standard from the IEEE 802.15 working group; ratified **2003**; the foundation of **Thread, Zigbee, WirelessHART, Z-Wave, DASH7**.
- Defines only the **bottom portion (PHY + data link layer)** of the stack - consortia build the full network solution on top. Goal: **low-cost WPAN with low power consumption**.
- Operates in unlicensed spectrum in three bands: **868 MHz, 915 MHz, 2400 MHz** - the **2.4 GHz band is the most used worldwide**.

**Device types:**

| Type | Capabilities |
|---|---|
| **FFD** (Full Function Device) | Any topology; can be the **PAN coordinator**; communicates with any device |
| **RFD** (Reduced Function Device) | **Star topology only**; cannot coordinate; talks only to the coordinator |

**Topologies:** **star** (simplest; all peer-to-peer messages route through the PAN coordinator; single point of failure at the coordinator) vs **peer-to-peer** (typical mesh; direct neighbour communication). The **PAN coordinator** sets up/manages the PAN, transmits network beacons, stores node information, is always an **FFD**, and runs on dedicated (wall) power; RFDs/low-power FFDs are battery-based, search for networks, transfer data, and can sleep for long periods. **Broadcast** to the whole fabric uses **PAN ID 0xFFFF**.

---

## 4. Zigbee (slides 29-34)

**Zigbee** is a WPAN protocol **based on IEEE 802.15.4** for commercial/residential IoT constrained by cost, power, and space. Named after the bee's zigzag pollen flight - like a packet hopping device-to-device through a mesh. It layers **network services similar to TCP/IP** on 802.15.4: forms networks, discovers devices, provides security, manages the network (no data-transport services or application execution environment). Being a mesh, it is **self-healing and ad hoc**.

**Three components:**

| Component | Role |
|---|---|
| **ZC** (Zigbee Coordinator) | Most capable device; forms/starts the network; fills the 802.15.4 **PAN coordinator** role (FFD); after formation can act as a ZR; assigns logical addresses; permits nodes to join/leave. **One ZC per network** |
| **ZR** (Zigbee Router) | Optional; shares mesh hopping/routing load; FFD associated with the ZC; participates in multi-hop routing; can assign addresses and admit nodes |
| **ZED** (Zigbee End Device) | Simple endpoint (light switch, thermostat); talks only to its coordinator; **no routing logic** - non-targeted messages are relayed; cannot perform associations |

**Traffic types Zigbee targets:** **periodic data** (sensors transmitting at defined rates); **intermittent data** (random events, e.g., a light switch); **repetitive low-latency data** (allocated time slots - computer mouse/keyboard).

**Topologies:**

| Topology | Behaviour | Trade-off |
|---|---|---|
| **Star** | Single ZC + ZEDs; two hops maximum | Limited distance; single point of failure at ZC |
| **Cluster tree** | Multi-hop with beaconing; ZC/ZR have children, ZEDs are endpoints; children talk only to parents (upstream/downstream) | Extends coverage; still single point of failure at centre |
| **Mesh** | Dynamic path formation and morphing; any-to-any routing (tree + table-driven) | ZC/ZR must be powered at all times; latency hard to predict; grows beyond line of sight with redundant paths |

Scale: up to **65,536 Zigbee End Devices** in theory.

---

## 5. Z-Wave (slides 35-44)

**Z-Wave** is a WPAN protocol for **consumer/home automation** (about 2,100 products; also lighting/HVAC in commercial buildings). A **900 MHz band mesh** technology; first manifested **2001 at Zensys** (Danish light-control company); the **Z-Wave Alliance** formed 2005 (Leviton, Danfoss, Ingersoll-Rand); **Sigma Designs** acquired the technology in 2008 (sole hardware-module provider). Alliance members now include SmartThings, Honeywell, Belkin, Bosch, Carrier, ADT, LG. Mostly a **closed protocol** with limited module manufacturers. Design based on **ITU-T G.9959** at PHY/MAC. Designed for home lighting/automation over **very low bandwidth**; several sub-1 GHz bands depending on country.

**Components:**

| Node | Role |
|---|---|
| **Controller** | Top-level device holding the mesh routing table; the host/master. **Primary controller**: the single master - maintains topology/hierarchy, includes/excludes nodes, allocates node IDs. **Secondary controller**: assists the primary with routing |
| **Slave** | Acts on received commands; cannot talk to neighbour slaves unless commanded; stores routing info but never computes/updates routing tables; typically acts as a **repeater** in the mesh |

Controller variants: **portable** (recalculates fastest routes on movement, like a remote) vs **static** (fixed, e.g., wall-plugged gateway; always on, receiving slave status). Controller attributes: **SUC** (Status Update Controller - receives topology-change notifications, assists slave routing), **SIS** (SUC ID Server - also includes/excludes slaves for the primary), **bridge controller** (static controller acting as gateway between the Z-Wave mesh and other networks - WAN/WiFi - controlling up to **128 virtual slave nodes**), **installer controller** (portable; network management + QoS analysis). Slave variants: **routing slave** (may send unsolicited messages using stored static routes) and **enhanced slave** (adds real-time clock + persistent storage, e.g., a gas meter).

**Routing:** the routing layer manages frame transport node-to-node, sets up the **repeater list**, scans for topology changes, and maintains the routing table - a simple one-hop-lookahead table built by the primary controller by asking each node what is reachable from it; **source routing** forwards each frame hop-by-hop along the chain. **Battery-based slave devices are never used as repeaters** (a repeater must always listen).

---

## 6. Wireless HART (slides 45-52)

**Wireless HART** is the latest release of the **Highway Addressable Remote Transducer** protocol - an **industrial** protocol for networked smart field devices, using the **TSMP (Time Synchronized Mesh Protocol)** created by Dust Networks. Built on an **IEEE 802.15.4 radio in the licence-free 2.4 GHz ISM band** for **industrial process control**. Wireless makes HART deployment cheaper/easier (top of a reaction tank, inside a pipe, separated warehouses). HART has the **most field devices of any field network**. Wired vs wireless HART differ in physical, data-link, and network layers (wired HART **lacks a network layer**).

**Key characteristics:**

- **TDMA time-slot access** (unlike other networks).
- Optimized for low power: all nodes can be **sleeping routers**, and **every node is a router**.
- A **gateway keeps the network synchronized** (critical time sync of sleeping/waking).
- Like ZigBee it sits on **802.15.4 DSSS** but adds a more deliberate **frequency-hopping** algorithm.
- **Security:** encryption and authentication.

A **true mesh**: any node can route for another (failed node replaced -> packet delivery preserved); routes change dynamically per time slot across DSSS channels; node pairs negotiate specific time slots minimizing collisions; sleeping nodes wake in their slot and listen; clocks kept synchronized by the gateway.

**Advantages:** extends to CONTROL (not just monitoring) - unlike WLAN/Bluetooth/ZigBee/IPv6 which are not widely adopted for industrial control; every node a router at very low power (mostly listening); transmissions only in allocated slots -> minimal retransmissions; very reliable - **every message acknowledged**; scales to ~**1,000 nodes**; frequency hopping minimizes interference; encryption + authentication.

**Limitations:** time-slot approach -> **long, nondeterministic latency**; network formation takes time (slot negotiation); slotted communications split the 802.15.4 bandwidth -> low throughput for bursty traffic; a **powered gateway (coordinator) is a single point of failure**; radios are **expensive**.

**Network structure components:**

| Component | Role |
|---|---|
| Field device | Connected to the industrial process plant |
| Wireless handheld | Remote diagnostics, configuration, calibration |
| Gateway | Bridges host applications and field devices |
| Network manager | Configures the network, scheduling, routing, communication management |
| Security manager | Manages/allocates encryption keys; tracks authorized devices |

---

## 7. IEEE 802.11 and WLAN (slides 53-61)

### 7.1 Basics

**IEEE 802.11** was one of the first adopters of the FCC's unlicensed **ISM bands**. It is a suite of protocols: 802.11 defines the **MAC and PHY** layers of a networking stack (governed by the IEEE LAN/MAN Standards Committee); "**WiFi**" is the WLAN implementation of 802.11 governed by the **Wi-Fi Alliance** (products passing interoperability testing are "Wi-Fi Certified"). The original protocol supported only **2 Mbps**. Success factor: the layered stack - replacing just the MAC and PHY layers let existing **TCP/IP** infrastructure work seamlessly; today nearly every device carries an 802.11 radio.

- Bands: global **2.4 GHz UHF** and **5 GHz SHF** ISM. 802.11b/g/n run on 2.4 GHz - susceptible to interference from Bluetooth devices, microwave ovens, cordless phones.
- WiFi provides **high bandwidth and excellent data rates** but with **high power consumption and limited coverage** -> **never used in industrial IoT**; ideal for **smart home/home security** (broadband at home); the newest generation, **WiFi 6.0**, suits retail and open WiFi infrastructures for digital mobile services.

**Role of WiFi in IoT:** built to replace Ethernet wirelessly over unlicensed bands; off-the-shelf, easy to implement/use, short-range, cross-vendor interoperability; **zero spectrum cost** (so little focus on spectral efficiency); designed for desktops (power efficiency not critical); in-building WiFi coverage is nearly ubiquitous - an obvious but not always appropriate IoT choice.

**Pros/cons of standard 802.11a/b/g/n/ac for IoT:** Pros - low infrastructure/device cost, ease of deployment, existing points of presence. Cons - **high power consumption, moderate range, spectrum congestion**.

### 7.2 WiFi HaLow (802.11ah)

Ratified **October 2016** specifically to address IoT **range and power** concerns. Uses the **900 MHz ISM licence-exempt band** for extended range at low power; **predefined wake/doze periods** optimize power; reach over a **1 km radius**; supports **station grouping** (minimize contention) and **relay** (extend reach). Catch: needs specialized APs/radios and client hardware - and chip vendors have shown little enthusiasm.

### 7.3 HEW (802.11ax)

The **High Efficiency Wireless (802.11ax)** standard adds IoT-friendly features: retains **targeted wake time** and **station grouping** from 802.11ah (power thrift + collision avoidance); **uplink multi-user MIMO** with smaller **78.125 kHz subcarrier spacing** allows **up to 18 clients sending data simultaneously within a 40 MHz channel**. Adoption depends on client/AP cost and market speed.

---

## 8. Low Power Wide Area Networks (LPWAN) (slides 62-64)

Cellular networks are a **misfit for battery-powered applications** and M2M. The viable solution for remote IoT devices is the **LPWAN**:

- **Licensed:** **NB-IoT** and **LTE-M**.
- **Unlicensed:** **Sigfox** and **LoRaWAN**.

LPWANs let battery-powered devices communicate over long distances, but only **small amounts of data** (lower bandwidth). Advantages over cellular: cheap, integrable into small circuits, **years of battery operation**. Devices send **small packets infrequently over long distances**; positioned as longer-range than WiFi/Bluetooth with **less power than cellular**.

**Objectives:** sensors that are cheap; small; battery-operated with great autonomy (**5-10 years!**); optimized for very small data rates at low monthly cost.

---

## 9. LoRa and LoRaWAN (slides 65-69)

- Maintained by the **LoRa Alliance**; coverage area **15 km**; bandwidth **125-500 kHz**; data rate **up to 27 kbps**; free **ISM band**; low power -> best for battery-powered industrial IoT; devices run up to **10 years** on battery.
- Limitation (unlicensed): only **1% duty-cycle bandwidth**; normally up to **140 messages of 12 bytes** uplink per day; downlinks more flexible; data always in **12-byte packets**. Best for battery sensor networks whose controllers sleep most of the time and transmit intermittently; data must reach a **gateway** before the server.

**Topology:** based on a **star** - more precisely a **star of stars** (multiple hubs). A node can associate with **more than one gateway**; no handoff needed - the **network service** captures multiple identical packets from different paths and picks the best route/source. Network-service responsibilities: **duplicate packet identification and termination, security services, routing, acknowledgment messages**. LPWAN systems need **5-10x fewer base stations** than a 4G network for similar coverage - all base stations listen to the same frequency set, logically forming one very large base station.

---

## 10. NB-IoT (slides 70-73)

**Narrowband IoT** is a **specialized licensed cellular** network for IoT: devices use frequencies inside a carrier's **licensed bands** with minimal power (especially when not transmitting).

- Power-saving features, but drawbacks: **no redundant coverage** and **roaming is difficult** (global deployments need multiple providers).
- Licensed LPWAN; **unlimited payload per day**; bandwidth **180 kHz** (the slide writes "180MHz"; the standard value is 180 kHz); **low cost, medium power consumption**; **no gateway needed** - devices communicate **directly to the server**; **data rate ~200 kbps**; massive number of connections; **mobility is not well supported**; known for good **indoor and outdoor** performance.

**Advantages:** more coverage; larger battery life; low device cost; more devices connected; low energy consumption.

**Applications:** smart metering (gas, water, electricity); intruder and fire alarms for homes/commercial properties; tracking of persons/animals/objects (kids monitoring, pet tracking, asset tracking, logistics tracking); connected industrial appliances/wearables; **smart parking** (worked example on the slide).

---

## 11. LTE-M (slide 74)

**LTE-M** (Long Term Evolution Machine Type Communication, aka **Cat-M1**) is a **4G cellular network specifically designed for IoT**. Provides the same advantages as NB-IoT plus:

- **10x faster data speeds**; better coverage through **roaming between networks** (NB-IoT has slightly better **indoor penetration**).
- Licensed LPWAN based on **LTE base stations**; higher bandwidth -> massive connection density and even **VoIP**.
- Trade-offs vs NB-IoT: **higher power consumption**; devices need a **gateway** to reach the server; **more expensive devices**.

---

## 12. Sigfox (slides 75-79)

**Sigfox** offers long-range, low-throughput IoT/M2M connectivity **end-to-end as a service** using **patented technologies** - base stations integrated with **software-defined radios**, designed for effective communication at **low power** (remote devices run long with minimal charging/maintenance), transmitting with minimal base stations via a **cellular-style approach** over the Internet.

**Features:**

| Feature | Detail |
|---|---|
| High network capacity | Scales to billions of objects |
| High energy efficiency | Modules transmit at only **10-50 mA** |
| **No pairing required** | No message synchronization between device and base station before transmission -> long battery life (advantage over other technologies) |
| Long range | **30-50 km** average |
| Interference resilience | **192 kHz Ultra Narrow Band (UNB)** + base-station spatial diversity of **+20 dB** (anti-jamming) |
| Security | Firewall security; throughput **100 bps** |

**Architecture (2 thin horizontal layers):**

| Layer | Contents |
|---|---|
| Layer 1 | Network equipment - base stations etc. - receiving messages from IoT devices and transmitting them to Sigfox support systems; **one-hop star topology** (a device connects to any nearby base station) |
| Layer 2 | **Sigfox support system**: processes base-station messages, delivers them to customer systems via **call-backs**; entry point for actors (Sigfox, end customers, operators, channels) via web interfaces/APIs; repositories and analytics tools; **BSS** (billing/ordering) and **radio planning** for deployment/monitoring |

**Applications:** people/goods/asset tracking; smart metering in energy; mHealth communication; automotive communication management in transport; remote control and monitoring; security.

---

## 13. DASH7 (slides 80-85)

**DASH7 (D7A)** is an "**instant-on**," long-range, low-power wireless standard for applications needing **modest bandwidth** (text messages, sensor readings, location-based advertising coordinates); excels in urban and industrial installations connecting **actuators and messaging applications** (sensors, alarms, states).

**Specification:**

| Parameter | Value |
|---|---|
| Standard | **ISO/IEC 18000-7** |
| Frequency | **433.92 MHz** |
| Range | ~**1-2 km** |
| Multihop | Yes, 2 hops |
| Data rate | **200 Kbps** max |
| Security | **AES 128-bit** shared-key encryption |

**Battery trade-offs (slides 81-82):** peak current level, peak duration, sleep current, recovery time between peaks, and ambient temperature determine battery net capacity. Transmission power drives peak current; DASH7 nodes can **scale TX power down** when the link budget to the preferred gateway is comfortable (energy savings + less interference). **Higher data rate -> shorter peak duration -> less battery drain**; DASH7 data rates: **high 166.7 kb/s, normal 55.6 kb/s, low 9.6 kb/s** - the LOWEST DASH7 rate still exceeds LoRaWAN's highest (SF7, 5.468 kb/s) and is 10x a typical LoRaWAN rate (SF10, EU). Trade-off: shorter maximum range.

**Device classes (4) in D7A:**

| Class | Behaviour |
|---|---|
| **Blinker** | Transmits only; no receiver |
| **EndPoint** | Transmits + receives; supports wake-up events |
| **Subcontroller** | Full-featured; not always active; wake-on-scan cycles like endpoints |
| **Gateway** | Connects the D7A network to other networks; always online; always listening unless transmitting |

**Communication models:** **pull** - query/response dialogs between tags and interrogators (D7A Query Protocol); **push** - tag-to-gateway data transfer, e.g., an automated beacon sent on time intervals (**Beacon Transmit Series**).

---

## 14. Wide-area cellular networks (4G & 5G) (slides 86-87)

Cellular networks (3G/4G/5G) dominate consumer mobile and have the **largest coverage of any wireless technology** - but carry **high operational cost and high power consumption**. For battery-powered IoT devices: a clear **no**. Still, some use cases fit nothing else:

- Autonomous cars, connected health infrastructure, real-time video surveillance, fleet management in transportation, time-sensitive industrial automation.

These need **frequent communication, high data volume, and distant deployment**; cellular offers data rates **> 380 kbps** with **520 MHz bandwidth (3G/4G)**, so neither streaming volume nor payload is a problem. **5G** is the real push for these applications. Two cellular IoT protocols are vying for dominance: **LTE-M** (great if the budget allows low power; US networks already in place) and **NB-IoT** (less costly, less battery, but coverage not yet everywhere).

---

## 15. 6LoWPAN (slides 88-93)

**6LoWPAN** = **IPv6 over Low-Power Wireless Personal Area Networks** - a network-layer protocol allowing even the smallest constrained devices to communicate using IPv6 over a WPAN. Created to overcome conventional transmission methodologies; low cost, short range, low memory usage, low bit rate.

**Structure:** an **edge router** + **sensor nodes** - even the smallest IoT devices join the network and transmit outward (e.g., LED streetlights).

**Basic requirements:**

- Makes individual nodes **IP-enabled**; interacts with 802.15.4 devices and other IP-network devices (e.g., WiFi).
- **AES-128 link-layer security** (AES block cipher, 128/192/256-bit keys, 128-bit blocks; defined in IEEE 802.15.4 - provides link authentication + encryption).
- Devices should support **sleep mode** (battery saving); minimal memory; **lowered routing overhead**.

**Features/advantages:** used with IEEE 802.15.4 in the 2.4 GHz band; outdoor range ~**200 m**; data rate **200 kbps** max; ~**100 nodes**; a **mesh** network that is robust, scalable, and **self-healing**; low-cost secure communication; uses **IPv6** so it can be **directly routed to cloud platforms**; one-to-many and many-to-one routing; leaf nodes sleep for long durations.

**Disadvantages:** less secure than Zigbee; less interference immunity than WiFi/Bluetooth; short range without the mesh topology.

**Applications:** wireless sensor networks; **home automation**; **smart agriculture**; industrial monitoring; enabling IPv6 packet transmission on networks with constrained power and reliability.

---

## 16. Master comparison and scenario frameworks

### 16.1 Technology quick-compare (from this unit's slides)

| Technology | Band | Range | Data rate | Power | Topology | Best for |
|---|---|---|---|---|---|---|
| Bluetooth Classic | 2.4 GHz, 79 ch | 10 m | 1-3 Mbps (2.1 eff.) | 1 W | Piconet/scatternet | Voice, cable replacement |
| BLE | 2.4 GHz, 40 ch | <150 m | 1 Mbps (0.3 eff.) | 0.01-0.5 W | P2P/broadcast/mesh | Consumer IoT, beacons |
| Zigbee | 802.15.4, 2.4 GHz | 100 m | 250 Kbps | Low | Star/cluster/mesh | Home/commercial automation (65,536 devices) |
| Z-Wave | 900 MHz (G.9959) | ~30 m | 100 Kbps | Low | Mesh (source routing) | Home automation, closed ecosystem |
| Wireless HART | 802.15.4 DSSS, 2.4 GHz | industrial | slotted | very low (sleeping routers) | TDMA mesh | Industrial process control (~1000 nodes) |
| WiFi (a/b/g/n/ac) | 2.4/5 GHz | moderate | high | high | star/hotspot | Smart home, video |
| WiFi HaLow (ah) | 900 MHz | ~1 km | low | low (wake/doze) | star + relay | IoT range/power fix |
| 802.11ax (HEW) | 2.4/5 GHz | moderate | high | improved | MU-MIMO star | 18 clients/40 MHz |
| LoRaWAN | ISM sub-GHz, 125-500 kHz | 15 km | up to 27 kbps | very low (10-yr battery) | star-of-stars | Sensors, 1% duty, 140x12B/day |
| NB-IoT | licensed cellular | carrier-wide | ~200 kbps | medium-low | cellular (no GW) | Meters, parking, tracking |
| LTE-M (Cat-M1) | licensed LTE | carrier-wide (roams) | 10x NB-IoT, VoIP | higher | cellular (GW) | Wearables, voice, mobility |
| Sigfox | UNB 192 kHz | 30-50 km | 100 bps | 10-50 mA | one-hop star + cloud | Tracking, metering, alarms |
| DASH7 | 433.92 MHz (ISO 18000-7) | 1-2 km, 2 hops | 9.6/55.6/166.7 kbps | low (TX scaling) | push/pull | Actuators, messaging |
| 6LoWPAN | 802.15.4, 2.4 GHz | ~200 m | 200 kbps | low (sleep) | self-healing mesh | IPv6 WSN, agriculture |
| Cellular 4G/5G | licensed, 520 MHz | national+ | >380 kbps+ | high | cellular | Cars, video, health infra |

### 16.2 Scenario frameworks

**Choose by requirement:**

```text
Range up to ~100 m, low power, many nodes          -> Zigbee / BLE / Thread
Cable replacement, voice, higher throughput        -> Bluetooth Classic
Home automation, closed ecosystem, sub-GHz         -> Z-Wave
Industrial process control, deterministic slots    -> Wireless HART
In-building, existing infrastructure, high data    -> WiFi (802.11)
Long range + low power + battery years             -> LPWAN:
   cheapest device + no gateway + direct server    -> NB-IoT
   mobility + VoIP + faster data + roaming         -> LTE-M
   unlicensed, longest range (30-50 km), tiny data -> Sigfox
   15 km, own gateways, 10-yr battery, 1% duty     -> LoRaWAN
   instant-on, 433 MHz, actuator messaging         -> DASH7
National coverage, streaming video, vehicles       -> Cellular 4G/5G
IPv6 to the smallest node, mesh WSN                -> 6LoWPAN
```

**Answer template (CO2 = "select appropriate technology"):** state the application requirements (range, data rate, power, cost, density, mobility) -> shortlist two technologies by the classification table -> compare on 3-4 parameters -> pick one and justify.

---

## 17. Common exam mistakes

1. Putting LoRaWAN/Sigfox in the PAN class - they are **LPWAN** (100 m-10 km+).
2. Saying BLE is voice-capable - per the table, Classic is NOT voice-capable but BLE IS.
3. Quoting BLE latency as 100 ms - that is Classic; BLE is **6 ms**.
4. Confusing piconet addressing: BR/EDR = 3-bit = 7 slaves; BLE = 24-bit = millions.
5. Saying 802.15.4 defines the whole stack - it defines **only PHY + data link**.
6. Mixing FFD/RFD: only the **FFD** can be a PAN coordinator; RFD is star-only.
7. Zigbee roles: only ONE **ZC** per network; ZEDs have no routing logic.
8. Z-Wave routing slave vs enhanced slave (adds RTC + persistent storage); battery devices are NEVER repeaters.
9. Wireless HART: forgetting TDMA time slots, "every node is a router," and the gateway's synchronization role.
10. WiFi HaLow frequency: **900 MHz** (802.11ah), not 2.4 GHz.
11. NB-IoT: it needs NO gateway (vs LTE-M which does); mobility is poorly supported.
12. Sigfox: 100 bps, no pairing, UNB 192 kHz - do not attribute pairing or broadband to it.
13. DASH7's lowest data rate (9.6 kb/s) still beats LoRaWAN's SF7 rate (5.468 kb/s).
14. 6LoWPAN: it is an **adaptation/network-layer** technology over 802.15.4 - not a radio of its own.

---

## 18. Rapid revision

### 18.1 One-line definitions

| Term | Definition |
|---|---|
| PAN / LAN / LPWAN / WAN | Range classes: up to 100 m / up to 100 m wired+wireless / 100 m-10 km+ low power / cellular |
| Bluetooth BR/EDR | Classic connection-oriented Bluetooth; piconet of 1 master + 7 slaves |
| Piconet / scatternet | Master+up-to-7 slaves / union of piconets sharing nodes |
| BLE | Low-energy Bluetooth: 40 channels, 6 ms latency, broadcast/mesh, directed advertising |
| Advertiser / scanner / initiator | BLE roles: broadcast / listen / connect |
| IEEE 802.15.4 | PHY+data-link WPAN standard (2003); 868/915/2400 MHz; FFD vs RFD |
| Zigbee | 802.15.4-based mesh WPAN: ZC/ZR/ZED; periodic/intermittent/repetitive traffic |
| Z-Wave | 900 MHz (G.9959) home-automation mesh; primary/secondary controllers; source routing |
| Wireless HART | Industrial TDMA mesh on 802.15.4 DSSS; every node a router; gateway-synced |
| TSMP | Time Synchronized Mesh Protocol (Dust Networks) behind Wireless HART |
| WiFi HaLow (802.11ah) | 900 MHz sub-GHz WiFi: ~1 km, low power, wake/doze |
| HEW (802.11ax) | High Efficiency WiFi: TWT, station grouping, UL MU-MIMO, 18 clients/40 MHz |
| LPWAN | Low Power Wide Area Network: long range, small infrequent data, years of battery |
| LoRaWAN | LoRa-Alliance unlicensed LPWAN: 15 km, 27 kbps, star-of-stars, 1% duty cycle, 12-byte frames |
| NB-IoT | Licensed cellular LPWAN: no gateway, 180 kHz, ~200 kbps, unlimited payload/day, poor mobility |
| LTE-M (Cat-M1) | Licensed LTE for IoT: 10x NB-IoT speed, roaming, VoIP; gateway + costlier |
| Sigfox | UNB (192 kHz) LPWAN-as-a-service: 30-50 km, 100 bps, no pairing, 10-50 mA |
| DASH7 | ISO/IEC 18000-7, 433.92 MHz, instant-on, 4 device classes, pull/push models |
| 6LoWPAN | IPv6 over 802.15.4 WPAN: edge router + sensor nodes, AES-128 link security, self-healing mesh |
| SUC / SIS | Z-Wave status-update controller / SUC ID server |
| HPA-irrelevant | (not this unit) - keep Z-Wave routing = source routing, one-hop tables |

### 18.2 Mnemonics

- Range classes: **"Please Let People Wander"** = PAN, LAN, LPWAN, WAN.
- PAN family: **"BT Helps Zigbees Zoom Wirelessly"** = Bluetooth, 802.15.4Helps (Thread/HART), Zigbee, Z-Wave (+ DASH7, ANT+).
- BLE states: **A-S-I-C-S** = Advertising, Scanning, Initiating, Connected, Standby.
- BR/EDR connection sub-modes: **A-S-H-P** = Active, Sniff, Hold, Park (Park removed in BT5).
- Zigbee trio: **C-R-E** = Coordinator, Router, End device.
- LPWAN pairings: **Licensed = LTE-M + NB-IoT; Free = LoRaWAN + Sigfox.**
- DASH7 classes: **B-E-S-G** = Blinker, EndPoint, Subcontroller, Gateway.

### 18.3 Quick reference

```text
Classes   : PAN <=100 m | LAN <=100 m | LPWAN 100 m-10 km+ | WAN cellular
BLE       : 40 ch | 6 ms | 0.3 Mbps eff. | mesh + broadcast | no pairing needed
BR/EDR    : 79 ch | piconet 1+7 | scatternet | active/sniff/hold (park gone)
802.15.4  : 868/915/2400 MHz | FFD vs RFD | PAN coord = FFD | bcast 0xFFFF
Zigbee    : ZC (1) + ZR + ZED | star/cluster/mesh | 65,536 ZEDs
Z-Wave    : 900 MHz | G.9959 | primary controller | SUC/SIS | 128 virtual slaves
WHART     : TDMA | every node router | gateway sync | ACK all | ~1000 nodes
WiFi      : 2.4/5 GHz | b/g/n there; ah = 900 MHz HaLow; ax = 18 clients/40 MHz
LoRaWAN   : 15 km | 27 kbps | star-of-stars | 140 x 12 B/day | 1% duty | 10-yr batt
NB-IoT    : licensed | 180 kHz | 200 kbps | unlimited payload/day | NO gateway
LTE-M     : Cat-M1 | 10x NB-IoT | roaming | VoIP | gateway | costlier
Sigfox    : UNB 192 kHz | 30-50 km | 100 bps | no pairing | 2-layer thin arch
DASH7     : 433.92 MHz | ISO 18000-7 | 2 hops | AES-128 | Blinker/EP/SubCtl/GW
6LoWPAN   : IPv6 + 802.15.4 | ~200 m | 200 kbps | ~100 nodes | AES-128 link
```

---

## 19. Practice questions

### 19.1 MCQs

1. ZigBee and Z-Wave belong to which range class?
   - A) LAN
   - B) PAN
   - C) LPWAN
   - D) WAN

2. BLE's latency from a non-connected state is:
   - A) 100 ms
   - B) 6 ms
   - C) 3 ms
   - D) 50 ms

3. A Bluetooth BR/EDR piconet supports up to:
   - A) 3 slaves
   - B) 7 slaves
   - C) 255 slaves
   - D) millions of slaves

4. BLE addressing allows:
   - A) 3-bit, 7 slaves
   - B) 24-bit, millions of slaves
   - C) 7-bit, 128 slaves
   - D) no addressing

5. IEEE 802.15.4 defines which layers?
   - A) all seven
   - B) PHY and data link
   - C) network and transport
   - D) application only

6. Which 802.15.4 device type can become a PAN coordinator?
   - A) RFD
   - B) FFD
   - C) ZED
   - D) Blinker

7. Zigbee's three components are:
   - A) AP, STA, hub
   - B) ZC, ZR, ZED
   - C) primary, secondary, slave
   - D) M, S, SB

8. Z-Wave's PHY/MAC standard is:
   - A) IEEE 802.15.4
   - B) ITU-T G.9959
   - C) ISO/IEC 18000-7
   - D) IEEE 802.11ah

9. In Wireless HART, the access method is:
   - A) CSMA/CA
   - B) TDMA time slots
   - C) ALOHA
   - D) polling

10. Which WiFi standard targets IoT with 900 MHz and ~1 km range?
    - A) 802.11n
    - B) 802.11ac
    - C) 802.11ah (HaLow)
    - D) 802.11ax

11. 802.11ax allows how many simultaneous clients in a 40 MHz channel?
    - A) 4
    - B) 9
    - C) 18
    - D) 36

12. Which LPWANs are licensed?
    - A) LoRaWAN and Sigfox
    - B) NB-IoT and LTE-M
    - C) Sigfox and NB-IoT
    - D) LoRaWAN and LTE-M

13. NB-IoT's payload per day is:
    - A) 140 x 12 bytes
    - B) 100 bps total
    - C) unlimited
    - D) 512 bytes

14. Sigfox's throughput is:
    - A) 27 kbps
    - B) 200 kbps
    - C) 100 bps
    - D) 1 Mbps

15. DASH7 operates at:
    - A) 2.4 GHz
    - B) 433.92 MHz
    - C) 900 MHz
    - D) 868 MHz

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | PAN <= 100 m class |
| 2 | B | BLE latency = 6 ms |
| 3 | B | 3-bit addressing = 7 slaves |
| 4 | B | BLE 24-bit -> millions |
| 5 | B | 802.15.4 = PHY + DLL only |
| 6 | B | Only FFD coordinates |
| 7 | B | Zigbee Coordinator/Router/End Device |
| 8 | B | Z-Wave uses ITU-T G.9959 |
| 9 | B | TDMA time slots |
| 10 | C | HaLow = 802.11ah, 900 MHz |
| 11 | C | UL MU-MIMO + 78.125 kHz spacing |
| 12 | B | Licensed LPWANs |
| 13 | C | NB-IoT = unlimited payload/day |
| 14 | C | Sigfox throughput 100 bps |
| 15 | B | ISO/IEC 18000-7 at 433.92 MHz |

---

### 14.2 Short-answer questions

**Q1. Classify IoT networks by range with two examples each.**

**Answer:** PAN (<= 100 m: Bluetooth, ZigBee, Z-Wave, Thread, NFC, RFID); LAN (Ethernet, WiFi); LPWAN (100 m-10 km+: LoRaWAN, Sigfox, LTE-M, NB-IoT); WAN (cellular 3G/4G/5G).

---

**Q2. Differentiate Bluetooth Classic and BLE (any five parameters).**

**Answer:** Power 1 W vs 0.01-0.5 W; throughput 2.1 vs 0.3 Mbps; latency 100 ms vs 6 ms; range 10 m vs <150 m; pairing mandatory vs optional; topology piconet/scatternet vs point-to-point/broadcast/mesh; channels 79 vs 40; min send time 100 ms vs 3 ms.

---

**Q3. What are FFD and RFD in IEEE 802.15.4?**

**Answer:** FFD supports any topology, can be the PAN coordinator, and communicates with any device; RFD is limited to a star topology, cannot coordinate, and communicates only with the coordinator. The PAN coordinator (always an FFD) beacons, stores node information, and runs on wall power.

---

**Q4. Name the three Zigbee components and their roles.**

**Answer:** ZC forms/starts the network (PAN-coordinator role, assigns addresses, admits nodes); ZR optionally routes multi-hop messages (also admits nodes); ZED is a simple endpoint with no routing logic that relays nothing and cannot associate.

---

**Q5. What are the three Zigbee traffic types?**

**Answer:** Periodic (rate defined by the application, e.g., sensor polling); intermittent (random events, e.g., a light switch); repetitive low-latency (allocated time slots, e.g., mouse/keyboard).

---

**Q6. Differentiate primary and secondary Z-Wave controllers.**

**Answer:** The primary controller is the single master maintaining topology and hierarchy - it includes/excludes nodes and allocates node IDs; secondary controllers only assist with routing.

---

**Q7. Why are battery-based Z-Wave devices never used as repeaters?**

**Answer:** A repeater must be always functional and listening for mesh messages; battery devices sleep to save power, so they cannot guarantee availability as repeaters.

---

**Q8. List four Wireless HART advantages and two limitations.**

**Answer:** Advantages: control-capable (not just monitoring), every node a low-power router, per-slot transmissions minimize retransmissions, every message acknowledged, ~1,000-node scaling, frequency hopping + encryption/authentication. Limitations: long nondeterministic latency and slow network formation; slotted bandwidth hurts bursty traffic; powered gateway = single point of failure; expensive radios.

---

### 14.3 Long-answer questions

**Q1. Classify IoT communication technologies by range and explain the selection factors.**

**Answer:** Section 1.2's four classes with examples + the selection factors (coverage, cost, environment, density, power, M2M nature, bandwidth, security) + the no-universal-solution line and topology note.

---

**Q2. Explain Bluetooth operation: roles, events, BR/EDR topologies, connection sub-modes, and BLE link states.**

**Answer:** Sections 2.3-2.6: roles (advertiser/scanner/initiator), events (advertising, paging, periodic 7.5 ms-81.91875 s, extended), piconet/scatternet (M/S/SB/P, 3-bit vs 24-bit), the 3-step connection (inquiry/paging/connection with active/sniff/hold/park), BLE states and the central/peripheral roles, directed advertising (3.75 ms, 1.28 s), and the Classic-vs-BLE table.

---

**Q3. Explain the Zigbee network: components, traffic types, and topologies.**

**Answer:** ZC/ZR/ZED definitions (Section 4); periodic/intermittent/repetitive-low-latency traffic; star vs cluster-tree vs mesh with trade-offs (single point of failure vs redundant paths; always-powered ZC/ZR); 65,536-ZED scaling.

---

**Q4. Describe the Z-Wave network: components, controller types, routing, and applications.**

**Answer:** History/alliance (Zensys 2001, Alliance 2005, Sigma 2008, ITU-T G.9959, closed protocol); primary vs secondary controllers; portable vs static; SUC/SIS/bridge/installer attributes; routing vs enhanced slaves; source routing with one-hop tables built by the primary controller; battery-slaves-never-repeat rule.

---

**Q5. Explain Wireless HART: characteristics, advantages, limitations, and network structure.**

**Answer:** TSMP + 802.15.4 DSSS at 2.4 GHz; TDMA slots, every node a router, gateway synchronization, frequency hopping, encryption/authentication; the advantage and limitation lists (Section 6); the five network-structure components (field device, handheld, gateway, network manager, security manager); the wired-vs-wireless layer difference (no network layer in wired HART).

---

**Q6. Explain WiFi's role in IoT with pros/cons, then describe WiFi HaLow and 802.11ax.**

**Answer:** MAC/PHY + Alliance certification; bands and interference; high bandwidth but high power/limited coverage -> not for industrial IoT, good for smart home; pros/cons table; HaLow: 802.11ah, 900 MHz, 1 km radius, wake/doze, station grouping, relay, specialized hardware; 802.11ax: TWT, grouping, UL MU-MIMO, 78.125 kHz subcarriers, 18 simultaneous clients/40 MHz.

---

**Q7. What is an LPWAN? Compare LoRaWAN, NB-IoT, LTE-M, and Sigfox.**

**Answer:** LPWAN definition + licensed (NB-IoT, LTE-M) vs unlicensed (LoRaWAN, Sigfox) + objectives (cheap, small, 5-10-year batteries, tiny data rates); then per technology: LoRaWAN (15 km, 27 kbps, star-of-stars, network-service dedup/security/routing/ACK, 1% duty, 140x12 B/day, 5-10x fewer base stations); NB-IoT (licensed, no gateway, 180 kHz, 200 kbps, unlimited payload, poor mobility, good indoor/outdoor, smart parking example); LTE-M (Cat-M1, 10x speed, roaming, VoIP, gateway, costlier); Sigfox (UNB, 30-50 km, 100 bps, no pairing, 10-50 mA, 2-layer architecture with BSS/radio planning).

---

**Q8. Explain DASH7 and 6LoWPAN with their specifications, features, and applications.**

**Answer:** DASH7: instant-on, ISO/IEC 18000-7, 433.92 MHz, 1-2 km/2 hops, 200 Kbps, AES-128; battery trade-offs and TX-power scaling; three data rates vs LoRaWAN; four device classes; pull (query) and push (beacon) models. 6LoWPAN: IPv6 over WPAN, edge router + sensor nodes, requirements (AES-128 link security, sleep, minimal memory, low routing overhead), features (mesh self-healing, ~200 m, 200 kbps, ~100 nodes, cloud-routable IPv6), disadvantages, applications (home automation, smart agriculture, industrial monitoring).

---

## 15. Glossary

| Term | Meaning |
|---|---|
| BR/EDR | Bluetooth Basic Rate/Enhanced Data Rate = Bluetooth Classic |
| BD_ADDR | Bluetooth device address exchanged during inquiry/paging |
| Piconet / scatternet | Master + up to 7 slaves / interconnected piconets via bridge nodes |
| FFD / RFD | Full-function / reduced-function 802.15.4 device |
| PAN ID 0xFFFF | Broadcast address to all nodes in the PAN |
| ZC / ZR / ZED | Zigbee coordinator / router / end device |
| SUC / SIS | Z-Wave status-update controller / SUC ID server |
| Bridge controller | Z-Wave static controller gateways to other networks (128 virtual slaves) |
| TSMP | Time Synchronized Mesh Protocol (Wireless HART / Dust Networks) |
| DSSS | Direct Sequence Spread Spectrum (802.15.4 modulation basis) |
| Wi-Fi Alliance | Body certifying "Wi-Fi Certified" interoperability |
| HaLow | 802.11ah sub-1-GHz long-range low-power WiFi |
| HEW | High Efficiency Wireless = 802.11ax |
| UL MU-MIMO | Uplink multi-user multiple-input-multiple-output (802.11ax) |
| LPWAN | Low Power Wide Area Network (LoRaWAN/Sigfox/NB-IoT/LTE-M) |
| UNB | Ultra Narrow Band (Sigfox, 192 kHz) |
| BSS | Business Support System (Sigfox billing/ordering layer) |
| Cat-M1 | LTE-M device category |
| Call-back | Sigfox mechanism delivering device messages to customer systems |
| D7A Query Protocol | DASH7 pull-model request/response mechanism |
| Beacon Transmit Series | DASH7 push-model interval beaconing |
| ISO/IEC 18000-7 | DASH7 air-interface standard |
| AES-128 | Link-layer encryption used by 6LoWPAN/DASH7 |

---

## 16. Unit 2 checklist

- [ ] Classify technologies into PAN/LAN/LPWAN/WAN with examples.
- [ ] List the eight technology-selection factors.
- [ ] Explain BLE roles (advertiser/scanner/initiator) and the four Bluetooth events.
- [ ] Draw piconet and scatternet; state 3-bit vs 24-bit addressing consequences.
- [ ] Walk the BR/EDR 3-step connection and the four connection sub-modes.
- [ ] Recite the Classic-vs-BLE comparison table (all 12 rows).
- [ ] Explain 802.15.4 scope, bands, FFD/RFD, star vs peer-to-peer, PAN ID 0xFFFF.
- [ ] Describe Zigbee's ZC/ZR/ZED, three traffic types, three topologies, 65,536-ZED scale.
- [ ] Explain Z-Wave's controllers (primary/secondary, portable/static, SUC/SIS/bridge/installer), slave variants, and source routing.
- [ ] Present Wireless HART: TSMP, TDMA, every-node-routing, gateway sync, advantages, limitations, and the five network components.
- [ ] Cover WiFi basics, pros/cons for IoT, HaLow (802.11ah), and 802.11ax features.
- [ ] Define LPWAN objectives and the licensed/unlicensed split.
- [ ] Compare LoRaWAN, NB-IoT, LTE-M, and Sigfox on range, rate, power, gateway need, and applications.
- [ ] Explain DASH7's specification, device classes, and pull/push models.
- [ ] State cellular's IoT role and the LTE-M vs NB-IoT competition.
- [ ] Explain 6LoWPAN's requirements, features, disadvantages, and applications.

---

**Next chapter when you are ready:** Unit 3 - IoT Communication Protocols (infrastructure: IPv6, RPL, 6LoWPAN, CCN; discovery: Physical Web, mDNS, UPnP; data: MQTT, CoAP, AMQP, XMPP, REST, WebSocket; identification: EPC, URIs; semantic: JSON-LD, Web thing model).
