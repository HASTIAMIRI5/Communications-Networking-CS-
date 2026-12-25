# Combined Course Summary

Computer networking enables independent devices to exchange data through connected links and shared protocols. The course develops a layered mental model for understanding how information travels, where it can fail, and which architectural choices meet performance and security needs.

## From bits to applications

At the physical layer, bits are represented as electrical, optical, or radio signals over media with finite capacity. Attenuation, interference, noise, and distance affect achievable rates. At the data-link layer, devices frame data for a local link, use link addresses, share the medium, and detect many accidental errors. Switches learn MAC addresses and forward frames within VLANs; wireless links use contention and acknowledgements suited to shared radio conditions.

The network layer provides logical addressing and forwarding across interconnected networks. IP offers best-effort delivery, while routers choose next hops using prefix-based forwarding tables. IPv4 and IPv6 have different address sizes and related control mechanisms. Routing protocols exchange reachability information within or between administrative domains; their policies and convergence characteristics matter. Congestion management spans network resources and end-host behavior.

The transport layer connects application processes. TCP offers a reliable ordered byte stream and uses flow control to respect receiver capacity and congestion control to respond to path conditions. UDP offers datagrams with fewer built-in guarantees, leaving application-specific behavior to the endpoints. RPC and other distributed interfaces must account for delay, partial failure, retries, serialization, and idempotency.

Session, presentation, and application concerns include maintaining state, encoding data, compressing, encrypting, and defining useful services. In Internet architectures, many session and presentation functions are implemented in application protocols and libraries. DNS supports name resolution; HTTP supports web exchanges; TLS protects data in transit when configured and validated correctly. Management tools such as SNMP provide observability and control, while firewalls, IDS/IPS, access controls, segmentation, patching, and incident response form complementary security layers.

## Design and operational reasoning

A sound network design starts with requirements: users, traffic, coverage, capacity, availability, budget, regulatory constraints, and threat model. Select topology and media to suit distance and environment. Plan address prefixes and segmentation, document routing and trust boundaries, and select transport and application protocols according to service needs. Measure latency, jitter, loss, throughput, and availability rather than relying on a single headline data rate.

Troubleshooting should proceed from observed symptoms and scope. Check power, physical links, signal quality, interface state, addressing, VLAN membership, routes, DNS, transport connectivity, and application behavior. Compare against a baseline and make controlled changes. Logs and alerts provide evidence but require context. A successful ping only verifies a limited path and protocol at one moment; it does not prove that a particular service is functioning.

## Modern architectures

SDN makes control more programmable and can coordinate forwarding behavior. NFV implements network functions in software. CDNs distribute eligible content toward users; IoT brings constrained and long-lived devices into network environments; cellular systems provide mobile wide-area access. These approaches can work together, but each introduces operational, performance, and security trade-offs. Secure onboarding, lifecycle updates, least privilege, segmentation, resilient design, and clear ownership should be planned from the outset.

The central lesson is to reason across layers without treating them as isolated silos. Standards and protocols make interoperation possible, while measurement, documentation, and security controls make networks reliable and maintainable.
