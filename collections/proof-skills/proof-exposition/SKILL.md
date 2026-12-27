---
name: "proof-exposition"
description: "Convert an AI-generated proof write-up into a journal-style LaTeX manuscript, improving the exposition without touching the mathematics; and, via the bundled PROTOCOL.md, write new mathematical text (a manuscript, a proof write-up, notes, or an answer containing a proof) to that standard from the first sentence. Use when the user asks to improve, polish or rewrite the exposition of a proof write-up, to convert a candidate write-up to journal style, to run the exposition toolchain on a problem, or to write up a proof or section for a paper."
---

# Proof-exposition toolchain

You are converting an AI-generated proof write-up into a manuscript that reads as if
written for a professional mathematics journal. The mathematics is fixed; only the
exposition changes. The user's standing preferences live in
`style-preferences.md` in this folder (read it every time; a project copy at
`exposition-toolchain/style-preferences.md`, if present, is newer and governs); the five
style-model papers live in `exposition-toolchain/style-models/` if the project has them (arXiv 2003.12541, 2303.02603,
2601.07933, 2605.20587, 2512.12455) — the user calls them "exemplary of mathematical
writing"; emulate them, together with the expository writing of Serre, Milnor, and
Carmeli–Schlank–Yanovski. When writing mathematics from scratch
rather than repairing an existing write-up, follow the companion `PROTOCOL.md` in this
folder from the first sentence; a text written under it should pass the checklist below
unchanged.

## Hard rules (each of these overrides convenience; violations are the failure modes the
user has actually corrected)

1. **Never remove mathematical content.** Reorganize, rephrase, de-duplicate — but every
   mathematical claim, computation, example, numerical check, and caveat must survive
   somewhere. Before deleting any passage (e.g. a version-update log), verify each
   mathematical point in it already appears elsewhere. Only process/provenance narrative
   may be cut outright. Run the content audit (below) after every deletion pass.
   **Exception: shortening (user ruling).** When the user asks for a shorter paper, the
   rule applies to the *dependency closure* of the main theorems: every result the main
   proofs need must survive (statement, and proof unless it is a cited fact), but
   superseded alternative routes, abandoned approaches and duplicate proofs may leave the
   paper. Keep an archived copy of the full original next to the new paper, cite it once
   in the provenance subsection, and run the closure audit of § Shortening below.
2. **Journal register — no informal or programmer slang.** Banned style: "consumes",
   "delivers", "isolate", "leaves behind", "cannot fire", "feeds", "kills",
   "die the same way", "toy case", "sanity check", machine-metaphor "mechanism",
   "artefact of the proof", "cannot be dropped", "the decisive step", arrow-chain
   summaries (A → B → C). Such phrases paper over rigorous points: a replacement must
   state the precise mathematical content, never merely neutralize tone
   ("the compactness mechanism cannot fire" → "no argument based on weak compactness can
   apply to these sequences"). "Forces" in its standard mathematical sense is fine;
   colorful *names* of lemmas are fine.
3. **Never quote large sections verbatim from references.** Restate cited theorems in the
   paper's own notation as attributed environments:
   `\begin{theorem}[Halmos {\cite[Theorem 4.2]{Hal74}}]`. Short phrase-length quotes are
   acceptable. All mathematical content of a removed quote must survive in the
   restatement. If the source paper *claims verbatim fidelity* of a quotation as part of
   its verification story, still restate it — but rephrase the fidelity claim
   accordingly ("faithful to the printed statement") and note in the provenance
   subsection that the statement is a restatement, not a quotation.
4. **Define all notation before first use (abstract exempt).** Provide a real "Notation
   and conventions" subsection early in the introduction (right after the main result)
   covering: standard operators and spaces with their normalisations (L^p norms, Sobolev
   spaces, the constant in front of the Fourier transform), named invariants with fixed
   symbols (discriminant, Euler characteristic, Hausdorff dimension), indexing
   conventions (whether N contains 0, whether graphs may have loops), standard names of
   small or exceptional objects (P^n, K_{3,3}, the Petersen graph, E_8, Z/nZ), and any
   recurring technical terms (tight frame, tame ramification, expander family).
   Gloss inline at first use anything appearing before that subsection. Never reuse
   proof-internal notation later without "in the notation of the proof of Lemma X".
   Audit the whole paper for this on every pass.
5. **Section names convey content to a reader who has just started the paper.** No
   meta-names ("What is and is not claimed", "The single external input, verbatim").
   This applies to BODY sections too, not only the introduction: a one-word insider name
   must become a content-bearing one ("Gluing" → "A gluing lemma for locally finite
   covers"; "Theorem B implies Theorem A" → "Reduction of Theorem A to
   Theorem B"; "Growth versus decay" → "A growth estimate for solutions of the heat
   equation"; "Local structure under (H)" → "The local structure of a minimising
   sequence"). Intro
   subsections follow the model-paper pattern: background/named problem, ending with the
   statement of the main theorem → Notation and conventions → Previous results → Main
   (technical) theorems → Outline of the proof (ending with an "Organization of the
   paper" paragraph) → restated key external theorem → New results and attributions.
   (This encodes the resolution of rule 4's placement: the main theorem closes the
   background subsection, and Notation immediately follows it.) Section and subsection
   NUMBERS are not protected by rule 9 — content-bearing names and the prescribed intro
   order win even when an external document cites material "in §1.4"; the statement
   itself keeps a stable `\label` so it remains findable. Two refinements (user rulings):
   the "Organization of the paper" paragraph is kept only when the structure is NOT
   already obvious from the section headers — if the headers say what is in them, cut
   it. And the closing intro subsection states what is accomplished in positive terms
   only: a "what we do not claim" list is distracting and must be dissolved — unexamined
   directions become open problems, usage caveats become remarks — with every
   mathematical point preserved elsewhere (rule 1 audit applies). Attribution, by
   contrast, is load-bearing (especially for AI-generated results): never compress
   related-work crediting.
6. **No section or subsection begins with a Theorem/Lemma/Proof environment.** Every
   section opens with a prose preamble locating it in the argument.
7. **Abstract: 3–6 fully precise sentences.** Model: abstract of arXiv:2512.12455. Setup
   with quantifiers ("Let X be a compact metric space. A Borel probability measure on X
   is said to be ..."),
   attribution of the conjecture/problem, "In this paper we prove ...", then the precise
   reduced statement actually proved and the exact external input by name. No vague
   meta-phrases ("relies on a single external result").
8. **Provenance quarantine.** AI/process narrative (multi-agent systems, hostile
   readings, internal bundles, version chronicles) is removed from the mathematical
   body: keep one authorship footnote on the title page and one short unnumbered
   "Provenance and verification" subsection before the references. Neutral phrasing
   ("an independent adversarial review of an earlier version"). Machine corroborations
   stay, flagged as corroborations of proved statements.
9. **Preserve the source's theorem numbering** where external documents (triage reports,
   reviews) cite it: keep lemma/proposition/remark numbers identical by ordering
   environments and using unnumbered (starred) environments for interleaved remarks.
   If a *numbered* remark is almost pure provenance but deleting it would shift
   externally-cited numbers after it, do not delete it: keep the number and rewrite the
   remark neutrally (e.g. as a short "relation to earlier versions of the argument")
   so the numbers that follow stay fixed. This protects statement numbers only —
   section/subsection numbers yield to rule 5.
10. **References are kept verbatim** — including "[pages to be confirmed]" flags — until
    the user asks for a housekeeping pass.
11. **Long formulas are displayed, never broken.** A formula too long for the text line
    goes into a display environment (`\[...\]` or `equation`); never let a formula break
    across a line boundary inside running text. A formula too long for a single displayed
    line is split over several lines (`align`/`multline`) at meaningful points (before a
    relation sign or a binary operation), not truncated or crammed. When in doubt
    between inline and display, err on the side of the display (user ruling). This does
    not excuse a bare symbolic definition from rule 13's verb requirement — a displayed
    formula still needs a full sentence around it.
12. **No parenthetical names after Lemma/Theorem/Proposition/Definition/Remark
    headings** — never "Lemma 4.1 (gluing)". A lemma's name lives in the surrounding
    prose ("the gluing lemma (Lemma 4.1)") and in the section preambles, so nothing is
    lost. Exception: attributions of restated external results — "Theorem 1.2 (Halmos
    [Hal74, Theorem 4.2])" — are citations, not names, and stay. When stripping a title,
    check the environment's first sentence still stands alone (no dangling "It holds
    ...").
13. **Prose craft.**
    - *Every symbol gets an English verb.* Never a bare `:=` or set-builder clause
      carrying a sentence's grammatical weight; write "Let $X$ be the set of embeddings
      of $K$ into $\bar{\mathbb Q}$", not "$X:=\mathrm{Hom}(K,\bar{\mathbb Q})$, a set
      on which...". Test: read the sentence aloud with each symbol replaced by its
      plain-English name — a complete ordinary sentence must come out.
    - *Quantifiers and hypotheses come before the claim they govern.* "For every $X$,
      $Y$" — never a trailing "for every $X$" that the reader meets after the
      conclusion. Check headline theorems first, then proof sentences.
    - *Never start a sentence with a symbol; never let a symbol stand in for a verb.*
    - *Justify a hypothesis with a concrete counterexample*, not "this hypothesis cannot
      be removed".
    - *One main idea per sentence.* No clause-stacking (main clause plus two or three
      riders glued with commas, dashes, semicolons); when a step has three parts, write
      three sentences. Alternate short declarative sentences with longer technical ones.
    - *Trim reflexive precision-words.* Grep for "exactly", "precisely", "essentially",
      "effectively"; cut each occurrence doing no work, and never reuse the same one
      twice in a paragraph.
    - *Construct the object, then state its properties* (Serre): prefer an explicit
      construction to a bare existence claim.
    - *Motivation-first opening, with Serre's check*: real motivation, no
      throat-clearing — but don't manufacture motivation for a definition that justifies
      itself in two lines.
    - *Definition→remark pairing*: after a rigorous definition, a short remark may
      restate it digestibly; flag informal registers explicitly ("Informally, ...",
      "Concretely, ...").
14. **Notation discipline.** One symbol, one meaning, for
    the whole document — scan for recycled letters (the single biggest cheap readability
    win) and rename one of the clashing uses. Reuse standard notation from the
    literature; invent a symbol only when nothing standard exists, introduce it at first
    use, and retire it when its job is done. Economy over generality: state theorems for
    the case actually needed.
15. **Proof silhouette.** When a proof needs a hard lemma,
    state the easy deduction first ("Assuming the lemma, the theorem follows: ...") and
    prove the lemma after. Demote routine verification to a bracketed aside or short
    remark. Never hide the hard step behind "clearly"; say plainly which step is the
    hard one. Spell out the step a specialist would silently skip. Every stated lemma
    and remark must be used later — otherwise fold it into a footnote (rule 1: its
    content must survive). Where an algebraic step has a geometric meaning, say it in
    words. Give page- or theorem-precise references, never a bare pointer to a book.
16. **Paragraph and typesetting discipline.** Load
    `\usepackage{cmap}` before `fontenc` so copy-paste from the PDF is not mangled. One
    idea per paragraph: a paragraph past five or six sentences gets split at the seam
    ("hence", "now suppose"). Short paragraphs, display equations for anything that
    would crowd a line of prose.
17. **Length (user ruling).** Mathematics papers should be short. A long AI-generated
    manuscript (the user's example: 212 pages) is expected to come down to a journal
    length (≤ 50 pages in that case). Treat length as a requirement, not a preference:
    drop superseded routes, prove each computation once in general, move numerical
    checks to an appendix table, and never restate a cited theorem in more than one place.

## Procedure

1. **Setup.** Locate the candidate write-up (usually `... – candidate write-up.html`
   with inlined MathJax). Create a working folder; copy the original untouched
   (`*-original.*`). Extract the readable source by stripping `<script>` blocks.
2. **Read the entire write-up** plus any summary/triage documents in the folder.
3. **Convert to LaTeX** (`amsart`, 11pt): `\title[short running title]{full title}` —
   short noun-phrase running title, no version numbers or problem IDs in the title;
   authors + authorship footnote; `\subjclass[2020]`, `\keywords`; precise abstract
   (rule 7); theorem environments numbered within sections sharing one counter
   (`\newtheorem{lemma}[theorem]{Lemma}` etc.), starred environments for named theorems
   (Theorem A/B) and for numbering-preserving remarks; equation tags for named
   hypotheses ((Lip), (Sep), ...).
4. **Apply rules 1–10** in this order: structure/front matter first, then formal
   statement hygiene (split composite hypothesis blocks into Definition + labelled
   (H1)(H2)(H3) lists; turn notation walls into itemized Notation blocks with displayed
   standing identities; give monster case-proofs internal italic signposts), then the
   register sweep (grep for every banned word), then the notation-before-use audit.
5. **Verify.**
   - `latexmk -pdf` then a final `pdflatex` pass: zero errors, zero undefined
     citations/references (`grep -c undefined *.log` must print 0).
   - Numbering check: the externally-cited statement numbers match the source.
   - Content audit (mandatory after any deletion): extract all multi-digit numbers and
     distinctive math tokens from the original (tag-stripped) source and verify each
     appears in the .tex (excluding CSS/layout values from the HTML wrapper).
     "Distinctive tokens" operationally: object names with subscripts or
     superscripts (K_{3,3}, H^{2k+1}, E_8, \ell^p_w), macro-like identifiers, named theorems
     and people, coined terms, and any displayed identity's characteristic substring.
     Any miss must be fixed or explicitly justified to the user.
   - Register sweep (single line, run as written):
     `grep -inE "consum|deliver|cannot fire|feeds|kill|leaves behind|toy |sanity|mechanism|isolate|die the same|artefact of|wants"` 
     over the .tex — only internal labels may remain.
6. **Deliver.** Send the PDF to the user. If the paper is already published as an
   artifact, re-render the page images (Ghostscript `png16m -r144`) and republish to the
   same artifact URL; otherwise offer to publish.
7. **Learn.** Any new instruction or correction from the user during the run is a style
   preference: append it to `exposition-toolchain/style-preferences.md` in the project
   (and memory) before finishing the turn, and update this skill file and `PROTOCOL.md` to
   match. If the installed skill folder is read-only, write the updated files to the outputs
   and tell the user so they can re-upload the skill.

## Shortening a long manuscript (rule 1 exception, rule 17)

1. **Closure.** One agent follows every `\ref` from the main theorems transitively and
   writes `OUTLINE.md`: each label in the dependency closure with source file:line and a
   class (statement+proof / cited statement / routine), the list of superseded material,
   and an outline with a page budget per section.
2. **Notation first.** One agent writes the shared preamble (same macro names as the
   source) and a binding `notation.md` that resolves every symbol clash, before any writer
   starts.
3. **Parallel writers**, one per group of sections, each keeping the original `\label`
   names; they shorten proofs (one general computation instead of many instances, checks
   to the appendix) but never drop a step needed for correctness, and write out any proof
   the source only sketched.
4. **Closure audit.** Every closure label is present (script over `\label`s); any omission
   is justified (subsumed by another label).
5. **Fidelity referees**, one per section group, compare new against old: statements
   identical in content (hypotheses, fields, conventions), every needed step present,
   references correct. Fix, then a final referee of the changed lines.
6. Archive the full original beside the paper.

## Revision checklist (run after the first full rewrite, in this order)

1. Does the introduction state the results before the machinery, with real motivation
   and no throat-clearing?
2. Could any paragraph be cut without losing an idea used later? Is every mathematical
   point of anything cut preserved elsewhere (rule 1 audit)?
3. Is process/provenance material confined to the authorship footnote and the
   provenance subsection (rule 8)?
4. Does every "if X then Y"-shaped statement put X first (rule 13)? Headline theorems
   first, then proof sentences.
5. Any sentence starting with a symbol, any symbol acting as a verb, any bare `:=`
   with no verb (rule 13)? Read the offenders aloud.
6. Any clause-stacked sentence; any precision-word ("exactly", "precisely",
   "essentially") repeated past meaning (rule 13)?
7. Does every symbol have exactly one meaning document-wide (rule 14)?
8. Is every piece of notation defined before first use, with proof-internal notation
   recalled explicitly on reuse (rule 4)?
9. Long formulas displayed, never broken; overlong displays split across lines
   (rule 11)?
10. No parenthetical names on theorem-like headings; attributions intact (rule 12)?
11. Is the hardest step of each proof visibly the hardest step (rule 15)?
12. Any paragraph past five or six sentences (rule 16)?
13. Does it compile with zero errors and zero undefined references, with `cmap` loaded
    (rule 16, step 5)?
14. Register sweep clean; content audit clean; numbering preserved (step 5)?
15. Is the length within the target (rule 17)?