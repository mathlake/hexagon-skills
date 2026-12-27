---
name: "proof-fix"
description: "Apply an upheld review round's findings the protocol's way — one task file per kind of fix (opus for mechanical, fable for a new argument), each re-deriving before editing, followed automatically by a scoped referee on exactly the lines changed. Use when the user says \"fix these\", \"apply the findings\", \"address the review\", or after a referee round reports Major findings."
---

# proof-fix — fix by model, then referee the fix

Self-contained: everything this skill needs is below. If `protocol/PROTOCOL.md` exists in the
working tree, read §§3 and 5 — that copy governs where it differs. Fixes are edits; edits
introduce errors; every round of fixes gets its own review. **That review is part of this skill,
not optional.**

## The rules this enforces

- **Only upheld findings get fixed.** Anything adjudication rejected is not fixed.
- **One kind of work per task file.** A task file that mixes kinds is two task files.
- **Which model.** `opus` for mechanical and local work — a sign, a citation, a rename, a ring
  on a displayed map, a missing hypothesis that is simply stated, compiles. `fable` for work
  needing a new argument — a lemma, a gap that must actually be closed, a proof replacing a
  spot-check.
- **Re-derive before editing.** What does not re-derive stays open and is reported, not patched.
- **Never paste a referee's fix straight in.** The referee names the defect; the argument is
  re-made here.
- **Stop rather than strengthen.** If a fix would need a stronger input than its source gives
  (a cited theorem used beyond its statement, a hypothesis narrowed below what the proof uses),
  or would make another statement false, the agent STOPS and reports exactly why. A fixer who
  finds the adjudication itself wrong records a "departure" with its re-derivation; the scoped
  referee settles it.
- **Every task file states** its inputs with line ranges, the check (which script or compile),
  and "stop when done".
- **Section-sized writes.** One Write per section then a handful of Edits, never hundreds of
  micro-edits; no single output over ~1,200 lines.
- **Parallel fixers own disjoint files or disjoint labelled regions,** re-read each file
  immediately before each edit, and never edit text another fixer owns. Anything that must cross
  into another owner's file is reported for the conductor.
- **Ripples and staleness.** After a fix, grep every file for the old hypothesis names, labels
  and status words ("not yet refereed", "from memory", "conjecture", "(Hx)") and update every
  occurrence, including the introduction and the headline theorem's input list.
- **New citations need vetting.** A citation added during a fix enters the citation register
  and goes through `/proof-plan`'s citation vetting (round 2) before the close.
- Foreground subagents only. No background agents, no `sleep`-and-check polling.

## Steps

1. **Read the summary** (the argument, or the newest `<slug>/review/*-SUMMARY.md`). Take every
   non-`OK` finding that adjudication upheld.
2. **Sort by kind.** Mechanical/local → `opus`. Needs a new argument → `fable`. Two kinds → two
   task files.
3. **Write the task file(s)** — `<slug>/review/<round>-fixes-<kind>-prompt.md`, from the template
   below (or `protocol/templates/task-fix.md` if the repo has it), with the header's deliverable
   set to `<round>-fixes-<kind>-DONE.md` so two kinds launched in parallel cannot overwrite each
   other's report. For each item: the finding, the line range, the exact change, and the
   statements that cite the fixed one — from the reverse edges of
   `python3 tools/depgraph.py <file>` where that tool is present, otherwise from a grep of
   `\ref` to the fixed label — to be re-read for ripples.
4. **Launch** foreground subagent(s) with "Read and follow exactly the instructions in
   `<prompt file>`", in parallel if independent. No background, no polling.
5. **Referee the fix.** From the DONE reports and `git diff`, collect the changed line ranges and
   run `/proof-referee <file> <ranges>` with suspicions = the items just fixed, their citers, and
   every "departure" or new argument the fixers report. Do not skip this because the fixes "were
   small" — in the week this protocol came from, the three new errors a round of fixes introduced
   were all small ones; later, a "small" fix narrowed a hypothesis below what a proof used.
6. **Update `STATUS.md`**: done / open / read next; whether the exit condition (no Critical, no
   Major) is met.
7. **Report in ≤ 20 lines**: items fixed, items left open and why, departures, the
   fix-referee's verdict, and the next step (`/proof-fix` again, or "ready for a human read").

## STATUS.md shape

```
# Status — <prob:slug>   (updated <date>)

**Done.** …   **Open.** …   **Read next.** `<file>` — why.

**For a human.** What needs a human eye, if anything — the double-check list `/proof-referee`
reads when the user names no suspicions.
```

## Task-file template to instantiate

```
model: opus          # fable if any item below needs a new argument — then split the file
budget: 25
deliverable: <slug>/review/<round>-fixes-<kind>-DONE.md

# Task: apply the fixes from `<round>-SUMMARY.md`

Fix **only** the items below. Do not review anything else, do not reformat, do not rename
beyond what an item says. You own: <files / labelled regions>; re-read before each edit.

## Items
For each: the finding, the line range, the exact change, and the statements that cite the
fixed one (the citation graph's reverse edges) which must be re-read for ripples.

1. <item> · lines <a>–<b> · change: … · re-check citers: `<label>`, `<label>`
2. …

## How
- Re-derive each item before editing (sympy where it is algebra); if it does not re-derive,
  leave it and say so in the deliverable.
- If a fix would need a stronger input than its source gives, STOP and report why.
- If you find the adjudication wrong, record a departure with your re-derivation.
- Edit in place; keep additions colour-coded if the paper uses that convention.
- Sweep for stale status words and old hypothesis names after editing.
- Recompile; the file must compile clean.

## When done
Write the deliverable: one line per item — done / left open and why / departure — plus the
compile result and any new citations added. Update `<slug>/STATUS.md`. Stop. The next task is a
scoped review of exactly the lines changed.
```