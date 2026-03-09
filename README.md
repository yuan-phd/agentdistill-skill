# Agentic Trace Quality Auditor

A skill for auditing agentic training data before fine-tuning.

Schema validation checks structure. This skill checks *meaning*.

---

## The Problem

When generating agentic traces for SLM distillation, your validation script catches structural errors — missing turns, wrong roles, absent verdicts. But it cannot catch:

- `calculate_payout` called after `check_rules` returned `eligible: false`
- Parameters that don't match values returned in prior observations
- A Thought that says "check eligibility" followed by an Action that calculates payout
- A verdict that contradicts the tool results

These traces pass schema validation. They corrupt your training data.

**High structural pass rate + low semantic pass rate = your validator was masking the real problem.**

---

## What This Skill Does

Audits ReAct-style agentic traces across four dimensions:

| Dimension | What it checks |
|---|---|
| Structural integrity | Roles, turn count, format — the basics |
| Semantic consistency | Tool call order, parameter accuracy, verdict-result alignment |
| Thought-Action alignment | Does the reasoning actually lead to the right action? |
| Training signal value | Is this trace worth training on, or should it be rewritten/discarded? |

For each trace, outputs a verdict (`PASS / FLAG / REJECT`), a diagnosis, and a recommended action (`KEEP / REWRITE / DISCARD`).

---

## Usage

### With Claude Code

Add the skill to your project:

```bash
curl -o SKILL.md https://raw.githubusercontent.com/yuan-phd/agentdistill-skill/main/SKILL.md
```

Then in Claude Code, paste your traces and ask:

```
audit these traces [paste traces]
```

Or reference the skill file directly:

```
using SKILL.md, audit the traces in data/train.jsonl (sample of 20)
```

### Recommended Workflow

For datasets of 100+ traces, don't audit everything individually:

1. Random sample 20 traces → establish baseline quality
2. Audit all DENIED traces → harder to generate correctly, higher error rate
3. Audit edge cases specifically → highest training value, most likely to contain errors
4. If issues > 10% in sample → fix the generator prompt first, then regenerate and re-audit

---

## Example Output

```
TRACE #12 — FLAG

Structural:   ✓
Semantic:     ✗ calculate_payout called after check_rules returned eligible: false
Thought-Act:  ✓
Signal value: LOW

Diagnosis: Tool call sequence is logically invalid. Training on this trace
           teaches the student model to call calculate_payout on ineligible
           claims — wasted compute and broken reasoning.
Action:    REWRITE — remove calculate_payout step, end after check_rules.

---

AUDIT SUMMARY
─────────────────────────────
Total audited:     20
Pass (keep):       14  (70%)
Flag (rewrite):     4  (20%)
Reject (discard):   2  (10%)

Top issues found:
  1. calculate_payout on ineligible claims — 3 traces
  2. parameter mismatch with prior observations — 2 traces
  3. verdict contradicts tool results — 1 trace

Dataset health: MARGINAL
Recommendation: Fix generator system prompt to explicitly prohibit
                calculate_payout when check_rules returns eligible: false.
                Regenerate flagged traces and re-audit.
```

---

## Diagnosis Patterns

Common patterns and what they tell you about your trace generator:

| Pattern | Root cause | Fix |
|---|---|---|
| Verdict contradicts tool results | Teacher ignored its own outputs | Lower temperature, stricter system prompt |
| Parameters don't match observations | Teacher hallucinated values | Add "use exact values from Observation" to prompt |
| Thought-Action mismatch throughout | ReAct format underspecified | Tighten format instructions with examples |
| All traces trivially easy | Seed scenarios too uniform | Add edge case seeds explicitly |
| Tool called after ineligible result | Teacher hedging | Add explicit conditional rule to system prompt |

---

## Background

This skill was extracted from [InsureAgent](https://github.com/yuan-phd/insureagent), a project distilling multi-step tool-calling behaviour from GPT-4o mini into Llama-3.2-1B via LoRA.

After cleaning traces with this auditor, tool sequence accuracy improved from 63.2% to 83.2%.

Full write-up: [link to blog post]

---

## Author

Ye Yuan, PhD — [github.com/yuan-phd](https://github.com/yuan-phd)
