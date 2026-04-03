You are helping the user document their smart home devices — IoT devices, sensors, switches, lights, etc. organized by room.

## Prerequisites

Check if `wiki/devices/` exists. If not, tell the user to run `/setup-wiki` first.

## Process

### Step 1: Pick a Room

Ask the user which room they want to document. If they want to do their whole house, go room by room.

### Step 2: List Devices

For each room, collect every smart device:
- **Device name** (e.g., "Desk lamp", "Motion sensor")
- **Type** (light, switch, sensor, thermostat, camera, speaker, lock, blind, plug, etc.)
- **Brand/Model** (if known)
- **Protocol** (Zigbee, Z-Wave, Wi-Fi, Matter, Thread, Bluetooth, IR)
- **Hub** (what controls it — Home Assistant, Hubitat, direct Wi-Fi, etc.)
- **Notes** (anything important — "flaky connection", "needs firmware update", "used for presence detection")

Prompt by device type to jog memory:
- "Any smart lights or light switches?"
- "Motion or door/window sensors?"
- "Thermostats or climate controls?"
- "Smart plugs or power monitoring?"
- "Cameras?"
- "Speakers or voice assistants?"
- "Smart locks?"
- "Blinds or curtain controllers?"
- "Anything else smart in this room?"

### Step 3: Generate the Document

Create `wiki/devices/{room-name}.md` (lowercase, hyphenated) with:

```markdown
# {Room Name} — Smart Devices

> Last updated: YYYY-MM-DD

| Device | Type | Brand/Model | Protocol | Hub | Notes |
|--------|------|-------------|----------|-----|-------|
| ... | ... | ... | ... | ... | ... |
```

### Step 4: Continue or Finish

Ask if they want to document another room. If yes, repeat. If no:
- Update `wiki/README.md` with links to all device files
- Offer to commit and push

## Batch Mode

If the user pastes a big list or a Home Assistant entity export, parse it intelligently and organize by room. Ask for confirmation before writing.
