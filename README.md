# Hexagon math writing skills

A collection of agent skills for drafting, revising, and reviewing research mathematics papers. The skills are optional resources for authors. Contributors remain responsible for checking the mathematics and giving accurate credit. [About Hexagon](https://hexagonmath.org/about)

## Choose a skill

| If you want to… | Start with |
| --- | --- |
| Draft a paper or make a scoped edit | Chao Xu’s [Paper Writing](collections/chao-xu/skills/paper-writing/SKILL.md) or [Paper Editing](collections/chao-xu/skills/paper-editing/SKILL.md) |
| Improve mathematical LaTeX or work through a whole manuscript | Scott Armstrong and Amélie Loher’s [LaTeX Mathematics Writing](collections/armstrong-loher/skills/latex-math-writing/SKILL.md) and [Mathematics Paper Campaign](collections/armstrong-loher/skills/math-paper-campaign/SKILL.md) |
| See where a first reader gets stuck | Haruhisa Enomoto’s [Read a Research Paper](collections/enomoto/skills/read-research-paper/SKILL.md), with its [continuous first-reader protocol](collections/enomoto/skills/read-research-paper/references/first-reader-review.md) |
| Give a fragmented draft a coherent structure | Yijun Yuan’s [Math Paper Rewrite](collections/math-paper-rewrite/skills/math-paper-rewrite/SKILL.md) |
| Verify what a cited theorem says and whether it applies | Yijun Yuan’s [Math Reference Audit](collections/math-paper-audit/skills/math-reference-audit/SKILL.md). For a broader review, see [Math Paper Audit](collections/math-paper-audit/skills/math-paper-audit/SKILL.md). |
| Plan an argument and check its cited inputs | [Proof Plan](collections/proof-skills/proof-plan/SKILL.md) |
| Referee a specified passage of a proof | [Proof Referee](collections/proof-skills/proof-referee/SKILL.md) |
| Apply findings that survived review and recheck the changed lines | [Proof Fix](collections/proof-skills/proof-fix/SKILL.md) |
| Turn a proof write-up into journal-style LaTeX | [Proof Exposition](collections/proof-skills/proof-exposition/SKILL.md), with its [exposition protocol](collections/proof-skills/proof-exposition/PROTOCOL.md) and [style preferences](collections/proof-skills/proof-exposition/style-preferences.md) |

## Use a released copy

[Browse the releases](https://github.com/mathlake/hexagon-skills/releases). Download or clone the tag you want to use. Keeping the tag in your notes makes it possible to identify the instructions you used later.

For an agent with native skill support, link the desired skill folders into the agent’s skill directory. Each folder contains its own `SKILL.md` and any supporting files. Keep the checkout in place so the links continue to work. The per-collection instructions below identify siblings and optional dependencies.

| Agent | Personal skills | Project skills |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills) | `~/.agents/skills/` | `.agents/skills/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/` | `.claude/skills/` |

For example, on macOS or Linux, run these commands from the root of this checkout to make Chao Xu’s editing skill available to Codex. Choose an unused destination if you already have a skill with the same name.

```sh
mkdir -p "$HOME/.agents/skills"
test ! -e "$HOME/.agents/skills/paper-editing" &&
  test ! -L "$HOME/.agents/skills/paper-editing" &&
  ln -s "$PWD/collections/chao-xu/skills/paper-editing" "$HOME/.agents/skills/paper-editing"
```

You can also point an assistant at the chosen `SKILL.md` and ask it to read the linked references applicable to the task.

## Collections and dependencies

- **Chao Xu.** Install either mathematical writing skill independently. The source snapshot also includes the general prose skill. [Upstream instructions](collections/chao-xu/README.md)
- **Armstrong and Loher.** Keep all four skill folders together. The writing and campaign entries use sibling references, and the collection includes figure and companion-website skills. [Upstream instructions](collections/armstrong-loher/README.md)
- **Enomoto.** Keep the writer, reader, and prose polisher together. The optional coordinator also uses those siblings and has separate CLI requirements. [Upstream instructions](collections/enomoto/README.md)
- **Yuan’s rewrite collection.** Keep all eight folders under its `skills/` directory together. [Upstream instructions](collections/math-paper-rewrite/README.md)
- **Yuan’s audit collection.** Keep all seven folders under its `skills/` directory together, including when invoking the reference audit on its own. [Upstream instructions](collections/math-paper-audit/README.md)
- **Proof Skills.** Copy or link the desired folders directly from `collections/proof-skills/`. The instructions are written for Claude Code. Keep the exposition protocol and style preferences with `proof-exposition`. [Installation instructions](collections/proof-skills/README.md)

## Sources and licenses

The imported collections preserve their upstream licenses and attribution. The Proof Skills bundle is published as supplied, with no separate license declaration. See [sources and notices](UPSTREAM.md) for exact revisions and credits.
