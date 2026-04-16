# Pakcave

A personal life operating system. Built from scratch in a basement in Seattle.

The Pakcave is not a chatbot, not a smart home, not a dashboard. It's a self-hosted intelligence and automation substrate that does the overhead of a life well-lived so the owner can do the living. The kernel is a hardened Go sandbox. The orchestrator is an LLM agent named Ada. The substrate below them is an append-only knowledge vault and a dozen quiet cron jobs watching the world on the owner's behalf.

## What lives here

| Repo | What it is |
|------|------------|
| [**engine**](https://github.com/Pakcave/engine) | The kernel. A custom Go container runtime — namespaces, cgroups, seccomp BPF, `pivot_root`. Executes untrusted code (LLM-generated scrapers, user payloads) with hard isolation. |
| [**vault**](https://github.com/Pakcave/vault) | Sovereign memory. An Obsidian knowledge base versioned in git — daily logs, people, projects, decisions. The canonical record of a life. Private. |
| [**ada**](https://github.com/Pakcave/ada) | Ada's brain under version control. OpenClaw workspace: her soul, her skills, her prompts, her memory curation. Private. |

More repos land here as the system grows: custom skills, OSINT scrapers, infra config, web apps.

## Architecture at a glance

```
┌──────────────────────────────────────────────────────┐
│                   Human (via Discord/Signal)         │
└────────────────────────┬─────────────────────────────┘
                         │
                  ┌──────┴──────┐
                  │     Ada     │  ← orchestrator (OpenClaw)
                  │  (CEO role) │
                  └──────┬──────┘
         ┌───────────────┼───────────────┐
         ▼               ▼               ▼
    ┌─────────┐   ┌──────────┐    ┌──────────┐
    │  Scout  │   │ Watchdog │    │  Scribe  │  ← specialized sub-agents
    │ (OSINT) │   │(security)│    │ (memory) │
    └────┬────┘   └─────┬────┘    └─────┬────┘
         │              │               │
         └──────────────┼───────────────┘
                        ▼
                 ┌─────────────┐
                 │   engine    │  ← hardened sandbox
                 │ (Go + BPF)  │     executes untrusted code
                 └──────┬──────┘
                        │
                 ┌──────┴──────┐
                 │    vault    │  ← sovereign memory
                 │  (Obsidian) │     the single source of truth
                 └─────────────┘
```

## Design principles

- **Sovereignty over convenience.** Everything runs locally first. Cloud is a peripheral, not the center.
- **Observability over magic.** Every action is traced. Nothing happens in silence.
- **Propose, confirm, execute.** External actions are never autonomous without explicit consent.
- **Hardened by default.** Untrusted code runs in a kernel-isolated sandbox. Always.
- **Append-only memory.** The vault records; it does not forget.

## Status

Tier 1 (engine) is operational. Tier 2 (sovereign memory, relationship system) is the current build. The long roadmap is ~30 modules across seven tiers.

---

*This organization is private by default. Public repos exist where the work is portable — for example, the engine may become open source once the API surface stabilizes.*
