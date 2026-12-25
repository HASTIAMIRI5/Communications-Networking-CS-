# Unit Notes and Review Questions

Use the prompts after each unit as short-answer checks. Explain the reasoning and, where useful, draw a packet or topology diagram.

## Unit 1 — Introduction to Data Communication and Networking

### Notes

- Data communication moves information between devices through a medium using agreed protocols. A useful model includes sender, receiver, message, medium, and protocol; performance is often described through bandwidth, throughput, latency, jitter, and loss.
- A network is a set of connected devices and links. LAN, MAN, WAN, PAN, and campus networks describe scope or use, while star, mesh, bus, and ring describe physical or logical topology.
- The OSI model is a teaching and troubleshooting framework: physical, data link, network, transport, session, presentation, and application. The Internet protocol suite is commonly grouped as link, Internet, transport, and application. These models are related but do not map one-to-one in every implementation.
- Standards and protocols enable interoperability. Ethernet and Wi-Fi provide link technologies; IP provides addressing and forwarding; TCP and UDP provide transport services; DNS and HTTP support common applications.
- Encapsulation adds layer-specific information as data moves down a stack; decapsulation removes it at the destination. A router generally forwards at the network layer, while a switch commonly forwards Ethernet frames within a LAN.

### Review questions

1. How do throughput and bandwidth differ, and how can latency still make a high-throughput link feel slow?
2. Describe encapsulation for a web request from an application to an Ethernet or Wi-Fi link.
3. Where would you begin investigating a failure that affects one LAN but not communication to other networks? Explain your layer-by-layer approach.
4. Compare a star and a mesh topology for resilience, cost, and operational complexity.

## Unit 2 — Physical Layer and Transmission Media

### Notes

- The physical layer represents bits as signals and defines interfaces, timing, connectors, frequencies, and transmission characteristics. A channel has finite capacity; noise, attenuation, interference, and distortion can limit reliable rates.
- Guided media include twisted-pair copper, coaxial cable, and optical fiber. Fiber supports long distances and high capacity and is resistant to electromagnetic interference; copper is often less expensive and can carry power in some Ethernet deployments. Unguided media include radio, microwave, and satellite links, each with coverage, interference, mobility, and latency trade-offs.
- Simplex, half-duplex, and full-duplex describe direction of communication. TDM, FDM, and WDM share a medium by assigning time slots, frequency bands, or optical wavelengths. Spread-spectrum techniques distribute a signal over a wider band and can improve robustness or coexistence in suitable systems.
- Bit rate is not the same as application throughput. Coding overhead, retransmissions, protocol headers, and contention reduce useful data rate. Signal quality and distance influence the feasible modulation and rate.

### Review questions

1. Choose a medium for a noisy factory floor and justify your decision using capacity, distance, interference, and cost.
2. Explain one difference between TDM and FDM, and give a setting where each is useful.
3. A link negotiates a high bit rate but transfers files slowly. Name four physical or link factors to investigate.
4. Why can satellite Internet have high bandwidth but still exhibit high round-trip latency?

## Unit 3 — Data Link Layer

### Notes

- The data link layer transfers frames across a single link or LAN. It handles framing, link-layer addressing, media access, and often error detection. Ethernet and Wi-Fi are common examples; PPP is used on point-to-point links.
- A frame check sequence based on CRC detects many accidental bit errors but does not correct them or provide cryptographic authenticity. Link protocols may discard corrupted frames or use retransmission, depending on the technology.
- ARQ uses acknowledgements, timers, and retransmission. Stop-and-wait is simple but inefficient on long-delay links; sliding-window approaches allow multiple outstanding frames. Go-Back-N retransmits from a missing frame onward; Selective Repeat retransmits only missing or damaged frames, at greater buffering and state cost.
- CSMA/CD was designed for shared, half-duplex Ethernet media. Modern switched full-duplex Ethernet does not use collision detection in the same way. Wi-Fi uses collision avoidance because a wireless sender cannot reliably detect all collisions while transmitting; acknowledgements and contention help manage access.
- Switches learn source MAC addresses and build a forwarding table. Unknown destinations are flooded within the relevant VLAN; broadcasts are also confined by VLAN boundaries.

### Review questions

1. What does a CRC provide, and what security property does it not provide?
2. Compare Go-Back-N and Selective Repeat when one frame is lost on a high-delay link.
3. Why is collision avoidance used in Wi-Fi rather than relying on Ethernet-style collision detection?
4. A switch receives a frame for an unknown unicast MAC. What does it do, and how does that behavior change after learning the destination?

## Unit 4 — Network Layer

### Notes

- The network layer provides logical addressing and forwarding between networks. IP is connectionless and best-effort: delivery, ordering, and retransmission are not guaranteed by IP itself. Routers use destination prefixes and forwarding tables to choose a next hop.
- IPv4 addresses are 32 bits; IPv6 addresses are 128 bits. A prefix length identifies the network portion. Subnetting divides address space into smaller routing and broadcast domains; host capacity depends on prefix and protocol conventions. IPv6 uses Neighbor Discovery and does not use IPv4-style broadcast.
- Static routes are manually configured. Distance-vector protocols exchange reachability information with neighbors; link-state protocols distribute topology information and compute paths; BGP exchanges routes between autonomous systems and applies policy as well as path attributes.
- NAT translates address or port information at a boundary; it is not a replacement for a firewall or a security model. ICMP supports diagnostics and control messages. Path MTU and fragmentation behavior can affect packet delivery.
- Congestion occurs when offered traffic exceeds available resources. Queue management, traffic shaping, admission control, and end-host congestion control address different parts of the problem.

### Review questions

1. A host has address `192.0.2.34/27`. What is the subnet network address, broadcast address, and conventional usable host range?
2. Contrast link-state and distance-vector routing in what information each router learns and how it reacts to a topology change.
3. Why can a route with the shortest AS path still be rejected or deprioritized by BGP?
4. Explain why successful local pings do not prove that a remote application path is healthy.

## Unit 5 — Transport Layer

### Notes

- Transport protocols provide communication between processes, commonly using port numbers. TCP provides a reliable, ordered byte stream with flow control and congestion control. UDP provides datagrams with minimal transport-level guarantees; applications can add their own reliability or timing behavior.
- TCP's three-way handshake synchronizes connection state. Sequence numbers, acknowledgements, retransmissions, and windows support reliable delivery. The receive window protects a receiver from being overwhelmed; the congestion window limits injection into the network.
- TCP congestion control reacts to loss or other congestion signals by adjusting its sending rate. Slow start, congestion avoidance, and recovery behavior vary by algorithm and implementation. Loss can indicate congestion but is not the only possible signal in modern networks.
- UDP can suit real-time media, DNS, or simple request-response protocols where low overhead or application-specific control matters. TCP is often suitable for web content and file transfer. The choice follows application requirements, not a rule that one is universally faster.
- RPC makes a remote operation look like a local procedure call, but network delay, partial failure, retries, serialization, and versioning remain real. An RPC should define timeout, error, and idempotency behavior.

### Review questions

1. Distinguish TCP flow control from congestion control by naming what each protects.
2. Why does a TCP handshake not guarantee that an application request will succeed?
3. Select TCP or UDP for a live voice stream and for a large file transfer; explain any application-level trade-offs.
4. What can go wrong if an RPC client retries a non-idempotent operation after a timeout?

## Unit 6 — Session and Presentation Concepts

### Notes

- The OSI session layer describes dialog control, checkpoints, and session management. Modern Internet applications commonly implement these concerns in application protocols, libraries, or middleware rather than a distinct session-layer protocol.
- Presentation concerns include data representation, serialization, character encoding, compression, and encryption. Interoperability requires explicit formats and consistent interpretation of values such as time, numbers, and text.
- Lossless compression reconstructs the original data exactly; lossy compression trades fidelity for size and is used where acceptable. Compression effectiveness depends on data and can add CPU cost or latency.
- Encryption protects confidentiality when properly designed and used. TLS combines authenticated key establishment and symmetric encryption for a secure channel. Encryption alone does not ensure a peer is trustworthy; certificate validation, endpoint security, and correct configuration matter.
- Avoid custom cryptographic algorithms. Use maintained libraries and current protocol versions, protect keys, and follow relevant organizational policy and standards.

### Review questions

1. Give examples of session responsibilities that an application may need even without an OSI session protocol.
2. Compare lossless and lossy compression and identify one appropriate use for each.
3. What protections does TLS provide in a correctly validated connection, and what does it not protect against?
4. Why should a protocol define character encoding and time representation explicitly?

## Unit 7 — Application Layer and Network Security

### Notes

- Application protocols define messages and behavior visible to applications. DNS maps names to records through a distributed, hierarchical system; caching improves efficiency but makes TTL and invalidation behavior important. DNSSEC can authenticate DNS data but does not encrypt DNS queries.
- HTTP is a request-response protocol. HTTPS uses HTTP over TLS. Caching, connection reuse, compression, and content delivery can improve performance. Authentication, authorization, input validation, secure cookie settings, and safe output handling address different security risks.
- SNMP supports monitoring and management through managed objects and agents. Prefer secure, access-controlled configurations; legacy community-string deployments can expose sensitive management functions.
- Firewalls enforce traffic policy; IDS detects suspicious patterns or behavior and alerts; IPS can take active blocking actions. Logs, segmentation, patching, backups, least privilege, and incident response complement detection.
- Security is layered. Protect management planes, minimize exposed services, use current software, and treat alerts as signals requiring investigation rather than proof of compromise.

### Review questions

1. What does a DNS TTL control, and why can a changed record take time to appear consistently?
2. How do authentication and authorization differ in an HTTP application?
3. Compare IDS and IPS in placement and operational risk.
4. Why should network management interfaces be isolated and access-controlled?

## Unit 8 — Next-Generation Communication Technologies

### Notes

- Software-Defined Networking (SDN) separates control logic from packet-forwarding devices through programmable interfaces. Network Function Virtualization (NFV) runs network functions as software on general-purpose infrastructure. The concepts complement but are not identical.
- IoT networks connect devices with varied power, bandwidth, mobility, and security requirements. Device inventory, segmentation, secure onboarding, updates, and lifecycle planning matter as much as connectivity.
- A Content Delivery Network (CDN) places content or application functions closer to users to reduce latency and origin load. Cache policy, consistency, privacy, and invalidation affect design.
- Cellular systems provide wide-area mobility through radio access and a core network. Generational labels describe evolving capabilities, but real performance depends on spectrum, coverage, congestion, device, and service design.
- These technologies interact: SDN can coordinate paths, NFV can provide virtualized services, CDNs can distribute content, and cellular or Wi-Fi access can connect users and IoT devices. Architecture choices should follow measurable requirements and threat models.

### Review questions

1. Explain one way SDN and NFV can be used together and one way they differ.
2. Name three lifecycle security controls for a large IoT deployment.
3. How can a CDN reduce latency, and what can cause stale content?
4. Compare a cellular access network and a CDN: what problem does each primarily solve?
