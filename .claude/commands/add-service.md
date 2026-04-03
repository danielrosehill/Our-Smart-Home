You are helping the user document a service running on their home network. Each service gets its own file in `wiki/services/`.

## Prerequisites

Check if `wiki/services/` exists. If not, tell the user to run `/setup-wiki` first.

## Process

### Step 1: Identify the Service

Ask the user:
- What service are they documenting? (e.g., Home Assistant, Jellyfin, Traccar, Grafana, Pi-hole)
- What software/version is it running?

### Step 2: Gather Details

For the service, collect:
- **Purpose**: What does it do in the household? (1-2 sentences)
- **Host**: Where does it run? (which device from the LAN map — IP and hostname)
- **Internal URL**: IP:port for LAN access
- **External URL**: Public domain (if exposed externally)
- **Auth method**: How do users/agents authenticate? (API key, token, OAuth, basic auth, none)
- **API**: Does it have a REST/GraphQL/WebSocket API? Endpoint?
- **MCP**: Does it have or could it have an MCP server? Endpoint?
- **Key features/automations**: What are the important things it does? (e.g., for HA: "lights off at midnight, AC on when temp > 28C")
- **Dependencies**: Does it depend on other services? (e.g., "uses Pi-hole for DNS")
- **Notes**: Any quirks, known issues, or important context

### Step 3: Generate the Document

Create `wiki/services/{service-name}.md` (lowercase, hyphenated) with:

```markdown
# {Service Name}

> {One-line purpose}

## Details

| Field | Value |
|-------|-------|
| Software | {name} {version} |
| Host | `{hostname}` (`{IP}`) |
| Internal URL | `http://{IP}:{port}` |
| External URL | `https://{domain}` (or "LAN only") |
| Auth | {method} |
| API | {endpoint or "None"} |
| MCP | {endpoint or "Not configured"} |

## What It Does

{Expanded description of purpose and key features}

## Key Automations / Config

{Bullet list of important automations, schedules, or configuration notes}

## Dependencies

{List of other services this depends on, with references to their wiki pages}

## Notes

{Quirks, known issues, important context}
```

### Step 4: Update Index

Add the new service to `wiki/README.md` under a Services section.

### Step 5: Confirm

Show the user the generated file and ask them to verify. Offer to add another service (`/add-service` again) or commit and push.

## Batch Mode

If the user says they want to add multiple services at once, collect brief details for all of them first, then generate all files together before asking for review.
