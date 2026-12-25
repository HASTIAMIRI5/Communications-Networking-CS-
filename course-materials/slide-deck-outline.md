# Slide Deck Outline

Suggested sequence for eight teaching sessions plus a final review. Each session can become a 45–75 minute lecture; use diagrams and short scenarios instead of text-heavy slides.

## Session 1 — Networking Foundations
1. Why networks: examples, requirements, and learning outcomes.
2. Communication system: sender, receiver, message, medium, protocol.
3. Network scope and topologies: LAN/WAN; star, mesh, and resilience.
4. OSI and Internet protocol models: purpose and mapping caveats.
5. Encapsulation walk-through: browser request to local link.
6. Performance vocabulary: bandwidth, throughput, latency, jitter, loss.
7. Activity: classify a fault by layer; recap and review prompts.

## Session 2 — Physical Layer and Media
1. Bits as signals: encoding, timing, and interfaces.
2. Channel limits: attenuation, noise, interference, and distance.
3. Copper, fiber, radio, microwave, satellite: comparative use cases.
4. Duplex modes and shared media.
5. TDM, FDM, WDM, and spread-spectrum concepts.
6. Activity: select media for office, factory, and remote site.
7. Recap: nominal rate versus goodput.

## Session 3 — Data Link Layer
1. Frames, MAC addresses, and local delivery.
2. Ethernet switches, learning tables, flooding, and VLANs.
3. Error detection: CRC and its limits.
4. ARQ: stop-and-wait, Go-Back-N, Selective Repeat.
5. Shared-medium access: CSMA/CD history and Wi-Fi CSMA/CA.
6. Activity: trace a frame through a switched VLAN.
7. Review: what link-layer success does and does not prove.

## Session 4 — Network Layer
1. IP's best-effort service and router forwarding.
2. IPv4 prefixes, subnetting, and address planning.
3. IPv6 address concepts and Neighbor Discovery.
4. Routing: static, distance-vector, link-state, and BGP policy.
5. NAT, ICMP, MTU, and common diagnostic clues.
6. Congestion and queueing concepts.
7. Activity: solve a subnet and interpret a route table.

## Session 5 — Transport Layer
1. Process-to-process communication and ports.
2. TCP handshake, sequence numbers, acknowledgements, retransmission.
3. Flow control versus congestion control.
4. UDP datagrams and application-specific reliability.
5. RPC: timeouts, retries, idempotency, and partial failures.
6. Activity: choose transport behavior for file, voice, and telemetry services.
7. Recap and review prompts.

## Session 6 — Session and Presentation Concepts
1. Dialog state, sessions, and checkpoints.
2. Serialization, formats, character encoding, and interoperability.
3. Lossless versus lossy compression and trade-offs.
4. TLS: secure channel, identity validation, and limitations.
5. Key handling and why custom cryptography is unsafe.
6. Activity: inspect a secure connection at a conceptual level.
7. Review and scenario discussion.

## Session 7 — Application Layer and Security
1. DNS hierarchy, records, caching, TTL, and DNSSEC scope.
2. HTTP request-response, HTTPS, caching, and performance.
3. Web service security: authentication, authorization, cookies, input handling.
4. SNMP and secure network management.
5. Firewalls, IDS/IPS, logging, and incident response.
6. Activity: follow a name-resolution and HTTP failure.
7. Review: layered controls and operational context.

## Session 8 — Next-Generation Networks
1. SDN architecture and programmable control.
2. NFV and virtualized network functions.
3. IoT constraints, onboarding, segmentation, lifecycle.
4. CDNs, caching, and edge delivery.
5. Cellular access and changing performance conditions.
6. Activity: sketch a connected campus architecture with trust boundaries.
7. Synthesis: integrate performance, resilience, and security.

## Session 9 — Review and Final Exam
1. Course map: packet journey across all layers.
2. Quick retrieval quiz using the 100-question bank.
3. Applied troubleshooting case and subnetting refresher.
4. Final exam instructions and assessment.
5. Post-exam reflection: concepts to revisit and next steps.
