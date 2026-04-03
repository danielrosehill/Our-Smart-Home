[![Part of the Claude Code Repos Index](https://img.shields.io/badge/Claude%20Code%20Repos-Index-blue?style=flat-square&logo=github)](https://github.com/danielrosehill/Claude-Code-Repos-Index)

# Our Smart Home — Agent Onboarding Wiki

## The Problem

Smart homes *can* be great — so long as the technology actually helps manage a busy household. Too often, it becomes a distraction, time-suck, and a chore (see: Home Assistant).

The bigger issue: every time you use a new AI tool or switch devices, you lose all the context about your home setup. You end up re-explaining your network, your services, your household rules — over and over.

## The Solution

Create a lightweight, agent-readable wiki that lives on your home network. When you onboard a new AI agent (Claude, ChatGPT, etc.), point it here. The agent reads your setup, connects to your tools via MCP, and saves the context into its own memory system.

**One wiki. Any agent. Instant onboarding.**

## How It Works

```
┌─────────────────────────────────────┐
│         Home Server / NAS           │
│                                     │
│  ┌─────────────┐  ┌──────────────┐  │
│  │  Agent Wiki  │  │   MetaMCP    │  │
│  │  (this repo) │  │  (tool hub)  │  │
│  └──────┬──────┘  └──────┬───────┘  │
│         │                │          │
└─────────┼────────────────┼──────────┘
          │                │
    Agent reads       Agent connects
    context docs      to home tools
          │                │
          ▼                ▼
   ┌──────────────────────────┐
   │     AI Agent Session     │
   │  (any device, any tool)  │
   └──────────────────────────┘
```

## Setup

### 1. Deploy the Wiki

Host this repo on your home server and serve it at a memorable URL:

- **Internal**: `http://192.168.x.x:port` or `http://agentwiki.local`
- **External** (optional): `https://agentwiki.yourdomain.com`

Any static file server works — nginx, Caddy, a simple Python HTTP server, or even a private GitHub/Gitea repo.

### 2. Fill Out the Template

You have two options:

**Option A — Interactive wizard (recommended)**: If you use [Claude Code](https://docs.anthropic.com/en/docs/claude-code), run the `/init` slash command from this repo. It walks you through an interactive onboarding — asking about your network, devices, services, and household — and generates a completed wiki file for you.

**Option B — Modular setup**: Run `/setup-wiki` to create a structured `wiki/` directory, then use individual commands to populate each section:

| Command | What it does |
|---------|-------------|
| `/setup-wiki` | Creates the wiki directory structure |
| `/add-lan-map` | Documents your LAN IP map |
| `/add-service` | Adds a service doc (run once per service) |
| `/add-mcp` | Documents MCP server configuration |
| `/add-devices` | Documents smart devices by room |
| `/add-household` | Documents routines, rules, and preferences |

**Option C — Manual**: Copy [`template.md`](template.md) and fill it in by hand with your actual home setup. Keep the headings and machine-readable formatting.

### 3. Set Up MCP (Optional but Recommended)

Deploy [MetaMCP](https://github.com/nicepkg/MetaMCP) or a similar MCP aggregator to bundle your home service APIs into a single endpoint agents can connect to.

### 4. Onboard an Agent

From any computer or device:

1. Point your agent to the wiki URL (or paste the content directly)
2. Ask the agent to read the wiki and save the context into its memory
3. Ask the agent to connect to the MCP endpoint
4. Done — the agent now understands your home

## What Goes in the Wiki

| Document | Purpose |
|----------|---------|
| `template.md` | Core home profile — LAN map, services, network, household, routines |
| Additional `.md` files | Deep dives on specific systems (optional) |

The template is built around a realistic home setup: a home server running containers, a NAS for storage, OPNsense as the firewall/router, Raspberry Pis for multi-room audio, Traccar for vehicle tracking, and Home Assistant tying it all together. Adapt it to whatever you actually run.

### The LAN IP Map

The most important section in the template is the **LAN IP map** — a single table listing every static IP on your network with its hostname, device, and role. This is the backbone agents use to resolve services, troubleshoot connectivity, and understand your infrastructure at a glance. Keep it updated.

## Design Principles

- **Plain markdown** — no build step, no dependencies, universally readable
- **Agent-first** — structured for machine parsing, still human-readable
- **Declarative** — describe *what is*, not *how to use it* (agents figure that out)
- **LAN map as source of truth** — every service references an IP from one canonical table
- **Living document** — update it when your setup changes; agents re-read on next session

---

For more Claude Code projects, visit [my index](https://github.com/danielrosehill/Claude-Code-Repos-Index).