Classify your target before validation begins. Classification determines which rules are active and which are N/A. Multiple types can apply to one target.

---

## Type taxonomy

| Type | Signals | Primary rules |
|------|---------|---------------|
| **skill-chain** | `SKILL.md`, skill frontmatter, `disable-model-invocation` | STR-SKL, DISC-SKL, TOP-01 |
| **hook-pipeline** | `hooks.json`, hook scripts on agent events | STR-HOOK, RUN-HOOK, SEC-02 |
| **subagent-graph** | Task tool, `subagent_type`, resume/interrupt semantics | TOP-*, PAR-*, STATE-* |
| **mcp-orchestration** | MCP descriptors, `CallMcpTool`, server folders | CON-MCP, SEC-MCP, RUN-MCP |
| **sdk-automation** | `@cursor/sdk`, `Agent.create`, CI agents | CON-SDK, RUN-SDK, SEC-03 |
| **heuristic-workflow** | Prompt-only plans, checklists, no hard contracts | TOP-HEU, OBS-*, DISC-HEU |
| **plugin-marketplace** | `.cursor-plugin`, manifest, component metadata | STR-PLG, CON-PLG |

---

## How to classify

Ask these questions in order:

**1. Does it have a `SKILL.md` with YAML frontmatter?**
→ Yes → `skill-chain` (primary type)

**2. Does it have `hooks.json` or event-driven scripts?**
→ Yes → add `hook-pipeline`

**3. Does it use Task tool, subagent_type, or resume/interrupt?**
→ Yes → add `subagent-graph`

**4. Does it call MCP tools via CallMcpTool or MCP descriptors?**
→ Yes → add `mcp-orchestration`

**5. Does it use `@cursor/sdk` or `Agent.create`?**
→ Yes → add `sdk-automation`

**6. Is it prompt-only with no hard contracts or schemas?**
→ Yes → add `heuristic-workflow`

**7. Does it have a `.cursor-plugin` manifest?**
→ Yes → add `plugin-marketplace`

If none of the above apply and the target is still agent-like, classify as `heuristic-workflow` and apply TOP-HEU, OBS-*, DISC-HEU.

---

## Type examples

### skill-chain

```
my-agent/
├── SKILL.md        ← frontmatter with name, description, tools
├── reference.md
└── scripts/
    └── verify.sh
```

Active rule set: STR-*, TOP-01, TOP-02, TOP-03, TOP-HEU, CON-01, SEC-01, SEC-02, OBS-*, RUN-01, DISC-SKL

---

### subagent-graph

```
orchestrator/
├── AGENTS.md           ← primary orchestration doc
├── agents/
│   ├── researcher.md   ← subagent_type: researcher
│   └── writer.md       ← subagent_type: writer
└── tools/
    └── task_manager.py
```

Active rule set: All TOP-*, PAR-01, PAR-02, STATE-*, plus base STR and SEC rules.

---

### mcp-orchestration

```
mcp-workflow/
├── SKILL.md
├── servers/
│   ├── github-mcp/
│   └── notion-mcp/
└── AGENTS.md
```

Active rule set: CON-MCP, SEC-MCP, RUN-MCP, plus standard STR, TOP, OBS rules.

---

### heuristic-workflow

```
my-workflow/
├── AGENTS.md           ← prompt-only plan
├── checklists/
│   └── review.md
└── README.md
```

Active rule set: TOP-HEU, OBS-01, OBS-03, DISC-HEU. Minimal structural rules.

---

## Multiple types

A target can have multiple types. Example:

```
skill-chain + mcp-orchestration
```

Active rules = union of both type rule sets. The validator applies all rules from all matched types and marks inapplicable rules as N/A with justification.

---

## What to tell the agent

State the type in your prompt if you know it:

```
Validate this skill-chain agent against FW-001
```

```
Validate this mcp-orchestration. Target type: mcp-orchestration + skill-chain.
```

If you don't state it, the agent classifies automatically based on file signals during discovery.

---

*BlankVisuals© Validator · FW-001 · v1.0.2 · MIT*
