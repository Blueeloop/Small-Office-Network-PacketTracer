# Verification

## Configuration checks

### Switch

```text
S1# show vlan brief
S1# show interfaces trunk
S1# show running-config
```

Expected:

- VLAN 10 and VLAN 20 exist with correct names.
- G0/1 is trunking and allows VLANs 10 and 20.
- Access ports are assigned to the intended VLAN.

### Router

```text
R1# show ip interface brief
R1# show running-config
R1# show ip dhcp binding
R1# show ip dhcp pool
```

Expected:

- Subinterfaces are up/up with the correct gateway addresses.
- DHCP bindings appear for staff and guest clients.
- Both pools have active leases after client requests.

## Connectivity tests

From a Staff VLAN host:

```text
C:\> ipconfig /renew
C:\> ping 192.168.10.1
C:\> ping 192.168.20.50
C:\> tracert 192.168.20.50
```

From a Guest VLAN host:

```text
C:\> ipconfig /renew
C:\> ping 192.168.20.1
C:\> ping 192.168.10.50
C:\> tracert 192.168.10.50
```

Expected:

- DHCP assigns an address in the correct subnet.
- Default gateway ping succeeds.
- Inter-VLAN ping succeeds through R1.
- Traceroute shows the local VLAN gateway as the first hop.

## Wireless test

- Connect a guest device to `Guest-WiFi`.
- Authenticate with the WPA2-PSK passphrase.
- Confirm the client receives a 192.168.20.x/24 address.
- Confirm the client can reach 192.168.20.1 and, if permitted by lab policy, 192.168.10.x hosts.
