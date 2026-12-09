# Cisco CCNA v7.0 – Final Practical Skills Assessments (PTSA)

Capstone end-to-end network builds and Packet Tracer Skills Assessments (**PTSA / SBA**) completed at the conclusion of each module in the **Cisco Networking Academy CCNA v7.0** curriculum. Unlike single-topic exercises, each capstone lab requires designing an addressing scheme, cabling physical/logical topologies, hardening network devices, configuring routing/switching/security services from scratch, and validating full end-to-end connectivity.

---

## 📂 Capstone Practical Exams by Module

| Module | Final Skills Assessment | Folder | End-to-End Configuration Scope |
| :--- | :--- | :--- | :--- |
| **CCNA 1 (ITN)** | Introduction to Networks – Final PT Skills Assessment | [CCNA 1](./CCNA%201) | Physical rack cabling, IPv4 VLSM subnetting, IPv6 addressing, router/switch baseline hardening, SSH remote access, unused port shutdown, and host connectivity verification. |
| **CCNA 2 (SRWE)** | Switching, Routing & Wireless Essentials – Final PT Skills Assessment | [CCNA 2](./CCNA%202) | 802.1Q VLANs & trunks, Router-on-a-Stick Inter-VLAN routing (IPv4/IPv6), LACP EtherChannel, DHCPv4 pools, Port Security, and Layer 2 switch hardening. |
| **CCNA 3 (ENSA)** | Enterprise Networking, Security & Automation – Final PT Skills Assessment | [CCNA 3](./CCNA%203) | Single-Area OSPFv2 routing, Standard & Extended IPv4 ACLs (VTY & traffic filtering), Dynamic NAT/PAT overload, SSH hardening, and end-to-end verification. |

---

## 🛠️ Integrated Skills Demonstrated

### 1. CCNA 1 — Network Design & Device Hardening (ITN)
- **Topology & Addressing:** Structured cabling, VLSM IPv4 subnet calculation from host requirements, and dual-stack IPv4/IPv6 host/interface assignment.
- **IOS Security Baseline:** Encrypted `enable secret`, console/VTY line security, password encryption (`service password-encryption`), MOTD banners, SSHv2 with RSA-1024 keys, and disabling unused switch ports.

### 2. CCNA 2 — Switched Infrastructure & Redundancy (SRWE)
- **VLANs & Inter-VLAN Routing:** Multi-switch VLAN segmentation, 802.1Q trunking with dedicated native VLANs, and Router-on-a-Stick subinterface routing for both IPv4 and IPv6.
- **Link Aggregation & Services:** Active LACP EtherChannel port-channels, router-based DHCPv4 address pools with excluded ranges, and MAC-based Port Security.

### 3. CCNA 3 — Enterprise Routing, Perimeter Security & NAT (ENSA)
- **Dynamic Routing:** Single-Area OSPFv2 (`area 0`) neighbor adjacencies, Router ID configuration, and network advertisements.
- **Access Control & Address Translation:** Named Standard ACLs protecting VTY lines, Extended ACLs restricting application traffic, and NAT/PAT (`overload`) enabling internal private subnets to reach external networks.

---

## ⚠️ Note on Repository Structure

Each directory (`CCNA 1`, `CCNA 2`, `CCNA 3`) contains the Packet Tracer `.pkt` build, addressing tables, and supporting documentation for its respective final practical exam.

---

**Author:** Elmer C.  
**GitHub:** [ElmerCIBS](https://github.com/ElmerCIBS)
