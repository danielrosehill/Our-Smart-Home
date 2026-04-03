# Our Smart Home — Agent Onboarding Wiki

## About This Project

This repository provides a template and tooling for creating an agent-readable smart home wiki. The wiki serves as a single source of truth that any AI agent can read to instantly understand a household's network, services, devices, and rules.

## Slash Commands

Use these slash commands to interactively build out the wiki:

| Command | Purpose |
|---------|---------|
| `/init` | Full interactive onboarding wizard — walks through everything and generates a `my-home.md` |
| `/setup-wiki` | Create the `wiki/` directory structure (run this first for modular docs) |
| `/add-lan-map` | Document the LAN IP map — static IPs, subnets, VLANs |
| `/add-service` | Add a service doc (one per service, e.g., Home Assistant, Traccar) |
| `/add-mcp` | Document MCP server configuration and tool endpoints |
| `/add-devices` | Document smart devices room by room |
| `/add-household` | Document routines, rules, preferences, and residents |

### Recommended Workflow

1. Run `/setup-wiki` to create the directory structure
2. Run `/add-lan-map` to establish the network source of truth
3. Run `/add-service` for each service (repeat as needed)
4. Run `/add-mcp` to document MCP tooling
5. Run `/add-devices` for each room
6. Run `/add-household` for routines and rules

Alternatively, `/init` does a single-pass through everything and generates one big file.

## Agent Wiki Location

> **Update this section after running `/setup-wiki`**: Once the wiki is populated, note the location here so agents reading this file know where to find the docs.

The wiki documents live in `wiki/` (once created). Entry point: `wiki/README.md`.

## Key Files

- `template.md` — The master template with placeholder values
- `CLAUDE.md` — This file (project context for Claude Code)
- `.claude/commands/` — Slash command definitions
