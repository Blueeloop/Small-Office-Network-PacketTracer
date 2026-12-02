# Topology

## Logical design

- **R1** performs inter-VLAN routing using router-on-a-stick.
- **S1** provides Layer 2 segmentation with VLAN 10 (Staff) and VLAN 20 (Guest).
- A single trunk carries tagged VLAN traffic between S1 and R1.
- Guest wireless clients connect through an access point placed on a VLAN 20 access port.

## Port plan

| Device | Interface | Mode | VLAN | Connected to | Notes |
|---|---|---|---:|---|---|
| R1 | G0/0/1 | Trunk parent | 10,20 | S1 G0/1 | Physical interface up, no IP |
| R1 | G0/0/1.10 | 802.1Q subinterface | 10 | VLAN 10 gateway | 192.168.10.1/24 |
| R1 | G0/0/1.20 | 802.1Q subinterface | 20 | VLAN 20 gateway | 192.168.20.1/24 |
| S1 | G0/1 | Trunk | 10,20 | R1 G0/0/1 | `switchport mode trunk` |
| S1 | Fa0/1 | Access | 10 | Staff PC1 | End-user port |
| S1 | Fa0/2 | Access | 10 | Staff PC2 | End-user port |
| S1 | Fa0/11 | Access | 20 | Guest AP / Guest PC | Guest segment |

## VLAN plan

| VLAN ID | Name | Subnet | Gateway |
|---:|---|---|---|
| 10 | STAFF | 192.168.10.0/24 | 192.168.10.1 |
| 20 | GUEST | 192.168.20.0/24 | 192.168.20.1 |
