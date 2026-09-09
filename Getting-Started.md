## Prerequisites
[![Oathe Security](https://img.shields.io/endpoint?url=https%3A%2F%2Faudit-engine.oathe.ai%2Fapi%2Fbadge%2Fcengicadis%2Fblankvisuals-validator&style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0naHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmcnIHZpZXdCb3g9JzAgMCAyNCAyNCcgZmlsbD0nd2hpdGUnPjxwYXRoIGQ9J00xMiAyQzkuMjQgMiA3IDQuMjQgNyA3djNINmMtMS4xIDAtMiAuOS0yIDJ2OGMwIDEuMS45IDIgMiAyaDEyYzEuMSAwIDItLjkgMi0ydi04YzAtMS4xLS45LTItMi0yaC0xVjdjMC0yLjc2LTIuMjQtNS01LTV6bTMgMTBIOVY3YzAtMS42NiAxLjM0LTMgMy0zczMgMS4zNCAzIDN2M3onLz48L3N2Zz4=&labelColor=000000&cacheSeconds=3600)](https://oathe.ai/report/cengicadis/blankvisuals-validator)

- **Cursor** with Agent mode enabled
- A target to validate: any repo, agent, or workflow built on FW-001

---

## Installation

### Option A — Personal skill (recommended)

Available in all your Cursor projects:

```bash
git clone https://github.com/cengicadis/blankvisuals-validator \
  ~/.cursor/skills/blankvisuals-validator
```

Cursor loads skills from `~/.cursor/skills/` automatically when the skill description matches your request.

### Option B — Project skill

Available only within a specific project:

```bash
# From your project root
git clone https://github.com/cengicadis/blankvisuals-validator \
  .cursor/skills/blankvisuals-validator
```

Commit `SKILL.md`, `reference.md`, and `.gitignore` if the team should share the same validation workflow.

---

## First run

1. Open the repo or agent you want to validate in Cursor
2. Open the Agent chat
3. Type one of these prompts:

```
Validate this repo against FW-001
```
```
Run BlankVisuals validator — precise & verify
```
```
Validate this MCP orchestration against FW-001
```
```
/validate this orchestration workflow
```

The agent will:
- Stamp FW-001 framework meta at the start
- Identify your target type (skill-chain, subagent-graph, etc.)
- Run checks in parallel where safe
- Return a validation canvas + chat summary

---

## What happens during a run

```
Step 0 — Record framework meta (FW-001)
Step 1 — Discover target (type, entrypoints, artifacts)
Step 2 — Resolve rule set (repo spec → built-in catalog)
Step 3 — Run independent checks in parallel (STR, CON, SEC, RUN)
Step 4 — Run dependent checks sequentially (TOP, E2E, STATE)
Step 5 — Compile evidence index
Step 6 — Set validation_confirmation (ISO-8601 UTC)
Step 7 — Publish validation canvas + chat summary
```

Validation confirmation is **never set before all evidence is collected**.

---

## Example prompts by use case

| Use case | Prompt |
|----------|--------|
| Full repo validation | `Run BlankVisuals validator on this repo. Precise & verify.` |
| Skill chain only | `Validate the agent in SKILL.md against FW-001` |
| Security domain only | `FW-001 security pass only: SEC-01, SEC-02, SEC-03` |
| MCP orchestration | `Validate this MCP orchestration against FW-001` |
| With custom rules | `Validate against VALIDATION.md, fill gaps with reference.md` |

---

## Verify your installation

```bash
cd ~/.cursor/skills/blankvisuals-validator
bash scripts/verify.sh
# Expected: OK: blankvisuals-validator v1.0.3 structure verify passed
```

---

## Next steps

- [How It Works](How-It-Works) — understand the six validation domains
- [Rule Catalog](Rule-Catalog) — see every rule with pass/fail conditions
- [Framework Types](Framework-Types) — classify your target correctly
- [Custom Rules](Custom-Rules) — add repo-specific rules via VALIDATION.md

---

*BlankVisuals© Validator · FW-001 · v1.0.3 · MIT*
