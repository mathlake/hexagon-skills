# Protocol for clear mathematical exposition

This protocol is the companion of `SKILL.md`. The skill repairs a finished write-up; the
protocol prevents the repairs from being needed. Read it before writing the first sentence
of any mathematical text — a manuscript, a proof write-up, a set of notes, or an answer
containing a proof — and follow it while writing, not afterwards. The same standard
applies whatever the medium; Part 7 is specific to LaTeX, the rest is not.

The style models are the five arXiv papers named in `SKILL.md` (2003.12541, 2303.02603,
2601.07933, 2605.20587, 2512.12455) together with Serre, Milnor, and
Carmeli–Schlank–Yanovski. When a question of style is not settled here, do what they do.

Bracketed tags such as [S13] point to the rule of `SKILL.md` that the protocol rule
prevents a violation of. A rule with no tag has no counterpart in the skill because it
arises only when composing from scratch.

---

## Part 0. The three questions to answer before writing anything

Do not begin drafting until you can write down, in complete sentences:

1. **The main statement**, with every hypothesis inside it, in a form that a reader could
   understand having read nothing else. If you cannot write this, you do not yet know
   what you are proving.
2. **The list of borrowed facts**: each external result you will use, with the exact
   location (author, work, theorem or page number) and a restatement in your own notation.
   [S3, S15]
3. **The hard step** of each proof: the one place where the argument could fail, or where
   a specialist would want to look first. The exposition will be built to point the reader
   at it. [S15]

Also fix, before drafting, a **notation ledger**: a table of every symbol you intend to
use, its meaning, and where it is introduced. Add to it as you write. It is the source of
the "Notation and conventions" subsection and the instrument for the one-symbol-one-meaning
check. [S4, S14]

---

## Part 1. Anatomy of the document

1. **Title.** A short noun phrase naming the result or the object. No version numbers,
   problem identifiers, or process words. In LaTeX, give a running title:
   `\title[short]{full}`.

2. **Abstract: three to six sentences, each mathematically exact.** [S7] Pattern (the
   abstract of arXiv:2512.12455):
   - a setup sentence with quantifiers ("Let $X$ be a compact metric space. A Borel probability
     measure on $X$ is said to be ...");
   - attribution of the problem or conjecture;
   - "In this paper we prove ..." followed by the exact statement proved, in the reduced
     form actually established;
   - the principal external input named ("using the Hahn–Banach theorem in its geometric form").
   Nothing vague ("relies on a single external result"), nothing about method in the
   abstract beyond the named input, and no notation that is not standard.

3. **Introduction, in this order.** [S5]
   1. Background and the named problem, ending with the statement of the main theorem.
   2. Notation and conventions (immediately after the main theorem, so nothing in the
      rest of the paper precedes its definition). [S4]
   3. Previous results.
   4. Main technical theorems (the statements the body proves, from which the main theorem
      is deduced).
   5. Outline of the proof. Close with an "Organization of the paper" paragraph only if
      the section headers do not already make the structure obvious.
   6. The key external theorem, restated in the paper's notation as an attributed
      environment. [S3]
   7. New results and attributions. Positive statements only: say what is accomplished.
      Never write a "what we do not claim" list. An unexamined direction is an open
      problem; a usage caveat is a remark. [S5]

4. **Section and subsection names carry content.** [S5] A reader who has just opened the
   paper must learn from the header what is in the section. Write "A gluing lemma for
   locally finite covers", not "Gluing"; "Reduction of Theorem A to Theorem B",
   not "Theorem B implies Theorem A". Never a meta-name ("Preliminaries" is tolerated
   only when followed by a content-bearing subtitle or subsections).

5. **Every section and subsection opens with prose** locating it in the argument: what
   is proved here, why it is needed, and what it uses. No section begins with a
   theorem, lemma, definition, or proof environment. [S6]

6. **No process narrative in the mathematical body.** [S8] Nothing about how the text was
   produced (drafts, reviewers, agents, tools, version history, "the earlier version
   claimed"). If provenance must be recorded, it goes in one authorship footnote on the
   title page and one short unnumbered subsection "Provenance and verification" placed
   before the references. Machine checks are reported there as corroborations of proved
   statements, never as the proof.

7. **Attribution is load-bearing.** [S5] Credit every prior result, idea, and technique at
   the point where it is used and again in the related-work discussion. Compress
   anything else before compressing attribution.

---

## Part 2. Statements: theorems, lemmas, propositions, definitions

1. **Self-contained.** A numbered statement can be read in isolation: every object in it is
   introduced inside it or in the Notation subsection, every hypothesis is stated inside
   it, and no pronoun or "this" points outside the environment. Test: cover the
   surrounding paragraph and read the statement alone.

2. **Hypotheses and quantifiers first, conclusion last.** [S13] "Let $\Omega \subset \mathbb R^n$ be a
   bounded Lipschitz domain and let $u \in H^1(\Omega)$. Then ..." Never a conclusion followed
   by a trailing "for every $x$" or "provided $p$ is odd".

3. **The heading carries no name.** [S12] Write `\begin{lemma}` and let the surrounding
   prose name it ("the gluing lemma (Lemma 4.1)"). The one permitted bracket is an
   attribution of a borrowed result: `\begin{theorem}[Halmos {\cite[Theorem 4.2]{Hal74}}]`.

4. **Borrowed results are restated, never quoted.** [S3] Put the cited theorem in your own
   notation, adapted to the case you use, with an attribution bracket and a precise
   citation. If you specialise or weaken it, say so in the sentence introducing it.

5. **Composite hypotheses are decomposed.** A reusable structure gets a Definition; a
   hypothesis with several clauses becomes a short labelled list ((H1), (H2), (H3)) or a
   tagged display ((Lip), (Sep)) that later text can cite by tag.

6. **Economy over generality.** [S14] State each result for the case the paper needs. If a
   more general form is true and cheap, put it in a remark after the proof, not in the
   statement.

7. **Definition, then an optional remark.** [S13] After a rigorous definition, a short
   remark may restate it in plainer terms, flagged as such ("Informally, ...",
   "Concretely, ..."). The definition itself contains no informal language.

8. **Justify every hypothesis you could be asked about** with a concrete counterexample
   in a remark ("The hypothesis that $f$ is continuous cannot be omitted: the indicator
   function of the rationals ..."), never with "this hypothesis cannot be dropped". [S13]

9. **Every numbered statement is used later.** [S15] If a lemma or remark is never
   referred to after it appears, it is either misplaced or a footnote.

---

## Part 3. Proofs

1. **Open with the shape of the argument.** Unless the proof is two lines, begin with one
   or two sentences saying what will be shown and by what route ("We show that $T$ is
   compact by exhibiting finite-rank approximants; their construction is Lemma 3.2, and
   the deduction occupies the rest of the proof.").

2. **Easy deduction first, hard lemma after.** [S15] When a theorem rests on a hard lemma,
   write "Assuming Lemma X, the theorem follows: ..." and prove Lemma X afterwards. The
   reader sees the architecture before the masonry.

3. **Name the hard step.** [S15] Say plainly which step carries the weight ("The
   substance of the proof is the following inequality."). Never write "clearly",
   "obviously", "it is easy to see", or "trivially" at the hard step. Use such words
   nowhere unless the step really is one line; if it is one line, write the line instead.

4. **Spell out the step a specialist would skip;** demote genuinely routine verification
   to a bracketed aside or a short remark. [S15] The test is not whether the step is
   easy but whether a competent non-specialist could reconstruct it in a minute.

5. **Every inference names its warrant.** Each step is justified by a numbered statement
   ("by Lemma 2.3"), a tagged display ("by (4.2)"), a named external result with a
   precise location ("by \cite[Theorem 3.4]{Rud87}"), or a definition. "It follows that"
   with no named reason is permitted only when the reason is the immediately preceding
   sentence.

6. **Construct, then state properties.** [S13] Prefer an explicit construction of the
   object to a bare existence claim, and prove the properties of the object you built.

7. **Case analysis is announced, exhaustive, and closed.** State the cases before
   treating them, say why they exhaust the possibilities, give each case an italic
   signpost (`\emph{Case 1: the sequence is bounded.}`), and end each case with the sentence that
   returns to the common conclusion.

8. **Say the meaning of an algebraic step in words** when it has one ("that is, the
   curve meets the divisor transversally"). [S15]

9. **Close by matching the claim.** The last sentence of a proof states what has been
   established in the words of the theorem, so the reader can check that nothing was
   left unproved.

10. **Proof-internal notation is local.** Retire it when the proof ends. If a later
    argument needs it, recall it explicitly: "in the notation of the proof of Lemma 4.1".
    [S4]

11. **Proofs of borrowed results are not reproduced** unless the paper needs a
    modification; then say what is modified and why.

---

## Part 4. Sentences and words

1. **Every symbol gets an English verb.** [S13] A sentence's grammatical weight is
   carried by words, never by `:=`, a set-builder clause, or a displayed formula alone.
   Write "Let $X$ be the set of embeddings of $K$ into $\bar{\mathbb Q}$", not
   "$X := \mathrm{Hom}(K, \bar{\mathbb Q})$, a set on which ...". Test: read the
   sentence aloud with each symbol replaced by its plain-English name. A complete
   sentence must come out.

2. **Never start a sentence with a symbol; never let a symbol act as a verb.** [S13] No
   "$\Rightarrow$", "$\therefore$", or "$\forall$" in running prose. No "s.t.", "iff",
   "wlog", "w.r.t.", "resp." in prose; write the words.

3. **Quantifiers and hypotheses before the claim they govern**, in proofs as in
   statements. [S13]

4. **One main idea per sentence.** [S13] A main clause with two or three riders glued by
   commas, dashes, or semicolons becomes two or three sentences. Alternate short
   declarative sentences with longer technical ones. A step with three parts is three
   sentences.

5. **Journal register.** [S2] No programmer or machine vocabulary, no colloquial
   emphasis, no upbeat framing. Banned: "consumes", "delivers", "isolate", "leaves
   behind", "cannot fire", "feeds", "kills", "die the same way", "toy case", "sanity
   check", "mechanism" as a machine metaphor, "artefact of the proof", "cannot be
   dropped", "the decisive step", "wants", and arrow-chain summaries (A → B → C). When
   you are tempted to use one, the temptation marks a place where the mathematics has
   not yet been said precisely: write the precise mathematical content instead of a
   neutral paraphrase. "Forces" in its standard mathematical sense is fine; colourful
   names for lemmas in the surrounding prose are fine.

6. **Trim reflexive precision-words.** [S13] "Exactly", "precisely", "essentially",
   "effectively", "in fact", "indeed", "note that", "observe that": each occurrence
   must do work, and none appears twice in a paragraph.

7. **State proved facts as facts, and unknowns as unknowns.** No hedging on a theorem
   ("it seems", "should", "we believe" belong only to conjectures and remarks). Where
   something is not known, say "We do not know whether ..." in a remark or open
   problem, not as a caveat inside a proof.

8. **Motivation first, but no manufactured motivation.** [S13] A section or definition
   opens with the reason it exists, in one or two sentences. If a definition justifies
   itself in two lines, do not write a paragraph of motivation for it.

9. **"We", never "I"; the reader is never addressed as "you".** The paper does not
   describe its own writing ("in this section we will now proceed to") beyond the
   preamble sentences of Part 1.5.

10. **One idea per paragraph, five or six sentences at most.** [S16] Split a longer
    paragraph at its seam ("hence", "now suppose", "conversely").

---

## Part 5. Notation

1. **Define before first use; the abstract is exempt.** [S4] Everything meets the reader
   in the Notation subsection or is glossed inline at its first appearance if it occurs
   earlier. Standard objects still need a line: $L^p$ norms and their normalisation, the
   Fourier transform and its constant, $\operatorname{Lip}(f)$, the Euler characteristic,
   the named small or exceptional objects ($\mathbb P^n$, $K_{3,3}$, the Petersen graph,
   $E_8$, $\mathbb Z/n\mathbb Z$), tensor and wedge products, and every coined term.

2. **One symbol, one meaning, for the whole document.** [S14] Consult the notation ledger
   before introducing any letter. Never recycle a letter across sections, and never use
   one letter for two objects in one proof even if the scopes do not overlap.

3. **Standard notation from the literature over invented notation.** Invent a symbol only
   when nothing standard exists; introduce it at first use with a verb ("we write
   $\mathcal H^s$ for the $s$-dimensional Hausdorff measure ..."); retire it when its job is done. [S14]

4. **Consistent typefaces.** Blackboard bold for the number systems, calligraphic for
   families of sets, roman for operators and named functions (`\operatorname{Lip}`,
   `\mathrm{Hom}`, declared once with `\DeclareMathOperator`). Never the same letter in
   two typefaces for two related objects unless the relation is the point.

5. **Tagged hypotheses and standing identities are displayed once,** with a tag, and
   cited by tag afterwards. A wall of change-of-variables notation becomes an itemised Notation
   block. [S11]

6. **Named statements** (Theorem A, Theorem B) are reserved for the main results and are
   stated in the introduction; body results carry section-based numbers.

---

## Part 6. Citations and references

1. **Every borrowed fact has a precise pointer:** theorem, lemma, or page number, never a
   bare pointer to a book or paper. [S15]

2. **Never quote at length.** [S3] Restate in your notation (Part 2.4). Phrase-length
   quotations, in quotation marks, are acceptable when the wording itself matters.

3. **Distinguish what is proved from what is borrowed** in every sentence where the
   distinction could be missed: "by the Riesz representation theorem" versus "by Lemma 3.2".

4. **Reference entries are complete** (authors, title, journal or arXiv identifier,
   year, pages) and are never altered silently; a flag such as "[pages to be confirmed]"
   is left in place until a dedicated housekeeping pass. [S10]

5. **Numbering, once circulated, is stable.** [S9] Give every numbered statement a
   `\label` at creation. After a version has been sent to a reader, do not renumber
   statements: insert new remarks as unnumbered environments and keep the existing
   numbers fixed, so that a reviewer's "Lemma 5.2" stays Lemma 5.2.

---

## Part 7. LaTeX typesetting

1. **Class and preamble.** `amsart`, 11pt. `\usepackage{cmap}` before `fontenc` so the
   PDF copies and pastes correctly. [S16] `\subjclass[2020]` and `\keywords` filled in.

2. **Theorem environments** share one counter, numbered within sections:
   `\newtheorem{theorem}{Theorem}[section]`, `\newtheorem{lemma}[theorem]{Lemma}`, and
   likewise for proposition, corollary, definition, remark. Starred environments for
   Theorem A, Theorem B, and for numbering-preserving insertions (Part 6.5).

3. **Long formulas are displayed, never broken.** [S11] A formula that would not fit on
   the text line goes in `\[...\]` or `equation`. A formula too long for one displayed
   line is split with `align` or `multline` before a relation sign or a binary
   operation. When in doubt between inline and display, display. A displayed formula
   still sits inside a full sentence with a verb (Part 4.1), and displays are punctuated
   as part of that sentence.

4. **Cross-references by label only:** `\ref`, `\eqref`, `\cite[Theorem 2.1]{key}`. No
   hard-coded statement or equation numbers anywhere in the text.

5. **Case signposts** inside long proofs are `\emph{...}` sentences, not subsections and
   not bold. Emphasis is `\emph`, never `\textbf` in running text.

6. **Maps and sets.** `f \colon X \to Y` (not `f : X \to Y`); `\mid` for "divides" and
   for set-builder bars; `\langle \ldots \rangle` for inner products; `\{ \ldots \}`
   with `\mid`, never a bare colon, for set-builder notation.

7. **Compile before delivering.** `latexmk -pdf` followed by a final `pdflatex` pass:
   zero errors, zero undefined citations or references (`grep -c undefined *.log` must
   print 0), no overfull boxes containing a formula.

---

## Part 8. Self-check before delivering

Run this list on the finished text, in order. Each item names the rule it checks.

1. Can the main theorem be read and understood from its statement alone? (Part 2.1)
2. Does the abstract have three to six sentences, each exact, naming the principal
   external input? (Part 1.2)
3. Does the introduction follow the prescribed order, and does the main theorem close the
   background subsection with the Notation subsection immediately after? (Part 1.3)
4. Does every section header say what the section contains, and does every section open
   with prose? (Parts 1.4, 1.5)
5. Is all process narrative confined to the authorship footnote and the provenance
   subsection? Is there no "what we do not claim" list? (Parts 1.6, 1.7)
6. In every statement and every proof sentence, do hypotheses and quantifiers precede the
   conclusion? (Parts 2.2, 4.3)
7. Does any theorem-like heading carry a name other than an attribution? (Part 2.3)
8. Is every borrowed result restated with a precise citation rather than quoted?
   (Parts 2.4, 6.1, 6.2)
9. In each proof, is the hard step visibly the hard step, and is "clearly" absent from
   it? Does each proof open with its shape and close by matching the claim?
   (Parts 3.1, 3.3, 3.9)
10. Does every inference name its warrant? (Part 3.5)
11. Read each sentence containing a symbol aloud with the symbol replaced by its English
    name. Does any sentence start with a symbol or use one as a verb? Is there any bare
    `:=`? (Parts 4.1, 4.2)
12. Any clause-stacked sentence? Any paragraph past six sentences? (Parts 4.4, 4.10)
13. Register sweep, run as written over the source:
    `grep -inE "consum|deliver|cannot fire|feeds|kill|leaves behind|toy |sanity|mechanism|isolate|die the same|artefact of|wants|clearly|obviously|easy to see|trivial"`
    Every hit is either an internal label or is rewritten with precise content.
    (Parts 3.3, 4.5)
14. Precision-word sweep: `grep -inE "exactly|precisely|essentially|effectively|in fact|indeed|note that|observe that"`.
    Every survivor does work, none repeats within a paragraph. (Part 4.6)
15. Walk the notation ledger: is every symbol defined before first use, does each have
    one meaning, is proof-internal notation recalled on reuse? (Part 5)
16. Is every numbered statement referred to later? (Part 2.9)
17. Are all long formulas displayed and all overlong displays split? (Part 7.3)
18. Does it compile with zero errors, zero undefined references, and `cmap` loaded?
    (Part 7.7)

---

## Part 9. Relation to the skill and to the preference record

- The skill `SKILL.md` is invoked on an existing write-up; this protocol is followed while
  producing one. A text written under the protocol should pass the skill's revision
  checklist without edits. If it does not, the protocol has a gap: record the gap.
- Every correction the user makes to a text written under this protocol is a style
  preference. Before finishing the turn, append it to `style-preferences.md` with
  provenance, and update the corresponding rule here and in `SKILL.md`, so that the
  three files never disagree. [Skill procedure step 7]
- Where this protocol and `SKILL.md` appear to conflict, the skill's rule is the
  user-confirmed ruling and wins; amend the protocol to match.
