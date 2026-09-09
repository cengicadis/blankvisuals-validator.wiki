# BlankVisuals© Validator — Wiki
[![Oathe Security](https://img.shields.io/endpoint?url=https%3A%2F%2Faudit-engine.oathe.ai%2Fapi%2Fbadge%2Fcengicadis%2Fblankvisuals-validator&style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0naHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmcnIHZpZXdCb3g9JzAgMCAyNCAyNCcgZmlsbD0nd2hpdGUnPjxwYXRoIGQ9J00xMiAyQzkuMjQgMiA3IDQuMjQgNyA3djNINmMtMS4xIDAtMiAuOS0yIDJ2OGMwIDEuMS45IDIgMiAyaDEyYzEuMSAwIDItLjkgMi0ydi04YzAtMS4xLS45LTItMi0yaC0xVjdjMC0yLjc2LTIuMjQtNS01LTV6bTMgMTBIOVY3YzAtMS42NiAxLjM0LTMgMy0zczMgMS4zNCAzIDN2M3onLz48L3N2Zz4=&labelColor=000000&cacheSeconds=3600)](https://oathe.ai/report/cengicadis/blankvisuals-validator)

Evidence-backed validation for AI agents, Cursor skills, MCP orchestrations, subagent graphs, hooks, and agentic repos — before deployment, not after.

| Field | Value |
|-------|-------|
| **Framework ID** | `FW-001` |
| **Version** | `v1.0.3` |
| **Method** | `precise & verify` |
| **License** | MIT |
| **Repo** | [github.com/cengicadis/blankvisuals-validator](https://github.com/cengicadis/blankvisuals-validator) |

---

## Quick navigation

| Page | What you'll find |
|------|-----------------|
| [Getting Started](Getting-Started) | Install, first run, example prompts |
| [How It Works](How-It-Works) | Architecture, six domains, evidence standard |
| [Rule Catalog](Rule-Catalog) | Every rule with check, pass, and fail conditions |
| [Framework Types](Framework-Types) | How to classify your target before validation |
| [Custom Rules](Custom-Rules) | VALIDATION.md format, examples, priority order |
| [Outputs](Outputs) | Validation canvas, chat summary, evidence YAML |
| [Troubleshooting](Troubleshooting) | Common issues and fixes |
| [Contributing](Contributing) | How to add rules, types, and examples |
| [Changelog](Changelog) | Version history |

---

## What it does

BlankVisuals© Validator is a **Cursor Agent Skill** (FW-001). When invoked, it:

1. Discovers your target — repo, agent, or orchestration built on FW-001
2. Resolves validation rules — your spec → `VALIDATION.md` → built-in catalog
3. Runs checks in parallel where safe, sequential where order matters
4. Records **verified evidence** per rule — command output, file citation, or tool result
5. Delivers a **validation canvas** and a short chat summary

It does **not** guess pass/fail. Unverified items return `INCONCLUSIVE`, not `PASS`. On critical or major rules, `INCONCLUSIVE` blocks the overall result the same way `FAIL` does.

---

## Install in one command

```bash
git clone https://github.com/cengicadis/blankvisuals-validator \
  ~/.cursor/skills/blankvisuals-validator
```

Then in any Cursor chat:

```
Validate this repo against FW-001
```

→ Full guide: [Getting Started](Getting-Started)

---

## Real example

Ran against a document cleaning agent:

```
Target: doc-cleaner v1.0.0
Rules evaluated: 21
Result: PASS — 18 pass · 0 fail · 3 minor warnings

CON-01: Tool path mismatch in agent definition — would have failed silently at runtime
RUN-01: No VALIDATION.md — missing documented verify command
```

Neither finding was obvious from manual review. Both fixed in under 5 minutes.

---
<img width="900" height="450" alt="Image" src="https://github.com/user-attachments/assets/c4c5bf70-d349-4288-9598-741c236623de" />

*BlankVisuals© Validator · FW-001 · v1.0.3 · MIT*

