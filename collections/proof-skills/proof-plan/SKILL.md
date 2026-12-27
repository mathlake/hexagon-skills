---
name: "proof-plan"
description: "Start a mathematical problem the protocol's way — PLAN.md with steps, an adversarial plan review, and team vetting of every cited theorem against its source with a CITATIONS.pdf report."
---

# proof-plan — a plan, then a review of the plan

Self-contained: everything this skill needs is below. If `protocol/PROTOCOL.md` exists in the
working tree, read §2 — that copy governs where it differs. Nothing here starts step 1.

## The rules this enforces

- **Lifecycle.** Open (problem sheet entry, folder) → plan → **the plan is adversarially
  reviewed before step 1 runs — so is any long prompt** → execute one step at a time (write →
  scoped referee → adjudicate, re-deriving before editing → fix, split by model → scoped
  re-referee), `STATUS.md` after each → close: `STATUS.md` says "ready for a human read" and
  **names what to double-check**, which is the list `/proof-referee` reads when the user gives no
  suspicions. Exit condition of the review loop: a round with no Critical and no Major finding.
- **The plan is composed in the window**, from the conversation — not by a subagent, and not
  from the paper. A task file, a plan or a deck made of the conversation saves nothing by being
  delegated; a paper is different, and the window never reads one.
- **One deliverable, one check, one model per step.** `opus` for anything a scoped review will
  catch — mechanical and local work, renames, compiles, referees. `fable` for work that needs a
  new argument: a lemma, a gap that must actually be closed, a proof replacing a spot-check.
  A step needing two models is two steps. **Never Fable for reading**: context is the cost, not
  the model.
- **Cited theorems are vetted, never trusted from memory.** Claude is prone to hallucinating
  the details of cited theorems: the hypotheses, the conventions, the theorem numbers, even
  whether the result exists, or whom to attribute it to. So whenever the crux of an argument
  rests on a cited result, that citation goes into the citation register
  (`<slug>/review/citations.md`) and is vetted by a team of agents (§ Citation vetting below)
  before anything depending on it is called "proved". Each vetting round produces a separate PDF,
  `<slug>/review/CITATIONS.pdf`, with one entry per cited input. The entry gives the statement as
  recalled, the precise statement from the source (quoted, with its location), how it is used,
  and the verdict. Until a citation is vetted ACCURATE, the result that rests on it is "proved
  modulo (named hypothesis)", not "proved".
- **Every agent checkpoints to file.** Agent runs die (rate limits, context, timeouts), and
  unsaved work is lost. Every task file therefore carries the checkpoint rule:
  - create the deliverable first;
  - append after every result;
  - keep an up-to-date "Resume here" section with the exact next command;
  - save intermediate data to resumable files;
  - stop after about 30–40 tool calls or 45 minutes and hand back.
  Append with a helper that inserts before a unique anchor line and checks that the file grew.
  Never put the anchor text itself inside a note, or later appends will truncate the log.
  Resuming an agent means reading its "Resume here" first. Commit after every run.
- **Grade every computational claim.** The grades are:
  - *exact*: an identity certified over ℤ[t^{±1}] or ℚ(t), or by a diamond-lemma check;
  - *mod p*: one prime and one parameter value; this is evidence only;
  - *classical*: q = 1, or Poisson;
  - *numerical*.
  Only *exact* supports "proved". Each check script carries a negative control (a deliberately
  wrong pattern, sign or coefficient that must fail); controls caught several real bugs.
  Beware specialisation: a certificate found at one specialisation (q = 1, or one prime) does not
  transfer to generic q. Membership in a span is a Zariski-closed condition, so a classical hit
  is not a quantum hit; it needs its own quantum check.
- **Concurrency.** Parallel agents each own disjoint files. If two must touch one file, assign
  disjoint labelled regions and have each re-read the file before every edit. A referee working
  while writers edit reads a snapshot copy. Run heavy computations one at a time under a memory
  cap (`ulimit -v`) with per-job timeouts.
- **Keep the main theorem's input list current.** The headline theorem carries an explicit,
  labelled list of everything it assumes: proved / cited (vetted) / project conjecture. Update
  it every round. Stale status lines ("not yet refereed", "recalled from memory", "conjecture")
  left after a fix are findings; sweep for them (grep for every hypothesis name) before any close.
- **Long autonomous runs.** When the user is away, keep going wave by wave. Send a short
  milestone message at each real milestone, never per agent. Mirror durable outputs (sections,
  STATUS, key review files) to any shared project after each wave, with an index file telling
  collaborators' agents what is where.
- Foreground subagents only. No background agents, no `sleep`-and-check polling.

## Steps

1. **Where.** If `<slug>/` does not exist, create it: `<slug>/PLAN.md`, `<slug>/STATUS.md`,
   `<slug>/review/`, `<slug>/code/` (`tools/new-problem.sh <slug> "<title>"` does this if the
   proof-protocol bundle is installed in the repo). Read `<slug>/STATUS.md` and, if the repo has
   a problem sheet, that problem's entry only (grep for `prob:<slug>`).
2. **Draft the plan in the window.** Fill the template below into `<slug>/PLAN.md`:
   - goal in one sentence; what is known and from where; what is easy (and so not to be spent on);
   - numbered steps, **each with one deliverable, one check, one model**;
   - if any input is missing (a file, a fact, which paper), ask the user once, then proceed.
3. **Review the plan** with a foreground subagent (`opus`), prompt:
   > Adversarial review of `<slug>/PLAN.md` only; read nothing else except the statements it names.
   > For each step: is the deliverable checkable by the named check? Is anything assumed that no
   > earlier step establishes? Is a step marked `opus` one that in fact needs a new argument? Is
   > the "easy" part actually easy — say why or why not? What is missing between the last step
   > and the goal? Which steps rest at a crux on a cited theorem, and does the plan vet each one?
   > Does any step's check accept mod-p or classical evidence where an exact one is needed?
   > At most 8 findings, ≤ 80 words each, tagged Major/Minor; append to
   > `<slug>/review/plan-review.md`. Do not rewrite the plan.
4. **Adjudicate in the window**: apply what is right, record under "Review of this plan" in
   `PLAN.md` what was applied and what was rejected and why. Update `STATUS.md`.
5. **Report in ≤ 20 lines**: the steps, the review's findings, and the one line the user should
   read to start step 1 (`/proof-referee` and `/proof-fix` do the rest).
6. **Citation vetting** — whenever a step's argument cites a result at a crux, and always before
   the close. See the section below.
7. **Periodic audit and strategy check.** After every ~10 completed steps, or whenever one route
   keeps branching (each case spawns new cases or strata), run a fresh audit agent. Its
   deliverable is `review/AUDIT-<date>.md`, with:
   - the main theorem as currently supported;
   - a dependency graph (Mermaid) with each node graded proved / exact-instance / stated /
     conjecture / cited;
   - a ranked list of open inputs with a one-line attack plan each;
   - the literature recalled from memory.
   Then decide in the window whether to pivot. A growing case tree is the signal to look for a
   uniform or structural reformulation rather than more cases. Example from experience: a
   stratification route was replaced by a module-free, two-sided criterion, which closed the
   problem uniformly. Record the decision under "Decisions taken".

## Citation vetting

Trigger: any step whose argument rests at a crux on a cited theorem. That means one the argument
cannot do without: a hypothesis it verifies, a conclusion it uses, a convention it inherits. Run
it again whenever a citation is added or its use changes (fix rounds add citations: those need a
round-2 vetting), and always before `STATUS.md` says "ready for a human read". Every PLAN that
cites the literature has a vetting step in its table: deliverable `review/CITATIONS.pdf`, check =
a second, independent vetting agent, model opus.

1. **Register (in the window, or by one extraction agent for a long paper).** Append each cited
   input to `<slug>/review/citations.md` with:
   - an id;
   - the source as recalled (authors, title, year, arXiv id if known, theorem number);
   - the statement as recalled, verbatim from our text;
   - every place it is used (labels/lines), and its role there: which hypothesis is checked,
     which conclusion is used;
   - whether it is a crux;
   - whether it was recalled from memory.
   Split compound citations into atomic entries, and group the entries by source for assignment.
2. **Vet, with a team of foreground subagents (opus), one per source or small batch.** Prompt:
   > For each register entry assigned to you: obtain the actual source (WebFetch the arXiv
   > abstract and PDF, or the journal page; do not reconstruct it from memory). If arXiv
   > rate-limits (HTTP 429), use ar5iv.labs.arxiv.org/html/<id>; pace your fetches. For books
   > with no open copy, a secondary source that quotes the numbered statement counts as
   > SECONDARY; say which. Quote the precise statement, with its theorem/section number and all
   > hypotheses and conventions, verbatim from the fetched text. Fetch summaries can invent
   > text, so record only quotes whose exact strings you have seen. Compare it with the
   > recalled statement and with how we use it:
   > - are the hypotheses satisfied in our setting? Field and characteristic, q formal versus q
   >   a number?
   > - do the conventions match (q vs q^{-1}, R vs R21, left vs right, which coproduct side)?
   > - is the theorem number right?
   > - does the conclusion say what we use?
   > - is the attribution right? Is the result in the cited paper at all?
   > Verdict per entry: ACCURATE / ACCURATE-WITH-CAVEATS (state the exact repair) / INACCURATE
   > (say what is false and what the source actually gives) / UNVERIFIABLE (the source could not
   > be obtained; say what was tried). Give the source quality: PRIMARY / SECONDARY / NONE. Never
   > mark ACCURATE without a quoted source text. Where a citation is unverifiable but the fact
   > has a short in-house proof, sketch that proof. Write to `<slug>/review/vet-<id>.md`.
3. **Cross-check.** A second, fresh subagent independently re-vets every crux entry and every
   entry not marked ACCURATE. It forms its own verdict BEFORE reading the first vetter's file,
   then records agree / disagree / new information (e.g. a source the first vetter could not
   get). Disagreements are adjudicated in the window by re-reading the quoted source text; write
   the decisions to `review/CV-adjudication.md`.
4. **Report as a PDF.** Compile `<slug>/review/CITATIONS.tex` to `CITATIONS.pdf` (from a
   generator script, so later rounds only add entries), one entry per cited input, with these
   fields:
   - id and source;
   - the statement as recalled;
   - the precise statement from the source, quoted, with its location and quality;
   - how and where it is used;
   - the verdict of each vetter;
   - the final adjudication;
   - the action required.
   Add a short section on access limits (blocked search, rate limits, books unavailable). Send
   the PDF to the user every time it is produced.
5. **Act on it.**
   - INACCURATE: becomes a Major finding, fixed via `/proof-fix`. Check what the proof actually
     uses before narrowing a hypothesis: an adjudication that says "only the lower bound is used"
     can be wrong, so the fix agent must verify it.
   - ACCURATE-WITH-CAVEATS: the repair is applied, then re-vetted.
   - UNVERIFIABLE: replaced by an in-house proof where short; otherwise it stays a named
     hypothesis in the statement of every result that uses it.
   Update `STATUS.md` with the counts in each verdict class.

## PLAN.md template

```
# Plan — <problem title>   (<prob:slug>)

Goal, in one sentence: …

What is known, and from where: …

What is easy (and therefore not to be spent on): …

## Steps

Each step: one deliverable, one check, one model. A step that needs two models is two steps.
Every check says its evidence grade (exact / mod p / classical / numerical).
The plan is adversarially reviewed before step 1 runs; the review's findings go below.

| # | step | deliverable | check | model |
|---|------|-------------|-------|-------|
| 1 | … | `<slug>/…` | `python3 code/….py` (exact) | opus |
| 2 | … | … | … | fable |
| k | audit + strategy check | `<slug>/review/AUDIT-<date>.md` | decision recorded | opus |
| n | citation vetting | `<slug>/review/CITATIONS.pdf` | second vetting agent | opus |

## Decisions taken (with date)

- …

## Review of this plan

- date · reviewer · findings applied / rejected and why
```

## STATUS.md template

```
# Status — <prob:slug>   (updated <date>)

**Done.** …

**Open.** …

**Main theorem assumes.** proved: … · cited (vetted): … · project conjectures: …

**Read next.** `<file>` — why.

**Citations.** n vetted: a ACCURATE, b WITH-CAVEATS, c INACCURATE, d UNVERIFIABLE (`review/CITATIONS.pdf`).

**For a human.** What needs a human eye, if anything.
```