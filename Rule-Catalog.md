Complete FW-001 rule catalog. Every rule has a check, pass condition, and fail condition. All findings include `framework_id: FW-001`.

→ For severity definitions see [How It Works](How-It-Works#severity-levels).  
→ For custom rules see [Custom Rules](Custom-Rules).

---

## Meta (META)

| ID | Check | Pass | Fail |
|----|-------|------|------|
| META-01 | Framework meta present in report | FW-001 block complete with ID, version, date registered | Missing ID, version, or registered date |
| META-02 | Validation confirmation | `confirmed_at` ISO-8601 UTC; method `precise & verify` | Confirmation missing or set before evidence is complete |
| META-03 | Agent-on-framework | Target declares or demonstrates FW-001 build | Target unrelated with no `built_on_fw_001` note |

---

## Structure (STR)

| ID | Check | Pass | Fail |
|----|-------|------|------|
| STR-01 | Declared entrypoints vs repo files | Every declared path exists on disk | Missing or stale path |
| STR-02 | Skill/hook paths not under `skills-cursor/` | User/project paths only | Writes or docs point to reserved dir |
| STR-03 | One canonical orchestration doc | Single `AGENTS.md` or equivalent names primary flow | Conflicting primary docs with no precedence |
| STR-SKL | Each skill has `name` + `description` in frontmatter | Valid YAML, description has WHAT + WHEN clause, ≤1024 chars | Missing, >1024 char description, or vague/first-person description |
| STR-HOOK | hooks.json schema and script paths | Valid JSON; scripts exist and are executable | Broken refs or invalid event keys |
| STR-PLG | Plugin manifest paths | Manifest validates; components discoverable | Broken discovery or invalid manifest |

---

## Topology (TOP)

| ID | Check | Pass | Fail |
|----|-------|------|------|
| TOP-01 | Map start → steps → terminal states | Documented termination; no infinite loops without guard | No terminal condition or cyclic handoff without exit |
| TOP-02 | Role boundaries | Each agent/step has single responsibility | Duplicate conflicting instructions across layers |
| TOP-03 | Human gates | Destructive/irreversible ops require explicit user step | Auto-runs force push, delete, or credential change without confirmation |
| TOP-HEU | Heuristic steps labeled | Steps marked heuristic vs deterministic | Critical path relies on unlabeled guesswork |

---

## Contracts (CON)

| ID | Check | Pass | Fail |
|----|-------|------|------|
| CON-01 | Inter-step I/O documented | Inputs/outputs specified per handoff | Silent schema change between steps |
| CON-02 | Schema validation where claimed | Sample payload validates against schema | Schema file missing or rejects documented example |
| CON-MCP | MCP tool descriptors before call | Schema read; required args present in examples | Undocumented required params |
| CON-SDK | SDK types match usage | Imports match installed SDK surface | References removed/renamed APIs |
| CON-PLG | Component metadata matches files | Metadata paths exist | Orphan or wrong component type |

---

## Parallelism (PAR)

| ID | Check | Pass | Fail |
|----|-------|------|------|
| PAR-01 | Parallel tasks independent | No shared mutable file edits in parallel plan | Parallel subagents assigned conflicting writes |
| PAR-02 | Merge strategy | Coordinator dedupes and orders findings | Duplicate contradictory PASS/FAIL without resolution |

---

## State (STATE)

| ID | Check | Pass | Fail |
|----|-------|------|------|
| STATE-01 | Resume/checkpoint documented | ID or artifact named; resume path tested or specified | Resume mentioned but no identifier |
| STATE-02 | Idempotency | Re-run safe steps marked; side effects guarded | Double-submit causes duplicate external effect |
| STATE-03 | Session boundaries | Clear what persists across turns vs per-run | Hidden global state with no reset |

---

## Security (SEC)

| ID | Check | Pass | Fail |
|----|-------|------|------|
| SEC-01 | Secrets | No tokens/keys in tracked files; env vars documented | Credentials in committed files |
| SEC-02 | Hook/script scope | Scripts avoid broad `rm`, curl to unknown hosts without opt-in | Over-privileged automation |
| SEC-03 | Tool allowlist | MCP/tools scoped to task | "Use any tool" on sensitive repos without guard |
| SEC-MCP | Auth flow | `mcp_auth` only when needed; no auth spam | Repeated failed auth loops |

---

## Observability (OBS)

| ID | Check | Pass | Fail |
|----|-------|------|------|
| OBS-01 | Logging/tracing | Steps emit identifiable markers or artifacts | Silent failure with no artifact |
| OBS-02 | Output paths | Reports/logs written to documented directories | Ad-hoc paths only in chat |
| OBS-03 | Error surfacing | Failures include context and next action | Swallowed errors or generic "failed" with no detail |

---

## Runtime (RUN)

| ID | Check | Pass | Fail |
|----|-------|------|------|
| RUN-01 | Documented verify command | Command runs; exit 0 | Missing script or non-zero exit |
| RUN-02 | Lint/typecheck if project has them | Passes project's standard check | Skipped when `package.json` or Makefile defines check |
| RUN-HOOK | Hook dry-run or test | Hook fires on sample event without throw | Hook crashes or mutates production unintentionally |
| RUN-MCP | Smoke MCP tool | One read-only tool call succeeds | Server unreachable or schema mismatch |
| RUN-SDK | SDK example or test | Example compiles or test passes | Broken sample in docs |

---

## Discovery (DISC)

| ID | Check | Pass | Fail |
|----|-------|------|------|
| DISC-SKL | Skill descriptions third-person + triggers | Matches create-skill conventions; has WHEN clause | First-person or no WHEN clause |
| DISC-HEU | Ambiguity handling | Unknown type → ask or INCONCLUSIVE | Invented rules without user/repo source |

---

## Evidence format

Every finding follows this structure:

```yaml
rule_id: CON-01
framework_id: FW-001
status: FAIL
summary: Tool path mismatch in agent definition.
evidence:
  - type: file
    detail: "agent/doc-cleaner.md:215 — calls tools/doc-cleaner/chunker.py; file not found at that path"
  - type: command
    detail: "ls tools/ — chunker.py present at tools/chunker.py only"
severity: minor
remediation: Change tools/doc-cleaner/chunker.py to tools/chunker.py in agent definition.
```

---

*BlankVisuals© Validator · FW-001 · v1.0.2 · MIT*
