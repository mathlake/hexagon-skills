---
name: "proof-referee"
description: "Adversarially referee a range of a mathematical paper the protocol's way — a fresh subagent given only a scope and named suspicions, findings tagged with a severity, then re-derived before anything is edited. Use when the user says \"referee\", \"review lines X–Y\", \"check whether lemma Z is circular\", \"is this proof right\", or after a writer subagent reports."
---

# proof-referee — scope, suspicions, severity, re-derive

Self-contained: everything this skill needs is below. If `protocol/PROTOCOL.md` exists in the
working tree, read §5 and `protocol/SEVERITY.md` — that copy governs where it differs.

## The rules this enforces

- **Scope + named suspicions.** A referee reads only its listed line ranges and is handed a list
  of specific things to confirm or refute. "Review the new version" is not a task.
- **Structural checks are a script first.** Before paying a referee to look for circularity,
  build the citation graph and hand it over.
- **One review per completed task, not per sub-part.** Rounds continue only while Critical or
  Major findings remain.
- **Output cap; append as you go.** Findings go to the referee's own file one at a time, each
  tagged with a severity, `OK` lines free, non-`OK` capped (~12, ≤ 150 words).
- **Referees are wrong sometimes.** Every finding is re-derived (sympy where it is algebra)
  before any edit. Never paste a referee's fix straight in. Adjudications are wrong sometimes
  too: a fixer who finds an upheld finding false must say so, and a scoped referee settles it.
- **The window conducts; the subagent reads.** The conversation never reads the paper itself.
- **Snapshots when writers are active.** If any agent may edit the scope during the review, the
  referee reads a frozen copy (`review/<file>-snapN.tex`).
- Foreground subagents only. No background agents, no `sleep`-and-check polling.

## Severity

Every finding carries **exactly one** of these.

- **Critical** — a stated result is **false**: a counterexample, or a computation that
  contradicts it. Nothing downstream **of it** can be trusted until it is restated.
- **Major** — a stated result **may be true but is not established**: no proof; a circular
  argument; a gap; a proof using a later or weakened statement beyond what it gives; a
  hypothesis missing from a statement that the proof needs; "verified numerically" where an
  argument is claimed; a cited fact used in a stronger form than its source gives.
- **Minor** — the mathematics stands: notation clash, misprint, wrong cross-reference, a claim
  stronger than what is proved *but not used*, an exposition gap a reader can fill, a stale
  status line.

A referee who cannot decide between two levels reports the higher one and says why.

## Standing suspicions (add to every task file, on top of the specific ones)

These caught the most real errors in practice:
1. **Hypothesis bookkeeping, both directions.** Does the headline statement list every
   hypothesis its proof uses (including lemmas it calls), and does it claim nothing its proof
   does not give? Check each "proved modulo" input list against the proof.
2. **Overclaimed status.** "Proved" resting on a sketch, a mod-p or classical check, a single
   specialisation, or an unvetted citation. "Exact" must mean an identity over ℤ[t^{±1}] /
   ℚ(t) or an equivalent certificate.
3. **Re-run the cited scripts on a fresh output path.** Resumable scripts skip cached results,
   so a re-run in place proves nothing. Check that each script has a negative control and that
   its output matches the claim.
4. **Conventions in transported identities.** q vs q^{-1}, R vs R21, left vs right, the order
   of fusion, which side of a coproduct. Re-derive one instance by hand.
5. **Circularity in inductions.** Write out the induction order explicitly (what each step uses
   at which index) and check it is well-founded.
6. **Cited facts.** Is the cited statement used in a form stronger than the source? Route
   doubtful citations to `/proof-plan`'s citation vetting instead of trusting memory.

## Steps

1. **Scope.** The file and line range from the arguments. If none given, take the lines the last
   task changed (`git diff --stat` / `STATUS.md`); if still unclear, ask once. Never "the whole
   file": the window does not read the paper — the referee does, and only its scope. A
   whole-theorem final referee is the exception, scoped to one headline theorem and its
   dependency chain.
2. **Structure first, by script.** If the question is circularity, dependence or a weakened
   statement, run `python3 tools/depgraph.py <file> [weakened,labels]` when that tool is present
   (it ships with the proof-protocol bundle) and hand the referee its output; otherwise have a
   cheap subagent grep the theorem-like environments and their `\ref`s into a citation list
   first. The referee then reads only what the graph flags.
3. **Named suspicions.** Turn what the user said into a list of specific things to confirm or
   refute ("the sign in (5.12)", "does the proof of X use Y before Y is stated"). If the user
   gave none, derive 3–5 from `STATUS.md`'s "double-check" list and the last fix report; say
   which. Always add the standing suspicions above.
4. **Write the task file** — `<slug>/review/<round>-<letter>-prompt.md`, from the template below
   (or `protocol/templates/task-referee.md` if the repo has it): header `model: opus`,
   `budget: 20`, deliverable `<round>-<letter>-review.md`; the scope; **the conventions the scope
   assumes, taken from `STATUS.md` / `PLAN.md`** (normalisations, notation, which ring — whatever
   the lines use without restating); the suspicions; the output cap. Several disjoint scopes →
   several referees, foreground, in parallel.
5. **Launch** the foreground subagent(s) with exactly "Read and follow exactly the instructions
   in `<prompt file>`". No background, no polling.
6. **Adjudicate.** For each non-`OK` finding: re-derive before believing it — algebra in sympy,
   by a subagent if it needs more than the finding's own lines. Say which findings you reject and
   why. Write `<slug>/review/<round>-SUMMARY.md` in the format of the last one; update
   `STATUS.md`.
7. **Report in ≤ 20 lines**: Critical / Major / Minor counts, the findings that survived
   adjudication, and whether the loop's exit condition (no Critical, no Major) is met. If not,
   the next line is `/proof-fix <summary>`.

## STATUS.md shape

```
# Status — <prob:slug>   (updated <date>)

**Done.** …   **Open.** …   **Read next.** `<file>` — why.

**For a human.** What needs a human eye — the "double-check" list step 3 reads.
```

## Task-file template to instantiate

```
model: opus
budget: 20
deliverable: <slug>/review/<round>-<letter>-review.md

# Referee <letter> — <scope title>

You are an adversarial referee. Your job is to find errors, not to praise.

## Scope — read ONLY this
- `<file>` lines <a>–<b>   (a snapshot if writers are active)
- for context you may also read the **statements** (not proofs) of: `<label>`, …
Do not read or comment on anything else. If your scope is insufficient, stop and write
`UNCLEAR: scope insufficient at line N`.

## Conventions you need
<normalisations, notation, which ring — whatever the scope assumes without restating>

## What to look for, in priority order
1. a stated result that is false                                    → Critical
2. circularity; a proof using a later or weakened statement; a gap  → Major
3. a hypothesis the proof needs but the statement lacks             → Major
4. a status overclaim (sketch / mod p / unvetted citation as proof) → Major
5. notation clash, misprint, wrong cross-reference, stale status    → Minor

## Specific suspicions — confirm or refute each explicitly
- <suspicion 1, with the line>
- <suspicion 2>
- the standing suspicions 1–6 of proof-referee

## Output
Append to the deliverable **one finding at a time** as you go. Each opens
`line · label · SEVERITY` with SEVERITY ∈ {Critical, Major, Minor, OK}. `OK` lines are one line
and unlimited; non-`OK` findings at most 12, ≤ 150 words each. Algebra longer than five lines
goes in a sympy script in `code/` and is cited by its output. Re-run cited scripts on a fresh
output path. Do not edit the .tex.
```