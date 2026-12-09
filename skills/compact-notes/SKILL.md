---
name: compact-notes
description: Use when the notes of a discovery topic under `.planning/discovery/` are too large for one read or mix many topics. Also use when the user asks to compact, split, or organize discovery notes, or invokes /compact-notes.
---

# Compact Discovery Notes

Split the notes file of a discovery topic into an index and several topic files. A later session then reads the index and only the topics that it needs.

This skill is self-contained. The notes file itself shows the item format: sections per bucket, and items with the IDs `F#`, `D#`, `A#`, `C#`, `Q#`, `P#`, `X#`, `E#`.

## Rules

**Compaction loses no fact.** It can merge duplicates, shorten resolved items, and reword entries. The Consolidation Log records each merge and each shortened item.

1. Each item ID of the original is in an output file, or the Consolidation Log names the item that replaced it.
2. Keep all metadata of an active item: the reason, the confidence, the status, the tags, and the cross-references.
3. Keep the header lines, the Design Intent, the latest Checkpoint, and the Scope in the index. Keep every archived checkpoint and every reference.
4. Never renumber an ID. Never use a merged ID again.
5. **Reword each entry into ASD-STE100 Simplified Technical English**: short sentences, active voice, one term for one thing. This is a change of words only. Keep the facts, the IDs, the tags, the metadata labels, the cross-references, the domain terms, and the code identifiers exactly as they are. If a new wording would drop or change a fact, keep the original wording.
6. The deliverable files are not notes. They are `{topic}-adr.md`, `{topic}-acceptance.md`, or the paths in the `## Deliverables:` header line. Do not change them.

## Process

### 1. Read

Find the topic in the user's message. If there is none, use the most recent notes file under `.planning/discovery/`, or ask.

Read `.planning/discovery/{topic}/{topic}-notes.md`. If it does not exist, tell the user and stop. If it contains `## Compacted: yes`, read the index and all the files that it lists. Then ask the user if they want a new compaction of the items added since the last one.

### 2. Consolidate

Examine all items before you split them.

- **Duplicates.** Two IDs record the same fact, in the same words or in different words. Keep one item with the metadata of both. When the two are in different buckets, keep the stricter one: a Constraint outranks an Assumption. Log the merge.
- **Superseded decisions.** Keep the active decision in the Decisions section. Move the superseded one to a `### Superseded` subsection of the same topic file, with all its metadata.
- **Resolved questions.** Shorten a resolved question to one line: `- ~~**Q3**~~ Resolved: → D12`. Do this only when the linked decision holds the answer and the reason. If the question context holds a fact that the decision does not, keep that fact.
- **Validated assumptions.** Shorten to one line with the ID, the statement, and the validation note. Drop `Impact if wrong:`. Keep an invalidated assumption in full, because its linked decision needs the context.
- **Cross-references.** Make each `Decisions anchored:` list complete, and remove superseded decisions from it. Make sure that each `Impact if wrong:` line and each `Supersedes:` line cites an ID that exists. A supersede chain must not be circular.

Write a Consolidation Log entry for each change:

```markdown
## Consolidation Log

- D15 merged into D3 (duplicate: both specified REST for the public API)
- A2 merged into C4 (same 10k user limit, constraint kept)
- D1 moved to superseded (superseded by D2)
- ~~Q3~~ shortened (resolved → D12)
- A5 shortened (validated)
- F2 `Decisions anchored` updated: added D14, removed D1
```

If a new compaction finds an earlier Consolidation Log, keep its entries and append the new ones.

### 3. Write the files

```
.planning/discovery/{topic}/
├── {topic}-notes.md          ← Index
├── fundamentals.md           ← All F# entries
├── topics/
│   ├── {tag}.md              ← The items with that primary tag
│   └── general.md            ← The items with no tag
├── experts.md                ← Expert Agents (E# entries)
├── references.md             ← Context & References
└── checkpoint-archive.md     ← Archived checkpoints
```

Write a file only when it has content.

**Topic files.** The primary tag of an item is its first tag. Write each item, with all its metadata lines, to `topics/{primary-tag}.md`. The file title is `# {Topic} — [{tag}]`. Use one `##` section per bucket that has items, in this order: Decisions (with `### Superseded` last), Assumptions, Constraints, Open Questions, Parking Lot, Contradictions. For an item with more than one tag, add a pointer line to the file of each other tag, in the section of its bucket:

```markdown
- ↗ **D5** also tagged [{this-tag}]: see topics/{primary-tag}.md
```

**Other files.** `fundamentals.md`, `experts.md`, `references.md`, and `checkpoint-archive.md` hold the content of their original sections. Give each one the title `# {Topic} — {section name}`.

**Index.** Rewrite `{topic}-notes.md` with this structure:

```markdown
# {Topic} — Discovery Notes

## Status: {from the original}
## Session: {from the original}
## Deliverables: {from the original, only if the line exists}
## Compacted: yes

---

## Design Intent

{from the original}

## Checkpoint (latest)

{from the original}

---

## Scope

{from the original}

---

## File Map

| File | Contents | Item count |
|------|----------|------------|
| `fundamentals.md` | Fundamentals (F1-F{n}) | {count} |
| `topics/{tag}.md` | [{tag}] decisions, assumptions, constraints, questions | {count} |
| `experts.md` | Expert agent records | {count} |
| `references.md` | Context and references | n/a |
| `checkpoint-archive.md` | Earlier checkpoints | {count} |
| `{deliverable path}` | Session deliverable, not changed by compaction | n/a |

## ID Quick Reference

- F1-F{n} → `fundamentals.md`
- D1, D3, D7 → `topics/{tag1}.md`
- D2, D4-D6 → `topics/{tag2}.md`
- A1, A3 → `topics/{tag1}.md`

## Consolidation Log

{the entries from step 2}
```

List each item ID in the ID Quick Reference. Add a File Map row for each deliverable file that exists.

### 4. Verify

Verify every ID, not a sample.

1. List each item ID of the original notes.
2. Search the output files for each ID. Each one must be in a file other than the index, or in the Consolidation Log with its replacement.
3. Make sure that each `↗` pointer names a file and an item that exist.
4. Search the deliverable files for IDs that the consolidation merged. Do not change the deliverables.

Correct each failure before you continue.

### 5. Report

Tell the user:

- The number of items before and after consolidation.
- What the consolidation changed, as a summary of the Consolidation Log.
- The topic files and their item counts.
- Each merged ID that a deliverable cites, with its replacement. The next `Complete` wrap-up of the discovery session rewrites the deliverable.
- That the discovery skill reads the compacted structure when the topic resumes.
