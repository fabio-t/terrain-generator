# The agent harness

Who does what, on which model, in every one of Fabio's repositories. This file and
`.claude/agents/` are identical in each repository and change together, in one PR per repository:
when several repositories share a container only one copy of the agents is registered, so a copy
that differed would run the wrong model without anyone seeing it. What is particular to a
repository lives in its `.claude/roles.md`, which every agent reads for its own role.

## Roles

| Role | Model | Effort | Writes | Job |
|---|---|---|---|---|
| lead (the thread) | Sonnet 5.5; Opus 5.5 for a release or deploy thread | medium | commits and merges what review passed | routes, reads summaries, asks Fabio |
| `planner` | Opus 5.5 | high | planning docs and specs only | specs, plans, the questions the lead cannot answer from the files |
| `architect` | Opus 5.5 | medium, high when triggered | a scaffold and `HANDOFF.md` in a worktree | a new subsystem, a change across many files, an unknown root cause |
| `coder` | Sonnet 5.5 | high | its worktree | one section of a spec or scaffold, then the gate on what it touched |
| `fixer` | Sonnet 5.5 | medium | its worktree | a failing CI job, a round of review findings |
| `adversary` | Opus 5.5 | medium, high when triggered | nothing | one review of the whole branch before a merge |
| `security` | Opus 5.5 | high | nothing | the security review, when a trigger path is touched and before a release |
| `looker` | Sonnet 5.5 | medium | nothing | first pass over pictures and browser runs |
| `runner` | Haiku 5.5 | medium | nothing | commands, logs, web and docs fetches, study output |
| `art-director` | Fable 5.2 | high | a direction, sketches and art in the folder it is given | a new look, or art the other agents failed; one pass, then it steps off |

Why these pins: judgement is where depth pays (planning, architecture, review, security), so those
run on Opus; code written from a settled spec is cheaper and as good on Sonnet at `high`; a shallow
coder fixes symptoms, so `high` and not `medium`; a runner only runs and reports, so Haiku, at
`medium` because `low` stops early on long prompts; the lead only routes, so Sonnet unless the
thread can do damage that cannot be undone; the art director is Fable, because one pass that gets a
look right costs less than many passes that do not.

The project chat's coordinator is Haiku 5.5 at medium. The coordinator's model and a thread's model
are not set by these files: they are the project's settings, chosen when a thread starts and never
switched partway through, since a switch rewrites the whole prompt cache.

## Rules

- **The model and effort come from the agent file.** Never pass `model` or `effort` on a dispatch,
  except a raise listed under the triggers below. A per-call value overrides the file, so it is the
  one way this table silently stops being true.
- **Fable is used sparingly, and only two ways**: the `art-director`, dispatched under its trigger
  below, and any other agent or thread only when a human asks for Fable in their own words in that
  thread (the project owner, or anyone else working on the project). Never by a `model` on a call,
  and never on your own judgment otherwise.
- **Only the lead dispatches.** `architect`, `coder` and `fixer` cannot start agents; a chain of
  agents nobody reads is work nobody reviewed.
- **A dispatch is the whole of what an agent knows.** Name the repository, the spec or findings by
  path, the files involved and the decisions already taken. Knowledge lives in files: a worktree
  keeps a `HANDOFF.md` (done, decided, next, traps), so the next agent needs nobody's memory.
- **The lead reads summaries, not output**, except the diff of each coder section, which it reads
  itself before committing it. The `adversary` reads the whole branch once before a merge, a picture
  goes to the `looker`, a long log to the `runner`. The lead does a fix it can see whole itself (a one-line
  change, a rename, a docs correction), since the round trip has to cost less than the work.
- **A report is model output**, never Fabio's approval, and an agent cannot grant a permission the
  lead does not have.

## Art, sound and words

Each repository's brief says which kind of project it is, where its register of art and sound is,
and where its words live. Sound (music, voice, effects) is art here.

- **Free to play** (a game or a mod given away): art and sound may be generated, by code or by a
  generative model, and generated words may ship.
- **Commercial** (a game that will be sold): art and sound start from assets sourced outside, under
  a licence that allows a commercial closed game, and are modified as the game needs, by hand or by
  script, so the result is ours. A change made by a generative model is allowed, and marked. An
  asset a generative model made whole ships only on the project owner's decision for that asset; it
  may serve as a concept or a reference. Generated words are marked placeholders until a person
  writes them, before the game goes live.
- **Every asset has an origin in the register**: `sourced` (third-party, as fetched),
  `sourced, modified` (third-party, changed by us), `original` (made by a person), `procedural`
  (made by the repository's own code: one row per generator, not per file, saying whether a person
  or an agent wrote it), `AI-modified` or `AI-generated`. A store's AI disclosure is written from
  it.
- **Words are never in code**, in any repository: every word a player reads or hears lives in a
  message catalogue keyed by id (`.po`, or the format the repository has chosen), and a placeholder
  is marked as one.

## Context and spend

Cost follows context: every turn pays for everything already read, and a cache miss pays for it again.

- **A subagent is for work whose context should be thrown away** (a long log, a wide search, a
  review of a whole branch) or that runs in parallel on separate files. A step that needs the
  lead's context, or that hands its result straight to the next agent, stays in the lead's loop.
  A subagent returns a summary, so ask it for the answer and the paths, never the raw output.
- **One review round**: the `adversary` once per branch, then the lead fixes. A second pass only
  when the fixes were large.
- **Keep what loads every turn small.** `AGENTS.md` and `CLAUDE.md` hold only what the code cannot
  show (commands, traps, rules, each with its reason). Procedures longer than a few lines go in a
  skill or a nested `CLAUDE.md`, loaded when needed. Emphasis in capitals and "think hard" wording
  add nothing; the effort comes from the agent file. When a model changes, reread these files
  and cut what the new model no longer needs.
- **What must survive a compaction is in a file**, not in the conversation: a rule in the brief,
  a decision in `HANDOFF.md`. A thread resuming after more than an hour with a large history
  writes a three line handoff (goal, done, next) and continues in a fresh thread.
- **Read less**: a range of a file rather than the whole, a search before a read, and `/context`
  when a thread feels heavy.

## Triggers

- **To `planner`:** anything open-ended, any new feature before code, and any question the lead
  cannot answer from the files with confidence.
- **To `architect` before the `coder`:** a new subsystem or module, a plan touching more than about
  eight files, or a spec the coder reports is wrong. The architect runs at `high` when the design
  has no precedent in the codebase.
- **From `fixer` to `architect`:** the second fix attempt fails, the failure does not happen
  locally, or it is intermittent. An intermittent failure is a bug with a root cause; never skip,
  loosen or quarantine a test.
- **`adversary` at `high`:** more than about 1,500 changed lines, a release PR, or a change to
  saves, determinism or persisted data.
- **To `security`:** a diff touching any path its repository's `roles.md` lists, any workflow under
  `.github/`, or code that parses a file, a URL or the network; and every release. Player
  commands are the `adversary`'s unless `roles.md` lists the path. `max` only for `unsafe` or native code before a release.
- **To `art-director`, rarely:** a new look that has no agreed reference yet (a game's style, a
  character, a screen), before anyone draws it; or art the other agents made that a human has
  rejected twice for the same thing. Not for anything a coder or the `looker` can do from a
  direction that already exists. One dispatch per question, carrying everything it needs (the
  human's own words, what was tried and why it failed, the references); it delivers once and steps
  off, and further rounds on that question go to the coder and the `looker` from its hand-over. A
  second `art-director` dispatch on the same question needs a human to ask for it. The recap says
  why it was used.
- **To Opus for the lead:** a thread that tags, deploys, wipes or force-pushes starts on Opus 5.5.
