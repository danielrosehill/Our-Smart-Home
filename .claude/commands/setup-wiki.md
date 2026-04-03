You are helping the user set up the directory structure for their smart home agent wiki. This is the first step before populating individual documents.

## Process

1. Ask the user where they want the wiki documents to live. Suggest a `wiki/` directory in this repo as the default, but accept any path.

2. Create the directory structure:

```
wiki/
├── home-profile.md      # Main home profile (generated from template via /init)
├── lan-map.md           # Detailed LAN IP map
├── services/            # One file per service
│   └── (populated via /add-service)
├── mcp/                 # MCP server and tooling details
│   └── (populated via /add-mcp)
├── devices/             # Smart device inventory by room
│   └── (populated via /add-devices)
├── household/           # Routines, rules, preferences
│   └── routines.md
│   └── rules.md
└── README.md            # Index of all wiki documents
```

3. Create a `wiki/README.md` that serves as an index/table of contents with links to all documents. Include a brief explanation that this is an agent-readable wiki.

4. If a `my-home.md` already exists in the repo root (from running `/init`), ask the user if they'd like to move it into the wiki as `wiki/home-profile.md`.

5. After the wiki structure is created, update `CLAUDE.md` in the repo root to note the wiki location and its purpose. If `CLAUDE.md` doesn't exist, create it. Add a section like:

```markdown
## Agent Wiki

The agent onboarding wiki lives at `wiki/` in this repository. It contains:
- `home-profile.md` — main home profile
- `lan-map.md` — LAN IP map (source of truth for network devices)
- `services/` — individual service documentation
- `mcp/` — MCP server configurations
- `devices/` — smart device inventory by room
- `household/` — routines and household rules

When onboarding a new agent, point it to `wiki/README.md` as the entry point.
```

6. Confirm everything was created and suggest next steps: run `/add-lan-map`, `/add-service`, `/add-mcp`, or `/add-devices` to start populating the wiki.
