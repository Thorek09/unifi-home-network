# Network architecture (proposed, not yet validated)

```text
Existing home router / LAN (192.168.50.0/24)
           |
      Proxmox vmbr0
           |
   OPNsense VM 101 (WAN)
   OPNsense VM 101 (LAN: 192.168.1.1/24)
           |
      Proxmox vmbr1 (initially isolated)
           +---- UniFi CT 100 (planned 192.168.1.10)
           |
      [future physical LAN NIC uplink]
           |
      Aruba managed PoE switch
           +---- UniFi access points
           +---- IP cameras --> standalone NVR
```

The existing home network and Proxmox management should remain accessible if the OPNsense VM is off. A bridge with no physical port is a valid isolated virtual switch. Connecting vmbr1 to a physical NIC is a later, deliberate change.

## Design questions
- Confirm whether OPNsense will eventually replace the home router or stay behind it.
- Identify actual NIC interface names, link speeds, and port-to-cable mapping.
- Select management, trusted, guest and camera VLAN IDs/subnets.
- Confirm NVR software and whether cameras are UniFi Protect or standard RTSP/ONVIF devices.
- Confirm switch model, PoE budget, trunk configuration and uplinks.

**Note:** UniFi Network manages supported UniFi devices, not Aruba switch configuration. UniFi Protect cannot simply be installed as a normal supported service on generic Proxmox hardware.
