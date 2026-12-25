# 100 Intermediate Networking Questions and Answers

Use these for practice before consulting the answers. Each answer is intentionally concise; expand it with a diagram or example when studying.

## Foundations and models

1. **Q:** What five elements are commonly used to describe a data communication system? **A:** Sender, receiver, message, transmission medium, and protocol.
2. **Q:** Why can application throughput be lower than a link's advertised bit rate? **A:** Headers, coding, contention, retransmissions, and idle time consume capacity.
3. **Q:** How is latency different from bandwidth? **A:** Latency is delay; bandwidth is a link's capacity or available data rate.
4. **Q:** What does jitter measure? **A:** Variation in packet delay over time.
5. **Q:** What does encapsulation do? **A:** Adds headers or trailers as data passes down protocol layers.
6. **Q:** What is decapsulation? **A:** Removing and interpreting protocol information as data moves up the receiving stack.
7. **Q:** Which OSI layer is primarily associated with IP routing? **A:** The network layer.
8. **Q:** What is the main difference between a protocol and a standard? **A:** A protocol defines communication rules; a standard is a formally agreed specification that may define protocols or interfaces.
9. **Q:** What is the role of a network topology? **A:** It describes how nodes and links are arranged physically or logically.
10. **Q:** Why is layering useful for troubleshooting? **A:** It narrows fault domains and separates responsibilities, while still allowing cross-layer interactions.

## Physical media and signals

11. **Q:** Which guided medium is generally immune to electromagnetic interference? **A:** Optical fiber.
12. **Q:** Name a key trade-off of satellite connectivity. **A:** Broad coverage can come with high propagation delay, especially for geostationary orbit.
13. **Q:** What is attenuation? **A:** Reduction in signal strength as it travels through a medium.
14. **Q:** What does FDM use to separate channels? **A:** Distinct frequency bands.
15. **Q:** What does TDM use to separate channels? **A:** Different time slots.
16. **Q:** In fiber systems, what does WDM separate? **A:** Optical wavelengths (colors) carried on the same fiber.
17. **Q:** Why does a higher symbol rate not always mean a proportionally higher data rate? **A:** Each symbol may encode multiple bits and coding/modulation constraints affect the mapping.
18. **Q:** What is full-duplex communication? **A:** Simultaneous transmission in both directions.
19. **Q:** Why can radio links vary in throughput over time? **A:** Interference, fading, distance, obstacles, and shared-medium contention vary.
20. **Q:** What is the difference between bit rate and goodput? **A:** Bit rate counts transmitted bits; goodput counts useful application data delivered per time.

## Data link

21. **Q:** What is the purpose of Ethernet's frame check sequence? **A:** Detect many accidental transmission errors in a frame.
22. **Q:** Does a CRC authenticate the sender? **A:** No; it detects accidental corruption, not malicious tampering.
23. **Q:** What address does an Ethernet switch learn from an incoming frame? **A:** The source MAC address and its ingress port/VLAN context.
24. **Q:** What does a switch do with an unknown unicast destination? **A:** Floods it within the VLAN, excluding the ingress port, until the destination is learned.
25. **Q:** What is a VLAN used for? **A:** Logical segmentation of a Layer 2 network into separate broadcast domains.
26. **Q:** What is ARQ? **A:** Error-control using acknowledgements, timers, and retransmissions.
27. **Q:** Why is stop-and-wait inefficient on a long-delay path? **A:** It leaves the link idle while waiting for each acknowledgement.
28. **Q:** What does Selective Repeat retransmit after a single missing frame? **A:** Only the missing or corrupted frame(s), rather than all later frames in the window.
29. **Q:** Why is CSMA/CA used by Wi-Fi? **A:** Wireless stations cannot reliably detect collisions while transmitting, so they try to avoid them and use acknowledgements.
30. **Q:** Does modern full-duplex switched Ethernet normally rely on CSMA/CD? **A:** No; dedicated full-duplex links eliminate the shared collision domain.

## Network layer and addressing

31. **Q:** What does an IP router primarily use to forward a packet? **A:** The destination IP prefix and its forwarding table, usually applying longest-prefix match.
32. **Q:** Is IP delivery guaranteed? **A:** No; IP is best-effort and does not guarantee delivery, order, or retransmission.
33. **Q:** What is the network address of `192.0.2.34/27`? **A:** `192.0.2.32`.
34. **Q:** What is the conventional broadcast address for `192.0.2.34/27`? **A:** `192.0.2.63`.
35. **Q:** How many conventional usable IPv4 host addresses are in a `/27` subnet? **A:** 30, excluding network and broadcast addresses.
36. **Q:** How many bits are in an IPv6 address? **A:** 128 bits.
37. **Q:** Does IPv6 use broadcast addressing? **A:** No; it uses multicast and anycast for related functions.
38. **Q:** What information does a link-state router distribute? **A:** Information describing its local links and their state, which routers use to build a topology map.
39. **Q:** What information does a distance-vector router typically exchange? **A:** Reachability and distance/cost information with neighboring routers.
40. **Q:** What is BGP's main scope? **A:** Inter-domain routing and policy-based route exchange between autonomous systems.
41. **Q:** Why is NAT not the same as a firewall? **A:** NAT translates addressing; a firewall enforces traffic policy, though devices may implement both.
42. **Q:** What is ICMP commonly used for? **A:** Network control and diagnostics, including error reporting and tools such as ping.
43. **Q:** What can a path MTU issue cause? **A:** Packets larger than a path segment can carry may be dropped or require adjustment/fragmentation behavior.
44. **Q:** What is longest-prefix match? **A:** Selecting the most specific matching route for a destination address.
45. **Q:** What is a default route? **A:** A fallback route used when no more specific route matches.

## Transport layer

46. **Q:** What transport service does TCP provide? **A:** A reliable, ordered byte stream with flow and congestion control.
47. **Q:** What does UDP provide? **A:** Connectionless datagrams with minimal transport-level reliability and ordering guarantees.
48. **Q:** What are transport port numbers used for? **A:** Identifying application processes or services on a host.
49. **Q:** What is the purpose of the TCP three-way handshake? **A:** Establish connection state and synchronize initial sequence information between endpoints.
50. **Q:** What does a TCP acknowledgement indicate? **A:** The next sequence number expected, cumulatively acknowledging preceding bytes.
51. **Q:** What does TCP flow control protect? **A:** The receiving endpoint from being overwhelmed by data.
52. **Q:** What does TCP congestion control protect? **A:** The network path from excessive offered traffic.
53. **Q:** What is a TCP receive window? **A:** An advertised limit on unacknowledged data based on receiver capacity.
54. **Q:** What is a TCP congestion window? **A:** A sender-side limit on in-flight data based on congestion-control state.
55. **Q:** Why can packet loss reduce TCP throughput? **A:** It can trigger retransmission and congestion response, reducing the sending rate.
56. **Q:** Is UDP always faster than TCP? **A:** No; performance depends on the network and application, and applications may need to implement reliability or congestion handling.
57. **Q:** Give an application where UDP can be appropriate. **A:** Real-time voice/video or a request-response protocol such as DNS, depending on design.
58. **Q:** Why is TCP often suitable for file transfer? **A:** Its reliable, ordered stream simplifies complete delivery of the file.
59. **Q:** What is an RPC? **A:** A request to invoke an operation on a remote service using a defined message format and protocol.
60. **Q:** Why should RPC operations consider idempotency? **A:** Retries after uncertain failures should not accidentally repeat non-repeatable side effects.

## Session, presentation, and secure channels

61. **Q:** Name one session-management concern. **A:** Maintaining dialog state, checkpoints, or continuity across related exchanges.
62. **Q:** Where are session-layer functions often implemented in modern Internet systems? **A:** In application protocols, middleware, or libraries rather than a separate OSI layer.
63. **Q:** What is serialization? **A:** Converting structured data into a representation suitable for storage or transmission.
64. **Q:** What is lossless compression? **A:** Compression that allows exact reconstruction of the original data.
65. **Q:** What is lossy compression? **A:** Compression that discards some information to reduce size, accepting a quality trade-off.
66. **Q:** Why specify character encoding in a protocol? **A:** So communicating systems interpret text bytes consistently.
67. **Q:** What does TLS help provide? **A:** Confidentiality and integrity in transit and, when certificate validation is correct, server authentication.
68. **Q:** Does encryption alone prove who sent a message? **A:** No; authentication requires mechanisms such as validated certificates or message authentication.
69. **Q:** Why avoid custom cryptographic algorithms? **A:** They are difficult to analyze safely; established, maintained protocols and libraries are better tested.
70. **Q:** What is a certificate's role in HTTPS? **A:** It binds an identity to a public key, subject to chain, name, validity, and trust checks.

## Application protocols and security

71. **Q:** What does DNS A record map to? **A:** An IPv4 address.
72. **Q:** What does DNS AAAA record map to? **A:** An IPv6 address.
73. **Q:** What does a DNS TTL influence? **A:** How long resolvers may cache a record before refreshing it.
74. **Q:** Does DNSSEC encrypt DNS queries? **A:** No; it provides origin authentication and integrity for DNS data, not query confidentiality.
75. **Q:** What does HTTPS add to HTTP? **A:** A TLS-protected channel for confidentiality and integrity, with server authentication when validated.
76. **Q:** How do authentication and authorization differ? **A:** Authentication verifies identity; authorization determines permitted actions.
77. **Q:** What is the purpose of an HTTP cache? **A:** Reuse eligible responses to reduce latency, bandwidth use, or origin load.
78. **Q:** Name one secure cookie attribute. **A:** `Secure`, `HttpOnly`, or `SameSite`, selected according to its purpose.
79. **Q:** What does an IDS do? **A:** Monitors events or traffic for suspicious patterns and generates alerts.
80. **Q:** What does an IPS do beyond an IDS? **A:** It can take inline actions such as blocking or dropping traffic, which introduces availability risks if misconfigured.
81. **Q:** Why is least privilege important for network management? **A:** It limits the impact of compromised accounts or devices.
82. **Q:** Why isolate management interfaces? **A:** To reduce exposure and restrict administrative access to trusted paths.
83. **Q:** What is the difference between a firewall and an IDS? **A:** A firewall enforces traffic rules; an IDS detects and reports suspicious activity.
84. **Q:** What is SNMP used for? **A:** Monitoring and managing network devices through agents and structured management objects.
85. **Q:** What should a responder do with an IDS alert? **A:** Validate it with context and evidence, then follow incident-response procedures rather than assuming it proves compromise.

## Emerging network technologies and operations

86. **Q:** What is SDN's broad architectural idea? **A:** Making network control programmable and more separate from packet-forwarding functions.
87. **Q:** What is NFV? **A:** Implementing network functions as software on general-purpose compute infrastructure.
88. **Q:** Are SDN and NFV synonyms? **A:** No; they address different architectural concerns and can be used together.
89. **Q:** How can a CDN improve user experience? **A:** By serving eligible content from locations closer to users and reducing origin load.
90. **Q:** What can cause stale CDN content? **A:** Cache TTL, invalidation delays, or incorrect cache-key and versioning behavior.
91. **Q:** Name two IoT security lifecycle controls. **A:** Secure onboarding, unique credentials, segmentation, signed updates, inventory, or end-of-life planning.
92. **Q:** Why can IoT devices need network segmentation? **A:** To limit lateral movement and constrain access if a device is compromised.
93. **Q:** What most directly affects cellular data performance in a particular location? **A:** Coverage, spectrum, congestion, radio conditions, device capability, and service configuration.
94. **Q:** What is a major difference between a cellular access network and a CDN? **A:** Cellular provides radio access and mobility; a CDN distributes content or services closer to users.
95. **Q:** What does network telemetry provide? **A:** Measurements or events that help operators observe performance and behavior.
96. **Q:** Why establish a performance baseline? **A:** It helps distinguish normal variation from abnormal behavior or degradation.
97. **Q:** What is defense in depth? **A:** Using multiple complementary security controls so one failure does not expose the whole system.
98. **Q:** Why is patch management a network security control? **A:** It reduces exposure to known vulnerabilities in networked systems and services.
99. **Q:** What is the value of a documented network diagram? **A:** It supports troubleshooting, change planning, risk assessment, and incident response.
100. **Q:** What is a sound first troubleshooting practice? **A:** Define symptoms and scope, gather evidence, and test hypotheses layer by layer without making uncontrolled changes.
