# HomeLab | Development infrastructure

My working home infrastructure for developing and testing software. The diagrams show my HomeLab, separate from the simulated [Networking coursework](networking.md).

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

### Packet Tracer topology

![Packet Tracer diagram showing the home LAN, ISP CGNAT, internet, WireGuard VPS, and remote clients](assets/homelab-topology.png)

This layout shows the underlying network paths. WireGuard runs over those paths, with the VPS as its hub. The bare-metal VM host is marked as planned.

## Anise | Read-only monitoring

Anise is a Raspberry Pi dashboard for checking LAN and VPN services without changing them. Overview shows reachability, DNS, and HTTP results at a glance. Diagnostics shows recent checks, latency, and packet loss for a selected service.

![Anise Overview with network and service health](assets/anise-overview.png)

![Anise Diagnostics with latency history and packet loss](assets/anise-diagnostics.png)

## Three-month objectives

- [x] **Deploy Anise on the spare Pi.** The read-only dashboard is live, with service health, VPN peer visibility, and network diagnostics. No automatic restarts.
- [ ] Bring up the new physical host with three separate VMs for Agent Hub, NAS, and local inference. Verify existing agent and phone-testing workflows before retiring the current setup. Keep these services private.
- [ ] Plan a separate public edge on the VPS for a Minecraft server and possibly a portfolio site. Route only the intentionally public service traffic there; do not expose administration or the private VMs.
