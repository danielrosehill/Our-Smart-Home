You are helping the user document their MCP (Model Context Protocol) server configuration for their smart home. This helps agents self-configure their MCP connections.

## Prerequisites

Check if `wiki/mcp/` exists. If not, tell the user to run `/setup-wiki` first.

## Process

### Step 1: MCP Overview

Ask the user:
- Do they use an MCP aggregator like MetaMCP? If so:
  - Where is it running? (device, IP, port)
  - What's the endpoint URL? (e.g., `http://192.168.1.10:3006/sse`)
- If they don't use MCP yet, briefly explain: "MCP lets AI agents connect to your home services through a standardized protocol. You can bundle multiple tools behind one endpoint with an aggregator like MetaMCP, or run individual MCP servers per service."

### Step 2: Bundled Tools (if using aggregator)

For each tool bundled in the aggregator, collect:
- **Tool name** (as it appears in MCP, e.g., `home-assistant`, `traccar`)
- **Backing service** (which service it connects to)
- **Capabilities** (what the agent can do through this tool — e.g., "device control, state queries, automation triggers")
- **Auth** (how the MCP server authenticates with the backing service)

### Step 3: Standalone MCP Servers

Ask if they have any MCP servers running independently (not through an aggregator):
- **Server name**
- **Endpoint URL**
- **Purpose** (what it does)
- **Auth method**

### Step 4: Agent Connection Instructions

Ask the user how they want agents to connect:
- Should the agent add the MCP endpoint as a user-level server?
- Are there any auth tokens or API keys the agent needs?
- Are there per-agent or per-session restrictions?

### Step 5: Generate Documents

Create `wiki/mcp/overview.md`:

```markdown
# MCP Configuration

> How AI agents connect to home services via MCP.
> Last updated: YYYY-MM-DD

## Aggregator

| Field | Value |
|-------|-------|
| Software | {MetaMCP / other} |
| Host | `{hostname}` (`{IP}`) |
| Endpoint | `{URL}` |
| Protocol | {SSE / Streamable HTTP} |

## Bundled Tools

| Tool Name | Service | Capabilities | Auth |
|-----------|---------|-------------|------|
| ... | ... | ... | ... |

## Standalone MCP Servers

| Server | Endpoint | Purpose | Auth |
|--------|----------|---------|------|
| ... | ... | ... | ... |

## Agent Connection Instructions

{Step-by-step instructions for connecting a new agent to the MCP endpoint}
```

If there are many tools, also create individual files in `wiki/mcp/` for complex ones.

### Step 6: Update Index

Add MCP documentation to `wiki/README.md`.

### Step 7: Confirm

Show the user the generated docs and ask them to verify. Offer to commit and push.
