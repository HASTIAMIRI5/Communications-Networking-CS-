# Final Exam — Communications Networking

**Suggested time:** 75 minutes · **Total:** 40 points. Answer all questions. Show work for subnetting and explain design choices briefly. This assessment is for study and teaching; instructors can adapt the timing and point values.

## Part A — Multiple choice (10 × 1 point)

Choose one answer for each question.

1. Which layer is primarily responsible for forwarding IP packets between networks?  
   A. Physical · B. Data link · C. Network · D. Presentation
2. Which medium is most resistant to electromagnetic interference?  
   A. Unshielded twisted pair · B. Coaxial copper · C. Optical fiber · D. AM radio
3. What does a CRC principally detect?  
   A. Unauthorized users · B. Accidental frame corruption · C. IP routing loops · D. DNS spoofing
4. What does a switch typically do with an unknown unicast MAC destination?  
   A. Drops every frame · B. Floods within the VLAN, excluding ingress · C. Sends it to the default router only · D. Changes the destination MAC
5. Which statement about IP is correct?  
   A. It guarantees ordered delivery · B. It retransmits all lost packets · C. It provides best-effort packet delivery · D. It encrypts payloads by default
6. Which protocol is connectionless at the transport layer?  
   A. TCP · B. UDP · C. TLS · D. Ethernet
7. TCP flow control primarily protects the:  
   A. Receiver · B. DNS resolver · C. Router's routing table · D. Certificate authority
8. What does a DNS TTL tell a resolver?  
   A. Maximum IP packet size · B. How long a record may be cached · C. TCP connection lifetime · D. Encryption key length
9. Which technology primarily distributes cached content closer to users?  
   A. CDN · B. NAT · C. ARQ · D. SNMP
10. Which statement correctly distinguishes IDS and IPS?  
   A. IDS assigns IP addresses; IPS assigns MAC addresses. · B. IDS detects and alerts; IPS can act inline to block traffic. · C. IDS encrypts; IPS compresses. · D. There is no operational difference.

## Part B — Short response (5 × 3 points)

11. Explain encapsulation for a web request as it moves from an application through transport, IP, and a local link.
12. A `/27` IPv4 subnet includes host `192.0.2.34`. Give its network address, broadcast address, and conventional usable host range.
13. Distinguish TCP flow control from congestion control and state what each protects.
14. Compare link-state and distance-vector routing in terms of information exchanged and how a router derives paths.
15. Give two controls that reduce risk in an IoT network and explain the threat each addresses.

## Part C — Applied scenarios (2 × 7.5 points)

16. A workstation can reach its default gateway but cannot load an intranet site by name. Describe a careful troubleshooting sequence with at least four distinct checks, and explain what each result would indicate.

17. A campus is planning wireless access for staff, guests, and sensors. Propose a high-level design that addresses segmentation, access control, monitoring, capacity, and device lifecycle. Identify one trade-off and how you would validate the design.

---

# Answer Key and Marking Guide

## Part A

1. C — Network layer. 2. C — Optical fiber. 3. B — Accidental frame corruption. 4. B — Flooding stays within the VLAN and excludes the ingress port. 5. C — IP is best-effort. 6. B — UDP. 7. A — Receiver. 8. B — Cache duration. 9. A — CDN. 10. B — An IPS may take inline action.

## Part B

11. **3 points:** Application data is handed to transport, which adds a TCP or UDP header; IP adds source/destination addressing; the local link adds framing and link addresses. Each receiver layer interprets/removes its corresponding information. Award partial credit for correct ordering and roles.
12. **3 points:** Network `192.0.2.32`; broadcast `192.0.2.63`; usable hosts `192.0.2.33`–`192.0.2.62` (30 conventional hosts). Award one point per correct component.
13. **3 points:** Flow control uses receiver-advertised capacity to avoid overrunning the receiving host; congestion control limits sender load based on network-path conditions. Award 1.5 each for distinction and purpose.
14. **3 points:** Link-state routers distribute local link/topology state and compute paths from a topology database; distance-vector routers exchange reachability/cost with neighbors and derive routes iteratively. Award partial credit for accurate comparison.
15. **3 points:** Any two well-explained controls, e.g. isolate sensors in VLANs/segments to constrain lateral movement; unique credentials and secure onboarding to prevent default/shared access; signed updates and inventory for patching and lifecycle; restrict outbound access to reduce command-and-control exposure. Award 1.5 per control and rationale.

## Part C

16. **7.5 points:** Strong answer establishes scope and avoids uncontrolled changes, then checks (a) local addressing, mask, gateway, and VLAN; (b) DNS resolution and resolver configuration; (c) route/path to the site by IP and gateway/firewall policy; (d) TCP reachability to the service port; (e) TLS/certificate or HTTP response and server health; and compares with a working host or logs. It explains what success/failure at each step localizes. Award up to 1.5 points for each of five coherent checks and interpretation.

17. **7.5 points:** Strong design separates staff, guest, and sensor traffic; applies identity-based access and least privilege; restricts guest/sensor reachability; monitors AP/controller and network telemetry; plans radio coverage/capacity from client density and interference; inventories devices, secures onboarding, and schedules updates/end-of-life. It names a trade-off (e.g. stronger isolation increases policy complexity) and validates through coverage/load testing, access-control tests, and operational monitoring. Award up to 5 points for coherent controls, 1 point for trade-off, and 1.5 for testable validation.
