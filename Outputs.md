# Every validation run produces two deliverables: a **validation canvas** and a **chat summary**.

---

## 1. Validation canvas

**Path:** `canvases/blankvisuals-validation-<target-slug>.canvas.tsx`

The primary deliverable. Contains all evidence, findings, and the final determination.

### Required sections

**Header**
```
Framework meta: ID, full name, version, date registered, source, domain package
Validation confirmation: confirmed_at (ISO-8601 UTC), method
Overall status: PASS | FAIL | INCONCLUSIVE
```

**Stats**
```
Total rules evaluated
Pass count / Fail count / Inconclusive count
```

**Rule table**
```
rule_id | domain | status | summary | severity
```

**Failed / inconclusive findings**
Each with full evidence strings.

**Remediation**
Ordered list for all FAIL items — what to fix and how.

### Example canvas header

```
BlankVisuals© Validator — doc-cleaner v1.0.0

Framework:       FW-001 · v1.0.3 · registered 2026-05-20
Confirmed at:    2026-05-26T17:45:00Z
Method:          precise & verify
Overall:         PASS with 3 minor warnings
Rules:           21 evaluated — 18 pass · 0 fail · 3 warnings
```

---

## 2. Chat summary

Short Markdown block delivered in chat after the canvas is written.

### Format

```markdown
## BlankVisuals© Validator — [target name]

**Framework:** FW-001 · v1.0.3 · registered 2026-05-20
**Confirmed:** 2026-05-26T17:45:00Z · precise & verify
**Overall:** PASS with 3 minor warnings
**Rules:** 18 pass · 0 fail · 3 warnings (of 21)

Open the canvas for full evidence. Critical failures: none.
```

---

## 3. Per-rule evidence blocks

Each rule finding includes a structured evidence block:

```yaml
rule_id: CON-01
framework_id: FW-001
status: FAIL
summary: Tool path mismatch in agent definition.
evidence:
  - type: file
    detail: "agent/doc-cleaner.md:215 — calls tools/doc-cleaner/chunker.py"
  - type: command
    detail: "ls tools/ → chunker.py at tools/chunker.py only; exit 0"
severity: minor
remediation: Change tools/doc-cleaner/chunker.py to tools/chunker.py in agent definition.
```

### Evidence types

| Type | What it contains |
|------|-----------------|
| `command` | Exit code + relevant stdout/stderr snippet |
| `file` | Path + line range + quoted excerpt |
| `tool` | MCP or tool result identifier |

---

## Result states

| State | Meaning | Deployment impact |
|-------|---------|------------------|
| `PASS` | Verified evidence of compliance | None |
| `FAIL` | Verified evidence of failure | Blocks on critical/major |
| `INCONCLUSIVE` | Evidence could not be obtained | Blocks on critical/major |
| `N/A` | Rule not applicable to this target type | None |

### Overall result

| Result | Condition |
|--------|-----------|
| **PASS** | Zero critical and major FAIL |
| **PASS with warnings** | Only minor FAIL or INCONCLUSIVE |
| **FAIL** | Any critical or major FAIL |
| **INCONCLUSIVE** | Blocking unknowns on critical/major rules |

---

## Canvas directory

The `canvases/` directory is created at your repo root. Each run produces a new canvas file named by target slug:

```
canvases/
├── blankvisuals-validation-doc-cleaner.canvas.tsx
├── blankvisuals-validation-my-agent.canvas.tsx
└── blankvisuals-validation-mcp-workflow.canvas.tsx
```

Previous canvas files are not overwritten — each run creates a new file.

---

*BlankVisuals© Validator · FW-001 · v1.0.3 · MIT*
