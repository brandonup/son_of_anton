# Subagent Model Selection

**When to load:** Before writing or editing a subagent spawn template, or when invoking `dispatching-parallel-agents`. Canonical source for which model each subagent runs on.

## Why model selection matters

Subagents inherit the parent session's model by default. If Dinesh runs on Opus, a Reviewer he spawns also runs on Opus — overkill for checklist-driven review.

**Principle: Brandon's priorities are (1) code quality / fewest bugs, (2) minimal token budget — in that order.** A shipped defect costs more tokens than upgrading the model that produced it (fix cycle = investigate + reproduce + fix + re-review + re-deploy + re-test). So quality-critical paths stay on capable models; savings come from non-quality-critical paths (research, routing, summarization).

## Required `model:` on Every Spawn

| Role | Model | Reason |
|---|---|---|
| **Reviewer (code review subagent)** | `sonnet` | Top defect categories (acl-leak, error-swallow, schema-mismatch, untested-infra) are checklist-detectable. Sonnet catches them. Different model from implementer adds perspective diversity. |
| **Gilfoyle (architecture / ADR / spec review subagent)** | `opus` | Design errors propagate to every downstream implementation. Quality-critical. |
| **Monica (AI systems advisor subagent)** | `opus` | Architectural + eval reasoning. Quality-critical. |
| **Dinesh subagent (changes requested, parallel ticket)** | `sonnet` default; `opus` when ticket involves multi-file schema, complex async, or new subsystem | Implementation quality is the primary defect surface |
| **Jared question-routing subagent** | `haiku` | Pattern match: ANSWERED vs ESCALATE |
| **Jared spec-consultation subagent** | `sonnet` | Lightweight reasoning over MEMORY.md and policies |
| **Jìan QA subagent (running an existing test plan)** | `haiku` | Executing a defined plan, not designing one |
| **Jìan eval-design subagent (new eval suite)** | `sonnet` | Some reasoning, but checklist-driven |
| **Richard process-analysis subagent** | `sonnet` | Structured diagnostic work |
| **Explore subagent (file/keyword lookup)** | `haiku` | Information gathering, not synthesis |
| **General-purpose research subagent** | `haiku` | Web search, doc lookup, summarization |
| **Memory writes / retrospective subagent** | `haiku` | Summarization with a fixed schema |
| **`dispatching-parallel-agents` for code tasks** | `sonnet` per child | Implementation parallelism |
| **`dispatching-parallel-agents` for research tasks** | `haiku` per child | Each child does information gathering |

## Escalation (when to upgrade mid-flight)

Full triggers and protocol: [`model-escalation.md`](model-escalation.md). The short version: **don't silently spawn Opus when Sonnet was planned, and don't silently undershoot when the task warrants Opus.** Stop and ask Brandon when a trigger fires.

## When `model:` Is Missing on a Spawn Template

Treat it as a bug. Either find the right value in the table above and add it, or stop and ask Brandon.

## Don't Use This Policy For Session-Level Model

Session-level model (when Brandon runs `/start <agent>`) is Brandon's call. This policy only governs the `model:` parameter on Agent-tool subagent spawns. Each agent file's "Recommended Model" section is the session-level guidance.
