# Add repo-specific validation rules that extend or override the built-in FW-001 catalog.

---

## Where to put your spec

The agent checks these locations in order and uses the first one found:

1. `VALIDATION.md` (repo root) ← recommended
2. `docs/validation.md`
3. `.cursor/validation/`

---

## Spec format

```markdown
## Framework

id: FW-001
name: BlankVisuals© Validator
version: v1.0.2
type: skill-chain | subagent-graph | mcp-orchestration

## Rules

- id: CUSTOM-01
  check: Every skill has a corresponding test fixture under tests/skills/
  pass: Fixture exists and runs green
  fail: Missing fixture or failing test

- id: CUSTOM-02
  check: No hardcoded environment names (staging, prod) in agent definitions
  pass: Agent uses env vars or config files for environment references
  fail: Hardcoded environment string found in agent definition

## Commands

verify: npm run validate
```

---

## Rule resolution priority

When rules conflict, higher priority wins:

1. **Rules stated in your prompt** — highest priority
2. **Repo spec** (`VALIDATION.md`, `docs/validation.md`, `.cursor/validation/`)
3. **Built-in catalog** (`reference.md`) — lowest priority

Custom rules in your repo spec override built-in rules with the same ID. To disable a built-in rule, override it with `pass: always` and note why.

---

## Source and domain package override

If your repo sets `Source` or `Domain package` in the spec, those values override the framework defaults for that validation run:

```markdown
## Framework

id: FW-001
source: my-company-agents
domain_package: internal-tooling
```

---

## Custom rule examples

### Require a test fixture per skill

```markdown
- id: CUSTOM-01
  check: Each skill directory has a tests/ subdirectory with at least one fixture
  pass: tests/ exists and contains at least one .json or .yaml file
  fail: Missing tests/ directory or empty tests/ directory
```

### Require CHANGELOG entry for every release

```markdown
- id: CUSTOM-02
  check: CHANGELOG.md contains an entry matching the version in SKILL.md
  pass: Version string from SKILL.md found in CHANGELOG.md
  fail: Version mismatch or CHANGELOG.md missing
```

### Prohibit direct production tool access

```markdown
- id: CUSTOM-03
  check: No tool in the allowlist has "prod" or "production" in its name or description
  pass: Tool names and descriptions contain no production environment references
  fail: Production tool reference found in tool allowlist
```

---

## Custom verify command

Override `RUN-01` by specifying your own verify command:

```markdown
## Commands

verify: npm run validate
```

or:

```markdown
## Commands

verify: bash scripts/my-verify.sh && python3 -m pytest tests/
```

The agent runs this command and maps exit code to `RUN-01` PASS/FAIL.

---

## Naming convention

Custom rule IDs must follow this pattern:

```
CUSTOM-NN
```

Where `NN` is a zero-padded two-digit number starting at `01`. Do not reuse built-in rule IDs (STR-01, TOP-02, etc.) for custom rules — use the override mechanism instead.

---

*BlankVisuals© Validator · FW-001 · v1.0.2 · MIT*
