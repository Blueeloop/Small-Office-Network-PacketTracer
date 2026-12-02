# Packet Tracer Build Guide

Use this guide to build the topology represented by the configuration files in `configs/` and capture the evidence listed in `verification/README.md`.

## Devices

Add these devices to a blank Packet Tracer workspace:

| Device | Model | Label | Quantity |
|---|---|---|---:|
| Router | ISR4331 or 2911 | R1 | 1 |
| Switch | 2960-24TT | S1 | 1 |
| PC | PC-PT | Staff-PC1, Staff-PC2 | 2 |
| Wireless AP | AccessPoint-PT or Wireless Router in AP mode | Guest-AP | 1 |
| Wireless host | Laptop-PT | Guest-Laptop | 1 |

## Cabling

Use Copper Straight-Through for every connection.

| From | To | Interface notes |
|---|---|---|
| R1 G0/0/1 | S1 G0/1 | Trunk uplink |
| S1 Fa0/1 | Staff-PC1 FastEthernet0 | Staff VLAN 10 |
| S1 Fa0/2 | Staff-PC2 FastEthernet0 | Staff VLAN 10 |
| S1 Fa0/11 | Guest-AP Ethernet | Guest VLAN 20 |

If a device model uses different interface names, adjust the port references in `configs/switch-s1.txt` and `configs/router-r1.txt` to match.

## Switch configuration

Open S1 CLI and paste:

```text
enable
configure terminal
hostname S1
no ip domain-lookup
vlan 10
 name STAFF
vlan 20
 name GUEST
interface FastEthernet0/1
 description Staff PC
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
interface FastEthernet0/2
 description Staff PC
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
interface FastEthernet0/11
 description Guest AP or Guest PC
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
interface GigabitEthernet0/1
 description Trunk to R1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
end
write memory
```

## Router configuration

Open R1 CLI and paste:

```text
enable
configure terminal
hostname R1
no ip domain-lookup
service password-encryption
interface GigabitEthernet0/0/1
 description Trunk to S1
 no shutdown
interface GigabitEthernet0/0/1.10
 description Staff VLAN gateway
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface GigabitEthernet0/0/1.20
 description Guest VLAN gateway
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
ip dhcp excluded-address 192.168.10.1 192.168.10.49
ip dhcp excluded-address 192.168.20.1 192.168.20.49
ip dhcp pool STAFF
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
ip dhcp pool GUEST
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 8.8.8.8
end
write memory
```

If `G0/0/1` is not present on your router model, use the first available routed interface and update the subinterface configuration accordingly.

## Guest wireless configuration

Configure Guest-AP with:

- SSID: `Guest-WiFi`
- SSID broadcast: enabled
- Security mode: WPA2-PSK
- Passphrase: `GuestNet!2026`
- Wired uplink: connected to S1 Fa0/11, which is an access port in VLAN 20

Associate Guest-Laptop with `Guest-WiFi` using the passphrase above. In Packet Tracer, wait for the AP and laptop link indicators to turn green before testing DHCP.

## DHCP and connectivity verification

On Staff-PC1:

```text
ipconfig /renew
ipconfig
ping 192.168.10.1
ping 192.168.20.50
tracert 192.168.20.50
```

On Guest-Laptop or a wired guest PC:

```text
ipconfig /renew
ipconfig
ping 192.168.20.1
ping 192.168.10.50
tracert 192.168.10.50
```

On R1:

```text
show ip interface brief
show ip dhcp binding
show ip route
```

On S1:

```text
show vlan brief
show interfaces trunk
```

## Save the lab

- Save the Packet Tracer file as `topology/office-network.pkt`.
- Capture screenshots into `verification/` using the filenames in `verification/README.md`.
- Only after those artifacts exist should the README describe the lab as built and verified.
