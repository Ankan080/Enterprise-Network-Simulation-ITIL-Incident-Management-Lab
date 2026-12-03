# Enterprise Network Simulation & ITIL Incident Management Lab

An end-to-end enterprise campus network simulation and IT Service Management (ITSM) incident workflow built using **Cisco Packet Tracer** and **ServiceNow (PDI)**. This project demonstrates Layer 2/Layer 3 network segmentation, inter-VLAN routing, core infrastructure services, structured CLI troubleshooting, and ITIL-aligned P1–P4 incident triage and SLA tracking.

---

## Architecture & Lab Topology

The simulated enterprise network models a multi-department corporate branch connected through a hierarchical switching and routing topology:

* **Core Routing Layer:** Cisco 2911 Integrated Services Router handling Inter-VLAN Routing (Router-on-a-Stick via 802.1Q subinterfaces) and default gateway services.
* **Access Switching Layer:** Cisco 2960 Catalyst Switch enforcing logical department isolation across multiple VLANs and trunk uplinks.
* **Network Segmentation:**
  * `VLAN 10` — Administration & Management (`192.168.10.0/24`)
  * `VLAN 20` — Engineering & Operations (`192.168.20.0/24`)
  * `VLAN 30` — Guest / General Access (`192.168.30.0/24`)
* **Core Infrastructure Services:** Dedicated internal servers providing centralized **DHCP** IP lease allocation and **DNS** name resolution across subnets.

---

## Repository Structure

```text
Enterprise-Network-Simulation-ITIL-Incident-Management-Lab/
├── topology/
│   └── enterprise_network_lab.pkt        # Cisco Packet Tracer simulation file
├── configs/
│   ├── core_router_running_config.txt    # Cisco 2911 IOS configuration
│   └── dept_switch_running_config.txt    # Cisco 2960 IOS configuration
├── docs/
│   ├── troubleshooting_runbook.md        # Layer 1–3 diagnostic & CLI procedures
│   └── itil_incident_workflows.md        # ServiceNow P1–P4 triage & SLA matrix
└── README.md
