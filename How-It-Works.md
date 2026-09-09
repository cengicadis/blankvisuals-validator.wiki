## Architecture overview

BlankVisuals© Validator is a **Cursor Agent Skill** built on framework **FW-001**. It runs as an agent inside Cursor — reading your repo files, running shell commands, and evaluating findings against a structured rule catalog.

It does not modify your files. All operations are read-only unless explicitly specified.

---

## The evidence standard — precise & verify

The core principle of FW-001:

> Every rule requires verified evidence or returns `INCONCLUSIVE`. There is no soft pass.

**Verified evidence** is one of:
- **Command output** — exit code + relevant stdout/stderr snippet
- **File citation** — path + line number + quoted excerpt
- **Tool result** — MCP or other tool result identifier

If evidence cannot be obtained, the rule returns `INCONCLUSIVE` — never `PASS`.

### What INCONCLUSIVE means

`INCONCLUSIVE` is not a soft pass. On **critical** or **major** rules, `INCONCLUSIVE` blocks the overall result exactly the same way `FAIL` does. It means: *the check was attempted but evidence could not be confirmed.*

### Result states

| State | Meaning |
|-------|---------|
| `PASS` | Rule checked, verified evidence exists |
| `FAIL` | Rule checked, evidence of failure exists |
| `INCONCLUSIVE` | Check attempted, evidence not obtainable |
| `N/A` | Rule does not apply to this target type |

---

## Six validation domains

### Structure (STR)
Checks that declared entrypoints exist, skill frontmatter is valid, paths are correct, and there are no references to reserved directories.

Key rules: `STR-01`, `STR-SKL`, `STR-03`

### Topology (TOP)
Checks that the workflow has a clear start, documented terminal states, role boundaries, and human gates for destructive or irreversible operations.

Key rules: `TOP-01`, `TOP-02`, `TOP-03`

### Contracts (CON)
Checks that inter-step inputs and outputs are documented, schemas validate against examples, and MCP tool descriptors are complete before calls.

Key rules: `CON-01`, `CON-02`, `CON-MCP`

### Security (SEC)
Checks for credentials in tracked files, over-privileged automation, and unconstrained tool access.

Key rules: `SEC-01`, `SEC-02`, `SEC-03`

### Observability (OBS)
Checks that steps emit identifiable artifacts, output paths are documented, and failures surface context and next action — never swallowed silently.

Key rules: `OBS-01`, `OBS-02`, `OBS-03`

### Runtime (RUN)
Checks that documented verify commands exist and exit 0, lint/typecheck passes if defined, and MCP tools can be smoke-tested.

Key rules: `RUN-01`, `RUN-02`, `RUN-MCP`

---

## Parallel vs sequential execution

The agent runs checks in two passes:

**Parallel** — independent domains with no shared mutable state:
- Structure, Contracts, Security, Runtime

**Sequential** — order-dependent checks:
- Topology (depends on full entrypoint map from STR)
- End-to-end path validation
- State and resume semantics

One **coordinator** thread merges parallel results, deduplicates findings, and resolves conflicts before the sequential pass begins.

---

## Rule resolution priority

When rules conflict, higher priority wins:

1. Rules stated explicitly in your prompt
2. Repo spec: `VALIDATION.md`, `docs/validation.md`, `.cursor/validation/`
3. Built-in catalog: `reference.md`

→ See [Custom Rules](Custom-Rules) for how to write a repo spec.

---

## Severity levels

| Level | When | Deployment impact |
|-------|------|------------------|
| `critical` | Security, data loss, wrong production action | Blocks deployment |
| `major` | Broken topology, contract break, failed verify | Blocks deployment |
| `minor` | Docs drift, style, non-blocking gaps | PASS with warning |

**Overall PASS:** zero critical and major FAIL. Minor FAILs produce PASS with warnings in the canvas.

---

## Validation confirmation

`validation_confirmation` is set **only when the run finishes** — after all evidence is collected and the canvas is written. It is never set before evidence is complete.

```yaml
validation_confirmation:
  confirmed_at: "2026-05-26T17:45:00Z"  # ISO-8601 UTC at completion
  method: precise & verify
  framework_id: FW-001
```

---

*BlankVisuals© Validator · FW-001 · v1.0.3 · MIT*
