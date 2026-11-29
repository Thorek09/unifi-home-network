# UniFi Home Network Lab

A staged home-network build using Proxmox VE, OPNsense, UniFi Network, an Aruba managed PoE switch, and a separate camera recording machine.

> **Status:** Lab / not live. The inventory and configuration below are based on earlier notes and photos; items marked *verify* are not yet confirmed operational.

## Current environment

- Host: repurposed AMD gaming PC, Ryzen 7 5700G (8 cores / 16 threads), 4 x 32 GB DDR4 (128 GB)
- Motherboard: ASUS TUF Gaming AM4 (exact model to verify)
- Network card: HPE 562T (physical installation shown; interface mapping to verify)
- GPU: NVIDIA GTX 650 (potentially removable)
- Hypervisor: Proxmox VE (screenshot showed 9.2.2)
- CT 100: UniFi Network controller (created; installation and operation to verify)
- VM 101: OPNsense (installation progressed; successful disk boot and interfaces to verify)
- Switch: Aruba managed PoE (exact model and PoE budget to verify)
- Camera system: planned separate physical NVR; software and storage TBD

## Lab network plan

| Component | Planned address or connection | Status |
| --- | --- | --- |
| Existing home LAN | 192.168.50.0/24 | Existing |
| Proxmox management | 192.168.50.59:8006 | Seen in screenshot; verify current |
| vmbr0 | Existing home LAN / OPNsense WAN | Earlier configuration; verify |
| vmbr1 | Isolated lab LAN | Earlier configuration; verify |
| OPNsense lab gateway | 192.168.1.1/24 | Planned |
| UniFi CT 100 | 192.168.1.10/24 | Planned; verify assignment |
| Aruba PoE switch | Lab LAN uplink | Not yet configured |

Keep Proxmox management accessible independently of OPNsense while testing. OPNsense WAN on a private home subnet is a temporary lab design; confirm WAN private-network blocking and routing settings before expecting connectivity.

## Roadmap

1. Inventory and confirm physical ports, disks, switch model and cabling.
2. Verify Proxmox management, storage and backups.
3. Verify CT 100 UniFi installation and connectivity.
4. Complete/verify VM 101 OPNsense boot and interface assignment.
5. Map NIC ports to Proxmox bridges without disrupting host access.
6. Configure Aruba switch and VLANs.
7. Adopt UniFi APs and configure wireless networks.
8. Set up separate camera NVR and camera VLAN.
9. Validate isolation, failover/recovery, backups, then deploy.

See [project status](docs/STATUS.md), [network design](docs/NETWORK.md), and [work checklist](docs/TASKS.md).

## Safety

Never commit passwords, tokens, private keys, full firewall backups containing secrets, or public-facing access details. Review screenshots and exported configurations before publishing. This repository should remain private while the lab is being developed.
