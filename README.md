# UniFi Dream Router 7 (UDR7) Configuration

This repository documents the complete configuration of a UniFi Dream Router 7,
from first power-on to advanced VLAN segmentation, Wi-Fi networks, and guest access.

## Hardware
- UniFi Dream Router 7 (UDR7)
- UniFi Access Points (U6 / U7 series)

## Software
- UniFi OS (latest stable)
- UniFi Network Application

## Network Goals
- Secure segmented network using VLANs
- Separate Staff, IoT, Guest, and Management networks
- WPA3 Wi-Fi where supported
- Guest isolation and captive portal (optional)

## Quick Start
1. Power up UDR7
2. Complete UniFi OS setup
3. Apply VLANs
4. Configure Wi-Fi & APs
5. Enable Guest Network

# Initial Setup – UDR7

## Power & Adoption
1. Power on UDR7
2. Connect WAN to ISP modem
3. Browse to https://unifi.ui.com
4. Sign in or create UniFi account
5. Adopt UDR7

## System Settings
- Device Name: UDR7-MAIN
- Country & Timezone
- Auto-update: Enabled (Stable channel)

## Management Access
- Disable cloud remote access if not required
- Enable local recovery account

# Network Design

## VLAN Overview

| VLAN | Name        | Subnet            | Purpose            |
|-----:|-------------|-------------------|--------------------|
| 1    | LAN         | 192.168.1.0/24    | Default / Mgmt     |
| 10   | STAFF       | 192.168.10.0/24   | Employees          |
| 20   | IOT         | 192.168.20.0/24   | Cameras, IoT       |
| 30   | GUEST       | 192.168.30.0/24   | Guest Wi-Fi        |

## Routing
- Inter-VLAN routing via UDR7
- Firewall rules restrict lateral movement

# VLAN Configuration

## Create Networks
UniFi Network → Settings → Networks → Create New

### STAFF VLAN
- Name: STAFF
- VLAN ID: 10
- Gateway: 192.168.10.1
- DHCP: Enabled

### IOT VLAN
- Name: IOT
- VLAN ID: 20
- Gateway: 192.168.20.1
- DHCP: Enabled
- Multicast DNS: Enabled (if needed)

### GUEST VLAN
- Name: GUEST
- VLAN ID: 30
- Gateway: 192.168.30.1
- DHCP: Enabled

# Wi-Fi & Access Points

## SSIDs

### Staff Wi-Fi
- Name: Office-Staff
- Security: WPA2/WPA3
- Network: STAFF
- Fast Roaming: Enabled

### IoT Wi-Fi
- Name: Office-IOT
- Security: WPA2
- Network: IOT
- Client Isolation: Enabled

### Guest Wi-Fi
- Name: Office-Guest
- Security: Open / WPA2
- Network: GUEST

# Guest Network

## Guest Policy
- Enable Guest Network
- Apply bandwidth limits
  - Download: 10 Mbps
  - Upload: 5 Mbps

## Isolation
- Block access to:
  - LAN
  - STAFF
  - IOT
- Internet only

## Optional
- Captive Portal
- Voucher-based access

# Firewall & Security

## Rules (Top to Bottom)

1. Allow Established & Related
2. Allow STAFF → Internet
3. Allow IOT → Internet
4. Block IOT → LAN
5. Block GUEST → All Internal
6. Allow GUEST → Internet

## Additional Security
- IDS/IPS: Enabled (Balanced)
- Block Malicious IPs: Enabled
- Geo-IP Filtering (optional)

# Troubleshooting

## Common Issues
- Devices not getting IP → Check VLAN assignment
- Wi-Fi connects but no internet → Firewall rules
- WhatsApp / VoIP issues → Disable SIP ALG & enable MSS clamping

## Logs
- UniFi Network → Insights → Client History
