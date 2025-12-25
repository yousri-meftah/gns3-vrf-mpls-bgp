# TP — VRF VPN over MPLS (OSPF + LDP + MP-BGP VPNv4) on GNS3 (AS 700)

This lab implements **L3VPN (VRF-based VPN)** over an **IP/MPLS** operator core:
- Provider core routing with **OSPF**
- Label distribution with **MPLS LDP**
- VPN route exchange with **MP-BGP (vpnv4)**
- Customer edge routing with **RIP (inside VRF)**

Based on the provided TP statement and topology.  
(See `docs/TP_VRF_BGP_MPLS.pdf`)

---

## Topology

The topology contains:
- Provider core (AS 700): **P1, P2**
- Provider edge: **PE1, PE2**
- Customer edge: **CE1, CE2**
- Two VPCs: **PC1, PC2**

The diagram is available in the TP PDF (page 2).  
![topology](docs/topology.PNG)

---

## Prerequisites

- **GNS3 >= 2.2.20**
- Cisco router images: **6 routers (C7200 or C3600)**
- 2 VPCs (PC1, PC2)
- IP addressing is given in the topology / configs

---

## IP plan (from provided configs)

### PCs
- **PC1**: `192.168.1.2/24`, GW `192.168.1.1`
- **PC2**: `192.168.2.2/24`, GW `192.168.2.1`

(Commands in `configs/`)

---

## Objectives (what you will configure)

1. Configure interfaces on CE/PE/P routers
2. Verify interfaces (`show ip interface brief`)
3. Configure **OSPF** in the provider core (PE1/PE2/P1/P2)
4. Configure **RIP** on customer/edge side (CE1/CE2 and inside VRF on PE1/PE2)
5. Enable **MPLS + LDP** in the core
6. Establish **MP-BGP VPNv4** between PE1 and PE2
7. Create **VRF** and bind CE-facing interfaces to VRF
8. Verify labels, neighbors, vpnv4 routes, and end-to-end ping

These match the TP checklist (see PDF page 3).  

---

## Lab Steps (high level)

### 1) Configure all interfaces
Configure all router interfaces according to the topology.

### 2) Provider core routing (OSPF)
Enable OSPF in the provider core (PE1, PE2, P1, P2).

### 3) Customer routing (RIP)
Enable RIP on CE1 and CE2 for LAN + CE-PE link.

### 4) Enable MPLS + LDP in the core
Enable CEF + MPLS on provider core links.  
Useful verification:
- `show mpls interfaces`
- `show mpls ldp neighbor`
- `show mpls ldp discovery`

### 5) Create VRF and bind CE-facing interfaces
Create VRF on PE1 and PE2 (example: `ce1`) with RD/RT, then apply:
- `ip vrf forwarding ce1` on CE-facing interface

### 6) RIP inside VRF + redistribute into BGP
Run RIP in the VRF address-family, then redistribute RIP into BGP in:
- `address-family ipv4 vrf ce1`

### 7) MP-BGP VPNv4 between PE1 and PE2
Configure iBGP in AS 700 between PE loopbacks and activate vpnv4:
- `address-family vpnv4`
- `send-community extended`

Verification:
- `show ip bgp vpnv4 all summary`
- `show ip bgp vpnv4 vrf ce1`

### 8) End-to-end test
From **PC1**, ping **PC2** (and reverse).  
If all is correct, you should have VPN connectivity through the MPLS core.

---

## Verification commands (quick checklist)

- Interfaces:
  - `show ip interface brief`

- OSPF:
  - `show ip ospf neighbor`
  - `show ip route`

- MPLS/LDP:
  - `show mpls interfaces`
  - `show mpls ldp neighbor`
  - `show mpls ldp discovery`
  - `show mpls ldp bindings`

- BGP VPNv4:
  - `show ip bgp vpnv4 all summary`
  - `show ip bgp vpnv4 vrf ce1`

- VRF routing table:
  - `show ip route vrf ce1`

---


## Notes / common issues

- Make sure **MPLS is enabled on all core-facing interfaces** (PE↔P, P↔P).
- MP-BGP vpnv4 typically uses **PE loopbacks** as update-source.
- When binding an interface to a VRF (`ip vrf forwarding ...`), you must re-apply the IP address.
- If PC1 ↔ PC2 ping fails, verify:
  - VRF routes exist: `show ip route vrf ce1`
  - vpnv4 routes are exchanged
  - LDP neighbors are up

    
