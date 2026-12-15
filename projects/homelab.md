# HomeLab | Infrastructure and networking

Two related projects: a simulated small-business network to practice segmentation and a working home lab for my development workflow. The Packet Tracer topology is a simulation, not a diagram of my home network.

## Secure Multi-VLAN Small Business Network

### Secure Multi-VLAN Small Business Network

A segmented multi-VLAN small office network design using a Cisco 2911 router and 3560 multilayer switch.

Includes:
- Inter-VLAN routing using SVIs
- DHCP relay from a centralized server
- NAT overload at the router edge
- ACL-based segmentation (Admin, Office, Server, IoT, Guest, Management)
- Cisco device hardening for secure management

**[Download Full PDF](../Secure%20Multi%20VLAN%20Small%20Business%20Network%20-%20Jacob%20Lau.pdf)**

<img width="770" height="481" alt="スクリーンショット 2025-11-20 030904" src="https://github.com/user-attachments/assets/73554d2b-6e61-48a7-81c2-e3ac7db13d94" />

## Agent Hub

[Agent Hub case study](agent-hub.md): An Ubuntu VM hosts isolated workers. I use the hub to track assignments, verify results, and control what ships. Remote access goes through a private VPN.

[HomeLab repository](https://github.com/soup-systems/HomeLab)

## Current topology

```mermaid
flowchart LR
    A["Explicitly approved VPN peers"] --> B["WireGuard on VPS"]
    B --> C["Private access to home lab"]
    C --> D["Windows host / Ubuntu agent VM"]
    C --> E["Pi-hole DNS"]
    D --> F["Agent Hub and isolated workers"]
```

This is a logical view, not the real endpoint or peer list. Peer approval is manual; access policy and onboarding can be refined later.

## Three-month objectives

- Use the spare Pi to observe VPN last handshakes, device uptime, and network performance. Monitoring only for now; no automatic restarts.
- Bring up the new physical host with three separate VMs for Agent Hub, NAS, and local inference. Verify existing agent and phone-testing workflows before retiring the current setup. Keep these services private.
- Plan a separate public edge on the VPS for a Minecraft server and possibly a portfolio site. Route only the intentionally public service traffic there; do not expose administration or the private VMs.
