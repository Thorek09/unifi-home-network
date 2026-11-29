# Work checklist

## Phase 1 — Validate current lab
- [ ] Confirm Proxmox access and version
- [ ] Record exact motherboard, RAM detection and storage inventory
- [ ] Record physical NIC names and port mappings
- [ ] Confirm OPNsense VM 101 boots from disk
- [ ] Verify OPNsense WAN and LAN interface assignments
- [ ] Confirm UniFi CT 100 software installed and accessible
- [ ] Capture a safe backup/snapshot baseline

## Phase 2 — Switching and segmentation
- [ ] Identify Aruba model and PoE budget
- [ ] Plan VLAN IDs, subnets, DHCP scopes and firewall policy
- [ ] Configure uplink and switch access/trunk ports
- [ ] Test LAN connectivity without losing Proxmox management

## Phase 3 — Wi-Fi and cameras
- [ ] Adopt UniFi access points
- [ ] Configure trusted and guest SSIDs
- [ ] Choose camera NVR software and storage retention target
- [ ] Configure camera VLAN and recording
- [ ] Test isolation and remote access policy

## Phase 4 — Deployment
- [ ] Verify firewall and DNS
- [ ] Test backup and recovery
- [ ] Document cabling and network diagrams
- [ ] Schedule cutover and rollback plan
- [ ] Mark production readiness
