# Design Notes

## Design decisions

- **Router-on-a-stick** keeps the lab simple and demonstrates 802.1Q inter-VLAN routing with one physical router uplink.
- **Separate DHCP pools** ensure each VLAN receives the correct default gateway and subnet.
- **WPA2-PSK guest Wi-Fi** provides basic wireless protection appropriate for a small lab; enterprise deployments would use WPA2/WPA3-Enterprise with centralized authentication.
- **Small address reservations** (`.1-.49` excluded) leave room for static infrastructure addresses.

## Security considerations

- Add ACLs to prevent guest devices from reaching staff resources if isolation is required.
- Change default device passwords and disable unused services before production use.
- Use a dedicated management VLAN for network infrastructure.
- Replace PSK guest authentication with individual credentials for stronger accountability.

## Possible extensions

- Add NAT overload and a simulated ISP connection.
- Add ACLs for guest-to-staff isolation.
- Add a DHCP snooping and port-security hardening lab.
- Include the Packet Tracer `.pkt` file and screenshots in `topology/`.
