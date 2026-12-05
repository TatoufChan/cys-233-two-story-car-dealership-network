# Fundamentals of Communications — Two-Story Car Dealership Network

Collaborative academic project completed and defended for **CYS 233: Fundamentals of Communication and Networking** (September – November 2026), designing and simulating a segmented network for a two-story car dealership in Cisco Packet Tracer.


### Team & Role
Completed as a four-member student team; contributed to network architecture design, IP addressing/subnetting, device configuration, service testing, and project documentation/defense.

### Architecture & Key Features
- **Core Backbone (`R-Core`, `SW-Core`):** Interconnects floor segments and routes traffic between network zones.
- **First Floor (Sales & Customer Service):** Wired workstations, IP phones (`IP-Phone-Sales`, `IP-Phone-Customer Service`), shared printer, and wireless access (`AP-Floor1`).
- **Second Floor (Management, Finance, HR & IT):** Departmental endpoints, IP phones (`IP-Phone-Mgmt`, `IP-Phone-Finance`), shared printer, wireless access (`AP-Floor2`), and centralized server (`Server-1`).
- **Services & Verification:** Configured segmented addressing, internal VoIP calling, wireless connectivity, and centralized server access, verified via connectivity tests (`ping`) and web service access.

### Topology Preview
![Network Topology Preview](IMG_2440.png)

*Note: Original simulation source files (`.pkt`) are kept private.*