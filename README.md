# Small Lab Setup
Segmented home network lab with VLANS, a zone based firewall, and documented troubleshooting. Built for Network+ study
# Home Network Lab: Phase 1

A segmented home network that doubles as a lab for CompTIA Network+ (N10-009) study. It covers VLAN design, a zone-based firewall, multi-SSID Wi-Fi, per-device policies, and documented troubleshooting.

> **Sanitized for publication.** IP addresses are example values that preserve the real design. Provider, SSID, and device-identifying details have been removed or generalized.

**Status:** ✅ Done · 🔮 Planned

## Contents

1. [Hardware](#1-hardware)
2. [Topology](#2-topology)
3. [WAN](#3-wan)
4. [VLAN and IP plan](#4-vlan-and-ip-plan)
5. [Wireless](#5-wireless)
6. [Zone-based firewall](#6-zone-based-firewall)
7. [Access policies and filtering](#7-access-policies-and-filtering)
8. [Troubleshooting highlights](#8-troubleshooting-highlights)
9. [Build log](#9-build-log)
10. [Network+ objective mapping](#10-network-objective-mapping)
11. [Roadmap](#11-roadmap)

---

## 1. Hardware

| Role | Device | Notes |
|---|---|---|
| ISP demarc | Fiber ONT | Converts the fiber signal to Ethernet. ISP equipment and responsibility |
| Gateway / firewall | UniFi Cloud Gateway Ultra | Routing, zone-based firewall, DHCP, DNS, IDS/IPS, UniFi controller |
| Access point | UniFi U7 Lite | Wi-Fi 7, dual-band (2.4 / 5 GHz), ceiling-mounted |
| PoE injector | 30W PoE+ (802.3at) | Headroom above the AP's ~13W peak draw |
| Structured cabling | 8-port Cat6 data module | Wall jacks terminated, left unpatched until wired clients are needed |

The ISP-supplied router was removed. The gateway connects directly to the ONT.

---

## 2. Topology

```mermaid
flowchart TD
    FIBER[ISP fiber line] --> ONT[ONT<br/>demarc point]
    ONT -->|WAN · CGNAT| GW[Gateway / Firewall<br/>LAN 172.16.1.1]
    GW -->|Trunk| POE[PoE+ Injector]
    POE -->|Data + power| AP[Access Point]
    GW -.->|LAN ports available| PANEL[Cat6 Data Module<br/>unpatched]
    AP -.->|Trusted SSID| T[Trusted · VLAN 10]
    AP -.->|Managed SSID| M[Managed · VLAN 20]
    AP -.->|IoT SSID| I[IoT · VLAN 30]
```

---

## 3. WAN

| Item | Detail |
|---|---|
| Connection | ONT directly to the gateway's WAN port, so there is no double NAT inside the home |
| Address type | CGNAT (100.64.0.0/10, RFC 6598). The ISP shares public IPv4 addresses across customers |
| Impact | Outbound traffic works normally. Inbound IPv4 port forwarding is not possible |
| Options if inbound access is needed | Request a public IP, use IPv6, or use an outbound-initiated overlay VPN |

---

## 4. VLAN and IP plan

Scheme: `172.16.<VLAN ID>.0/24`. The third octet matches the VLAN ID, so an address identifies its segment at a glance.

| VLAN ID | Name | Subnet | Gateway | Status |
|---|---|---|---|---|
| 1 | Default / Management | 172.16.1.0/24 | 172.16.1.1 | ✅ |
| 10 | Trusted | 172.16.10.0/24 | 172.16.10.1 | ✅ |
| 20 | Managed | 172.16.20.0/24 | 172.16.20.1 | ✅ |
| 30 | IoT | 172.16.30.0/24 | 172.16.30.1 | ✅ |
| 40 | Guest | 172.16.40.0/24 | 172.16.40.1 | 🔮 |
| 50 | Lab | 172.16.50.0/24 | 172.16.50.1 | 🔮 |

**Design decisions**

- **Default subnet changed:** the gateway auto-selected a common `192.168.x.0/24` range. Moving off it keeps internal addresses clearly distinct from ISP equipment and avoids overlap.
- **DHCP:** ranges are managed by the gateway per network. Reservations are used where a policy must always target the same device.
- **Local domain:** `home.arpa` (RFC 8375) instead of `.local`, which conflicts with mDNS.

---

## 5. Wireless

| SSID purpose | VLAN | Status |
|---|---|---|
| Trusted | 10 | ✅ |
| Managed | 20 | ✅ |
| IoT | 30 | ✅ |
| Guest | 40 | 🔮 |

- Each SSID maps to its own VLAN, so one access point serves every segment over a trunk link.
- The security mode for each SSID was chosen around client compatibility, since some IoT devices don't support WPA3.
- Channel and channel width were tuned on both radios using Wi-Fi scan results.

---

## 6. Zone-based firewall

Networks are grouped into zones, and policy is set between zones instead of rule by rule for each network.

| Zone | Networks |
|---|---|
| Internal | Default, Trusted |
| Managed (custom) | Managed |
| IoT (custom) | IoT |
| Hotspot (built-in) | Reserved for the future Guest network |
| External | Internet |

**Policy matrix**

| From → To | Action | Source |
|---|---|---|
| Managed → Internal | Block | Default |
| IoT → Internal | Block | Default |
| Managed ↔ IoT | Block | Default |
| Managed / IoT → External | Allow | Default |
| Internal → IoT | Allow | Custom policy |
| IoT → Internal (return traffic) | Allow established/related | Created with the custom policy |

mDNS is enabled for Trusted and IoT so casting and device discovery work across the VLAN boundary.

**Validation plan**

Results will be added as each test is run.

| Test | Expected result |
|---|---|
| Trusted device casts to an IoT TV | Works |
| Trusted device pings an IoT device | Replies |
| Managed device pings a Trusted device | Fails |
| IoT device initiates a connection to Trusted | Blocked |
| Every network reaches the internet | Works |

---

## 7. Access policies and filtering

| Control | Implementation |
|---|---|
| Consistent device identity | Rotating private MAC addresses disabled on managed devices, so policies keep matching |
| Device grouping | Managed devices grouped into one policy object |
| Scheduled access | Time-based internet policy applied to the group |
| Application control | Layer 7 category blocking, toggled as needed |
| Content filtering | Applied at the network level |

**Ad blocking:** the gateway offers DNS-based ad blocking per network. DNS filtering can't remove ads served from the same domain as the content, such as YouTube ads.

---

## 8. Troubleshooting highlights

### Laptop connects to Wi-Fi, then drops within seconds

- **Symptom:** a macOS laptop associated with the main SSID and then dropped. A phone on the same SSID worked.
- **Isolation:** wired connection worked → phone hotspot worked → a new, clean SSID worked. That ruled out the laptop's hardware and the WAN, and pointed to the SSID configuration.
- **Evidence:** macOS Wireless Diagnostics reported a LAN connectivity failure. The laptop associated but couldn't reach the gateway.
- **Fix:** rebuilt the SSID from a clean baseline.
- **Lesson:** after many configuration changes, return to a known-good state and change one variable at a time.

### Every wall jack shows "no link"

- **Cause:** the runs were punched down on the data module, but its front ports weren't patched to an active device.
- **Lesson:** "no link" is a Layer 1 problem. An APIPA address (169.254.x.x) means the link is up but DHCP failed.

### "Incorrect password" with the correct password

- **Cause:** the SSID was WPA3-only and the TV didn't support it.
- **Fix:** used a security mode the client supports.
- **Lesson:** a client's error message can point to the wrong cause.

### Internet outage after removing the ISP router

- **Evidence:** the ONT's service lights were off, and those don't depend on customer equipment.
- **Fix:** the ISP diagnosed and repaired an ONT fault.
- **Lesson:** knowing where the demarcation point sits shows who owns the problem.

---

## 9. Build log

| Date | Change | Outcome / lesson |
|---|---|---|
| 2026-12-03 | Planned cable runs | Measured the actual path and added 3–5 ft of slack |
| 2026-12-06 | Tested wall jacks | "No link" traced to unpatched ports |
| 2026-12-08 | Mounted the AP and cabled AP → PoE → gateway | Central ceiling position for coverage |
| 2026-12-08 | Changed the default subnet | Brief loss of management access until DHCP leases renewed |
| 2026-12-08 | Connected a TV | WPA3 compatibility issue identified |
| 2026-12-08 | Removed the ISP router | ONT fault found and escalated to the ISP |
| 2026-12-09 | Connected the gateway directly to the repaired ONT | Identified CGNAT from the WAN address range |
| 2026-12-09 | Created VLANs and mapped SSIDs | Laptop Wi-Fi issue isolated and resolved |
| 2026-12-10 | Configured the zone-based firewall | Custom zones, Trusted → IoT policy, mDNS |
| 2026-12-11 | AP stopped responding | Recovered with a PoE power cycle. Confirmed the power budget was sufficient |
| 2026-12-12 to 12-18 | Configured access policies | Device grouping, schedules, app and content filtering |
| 2026-12-18 | Final tuning | Radios tuned, test SSIDs removed, wiring finalized |

---

## 10. Network+ objective mapping

| Concept from this build | N10-009 domain |
|---|---|
| Subnetting, RFC 1918 ranges, CGNAT range, APIPA | 1.0 Networking Concepts |
| VLANs, trunk vs. access, native VLAN | 2.0 Network Implementation |
| NAT and double NAT | 2.0 Network Implementation |
| SSIDs, WPA2/WPA3, channels, channel width | 2.0 Network Implementation |
| Structured cabling, punch-down, demarcation point | 2.0 Network Implementation |
| DHCP scopes and reservations, DNS | 3.0 Network Operations |
| Documentation: topology, IP plan, build log | 3.0 Network Operations |
| Segmentation, firewall zones, content filtering | 4.0 Network Security |
| Troubleshooting methodology, PoE power budget, Wi-Fi issues | 5.0 Network Troubleshooting |

---

## 11. Roadmap

- 🔮 **Validation:** run the firewall test plan and publish the results
- 🔮 **Guest network:** isolated guest SSID in the Hotspot zone
- 🔮 **Wired clients:** managed switch at the panel, with port mirroring for Wireshark
- 🔮 **Phase 2:** Pi-hole or AdGuard Home, Wi-Fi heatmap, a hand-terminated Cat6 cable (T568B), and packet captures of DHCP DORA and blocked inter-VLAN traffic
- 🔮 **Phase 3:** Proxmox mini PC on the Lab VLAN for security tooling (SIEM, IDS, vulnerable VMs)
