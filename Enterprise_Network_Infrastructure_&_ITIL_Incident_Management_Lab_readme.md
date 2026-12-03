# Enterprise Network Infrastructure & ITIL Incident Management Lab

An end-to-end simulation integrating **Cisco Enterprise Routing & Switching (Cisco Packet Tracer)** with **ITIL Incident Management Workflows (ServiceNow PDI)**. This project demonstrates real-world Network Operations Center (NOC) and L1/L2 Network Engineering capabilities—from network segmentation and bottom-up OSI troubleshooting to SLA/OLA tracking, severity classification, and structured escalation.

---

## 🎯 Business Problem & Operational Value

Enterprise networks suffer significant financial and productivity losses during unplanned outages. This lab addresses four core operational challenges faced by managed service providers and enterprise NOC teams:

1. **Broadcast Containment & Departmental Isolation:** Segmented HR, IT, and Server infrastructure into isolated VLANs (`10`, `20`, `30`) to eliminate unnecessary broadcast traffic and enforce Layer 2 boundaries.
2. **Reduced Mean Time to Resolve (MTTR):** Enforced structured bottom-up OSI troubleshooting (`ipconfig` $\rightarrow$ `ping` $\rightarrow$ `tracert` $\rightarrow$ `netstat`) to separate local Layer 2 switch health from Layer 3 routing faults before escalating.
3. **Contractual SLA & OLA Protection:** Applied ServiceNow's automated Impact $\times$ Urgency Priority Matrix to ensure multi-department core outages (**P1 Critical**) receive immediate escalation over single-endpoint issues (**P3 Moderate**).
4. **Auditability & Problem Management:** Documented exact diagnostic outputs, root causes, and CLI remediation steps inside incident records to build an operational knowledge base.

---

## 🏗️ Network Architecture & Topology

The lab simulates a multi-department enterprise branch connected via a **Router-on-a-Stick** architecture:

* **Core Routing (`Core-Router` - Cisco 2911):**
  * Subinterfaces configured with 802.1Q encapsulation (`Gig0/0.10`, `Gig0/0.20`, `Gig0/0.30`) acting as default gateways.
  * Router-based DHCP pools (`HR_POOL`, `IT_POOL`) with excluded gateway ranges.
* **Access Switching (`Dept-Switch` - Cisco 2960):**
  * Access ports assigned to **VLAN 10 (HR)**, **VLAN 20 (IT)**, and **VLAN 30 (Servers)**.
  * Uplink port configured as an **802.1Q Trunk** carrying tagged VLAN traffic to `Core-Router`.
* **Network Services (`Server-VLAN 30`):**
  * Static IP addressing hosting internal DNS (`intranet.corp.local`) and web services.

| VLAN ID | Department | Subnet | Default Gateway | IP Assignment |
| :--- | :--- | :--- | :--- | :--- |
| **VLAN 10** | Human Resources (HR) | `192.168.10.0/24` | `192.168.10.1` | DHCP (`HR_POOL`) |
| **VLAN 20** | Information Technology (IT) | `192.168.20.0/24` | `192.168.20.1` | DHCP (`IT_POOL`) |
| **VLAN 30** | Core Servers | `192.168.30.0/24` | `192.168.30.1` | Static (`192.168.30.10`) |

---

## 🛠️ Simulated Outage Scenarios & ITSM Workflows

### Scenario A: Core Router Uplink Failure (P1 Critical — Escalated L1 $\rightarrow$ L2)
* **Symptom:** Users across both HR (`VLAN 10`) and IT (`VLAN 20`) lost access to `intranet.corp.local` and inter-VLAN resources simultaneously.
* **L1 Triage & Diagnostics:**
  * Verified local Layer 2 switch connectivity by pinging same-VLAN peers (Success).
  * Pinged default gateways (`192.168.10.1` / `192.168.20.1`) and ran `tracert` (Timed out at first hop).
  * Confirmed local switch health and isolated the fault to the Layer 3 core uplink.
* **ServiceNow ITIL Execution:**
  * Logged Incident with **High Impact** + **High Urgency** = **P1 Critical**.
  * Attached terminal triage outputs (`ipconfig /all`, `tracert`) to Work Notes and escalated from `Service Desk` (L1) to the `Network` group (L2), triggering both customer SLA and internal Network Group OLA timers.
* **L2 Resolution & Verification:**
  * Identified `Gig0/0` administrative shutdown on `Core-Router`, restored interface via `no shutdown`, verified inter-VLAN routing and DNS resolution, and closed ticket under `Resolved - Permanent Fix Applied`.

### Scenario B: Endpoint Gateway Misconfiguration (P3 Moderate — Resolved at L1)
* **Symptom:** Single workstation (`HR-PC2`) reported inability to reach the corporate intranet while adjacent HR endpoints remained operational.
* **L1 Triage & Diagnostics:**
  * Executed `ipconfig /all` on `HR-PC2` and identified an incorrect static default gateway configuration outside the `192.168.10.0/24` gateway (`192.168.10.1`).
* **ServiceNow ITIL Execution:**
  * Classified as **Medium Impact** + **Medium Urgency** = **P3 Moderate** (single-user impact).
* **L1 Resolution & Verification:**
  * Restored `HR-PC2` interface to dynamic DHCP allocation (`HR_POOL`), verified valid lease acquisition (`192.168.10.x`), confirmed `ping intranet.corp.local`, and resolved at L1 without escalation.

---

## 📂 Suggested Repository Structure

```text
enterprise-network-itil-lab/
├── README.md                          # Project overview, topology, and incident case studies
├── topology/
│   ├── enterprise_lab.pkt             # Cisco Packet Tracer simulation file
│   └── network_diagram.png            # Exported logical topology screenshot
├── configs/
│   ├── core_router_running_config.txt # Cisco 2911 subinterfaces, 802.1Q, & DHCP config
│   └── dept_switch_running_config.txt # Cisco 2960 VLAN database & trunk port config
└── servicenow_evidence/
    ├── P1_core_uplink_incident.png    # ServiceNow P1 ticket, SLA/OLA tracking & work notes
    └── P3_gateway_misconfig.png       # ServiceNow P3 L1 resolution & closure code
```

---

## 🚀 Key Technical Competencies Demonstrated

* **Routing & Switching:** VLAN Segmentation, 802.1Q Trunking, Router-on-a-Stick Inter-VLAN Routing, Cisco IOS CLI.
* **Network Services & Diagnostics:** DHCP Pool Administration, Internal DNS Resolution, ICMP, `ipconfig`, `ping`, `tracert`, `netstat`.
* **ITSM & NOC Operations:** ServiceNow Incident Management, ITIL Severity/Priority Matrix, SLA & OLA Tracking, L1-to-L2 Escalation Handoffs, Root Cause Documentation.