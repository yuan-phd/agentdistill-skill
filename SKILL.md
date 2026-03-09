# Agentic Trace Quality Auditor

## What This Skill Does

Given one or more agentic traces (ReAct-style: Thought → Action → Observation loops),
this skill audits each trace for training data quality. It goes beyond schema validation
to detect semantic errors, reasoning inconsistencies, and low-value training signal
that would silently corrupt a fine-tuning dataset.

Schema validation (e.g. Pandera) can check structure. This skill checks *meaning*.

---

## When To Use This Skill

Use this skill after generating agentic traces for SLM distillation, before fine-tuning.

Trigger phrases:
- "audit these traces"
- "check my training data"
- "are these traces good enough to train on"
- "why is my student model not learning tool calls"
- "review trace quality"

---

## Inputs

Provide one or more traces in any of these formats:

**Single trace (JSON):**
```json
{
  "conversations": [
    {"role": "system", "content": "..."},
    {"role": "user", "content": "Process claim for P-1001..."},
    {"role": "assistant", "content": "Thought: ...\nAction: lookup_policy({...})"},
    {"role": "user", "content": "Observation: {...}"},
    {"role": "assistant", "content": "Verdict: APPROVED\nPayout: $700\nReasoning: ..."}
  ]
}
```

**Batch (JSONL file path or pasted lines)**

**Optional context to provide:**
- What tools exist and what they return
- What a "correct" final output looks like
- Known class distribution (e.g. 40% APPROVED / 60% DENIED)

---

## Audit Dimensions

Evaluate every trace across these four dimensions:

### 1. Structural Integrity
*Can be partially caught by schema checks, but verify here too.*

- [ ] First turn is `system`
- [ ] At least one `user` turn with the task
- [ ] At least 2 `assistant` turns with `Action:`
- [ ] Final `assistant` turn contains a verdict/decision
- [ ] No `assistant` turn contains `Observation:` (hallucinated tool result)
- [ ] Roles alternate correctly (assistant never follows assistant without observation)

### 2. Semantic Consistency
*This is what schema checks cannot catch.*

- [ ] **Tool call order is logically valid**
  - Tools that depend on earlier results are called after, not before
  - Example violation: `calculate_payout` called before `check_rules` — payout is meaningless if claim is ineligible
  
- [ ] **Parameters match prior observations**
  - Values passed into tool calls must be traceable to earlier Observation outputs
  - Example violation: `lookup_policy` returns `deductible: 500`, but `calculate_payout` is called with `deductible: 1000`
  
- [ ] **Verdict is consistent with tool results**
  - If `check_rules` returns `eligible: false`, verdict must be DENIED
  - If `calculate_payout` returns `payout: 0`, verdict must be DENIED
  - Example violation: `check_rules` returns `eligible: false` but verdict is APPROVED

- [ ] **Reasoning matches the evidence**
  - The `Reasoning:` field must reference actual tool outputs, not invented facts
  - Example violation: Reasoning says "flood is covered" but `check_rules` Observation shows flood not in `policy_covers`

### 3. Thought-Action Alignment
*The Thought before each Action must logically lead to that Action.*

- [ ] If Thought says "I need to check eligibility" → Action should be `check_rules`, not `calculate_payout`
- [ ] If Thought says "I have all the information needed" → next turn should be a verdict, not another tool call
- [ ] Thought should not reference information not yet obtained
  - Example violation: Thought says "since the deductible is $500..." before `lookup_policy` has been called

Flag any trace where Thought and Action point in different directions — this teaches the student model incoherent reasoning chains.

### 4. Training Signal Value
*Not all valid traces are equally useful for training.*

Rate each trace on signal value:

**High value:**
- Edge cases (claim exactly at deductible, annual limit nearly exhausted)
- DENIED cases with non-obvious reasons (covered claim type but lapsed policy)
- Cases where multiple conditions interact (eligible type + active policy + BUT limit reached)
- Cases where the model must use all 3 tools

**Low value (consider removing or replacing):**
- Trivially approved claims with no interesting conditions
- Duplicate scenarios with only surface-level variation (same policyholder, same claim type, slightly different amount)
- Cases where verdict is determinable from step 1 alone (e.g. policy is lapsed → immediate DENIED)

**Toxic (must remove):**
- Any trace where the verdict contradicts the tool outputs
- Any trace where the model hallucinates an Observation
- Any trace where parameters are copied incorrectly between steps

---

## Output Format

For each trace audited, output:

```
TRACE #N — [PASS / FLAG / REJECT]

Structural:   ✓ / ✗ [issue]
Semantic:     ✓ / ✗ [issue]
Thought-Act:  ✓ / ✗ [issue]
Signal value: HIGH / MEDIUM / LOW / TOXIC

Diagnosis: [1-2 sentences explaining the most important issue, if any]
Action:     KEEP / REWRITE / DISCARD
```

After all traces, output a summary:

```
AUDIT SUMMARY
─────────────────────────────
Total audited:     N
Pass (keep):       N  (X%)
Flag (rewrite):    N  (X%)
Reject (discard):  N  (X%)

Top issues found:
  1. [most common issue type] — N traces
  2. [second most common]     — N traces
  3. ...

Dataset health: GOOD / MARGINAL / POOR
Recommendation: [one concrete next step]
```

---

## Diagnosis Patterns

Common failure patterns and what they indicate:

| Pattern | Likely Cause | Fix |
|---|---|---|
| Verdict contradicts `check_rules` output | Teacher model ignored tool result | Regenerate with lower temperature |
| Parameters don't match prior observations | Teacher model hallucinated values | Add explicit "use the exact value from the Observation" to system prompt |
| Thought-Action mismatch throughout | System prompt is ambiguous | Tighten the ReAct format instructions |
| All traces are trivially easy | Seed scenarios lack diversity | Add edge case seeds explicitly |
| Tool sequence always identical | Teacher found one path and repeats it | Add scenario variety; inject unusual cases |
| High structural pass rate but low semantic pass rate | Schema validation was masking real problems | This is exactly why this skill exists |

---

## Batch Audit Workflow

When auditing a full JSONL dataset (100+ traces), use this sampling strategy:

1. **Random sample 20 traces** — establish baseline quality
2. **Sample all DENIED traces** — DENIED cases are harder to generate correctly; audit all
3. **Sample traces near decision boundaries** — cases where claimed_amount ≈ deductible, or claims_this_year = max_claims - 1
4. **If issues found in sample > 10%** — audit the full dataset

Do not audit every trace individually for large datasets. Fix the generator prompt first, regenerate, then re-audit the sample.

---

## What This Skill Does NOT Do

- Does not run code or execute tool calls to verify Observation values
- Does not check whether the claimed payout amount is mathematically correct
  (use a calculator or the actual tool for that)
- Does not guarantee the fine-tuned model will learn correctly
  (trace quality is necessary but not sufficient)
- Does not replace held-out evaluation after training

---

## Example: Catching a Subtle Semantic Error

**Trace (looks fine at first glance):**
```
Action: lookup_policy({"user_id": "P-1002"})
Observation: {"plan_type": "Basic", "covers": ["fire", "theft"], "deductible": 1000, ...}

Action: check_rules({"claim_type": "storm", ...})
Observation: {"eligible": false, "reason": "storm not covered under Basic plan"}

Action: calculate_payout({"claimed_amount": 5000, "deductible": 1000, ...})
Observation: {"payout": 4000}

Verdict: DENIED
Payout: $0
Reasoning: Storm damage is not covered under this policy.
```

**What schema validation sees:** PASS (4 turns, 3 tool calls, has Verdict)

**What this skill catches:**
- `calculate_payout` was called after `check_rules` returned `eligible: false` — **this tool call should never happen**
- The model computed a payout for an ineligible claim, then ignored it
- This trace teaches the student model to call `calculate_payout` even for denied claims — **wasted compute and confused reasoning**

**Action: REWRITE** — remove the `calculate_payout` step, end after `check_rules` returns ineligible.

---

## Notes for Claude Code Usage

When used in Claude Code, this skill works best when you also provide:
- The tool signatures (function names + parameter names + types)
- One example of a known-good trace to use as reference
- The system prompt used to generate the traces

The more context about what "correct" looks like, the more precise the semantic audit will be.
