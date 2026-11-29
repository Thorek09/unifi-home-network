# Project status — 2026-11-29

**Overall:** Pre-deployment lab. Not live.

## Confirmed from user and photos
- AMD Ryzen 7 5700G CPU; 4 x 32 GB RAM (128 GB).
- Proxmox web UI shown with CT 100 (unifi-controller) and VM 101 (OPNsense).
- HPE 562T network adapter and Aruba switch pictured.
- Camera recording is intended for a separate standalone machine.

## Historical progress (previous AI transcript; verify on next session)
- Proxmox management address was 192.168.50.59 on the existing 192.168.50.0/24 home LAN.
- Planned isolated 192.168.1.0/24 network on vmbr1.
- OPNsense VM creation and installation wizard reached the installation phase.
- VM startup had intermittent issues; prior AI proposed several speculative fixes.
- UniFi controller container created; software installation not independently confirmed.

## First checks when resuming
1. Can the host be reached at its management address?
2. Does OPNsense VM 101 boot from its virtual disk and show WAN/LAN interfaces?
3. Is UniFi actually installed and running in CT 100, and which bridge is it on?
4. What NIC names and bridge port mappings are shown in Proxmox?
5. What exact Aruba model, physical port connections and PoE budget are available?
6. What disks are installed and where will backups live?

Record changes and outcomes in this file as work progresses.
