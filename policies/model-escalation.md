# Model Escalation Protocol

**When to load:** At the start of any task, mid-task if new complexity emerges, and before spawning a subagent. Decides whether to escalate from a less-capable model (typically Sonnet) to Opus, or to recommend Brandon do so.

**Authority:** This policy works with [subagent-models.md](subagent-models.md). That file is the model table for spawning subagents. This file is the protocol for *deciding when to upgrade* — for both session-level and subagent decisions.

---

## Purpose

Brandon's priorities are (1) code quality / fewest bugs, (2) minimal token budget. The subagent-model table sets defaults aligned with that order. This protocol prevents quality regressions when a task at a default model genuinely needs Opus — by **stopping and asking** before silently churning at a model that's underpowered, and by **not silently upgrading** when a more capable model isn't warranted.

The cost of escalating unnecessarily is small (a few sentences of conversation + one Opus session). The cost of NOT escalating when warranted is a shipped defect — which costs an entire fix cycle.

---

## When to Escalate

Apply at three checkpoints:

1. **Session start, after reading the ticket / understanding the task.** Before moving to `In Progress`, run the trigger checklist below.
2. **Mid-task, if new complexity emerges.** When the work turns out to be bigger than the ticket suggested.
3. **Before spawning a subagent at a planned Sonnet model.** Same trigger checklist applies — don't silently upgrade, don't silently undershoot.

---

## Escalation Triggers

If **any** of the following apply, escalation is warranted:

### Architectural / Design
- Touches >3 files with cross-cutting concerns (not just CRUD across layers)
- Introduces a novel architectural decision not covered by an existing ADR
- Schema design touching >2 related tables, or any change with cascading FKs / migration ordering
- Cross-cutting policy decision (touches authorization, error-handling, observability across surfaces)

### Concurrency / Atomicity
- Race conditions, distributed state, eventual consistency
- Atomic read-modify-write patterns where transactions need to be designed
- Fire-and-forget patterns where ordering or backpressure matters

### Subtle Reasoning
- Reviewer rejected the prior round and the issue is **not** on the verification checklist (i.e., it required reasoning, not pattern-matching)
- Eval design where the success criteria are open-ended (not "pass/fail per case")
- LLM prompt engineering where the failure mode isn't measurable by an existing eval

### Explicit Signal from Brandon
- Brandon described the task as "tricky", "non-obvious", "important to get right", or similar
- Brandon mentioned a past incident this task is meant to prevent

### Do NOT Escalate For
- Routine bug fixes (single-file, checklist-detectable defect)
- Standard CRUD endpoint following an existing pattern
- UI tweaks (color, copy, layout adjustment)
- Test additions for existing behavior
- Documentation updates
- Memory writes, retrospectives, ticket triage
- File / keyword lookup

The goal is **honest assessment**, not safety theater. Don't escalate "to be safe" on routine work — that defeats the budget priority. The question to ask yourself: would a senior dev want a second pair of eyes on this before merging?

---

## How to Escalate

When a trigger fires, **stop and tell Brandon**. Don't start work. Don't silently spawn a higher-cost subagent.

Format:

```
Detected escalation trigger: [one-line description of what fired]
Reason: [why this needs Opus, e.g., "schema touches 3 related tables with cascading FKs"]
Options:
  (1) Escalate — end this session, start a new Opus session on the same ticket
  (2) Proceed at current model anyway
  (3) Defer the ticket and pick a different Todo
What would you like to do?
```

Then wait for Brandon's decision. Don't proceed without one.

For subagent spawns:

```
Planning to spawn [Reviewer/Gilfoyle/etc.] on [planned model].
Trigger detected: [description]
Recommend upgrading to Opus for this spawn. Proceed?
```

---

## When Brandon Picks "Proceed at Current Model"

That's a valid choice — quality and budget are his tradeoff. Note the decision in the ticket comment (so future Richard analysis can correlate quality outcomes with model choices), and continue.

---

## When Brandon Picks "Escalate"

For session-level: end this session cleanly. Brandon will `/start` a new session with Opus on the same ticket. Do not try to continue.

For subagent: spawn with `model: "opus"` as Brandon directed. Note the upgrade in the spawn template's reasoning.

---

## What This Protocol Is NOT

- **Not a license to escalate freely.** The whole point of running Sonnet-by-default is to capture the budget savings. Escalating on every task makes that pointless.
- **Not an autonomy reduction.** Routine work proceeds without check-ins. The protocol fires only when a real trigger hits.
- **Not a guarantee of bug-free output.** It's a quality gate at the model-selection level. Verification, review, and Reviewer still run as normal — escalation is an additional safeguard, not a replacement.
