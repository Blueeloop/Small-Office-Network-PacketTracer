# Small Office Network Lab

A Cisco Packet Tracer lab that models a small office network with segmented staff and guest traffic, inter-VLAN routing, dynamic addressing, and secured guest wireless access.

## Overview

The design uses two VLANs connected through an 802.1Q trunk to a router-on-a-stick configuration. A router provides default gateways and DHCP pools for both networks, while an access point delivers WPA2-PSK guest Wi-Fi on the guest VLAN.

## Objectives

- Segment office users and guests into separate VLANs.
- Route traffic between VLANs through a single router interface.
- Provide automatic IP addressing with DHCP pools.
- Offer guest wireless access secured with WPA2-PSK.
- Verify connectivity with ICMP and path tracing.

## Topology

```text
                [ISP/Cloud - optional]
                         |
                    G0/0/0 (DHCP/NAT optional)
                     [Router R1]
                    G0/0/1.10 192.168.10.1/24
                    G0/0/1.20 192.168.20.1/24
                         |
                    G0/0/1 trunk (802.1Q)
                         |
                     [Switch S1]
              -------------------------
              |                       |
        Fa0/1-10 access          Fa0/11 access
          VLAN 10 Staff           VLAN 20 Guest
              |                       |
        [Staff PCs]            [Guest AP / Guest PC]
```

## Addressing

| Segment | VLAN | Subnet | Gateway | DHCP Pool | Purpose |
|---|---:|---|---|---|---|
| Staff | 10 | 192.168.10.0/24 | 192.168.10.1 | 192.168.10.50-192.168.10.200 | Wired office users |
| Guest | 20 | 192.168.20.0/24 | 192.168.20.1 | 192.168.20.50-192.168.20.200 | Guest wired/wireless users |

## Key configuration areas

- **Switch S1**: VLAN creation, access ports, and an 802.1Q trunk uplink.
- **Router R1**: subinterfaces for VLAN 10 and VLAN 20, `dot1Q` encapsulation, and separate DHCP pools.
- **Guest AP**: SSID broadcast for guest access, WPA2-PSK authentication, and guest VLAN association.
- **Verification**: `ping`, `traceroute`, DHCP lease checks, and VLAN/trunk inspection commands.

## Repository contents

| Path | Purpose |
|---|---|
| `configs/router-r1.txt` | Router-on-a-stick, DHCP, and interface configuration. |
| `configs/switch-s1.txt` | VLAN, access port, and trunk configuration. |
| `configs/guest-ap.txt` | Guest wireless configuration reference. |
| `topology/topology.md` | Logical topology and port plan. |
| `docs/packet-tracer-build-guide.md` | Step-by-step build, configuration, and verification workflow. |
| `verification/verification.md` | Expected verification commands and outcomes. |
| `verification/README.md` | Required screenshot evidence and filenames. |
| `docs/design-notes.md` | Design decisions and assumptions. |

## Verification

The lab is considered working when:

- Staff and guest hosts receive addresses from the correct DHCP pool.
- Hosts can ping their default gateway.
- A staff host can reach a guest host through router-on-a-stick routing.
- `traceroute` shows the local gateway as the first hop for inter-VLAN traffic.
- Guest wireless clients authenticate using WPA2-PSK and receive a VLAN 20 address.

## Assumptions

- This repository contains the lab design, configuration references, build guide, and verification checklist. Add `topology/office-network.pkt` and the screenshots listed in `verification/README.md` when the Packet Tracer lab is built.
- Interface names follow a common ISR/Catalyst Packet Tracer layout and may need adjustment for a different device model.
- The guest network is logically separated by VLAN; production deployments should also add ACLs or firewall rules to restrict guest access to internal resources.
