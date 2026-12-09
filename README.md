# Discovery Skill

[![skills.sh](https://skills.sh/b/abdielou/discovery-skill)](https://skills.sh/abdielou/discovery-skill)

A structured facilitation skill that guides discovery sessions with first-principles decomposition, persistent notes, and optional background reviews.

Works with **Claude Code**, **OpenCode**, **Codex**, **Cursor**, and any other agent the [`skills` CLI](https://github.com/vercel-labs/skills) supports.

## What it does

The discovery skill turns the AI into a **Facilitator** for structured thinking sessions. You (the Explorer) own the substance — domain knowledge, decisions, priorities. The AI owns the process — pacing, transitions, completeness checks, synthesis.

### Key features

- **Two-axis modes** — *presence* (solo step-zero vs. facilitated) is set at invocation, and *depth* (deep first-principles vs. shallow mapping) is inferred by the agent (see [Modes](#modes-presence--depth))
- **First-principles decomposition** — breaks down problems to irreducible truths before exploring solutions
- **Seven-bucket notes system** — Fundamentals, Decisions, Assumptions, Constraints, Open Questions, Parking Lot, Contradictions
- **Background research and review**: the agent does small research inline. It starts a background agent only for large, independent work, and records each review in the notes
- **Few questions**: the agent records what you say and tells you what it recorded. It asks only what it cannot derive from the goal, the notes, or the code
- **Session continuity** — persistent notes file enables pause/resume across sessions
- **Session deliverables**: a completed session offers an ADR and Gherkin acceptance criteria next to the notes, both derived from the recorded decisions
- **Assumption hunting** — actively surfaces unstated assumptions and tracks their impact
- **Contradiction detection** — flags conflicts between decisions in real time
- **Simplified Technical English**: every message and every note entry follows ASD-STE100 style, adapted to the session language when the session is not in English
- **Socrates integration** — dialectic stress-testing for deep or contentious decompositions. Optional, and read from a local install only. Add it with `npx skills add ZetaMinusOne/socrates`. The skill never downloads protocol files at runtime.

### Modes (presence × depth)

Discovery runs along two **independent** axes — all four combinations are valid:

- **Presence — who is driving:**
  - **solo** — the agent runs discovery alone against a ticket and the codebase as its only sources of truth. This is *step zero* of a development workflow: it populates the notes, then stops at an **executive summary** and waits for the human. It never resolves Open Questions or unconfirmed Assumptions on its own.
  - **facilitated** *(default)* — the agent runs discovery with you, turn by turn. This is where Open Questions and Assumptions get resolved.
- **Depth — how much rigor** (the agent infers it from the goal and the code, and states it in one line; you can override it at any time):
  - **deep** — full first-principles decomposition to irreducible truths.
  - **shallow** — light mapping for well-understood domains or changes that follow an existing pattern. Depth scales the decomposition, not the buckets — even a shallow pass returns named Assumptions and Open Questions.

A discovery typically **starts solo and transitions to facilitated** when you join: the agent hands you a pre-read (problem statement with candidate goals, proposed approach, the depth it used, and a ranked list of decisions it needs from you — each with a recommended default), and you converge from the already-populated notes file.

## Installation

### Any agent (recommended)

The [`skills` CLI](https://github.com/vercel-labs/skills) installs to Claude Code, OpenCode, Codex, Cursor, and 75 more agents:

```bash
npx skills add abdielou/discovery-skill
```

Install one skill only, or target one agent:

```bash
npx skills add abdielou/discovery-skill --skill discovery
npx skills add abdielou/discovery-skill -a claude-code -g
```

### Claude Code plugin

```
/plugin marketplace add abdielou/discovery-skill
/plugin install discovery@abdielou-discovery-skill
```

### Local development

```bash
claude --plugin-dir ./path/to/discovery-skill
```

## Usage

### Claude Code

```
/discovery <topic or context>
```

**Examples:**

```
/discovery API redesign for billing module
/discovery new onboarding flow — here's the wireframe [attach]
/discovery --solo billing-api     # step-zero solo pass — produces a pre-read, then waits for you
/discovery                        # asks what you'd like to explore
```

The `solo` keyword (or `--solo` flag) starts a step-zero pass; without it, discovery is facilitated. A solo-populated notes file resumes into a facilitated session like any other — run `/discovery <topic>` again to join.

**Continuing a previous session:**

```
/discovery billing-api            # reads existing notes and picks up where you left off
```

### OpenCode and other agents

The skill activates automatically when you use phrases like:
- "discovery session"
- "facilitated discussion"
- "help me think through this design"
- "solo discovery" / "do a step-zero pass" (for the solo presence mode)
- "compact notes" (for organizing existing discovery notes)

Or explicitly load it:

```
Load the discovery skill
```

**Examples:**

```
Let's do a discovery session on the API redesign for the billing module.
```

```
Help me think through the new onboarding flow. Here's the wireframe...
```

```
Compact the notes for billing-api discovery
```

## How it works

1. **Goal refining** — you give some input, the agent offers 2-4 candidate goals, and you choose one. This comes first
2. **Decomposition** — the agent infers the depth, derives the irreducible truths (Fundamentals) itself, and shows them as a draft for you to correct. It asks a "why" question only when it cannot derive the answer and the answer changes the design
3. **Facilitated exploration**: the agent records each statement in the notes, tells you what it recorded, and moves the session forward with a maximum of two questions per turn
4. **Research and review**: the agent reads the code itself, and uses a background agent only for large, independent work
5. **Checkpoint synthesis** — periodic narrative summaries catch drift and misunderstandings
6. **Wrap-up** — surfaces unresolved items and produces a complete handoff artifact
7. **Deliverables**: at the close of a completed session, the facilitator offers an ADR and Given/When/Then acceptance criteria

All decisions, assumptions, and context are captured in `.planning/discovery/{topic}/{topic}-notes.md` — the single source of truth for the session.

A completed session can also write two derived files in the same directory. Both are optional. The facilitator asks which ones you want at wrap-up. `{topic}-adr.md` holds one Architecture Decision Record for the topic. `{topic}-acceptance.md` holds acceptance criteria as Gherkin scenarios, each tagged with the decisions it verifies. Both files cite the notes and never add a decision. Ask for them before the end with "write the ADR" or "write the acceptance criteria". Name another location in the session, or set a default in your project instructions, for example `docs/adr/` for ADRs and `tests/acceptance/` for `.feature` files.

## Repository structure

```
discovery-skill/
├── skills/
│   ├── discovery/
│   │   ├── SKILL.md                 # Main skill definition
│   │   └── references/              # Read on demand
│   │       ├── notes-format.md      # Notes file structure and bucket rules
│   │       ├── solo.md              # Solo (step-zero) presence
│   │       ├── compacted-notes.md   # How to read and write compacted notes
│   │       ├── deliverables.md      # ADR and acceptance criteria
│   │       └── socrates.md          # Optional Socrates integration
│   └── compact-notes/
│       └── SKILL.md                 # Note compaction, self-contained
├── .claude-plugin/                   # Claude Code plugin metadata
│   ├── plugin.json
│   └── marketplace.json
├── .gitignore
└── README.md
```

One layout serves every agent. Claude Code discovers `skills/*/SKILL.md` automatically as a plugin. The `skills` CLI reads the same convention and installs to the other agents.

## Development

**Add a skill:** create `skills/<name>/SKILL.md` with `name` and `description` frontmatter. Put its reference files in `skills/<name>/references/` and link to them as `references/<file>.md`. The `skills` CLI installs only the directory of each skill, so a skill cannot read a file outside its own directory.

**Bump the version in both manifests.** The version lives in two files that must stay in sync:

- `.claude-plugin/plugin.json`
- `.claude-plugin/marketplace.json`

**Verify what gets published** before you push:

```bash
npx skills add ./ --list
```

## License

MIT
