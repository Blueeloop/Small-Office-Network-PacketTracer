# Verification Evidence

Add these screenshots to this folder after building the lab in Packet Tracer. Do not claim the lab is verified until the matching `.pkt` file and screenshots are present.

| Filename | What it must show |
|---|---|
| `01-staff-ipconfig.png` | Staff PC `ipconfig` output with a `192.168.10.x` address, gateway `192.168.10.1`. |
| `02-guest-ipconfig.png` | Guest laptop/PC `ipconfig` output with a `192.168.20.x` address, gateway `192.168.20.1`. |
| `03-cross-vlan-ping.png` | Staff PC successfully pinging a guest address, or guest PC successfully pinging a staff address. |
| `04-switch-status.png` | S1 output of `show vlan brief` and `show interfaces trunk` in the same screenshot if practical. |
| `05-router-route.png` | R1 output of `show ip route` showing connected VLAN 10 and VLAN 20 networks through the subinterfaces. |
| `06-wireless-association.png` | Guest laptop associated with `Guest-WiFi`, with WPA2-PSK settings or a successful connection state visible. |

Optional additional evidence:

- R1 `show ip dhcp binding` showing leases in both VLAN subnets.
- `tracert` output showing the local gateway as the first hop for inter-VLAN traffic.
