# Notes File Format

## Design Principles

- **Bullet lists, not tables** — trivially appendable, no row formatting overhead
- **Topic tags** on every item — enables fast scanning (`grep "\[auth\]" notes.md`)
- **Sections created on-demand** — start with Design Intent + Checkpoint only, add sections when items exist
- **Flat within sections** — no sub-grouping; tags carry the topic signal
- **Cold-start header** — Design Intent + latest Checkpoint always at top
- **Simplified Technical English** in every entry: short sentences, active voice, one term for one concept (see the main discovery skill, Language and Style)

## Template

```markdown
# {Topic} — Discovery Notes

## Status: In progress | Paused at {topic} | Solo pre-read — awaiting human | Complete
## Session: {date}
## Deliverables: adr={path}, acceptance={path}

(Add the Deliverables line only when a deliverable path differs from the default. See Session Deliverables.)

---

## Design Intent

(Write at session start, when the explorer accepts a goal in Goal Refining. 1-3 sentences.)

## Checkpoint (latest)

(Narrative synthesis of where we are. Updated every ~10 decisions or at topic transitions. Previous checkpoints move to archive at bottom.)

---

## Scope

**In:** (what we're designing/deciding)
**Out:** (what we've explicitly excluded and why)

---

## Fundamentals

(Irreducible truths discovered through first-principles decomposition. Decisions must trace back to these.)

- **F1** [topic-tag] Fundamental truth
  Derived from: what was decomposed to reach this
  Decisions anchored: D#, D#

---

(Sections below are created on-demand. Do not scaffold empty sections.)

## Decisions

- **D1** [topic-tag] Decision statement
  Why: rationale
  Rejected: alternatives considered
  Confidence: firm | tentative | provisional (→ Q#)

- **D2** [topic-tag] Decision statement
  Why: rationale
  Confidence: firm
  Supersedes: D1

## Assumptions

- **A1** [topic-tag] Assumption statement
  Status: unverified | validated | invalidated (→ D#)
  Impact if wrong: which decisions break

## Constraints

- **C1** [topic-tag] Constraint statement
  Source: who/what imposed this

## Open Questions

- **Q1** [topic-tag] Question
  Context: why this matters
  ~~Resolved: → D#~~  (strike through when answered)

## Parking Lot

- **P1** [topic-tag] Deferred topic
  Context: why it came up
  Blocks: D# or nothing

## Contradictions

- **X1** Conflict description
  Between: D# and D#
  Resolution: explorer's call | pending

## Expert Agents

(Registry of spawned expert agents. Consult before spawning new ones — reuse where possible.)

- **E1** [Domain] Expert — agent ID: {id}
  Scope: what they were asked to review
  Status: active | completed
  Findings: pass | issues: ...
  Decisions covered: D#-D#
  Can reuse for: topics this expert is qualified to review next

## Context & References

(Key files, codebase findings, architecture notes — anything the next agent needs)

---

## Checkpoint Archive

### CP1 — {topic} — {date}
(previous checkpoint narratives, moved here when superseded)
```

## The Seven Buckets

### Fundamentals (F1, F2, ...)
- Irreducible truths discovered through first-principles decomposition — not given externally (those are Constraints) but derived by the facilitator, who decomposes the goal until no further "why?" has an answer. The explorer corrects the draft
- Established during the decomposition phase early in the session, but can be added anytime
- Every decision should trace back to at least one fundamental. If a decision can't, it's worth questioning
- Unlike constraints (immutable inputs), fundamentals are discovered truths — they can be revised if the decomposition was wrong, but this should be rare and significant
- Record `Derived from:` to show the decomposition chain that produced this truth
- Record `Decisions anchored:` and update as new decisions reference this fundamental

### Decisions (D1, D2, ...)
- Source of truth — if a decision contradicts an earlier artifact, the decision wins
- Always include: rationale, alternatives rejected, confidence level
- Tag with topic labels: `[pricing]`, `[auth]`, `[data-model]` — items can have multiple tags
- When a decision supersedes an earlier one, add `Supersedes: D#` and mark the earlier one
- Confidence levels:
  - **firm** — committed, would need strong reason to revisit
  - **tentative** — best current thinking, revisit if we learn more
  - **provisional** — placeholder until a question is answered (`→ Q#`)

### Assumptions (A1, A2, ...)
- Things the explorer treats as true but hasn't verified
- Actively hunt for these — they're the most common source of downstream failure
- Track status: `unverified` → `validated` / `invalidated (→ D#)`
- When invalidated, trace which decisions are affected
- Record impact: "if wrong, D3 and D7 need redesign"

### Constraints (C1, C2, ...)
- Non-negotiable boundaries that shape the solution space
- Record the source (who/what imposed this constraint)
- These don't change through discussion — they're inputs, not outputs

### Open Questions (Q1, Q2, ...)
- Questions **you raised** that affect design or implementation
- Never have more than 1-2 open at a time — resolve before opening more
- When answered, strike through and create a Decision: `~~Q3~~ → D12`

### Parking Lot (P1, P2, ...)
- Topics **explicitly deferred by the explorer**
- You may flag when a parked item is relevant: "P3 may connect here — your call"
- But never advocate for pulling it in — that's the explorer's decision
- Record what the item blocks (if anything) so the explorer can prioritize

### Contradictions (X1, X2, ...)
- When you detect that a new statement or decision conflicts with an earlier one, flag it
- Present both sides neutrally: "D3 says X, but what you just said implies Y"
- The explorer resolves — you record the resolution

## Solo-Mode Write-Permissions

In **solo** presence (step-zero discovery — see the main skill's Modes section), you populate buckets from the ticket and the codebase alone, with no human present. The buckets are unchanged; what changes is what you may *resolve*. The governing principle: **try hard to answer, not to decide.**

| Bucket | Solo-mode permission |
|---|---|
| Fundamentals | Populate freely — derivable from ticket + code |
| Constraints | Populate freely — often explicit in code/ticket |
| Decisions | Record decisions **already embodied in the codebase** (e.g. existing architecture). Do **not** make new decisions. |
| Contradictions | Populate freely — surfacing conflicts is exactly what solo discovery is for |
| Parking Lot | Populate freely |
| Open Questions | **Append-only.** Add questions; never resolve them. |
| Assumptions | **Append-only.** Record assumptions you're making, clearly flagged as unconfirmed; never elevate an assumption into a decision. |

Open Questions and unconfirmed Assumptions stay **visibly unresolved** until the human joins. Resolution — closing a question into a Decision, validating/invalidating an assumption, elevating an assumption into a decision — is a **facilitated-phase activity only**. A solo pass that quietly closes questions by guessing produces a file that looks aligned but has buried its uncertainty; that defeats the purpose.

### Executive summary (the solo terminal checkpoint)

A solo pass ends by writing its executive summary **inline as the latest Checkpoint** (not a separate file), and setting Status to `Solo pre-read — awaiting human`. It reuses the normal checkpoint-synthesis machinery, formatted as a human pre-read with this structure:

1. **Problem statement, in the agent's own words** — one paragraph, then the candidate goals with the recommended one first.
2. **Proposed approach** — the shape of the solution, briefly.
3. **Depth used** — `deep` or `shallow`, with a one-line reason. The agent infers it. The human is not asked to confirm it.
4. **Decisions needed from you** — a ranked list, most-blocking first. Each item: the decision; why it's blocked; and the agent's recommended default with reasoning.

The "Decisions needed" list is normally backed by the append-only Open Questions (and unconfirmed Assumptions) recorded during the pass — the summary ranks and frames them for the human, it does not resolve them.

## Session Deliverables

A session that ends with Status `Complete` can write two files next to the notes file. Both are optional. The facilitator asks the explorer at wrap-up which ones to write. Both files derive from the notes file. They cite item IDs. They hold no decision, assumption, or question that the notes file does not hold. A gap is an outcome or a decision that a deliverable cannot state without a fact the notes file does not hold. If a deliverable exposes a gap, add a `Q#` to the notes file first. Tell the explorer.

An **active decision** is a decision that no later decision supersedes. Provisional decisions are active.

Both files are derived artifacts. Rewrite each requested file in full at every `Complete` wrap-up. When a `Complete` session resumes, set the notes Status to `In progress` and set the `## Status:` line of each deliverable to `Stale (rewrite at wrap-up)`.

Write both files in ASD-STE100, like the notes file.

### Location

The default location for both files is next to the notes file, in `.planning/discovery/{topic}/`. Three sources can change it, in this order of precedence:
1. The explorer names a directory or a file path for either file, at any point in the session.
2. The project instructions (for example `CLAUDE.md`) name a default location for ADRs or for acceptance tests.
3. The default applies.

Rules:
- Record every non-default path in the notes header: `## Deliverables: adr={path}, acceptance={path}`. Write the line as soon as the path is known. Name only the files that differ from the default. Resume, rewrite, and stale marking read this line to find the files.
- When the explorer names a directory, keep the default file name inside it. When the explorer names a file path, use it as given.
- When the target directory already holds ADRs or feature files, follow their file naming, numbering, and title format. Keep the template body. For example, `docs/adr/0007-gas-publish.md` with the title `# ADR 0007: Gas publish` when the directory holds `0006-*.md` with that title format.
- When the acceptance path ends in `.feature`, write the Gherkin block alone, without the Markdown wrapper. Put the Status, Date, and Source lines in a `#` comment block at the top. The `Feature:` line carries the title. Put the **Decisions not covered** list in a `#` comment block at the end.

### ADR (`{topic}-adr.md`)

One Architecture Decision Record for the topic. Write one ADR by default. If the firm decisions form independent groups that a team could reverse separately, write one numbered ADR per group (`ADR-001`, `ADR-002`) in the same file. Each one uses the full structure below.

Derivation rules:
- **Title**: the topic slug, as in the notes file name, unless the target directory has its own title format (see Location).
- **Status**: `Accepted` when every cited decision is firm. `Proposed` when any cited decision is tentative, or when the explorer asked for the ADR before the session was complete. Give the reason after `Proposed`, for example `Proposed (D7 is tentative)`. Only the decisions under **Decision** count. Deferred decisions do not change the Status.
- **Context**: from Design Intent, Scope, Fundamentals, and Constraints. Cite `F#` and `C#`.
- **Decision**: from the active decisions. Cite each one, for example `(D4)`. Skip superseded decisions. List provisional decisions under **Deferred** with their `Q#`.
- **Consequences**: from unverified Assumptions, Contradictions with `Resolution: pending`, and open Questions that touch the cited decisions. State what the team accepts and what it must watch. Cite `A#`, `X#`, and `Q#`.
- **Rejected alternatives**: from the `Rejected:` line of each decision under **Decision**. Take the reason from the `Why:` line. Deferred decisions have no entry here.

Template:

```markdown
# ADR: {Topic}

## Status: Accepted | Proposed ({reason}) | Stale (rewrite at wrap-up)
## Date: {date}
## Source: .planning/discovery/{topic}/{topic}-notes.md

## Context

(One short paragraph. Cite F# and C#.)

## Decision

- Decision statement (D#)
- Decision statement (D#)

### Deferred

- Decision statement (D#, waits for Q#)

## Consequences

- What the team accepts or must watch (A#, X#, or Q#)

## Rejected alternatives

- Alternative: why it lost (D#)
```

Omit the **Deferred** heading when no provisional decision exists. Group the bullets under **Decision** by topic tag when that list has more than five bullets. Deferred bullets do not count.

### Acceptance criteria (`{topic}-acceptance.md`)

Gherkin scenarios that a human can verify. Each scenario describes what a user or a system observes. It does not describe implementation.

Derivation rules:
- Start from Design Intent and the Scope **In** list. Write one or more scenarios for each observable outcome.
- Add a scenario for each Constraint that a test can observe. A constraint tag on a decision scenario also counts as coverage.
- Tag each scenario with the decisions and the constraints it depends on: `@D2 @D6 @C1`. A scenario that depends on none has no tag.
- Write one `Feature` for the topic. Group the scenarios in one `Rule` block per topic tag. Omit a `Rule` block that has no scenario. One `Feature` per file keeps the block valid for Cucumber and similar tools.
- Skip superseded and provisional decisions. A provisional decision waits for its `Q#`. A Scope **In** item whose decisions are all provisional gets no scenario yet. Its decisions appear under **Decisions not covered**.
- Write no scenario for a Scope **Out** item.
- After the scenarios, list every active decision that no scenario tags under **Decisions not covered**. Add every constraint that no scenario tags to the same list. Give a reason for each one. Never drop a decision or a constraint silently.

Template:

````markdown
# Acceptance Criteria: {Topic}

## Status: Current | Stale (rewrite at wrap-up)
## Date: {date}
## Source: .planning/discovery/{topic}/{topic}-notes.md

```gherkin
Feature: {Topic}

  Rule: {topic-tag}

    @D2 @D6
    Scenario: {short name}
      Given {precondition}
      When {action}
      Then {observable result}
      And {observable result}

  Rule: {topic-tag}

    @C1
    Scenario: {short name}
      Given {precondition}
      When {action}
      Then {observable result}
```

## Decisions not covered

- **D#**: reason. For example: an internal choice with no observable behavior.
````

## Compacted Format

When notes grow large, they can be compacted via `/compact-notes {topic}` into multiple files for better retrieval and reduced context. Compaction is **lossless** — every item is preserved.

### Compacted directory structure

```
.planning/discovery/{topic}/
├── {topic}-notes.md          ← Index file (Design Intent, Checkpoint, Scope, file map, ID quick reference)
├── {topic}-adr.md            ← Session deliverable, unchanged by compaction (if it exists)
├── {topic}-acceptance.md     ← Session deliverable, unchanged by compaction (if it exists)
├── fundamentals.md           ← All F# entries (cross-cutting anchors)
├── topics/
│   ├── {tag1}.md             ← All items tagged [tag1], organized by bucket
│   ├── {tag2}.md             ← All items tagged [tag2], organized by bucket
│   └── general.md            ← Items with no topic tag
├── experts.md                ← Expert Agents registry
├── references.md             ← Context & References
└── checkpoint-archive.md     ← Archived checkpoints
```

### How to detect compacted notes

The index file (`{topic}-notes.md`) contains `## Compacted: yes` when notes have been compacted.

### Reading compacted notes

When continuing a session with compacted notes:
1. Read `{topic}-notes.md` (index) for Design Intent, Checkpoint, Scope, and file map
2. Read `fundamentals.md` for the foundational truths
3. Read topic files on-demand based on what the explorer wants to discuss
4. Don't read all topic files at once — the point of compaction is to reduce context

### Writing to compacted notes

When adding new items during a session with compacted notes:
- Write new items to the appropriate topic file under `topics/`
- New fundamentals go to `fundamentals.md`
- Update the index file's ID Quick Reference and item counts
- If a new topic tag appears, create a new `topics/{tag}.md` file

### Cross-referenced items

Items with multiple topic tags live in their primary tag's file (first tag listed). Other tag files contain a cross-reference pointer:

```markdown
- ↗ **D5** also tagged [{this-tag}] — see `topics/{primary-tag}.md`
```

## Why This Structure

1. **Append-only workflow**: adding an item = add a bullet. No table columns to maintain.
2. **Cross-bucket scanning**: `grep "\[auth\]" notes.md` finds all auth-related items in one pass.
3. **Contradiction detection**: all decisions in one flat list — scan D1-D30 linearly.
4. **No classification tax**: no "which thread does this belong in?" decision. Tags are lightweight and an item can have multiple: `[auth][ux]`.
5. **Progressive growth**: a 5-minute session has 3 sections. A 2-hour session has 10. No empty scaffolding.
6. **Cold start in 10 seconds**: Design Intent → latest Checkpoint → section headers → ready.
