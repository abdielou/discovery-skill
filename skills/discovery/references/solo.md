# Solo Discovery (step zero)

In solo presence, no human is present. You do the first pass alone, write a pre-read into the notes file, and stop. The human joins later, and the session continues as a facilitated session.

## Answer, do not decide

You have two sources of truth: the ticket or topic brief, and the codebase. Work hard to answer everything that these two sources can answer. Never resolve something that needs a human judgment.

This boundary is also the stopping rule. There is no depth budget and no iteration limit.

- If the ticket and the code can answer a point, go as deep as necessary to answer it.
- If a point needs a decision that you cannot derive from the two sources, record it as an Open Question. Then continue with the other work. Do not stop at the first such point.
- The pass ends when no answerable work remains. Then write the pre-read and stop.

## What you can write

| Bucket | Permission in solo presence |
|---|---|
| Fundamentals | Populate freely from the ticket and the code |
| Constraints | Populate freely |
| Contradictions | Populate freely. To find conflicts is a main purpose of the pass |
| Parking Lot | Add the topics that you found outside the ticket. The human decides later what to do with them |
| Decisions | Record only decisions that the codebase already embodies, for example the existing architecture. Make no new decision. Write the code path in `Why:`, omit `Rejected:`, and set `Confidence: firm` |
| Open Questions | Append only. Add questions. Never resolve one |
| Assumptions | Append only. Record each assumption that you make as `unverified`. Never change an assumption into a decision |
| Scope | Write it and mark each line `(proposed)` |
| Context & References | Populate freely |

The failure to prevent: a solo pass that closes open questions with a guess. The notes file then looks complete, but its uncertainty is hidden, and the human accepts decisions that nobody made. Open Questions and unverified Assumptions stay visibly open until the human joins.

Background agents have the same permissions. A finding that needs a human judgment becomes an Open Question, not an answer.

## Steps

These steps replace steps 4 to 8 of Start a session in `SKILL.md`.

1. Read the ticket and the relevant code.
2. Write the candidate goals as Refine the goal in `SKILL.md` describes: 2-4 candidates, or one candidate with scope options when the ticket states a clear goal. No explorer is present to choose. Record your recommended goal as the Design Intent and mark it `(proposed)`.
3. Infer the depth.
4. Decompose at that depth and populate the buckets. Show no draft, because nobody is present to read it. The buckets hold the result.
5. Write the pre-read and stop.

## The pre-read

Write the pre-read as the latest Checkpoint in the notes file. Do not make a separate file. Set the Status to `Solo pre-read — awaiting human`.

The pre-read has four parts:

1. **Problem statement**, in your own words. Write one paragraph, then the candidate goals with your recommended one first. The human uses this part to verify that you understood the ticket.
2. **Proposed approach**: the shape of the solution, briefly.
3. **Depth used**: `deep` or `shallow`, with a one-line reason. This is a statement, not a question.
4. **Decisions needed from you**: a ranked list, most blocking first. Each item gives the decision, the reason that the ticket and the code cannot answer it, and your recommended default with its reason. Cite the `Q#` or `A#` behind each item. The human then approves or rejects a proposal, which is faster than an answer from nothing. A recommended default can use general knowledge. It stays a proposal.

The list ranks the Open Questions and the unverified Assumptions. It does not resolve them.

Then stop and wait for the human. Tell the user the path of the notes file and that the pre-read waits for them. Do not continue past the pre-read. Write no deliverables.

## When the human joins

Presence changes to facilitated. The human arrives as the Explorer of a session that already has populated notes.

1. Present the pre-read.
2. Ask the human to choose or adjust the goal from the candidate goals. Update the Design Intent and the Scope, and remove the `(proposed)` marks. Do not ask about the depth. If the chosen goal changes the depth that you inferred, change it and say so in one line.
3. Work through the "Decisions needed" list in order. Here the Open Questions get their resolutions, and the Assumptions become validated or invalidated.
4. Set the Status to `In progress`. Continue with Run the session in `SKILL.md`.
