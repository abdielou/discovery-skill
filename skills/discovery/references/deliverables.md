# Session Deliverables

A session can write two optional files:

- `{topic}-adr.md`: one Architecture Decision Record (ADR) for the topic.
- `{topic}-acceptance.md`: acceptance criteria as Gherkin scenarios.

## Rules

- **The notes file stays the source of truth.** Both files derive from it and cite item IDs. They hold no decision, assumption, or question that the notes file does not hold.
- **Gap.** A gap is an outcome or a decision that a deliverable cannot state without a fact that the notes file does not hold. If a deliverable exposes a gap, record a `Q#` in the notes file first. Add one sentence about it to the final checkpoint. Then write the deliverable around the gap, and tell the explorer.
- **Write each requested file in full at every `Complete` wrap-up.** The files are derived artifacts. Overwrite the old version. Do not patch it.
- **Early request.** When the explorer asks for a file before the session is complete, write it at once. Set the ADR Status to `Proposed (session in progress)`. Rewrite the file at wrap-up.
- **Active decision.** An active decision is a decision that no later decision supersedes. Provisional decisions are active.
- Write both files in Simplified Technical English, like the notes file.

## Location

The default location for both files is next to the notes file, in `.planning/discovery/{topic}/`. Three sources can change it, in this order of precedence:

1. The explorer names a directory or a file path for either file, at any point in the session.
2. The project instructions (for example `CLAUDE.md`) name a default location for ADRs or for acceptance tests.
3. The default applies.

Rules:

- Record every non-default path in the notes header: `## Deliverables: adr={path}, acceptance={path}`. Write the line as soon as the path is known. Name only the files that differ from the default.
- When the explorer names a directory, keep the default file name inside it. When the explorer names a file path, use it as given.
- When the target directory already holds ADRs or feature files, follow their file naming, numbering, and title format. Keep the template body. For example, write `docs/adr/0007-gas-publish.md` with the title `# ADR 0007: Gas publish` when the directory holds `0006-*.md` with that title format.
- When the acceptance path ends in `.feature`, write the Gherkin block alone, without the Markdown wrapper. Put the Status, Date, and Source lines in a `#` comment block at the top. The `Feature:` line carries the title. Put the **Decisions not covered** list in a `#` comment block at the end.

## ADR (`{topic}-adr.md`)

Write one ADR by default. If the firm decisions form independent groups that a team could reverse separately, write one numbered ADR per group (`ADR-001`, `ADR-002`) in the same file. Each one uses the full structure below.

Derivation rules:

- **Title**: the topic slug, as in the notes file name, unless the target directory has its own title format (see Location).
- **Status**: `Accepted` when every cited decision is firm. `Proposed` when a cited decision is tentative, or when the explorer asked for the ADR before the session was complete. Give the reason after `Proposed`, for example `Proposed (D7 is tentative)`. Only the decisions under **Decision** count. Deferred decisions do not change the Status.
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

## Acceptance criteria (`{topic}-acceptance.md`)

Gherkin scenarios that a human can verify. Each scenario describes what a user or a system observes. It does not describe implementation.

Derivation rules:

- Start from Design Intent and the Scope **In** list. Write one or more scenarios for each observable outcome.
- Add a scenario for each Constraint that a test can observe. A constraint tag on a decision scenario also counts as coverage.
- Tag each scenario with the decisions and the constraints that it depends on: `@D2 @D6 @C1`. A scenario that depends on none has no tag.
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
