# RAM capacity verification

Photo dated 2026-11-29 shows a Corsair module label reading **CMV32GX4M2A2666C16** (check exact characters against physical label). This model designates a 32 GB kit of **2 x 16 GB DDR4-2666 CL16** modules, not a 32 GB module.

Previous inventory was user-reported 4 x 32 GB = 128 GB. If all four modules match this photographed kit, installed memory is likely **4 x 16 GB = 64 GB**. **Do not treat this as confirmed until Proxmox/BIOS reports actual capacity.**

## Verify

On Proxmox host: `free -h` for total usable RAM; `dmidecode -t memory` for individual DIMM sizes and part numbers (may require root). Avoid publishing serial numbers from output.

Update README and STATUS after verification.
