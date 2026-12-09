# Notes File Format

Location: `.planning/discovery/{topic}/{topic}-notes.md`. `{topic}` is a short kebab-case slug of the topic.

## Principles

- **Bullets, not tables.** To add an item, append a bullet.
- **A topic tag on each item**: `[auth]`, `[pricing]`. An item can have more than one tag: `[auth][ux]`. A search for `[auth]` then finds the auth items in all buckets.
- **Flat sections.** Do not make sub-groups in a bucket. The tags carry the topic.
- **Sections on demand.** Start with Design Intent and Checkpoint only. Add Scope as soon as the goal gives a limit. Add each other section when its first item exists. Do not write empty sections.
- **Cold start at the top.** Design Intent and the latest Checkpoint come first. A new agent starts from them.
- **Stable IDs.** Number the items of each bucket in order: `D1`, `D2`. Never reuse or renumber an ID. Other items and the deliverables cite the IDs.
- **Simplified Technical English** in every entry (see Language and style in `SKILL.md`).

## Template

```markdown
# {Topic} — Discovery Notes

## Status: In progress | Paused at {thread} | Solo pre-read — awaiting human | Complete
## Session: {date}
## Deliverables: adr={path}, acceptance={path}

---

## Design Intent

(The goal that the explorer accepted. 1-3 sentences.)

## Checkpoint (latest)

(A short narrative: where the session is, what is decided, what is open.)

---

## Scope

**In:** (what the session designs or decides)
**Out:** (what is excluded, and why)

---

## Fundamentals

- **F1** [topic-tag] Fundamental truth
  Derived from: the decomposition chain that gave this truth
  Decisions anchored: D#, D#

---

## Decisions

- **D1** [topic-tag] Decision statement
  Why: rationale
  Rejected: alternatives considered
  Confidence: firm | tentative | provisional (→ Q#)
  Superseded by: D2

- **D2** [topic-tag] Decision statement
  Why: rationale
  Rejected: alternatives considered
  Confidence: firm
  Supersedes: D1

## Assumptions

- **A1** [topic-tag] Assumption statement
  Status: unverified | validated | invalidated (→ D#)
  Impact if wrong: the decisions that break

## Constraints

- **C1** [topic-tag] Constraint statement
  Source: who or what imposed it

## Open Questions

- **Q1** [topic-tag] Question
  Context: why this matters

- ~~**Q2**~~ [topic-tag] Question
  Context: why this matters
  Resolved: → D#

## Parking Lot

- **P1** [topic-tag] Deferred topic
  Context: why it came up
  Blocks: D# or nothing

## Contradictions

- **X1** [topic-tag] Conflict description
  Between: the two sides (item IDs, code paths, or statements)
  Resolution: pending | the explorer's resolution

## Expert Agents

- **E1** [Domain] Expert
  Scope: what the agent reviewed
  Status: active | completed
  Findings: pass | issues: ...
  Decisions covered: D#-D#

## Context & References

(Key files, codebase findings, architecture notes: what the next agent needs.)

---

## Checkpoint Archive

### CP1 — {thread} — {date}
(An earlier checkpoint.)
```

## Header lines

- **Status.** `In progress` during a session. `Paused at {thread}` when the session stops before completion: name the thread where it stopped. `Solo pre-read — awaiting human` at the end of a solo pass. `Complete` when the explorer closes the topic.
- **Session.** The date of the first session, as `YYYY-MM-DD`. Add the date of each later session.
- **Deliverables.** Add this line only when a deliverable path differs from the default. Name only the files that differ. Write it as soon as the path is known. Resume and wrap-up read this line to find the files.

## Buckets

**Fundamentals (`F#`).** Irreducible truths that you derive when you decompose the goal. The explorer corrects the draft. Each decision traces to one or more fundamentals. Question a decision that does not. Keep `Decisions anchored:` current when a new decision cites the fundamental. A fundamental changes only if the decomposition was wrong. That is rare and significant.

**Decisions (`D#`).** The source of truth. If a decision contradicts an earlier artifact, the decision wins. Each decision has a reason, the rejected alternatives, and a confidence:
- `firm`: committed. A change needs a strong reason.
- `tentative`: the best current thinking. Examine it again if the session learns more.
- `provisional (→ Q#)`: a placeholder until the question has an answer.

When a decision replaces an earlier one, add `Supersedes: D#` to the new one and `Superseded by: D#` to the old one. Do not delete the old one.

**Assumptions (`A#`).** Statements that the session treats as true and that nobody verified. They are the most frequent cause of later failures, so look for them. When an assumption is invalidated, examine the decisions in its `Impact if wrong:` line.

**Constraints (`C#`).** Limits imposed from outside. They are inputs. Discussion does not change them.

**Open Questions (`Q#`).** Questions that affect the design and have no answer yet. You or the explorer can raise them. When a question gets an answer, strike through its ID and add `Resolved: → D#`. If the answer is a fact and not a decision, write the fact after `Resolved:`.

**Parking Lot (`P#`).** Topics that are deferred. In a facilitated session, the explorer defers them. Only the explorer brings a parked item back.

**Contradictions (`X#`).** Conflicts between two sources: items, the code, the ticket, or project documents. State both sides neutrally. The explorer resolves the conflict. You record the resolution.

**Expert Agents (`E#`).** One entry for each review by a background agent. The entry records what the review covered, so that a later session does not repeat it. If you record an agent ID, use it only in the session that started the agent. A later session cannot resume that agent.

## Checkpoints

Write a new checkpoint at each topic transition, or after about 10 new decisions. Move the previous checkpoint to the Checkpoint Archive with the next `CP#` number. The latest checkpoint and the Design Intent must be sufficient for a cold start.
