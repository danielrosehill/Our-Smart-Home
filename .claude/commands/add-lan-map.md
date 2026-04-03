You are helping the user document their LAN IP map — the single source of truth for every device on their home network.

## Prerequisites

Check if `wiki/` exists. If not, tell the user to run `/setup-wiki` first.

## Process

### Step 1: Network Basics

Ask the user:
- What is their LAN subnet? (e.g., `192.168.1.0/24`, `10.0.0.0/24`)
- Do they use VLANs? If so, list each VLAN with its subnet, name, and purpose.
- What DHCP range is reserved for dynamic clients?

### Step 2: Static IP Devices

Walk through device categories one at a time to build the table. For each device collect:
- **IP address**
- **Hostname**
- **Device type** (server, NAS, Pi, VM, container, AP, switch, etc.)
- **Role** (what it does)
- **OS / Firmware** (if known)

Prompt by category to jog memory:
1. "Network infrastructure — router/firewall, switches, access points?"
2. "Servers — home server, Proxmox host, Docker host?"
3. "Storage — NAS, backup targets?"
4. "Single-board computers — Raspberry Pis, Orange Pis?"
5. "Smart home hubs — Home Assistant, Hubitat, Zigbee coordinators?"
6. "Containers or VMs with static IPs?"
7. "Printers, cameras, or other IP devices?"
8. "Anything else with a static lease?"

### Step 3: Generate the Document

Write `wiki/lan-map.md` with:

```markdown
# LAN IP Map

> Source of truth for all static IP assignments on the home network.
> Last updated: YYYY-MM-DD

## Network Overview

- **Subnet**: ...
- **DHCP Range**: ...
- **VLANs**: (if applicable)

## IP Assignments

| IP Address | Hostname | Device | Role | OS / Firmware | VLAN |
|------------|----------|--------|------|---------------|------|
| ... | ... | ... | ... | ... | ... |
```

Sort the table by IP address. Group by VLAN if they use VLANs.

### Step 4: Cross-Reference

- If `wiki/home-profile.md` exists and has a LAN map section, note that `wiki/lan-map.md` is now the authoritative version and offer to update the profile to reference it.
- Update `wiki/README.md` to reflect the new document.

### Step 5: Confirm

Show the user the completed table and ask them to verify. Offer to commit and push when confirmed.
