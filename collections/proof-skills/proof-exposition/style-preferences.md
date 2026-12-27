# Style preferences for proof-exposition editing

Accumulating record of the user's exposition preferences, learned by proposing concrete
edits to real papers and recording what is accepted, rejected, or modified. This file is
the seed of the future skill: every entry must be actionable on a *future* paper without
context from the session that produced it.

Format per entry: **the rule**, followed by *provenance* (which paper/edit taught it) and,
where useful, a before/after example.

## Confirmed preferences

1. **Target register: journal-style manuscript.** Rewrite AI proof write-ups as if for
   submission to a mathematics journal: provenance/verification narrative condensed to a
   short section or authorship note, process narrative (internal review logs, bundle
   paths, version-update chronicles) removed from the mathematical body, standard paper
   anatomy. *(first paper, session 2026-08-22, register question.)*

2. **Output format: LaTeX.** Convert HTML+MathJax write-ups to a LaTeX manuscript and do
   all exposition work there. *(first paper, same session.)*

3. **Never remove mathematical content.** Reorganizing, rephrasing, and de-duplicating are
   allowed; deletion of mathematical claims, computations, examples, numerical checks, or
   caveats is not. Before cutting any passage, verify every mathematical point in it
   survives elsewhere in the document. Only process/provenance narrative may be cut
   outright. *(first paper, user instruction mid-session 2026-08-22.)*

4. **Formal mathematical register — no Claude-esque or programmer slang.** Rejected as
   inappropriate: upbeat, informal, programmer-flavoured constructions such as
   "consumes/consuming it", "delivers", "isolate", "leaves behind", "cannot fire",
   "feeds", "kills the class", "die the same way", "toy case", "sanity check",
   "mechanism" as machine metaphor, "artefact of the proof", "cannot be dropped",
   "the decisive structural step". Two-part rule: (a) match the sober register of a
   professional mathematics journal; (b) such slang tends to *paper over rigorous points*
   — a replacement must state the precise mathematical content, not merely neutralize
   the tone. Examples from the first paper:
   - "the compactness mechanism provably cannot fire" → "consequently no argument based
     on weak compactness can apply to these sequences";
   - "(Sep) is what 'transversality' leaves behind" → "(Sep) is precisely the condition
     that the transversality hypothesis imposes after this reduction (§3, step (f))";
   - "Its hypotheses isolate exactly what the Hodge decomposition delivers" → "Its
     hypotheses are precisely the conclusions furnished by the Hodge decomposition, in
     the form established in Proposition 5.4";
   - "re-derives ... rather than consuming it" → "recovers ... ; that theorem is not used
     in the proof".
   *(first paper, user instruction 2026-08-22.)*

5. **Abstracts must be mathematically precise throughout.** Every sentence gives an exact
   mathematical description — definitions with quantifiers, the precise reduced statement
   — not a gist. Vague meta-phrases ("relies on a single external result") are rejected;
   name the result and state its exact role. Template: the abstract of arXiv:2512.12455
   (setup sentence with quantifiers → conjecture attribution → "In this paper, building
   upon …, we establish …"). *(first paper, user instruction 2026-08-22.)*

6. **Never quote large sections verbatim from references.** Restate cited theorems in the
   paper's own notation as attributed numbered environments —
   `\begin{theorem}[Halmos {\cite[Theorem 4.2]{Hal74}}]` — as the model papers do. Short
   phrase-length quotations are acceptable. Every mathematical statement inside a removed
   quote must survive in the restatement (rule 3). *(first paper, same instruction.)*

7. **Section names must convey content to a reader just starting the paper.** No
   meta-names ("What is and is not claimed", "The single external input, verbatim").
   Use content nouns; intro subsections follow the standard pattern (background /
   Previous results / Main results / Outline of the proof / Related work / Notation).
   *(first paper, same instruction.)*

8. **No section or subsection begins with a Theorem/Lemma/Proof environment.** Every
   section opens with a prose preamble locating it in the argument. *(first paper, same
   instruction.)*

9. **Style models.** The user designated five arXiv papers to emulate (2003.12541,
   2303.02603, 2601.07933, 2605.20587, 2512.12455); LaTeX sources in
   `exposition-toolchain/style-models/`. The user calls them "exemplary of mathematical
   writing" — emulate closely: short running title (`\title[short]{full}`),
   `\subjclass`/`\keywords`, an early Notation subsection, an "Organization of the
   paper" paragraph, content-noun section names, attributed restatements of cited
   theorems. *(first paper, instructions 2026-08-22, reinforced.)*

9a. **Define all notation before first use; the abstract is exempt.** Every symbol and
   term ($L^p(\mu)$, $\operatorname{Lip}(f)$, Radon measure, tight frame, Hausdorff
   dimension, $\mathcal H^s$, standard names $\mathbb P^n$/$K_{3,3}$/$E_8$/$\mathbb Z/n\mathbb Z$,
   wedge products, coined terms like "sparse") is defined at or before first use — via an
   early Notation subsection plus inline glosses where needed. Never reuse
   proof-internal notation later without an explicit recall ("in the notation of the
   proof of Lemma X"). Run a dedicated audit for this on every paper. *(first paper, user
   instruction 2026-08-22.)*

10. **Long formulas are displayed, never broken.** A formula too long for the text line
    goes into a display environment; never break a formula across a line inside running
    text. A formula too long for one displayed line is split across several lines
    (align/multline) at meaningful points. *(first paper, user pointer 2026-08-22.)*

11. **No parenthetical names after Lemma/Theorem/etc. headings.** "Lemma 4.1 (gluing)"
    is not allowed; the name lives in prose ("the gluing lemma (Lemma 4.1)").
    Attributions of restated external theorems ("Theorem 1.2 (Halmos [Hal74, Theorem
    4.2])") are citations, not names, and stay. *(first paper, user pointer 2026-08-22.)*

12. **Further rulings** *(user, 2026-08-22)*:
    - **Displays:** where the length-based rule (10) and the role-based rule (displays
      only for computation) conflict, err on the side of displaying more often.
    - **Organization paragraph:** keep it only when the paper's structure is not obvious
      from the section headers; cut it when the headers already say what is in them.
    - **No "what we do not claim" lists:** a mathematics paper states what is
      accomplished; enumerating what is not established is distracting. Dissolve such
      lists into positive statements — unexamined directions become open problems,
      usage notes become remarks — preserving every mathematical point elsewhere
      (rule 3 audit applies).
    - **Attribution is load-bearing:** effort should be given to attribution; never
      compress related-work crediting, especially for AI-generated results.

12a. **Prose-craft, notation, proof-silhouette, and typesetting rules** *(user,
    2026-08-22)*:
    every symbol gets an English verb (no bare `:=` carrying a sentence; read-aloud
    test); quantifiers and hypotheses precede the claim they govern; never start a
    sentence with a symbol; justify hypotheses with concrete counterexamples; one main
    idea per sentence (no clause-stacking) and a trim of reflexive precision-words
    ("exactly", "precisely", "essentially"); construct-then-state over bare existence;
    motivation-first openings with Serre's over-motivation check; definition→remark
    pairing with explicit informality flags; proof silhouette (easy deduction before
    hard lemma, routine verification demoted, hard step never behind "clearly",
    expert-skipped steps spelled out, page-precise references); one symbol one meaning
    document-wide, notation retired when done, economy over generality;
    `\usepackage{cmap}`; one idea per paragraph with a 5–6 sentence cap; a closing
    revision checklist.

13. **Editing order: front matter first, then formal statement hygiene.** Title/abstract/
   front-matter structure is the highest-visibility fix and sets the tone; dense formal
   statements (hypothesis blocks, notation walls, monster proofs) are restructured next.
   De-duplication and reference housekeeping are later passes. *(first paper, same session.)*

## Proposed, awaiting user reaction

From the first paper's front-matter + statement-hygiene pass (2026-08-22):

- **P1. Short abstract, mechanism to the introduction.** Abstract states the notion, the
  history in one sentence, the theorem, and a 2–3 sentence gesture at method (naming the
  single external input). The old abstract's full mechanism paragraph moves into the
  introduction ("The mechanism, in one paragraph") rather than being deleted.
- **P2. Version-update logs are dissolved, not kept.** A "v1.1 changes" section is
  removed once each of its mathematical points is verified to exist in a body remark;
  the audit is mandatory before deletion.
- **P3. Preserve the original's theorem numbering in conversion.** External documents
  (triage reports, reviews) cite "Lemma 5.2", "Remark 10.2"; keep lemma/prop numbers
  identical, using unnumbered remark environments where needed to avoid shifting
  counters.
- **P4. Named-container definition extracted from the hypothesis block.** Composite
  hypotheses like (H) are split: reusable structures get a Definition; (H) itself becomes
  a short labelled list (H1)–(H3).
- **P5. Transport/notation walls become itemized Notation blocks** with the standing
  identities displayed once.
- **P6. Monster case-proofs get internal signposts** (\emph{Type (i)... The set
  $\mathcal Y^0$ and the partition... The commutator law...}) without changing the text.
- **P7. Provenance quarantine target:** one unnumbered subsection "Provenance and
  verification" at the end of the body (before references) + a title-page authorship
  footnote; attributions like "hostile reading" become "independent adversarial review of
  an earlier version".
- **P8. Automated content-preservation audit** after any deletion pass: sweep all numeric
  literals and distinctive math tokens of the source and verify each survives (CSS/layout
  numbers excluded).
- **P9. References: keep verbatim, including "[pages to be confirmed]" flags,** until a
  dedicated housekeeping pass.

## Open questions about target style

- Target register: internal-review document (provenance and verification talk allowed
  throughout) vs. journal-style manuscript (provenance quarantined or removed)?
- Output format: keep self-contained HTML+MathJax, or convert to LaTeX?
