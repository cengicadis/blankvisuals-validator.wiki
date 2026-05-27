
---

## Skill not invoked

**Symptom:** Cursor doesn't trigger the validator when you ask for validation.

**Fix:** Use explicit trigger phrases:

```
Run BlankVisuals validator on this repo
Validate this agent against FW-001
/validate this workflow
BlankVisuals FW-001 validation
```

If still not triggering, verify the skill is installed correctly:

```bash
ls ~/.cursor/skills/blankvisuals-validator/SKILL.md
# Should exist
```

Restart Cursor after installation if the skill was just added.

---

## Early or false PASS

**Symptom:** The agent returns PASS too quickly without checking files, or claims PASS on rules that weren't verified.

**Fix:** Add `precise & verify` to your prompt:

```
Run BlankVisuals validator — precise & verify. Evidence required for every rule.
```

If a rule shows PASS without evidence, ask the agent to re-evaluate that specific rule:

```
Re-check STR-01 with evidence. Show file citations.
```

---

## No canvas produced

**Symptom:** The agent delivers a chat summary but no canvas file appears in `canvases/`.

**Fix:** Ask explicitly:

```
Produce the validation canvas at canvases/blankvisuals-validation-<target>.canvas.tsx
```

The canvas directory must exist or be creatable at your repo root. If Cursor doesn't have write access to that path, the canvas won't be written.

---

## Wrong rules applied

**Symptom:** Rules are firing that don't apply to your target type, or rules that should apply aren't being checked.

**Fix:** State your framework type explicitly in the prompt:

```
Validate this skill-chain agent against FW-001. Framework type: skill-chain.
```

Or add a `VALIDATION.md` at your repo root with the correct type:

```markdown
## Framework

id: FW-001
type: skill-chain
```

→ See [Custom Rules](Custom-Rules) for the full spec format.

---

## Reserved path scanned

**Symptom:** Agent attempts to validate `~/.cursor/skills-cursor/` or similar reserved paths.

**Fix:** State the exclusion explicitly:

```
Validate this repo. Exclude ~/.cursor/skills-cursor/ — do not scan reserved paths.
```

The validator should never target `~/.cursor/skills-cursor/`. If it does, this is a bug — please [open an issue](https://github.com/cengicadis/blankvisuals-validator/issues).

---

## verify.sh fails

**Symptom:** `bash scripts/verify.sh` exits non-zero.

**Fix:** Run the script and read the error:

```bash
bash scripts/verify.sh
```

Common causes:

| Error | Fix |
|-------|-----|
| `missing required file: README.md` | Add README.md to repo root |
| `missing required file: .gitignore` | Add .gitignore to repo root |
| `SKILL.md missing YAML frontmatter` | First line of SKILL.md must be `---` |
| `SKILL.md missing name: blankvisuals-validator` | Add `name: blankvisuals-validator` to frontmatter |
| `missing .vscode/settings.json` | Add `.vscode/settings.json` with project-only keys |
| `personal editor prefs in settings.json` | Remove `cursorSmoothCaretAnimation` and `cursorStyle` from settings.json |

---

## INCONCLUSIVE on a rule I expect to pass

**Symptom:** A rule returns INCONCLUSIVE when you know the evidence exists.

**Fix:** Point the agent to the specific evidence:

```
Re-check RUN-01. The verify command is: bash scripts/verify.sh
Run it and record exit code.
```

INCONCLUSIVE means the agent couldn't obtain evidence — not that the rule failed. Providing the evidence location directly resolves most cases.

---

## MCP rules not firing

**Symptom:** CON-MCP, SEC-MCP, RUN-MCP are marked N/A but your agent uses MCP.

**Fix:** State the type explicitly:

```
Validate this mcp-orchestration. Apply CON-MCP, SEC-MCP, RUN-MCP rules.
```

MCP rules activate only when the agent identifies the target as `mcp-orchestration` type. If MCP signals (MCP descriptors, CallMcpTool, server folders) aren't obvious in the repo structure, the agent may miss the classification.

---

## Something not listed here

[Open an issue](https://github.com/cengicadis/blankvisuals-validator/issues) with:
- What you expected
- What happened
- The prompt you used
- Cursor version and OS

---

*BlankVisuals© Validator · FW-001 · v1.0.2 · MIT*
