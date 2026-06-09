# Proxmox Installation

## Hardware

- Lenovo ThinkCentre M910q
- Intel i7-7700T
- 16 GB RAM
- 500 GB SSD

## Installation Notes

- Downloaded Proxmox VE ISO
- Created bootable USB drive using Rufus
- Booted from USB drive
- Configured static IP 192.168.1.50
- Connected via Ethernet
- Installed Proxmox VE
- Updated Proxmox to most recent version with `apt update`, `apt full upgrade -y`

## Issues Encountered

- Hardware Acceleration KVM (Kernal-based Virtual Machine) was originally disabled, had to re-enable Intel Virtualization Technology (VT-x) and Intel VT-d in BIOS

## Lessons Learned

- Proxmox works best over Ethernet
- Static IP simplifies management and prevents future issues regarding DHCP
- BIOS virtualization settings need to be updated to prevent performance issues
