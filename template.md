# Smart Home Agent Wiki — Template

> **Instructions**: Copy this file, replace the placeholder values with your actual setup, and delete any sections that don't apply. Keep the heading structure intact — agents use it to navigate.

---

## Household

- **Location**: City, Country (Timezone)
- **Residents**: Names/roles (e.g., "Daniel — admin", "Partner — user")
- **Pets**: Type, name, relevant needs (e.g., feeding schedule)
- **Languages spoken**: Primary language(s) for notifications and voice assistants

---

## LAN IP Map

> Assign static IPs and document them here. This is the single source of truth for what lives where on your network. Agents use this to resolve services and troubleshoot connectivity.

| IP Address | Hostname | Device | Role | OS / Firmware |
|------------|----------|--------|------|---------------|
| `192.168.1.1` | `gateway` | OPNsense box | Firewall / router | OPNsense 25.x |
| `192.168.1.2` | `switch-main` | Managed switch | Core network switch | — |
| `192.168.1.10` | `homeserver` | Home server | Docker host, services | Ubuntu / Proxmox |
| `192.168.1.11` | `nas` | NAS (Synology/TrueNAS) | Storage, backups, media | DSM / TrueNAS |
| `192.168.1.20` | `ha` | Home server (container) | Home Assistant | HAOS / Docker |
| `192.168.1.30` | `traccar` | Home server (container) | GPS/vehicle tracking | Traccar |
| `192.168.1.40` | `pi-living` | Raspberry Pi | Music streaming (living room) | Raspberry Pi OS |
| `192.168.1.41` | `pi-bedroom` | Raspberry Pi | Music streaming (bedroom) | Raspberry Pi OS |
| `192.168.1.42` | `pi-kitchen` | Raspberry Pi | Music streaming (kitchen) | Raspberry Pi OS |
| `192.168.1.50` | `pihole` | Home server (container) | DNS ad-blocking | Pi-hole |
| `192.168.1.100-199` | — | DHCP range | Dynamic clients | — |

> **Tip**: Keep this table updated when adding devices. If your OPNsense hands out static leases via DHCP, mirror those assignments here.

---

## Network

- **Firewall/Router**: OPNsense at `192.168.1.1`, admin panel at `https://192.168.1.1`
- **Subnet**: `192.168.1.0/24`
- **DNS**: Pi-hole at `192.168.1.50` (or OPNsense Unbound)
- **VPN**: WireGuard / OpenVPN via OPNsense (if configured)
- **Wi-Fi SSIDs**: `HomeNet` (main), `IoT` (isolated VLAN for smart devices)
- **VLANs** (if applicable): e.g., VLAN 10 — trusted, VLAN 20 — IoT, VLAN 30 — guest

---

## Services

> List each service your household runs. For each, include its IP from the LAN map above, external DNS (if any), what it does, and whether it has an API or MCP server.

### OPNsense

- **Purpose**: Firewall, router, DHCP, VPN, traffic shaping
- **Internal**: `https://192.168.1.1`
- **API**: REST API (key + secret auth)
- **Notes**: Manages VLANs, port forwarding, static DHCP leases

### Home Assistant

- **Purpose**: Central hub — automations, device control, dashboards
- **Internal**: `http://192.168.1.20:8123`
- **External**: `https://ha.yourdomain.com`
- **MCP**: `http://192.168.1.20:8123/mcp` (if using HA MCP integration)
- **Key automations**: Brief list (e.g., "Lights off at midnight", "AC on when temp > 28C")
- **Notes**: Any quirks or important context

### NAS

- **Purpose**: File storage, backups, media library
- **Internal**: `http://192.168.1.11:5000` (admin), SMB/NFS shares
- **Shares**: List key shares and mount points (e.g., `/media`, `/backups`, `/photos`)
- **Notes**: Backup schedule, RAID config, who has access

### Traccar

- **Purpose**: GPS tracking for vehicles and personal devices
- **Internal**: `http://192.168.1.30:8082`
- **External**: `https://traccar.yourdomain.com` (if exposed)
- **API**: REST API at `/api`
- **Tracked devices**: List vehicles/devices and their tracker hardware
- **Notes**: Geofence alerts, notification rules

### Music Streaming (Raspberry Pis)

- **Purpose**: Whole-home audio via Raspberry Pis running a streaming client
- **Software**: Snapcast / Shairport-Sync / Mopidy / other
- **Devices**:
  - `pi-living` (`192.168.1.40`) — Living room speaker
  - `pi-bedroom` (`192.168.1.41`) — Bedroom speaker
  - `pi-kitchen` (`192.168.1.42`) — Kitchen speaker
- **Source**: Describe the audio source (e.g., Mopidy on homeserver, Spotify Connect, Airplay)
- **Notes**: How to group zones, volume control method

### Chore Tracker (e.g., Donetick, Grocy)

- **Purpose**: Household task/chore management
- **Internal**: `http://192.168.1.10:port`
- **API**: Endpoint and auth method
- **Notes**: How chores are assigned, frequency

### Other Services

> Add more as needed. Common examples:
> - **Surveillance** (Frigate, Zoneminder)
> - **Reverse proxy** (Nginx Proxy Manager, Caddy, Traefik)
> - **Monitoring** (Grafana, Uptime Kuma)
> - **Grocery/meal planning** (Grocy, Mealie)
> - **Media server** (Jellyfin, Plex)

---

## Devices

> List smart devices grouped by room. Include protocol (Zigbee, Z-Wave, Wi-Fi, Matter) where relevant.

### Living Room

| Device | Type | Protocol | Notes |
|--------|------|----------|-------|
| | | | |

### Bedroom

| Device | Type | Protocol | Notes |
|--------|------|----------|-------|
| | | | |

### Kitchen

| Device | Type | Protocol | Notes |
|--------|------|----------|-------|
| | | | |

### Other Rooms / Outdoor

| Device | Type | Protocol | Notes |
|--------|------|----------|-------|
| | | | |

---

## Routines & Schedules

> Describe recurring patterns the agent should know about. These help agents give better suggestions and avoid disrupting household rhythms.

- **Morning** (approx. time): What happens (e.g., lights on, coffee machine, news briefing)
- **Workday**: Typical schedule, who's home when
- **Evening**: Wind-down routines (e.g., dim lights, lock doors)
- **Night**: Security mode, quiet hours
- **Weekend**: Any differences from weekdays
- **Shabbat / holidays** (if applicable): Special automation rules

---

## Household Rules & Preferences

> Things an agent should always respect. Be explicit — agents don't infer social norms.

- Example: "Never turn off the office AC during work hours (9–18)"
- Example: "Don't send notifications between 23:00–07:00 unless it's a security alert"
- Example: "Always confirm before making purchases or changing thermostat schedule"
- Example: "Prefer energy-saving mode when nobody is home"

---

## MCP Tooling

> Describe the MCP setup so agents can self-configure their connections.

### Aggregator

- **Tool**: MetaMCP (or alternative)
- **Endpoint**: `http://192.168.1.10:port/sse`
- **How to add**: Add as a user-level MCP server in your agent's MCP config

### Bundled Tools

| Tool Name | Service | Capabilities |
|-----------|---------|-------------|
| `home-assistant` | Home Assistant | Device control, automations, state queries |
| `chore-tracker` | Donetick | Task CRUD, assignment, completion |
| `traccar` | Traccar | Vehicle location, geofences, trip history |

### Standalone MCP Servers

| Server | Endpoint | Purpose |
|--------|----------|---------|
| | | |

---

## Agent Onboarding Checklist

When onboarding a new agent, ask it to:

- [ ] Read this entire wiki
- [ ] Save household context (LAN map, services, rules) to its persistent memory
- [ ] Connect to the MCP endpoint(s) listed above
- [ ] Confirm it can reach key services (e.g., query Home Assistant state)
- [ ] Acknowledge the household rules and preferences
