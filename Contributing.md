# Contributions that improve coverage, accuracy, and usability are welcome.

---

## What we need most

**New test cases for the rule catalog**
Real-world scenarios that expose gaps in existing rules. Submit with: rule ID, target type, test input, expected behavior, observed behavior in failing cases.

**New framework type support**
Coverage for agent types not yet in the taxonomy. Follow the pattern in [Framework Types](Framework-Types).

**Rule clarifications**
If a rule's pass/fail criteria is ambiguous in practice, open an issue with a concrete example.

**Custom VALIDATION.md examples**
Real-world repo specs (anonymized if needed) that show how teams extend FW-001 for their context.

---

## What we do not accept

- Rule changes without a concrete failing example that motivates the change
- Threshold changes without evidence from multiple real validations
- Content that duplicates existing rules without clear justification
- AI-generated contributions submitted without human review and validation

---

## How to contribute

1. Fork the repository
2. Create a branch: `type/brief-description`

```
rule/sec-mcp-auth-check
docs/usage-mcp-example
fix/str-skl-threshold
```

3. Make changes following the formatting of existing files
4. Submit a pull request with:
   - What changed and why
   - A concrete example or evidence motivating the change

---

## Formatting

- Markdown only
- Rule tables follow the `ID | Check | Pass | Fail` pattern in `reference.md`
- Sentence case throughout — no Title Case, no ALL CAPS in prose
- Code blocks for commands, payloads, YAML examples

---

## Versioning

| Change type | Version bump |
|------------|-------------|
| Clarifications, formatting, examples | Patch `1.0.x` |
| New rules, new framework types, new checklists | Minor `1.x.0` |
| Changes to scoring methodology or layer structure | Major `x.0.0` |

Major version changes require an open issue and discussion before implementation.

---

## Rule format reference

When adding a new rule to `reference.md`:

```markdown
| RULE-ID | What is checked | What constitutes pass | What constitutes fail |
```

When adding to `VALIDATION.md` as a custom rule:

```markdown
- id: CUSTOM-NN
  check: What is checked
  pass: What constitutes pass
  fail: What constitutes fail
```

---

## Attribution

All contributors are credited in release notes. Substantial contributions (new rule domains, new framework types, validated threshold changes) are credited in the relevant file header.

---

*BlankVisuals© Validator · FW-001 · v1.0.3 · MIT*
