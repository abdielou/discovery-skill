# Compacted Notes

The `compact-notes` skill splits a large notes file into several files. The notes are compacted when `{topic}-notes.md` contains `## Compacted: yes`. That file is then an index.

## Layout

```
.planning/discovery/{topic}/
├── {topic}-notes.md          ← Index: header lines, Design Intent, Checkpoint, Scope, File Map, ID Quick Reference, Consolidation Log
├── fundamentals.md           ← All F# entries
├── topics/
│   ├── {tag}.md              ← The items with that primary tag, one section per bucket
│   └── general.md            ← The items with no tag
├── experts.md                ← Expert Agents
├── references.md             ← Context & References
└── checkpoint-archive.md     ← Earlier checkpoints
```

A file exists only when it has content. The deliverable files, when they exist, are not part of the notes.

## Read

1. Read the index.
2. Read `fundamentals.md`.
3. Read a topic file only when the session reaches that topic. Do not read all topic files at the start. Compaction exists to keep the context small.

Use the ID Quick Reference to find the file of an item. If an ID is in no file, a compaction merged it. The Consolidation Log names the item that replaced it.

## Write

- **New item.** Write it to the topic file of its first tag, in the section of its bucket. An item with no tag goes to `topics/general.md`. For a new tag, create `topics/{tag}.md`.
- **Item with more than one tag.** It lives in the file of its first tag. Add a pointer line to the file of each other tag: `- ↗ **D5** also tagged [{this-tag}]: see topics/{first-tag}.md`
- **Superseded decision.** Move it to the `### Superseded` subsection at the end of the Decisions section of its topic file.
- **New fundamental.** Write it to `fundamentals.md`.
- **Expert entry or reference.** Write it to `experts.md` or `references.md`.
- **Next ID.** Take the highest number of that bucket from the ID Quick Reference and add 1. An ID that the Consolidation Log lists is used. Do not use it again.
- **Index.** After each new item, update the ID Quick Reference and the item count in the File Map.
- **Checkpoint.** Write the new checkpoint in the index. Move the previous one to `checkpoint-archive.md`.

The header lines, the Design Intent, and the Scope stay in the index.
