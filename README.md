# Hexagon math writing skills

Hexagon is making a collection of AI skills available to contributors who write, revise, or check mathematics with an AI assistant. Try a few and see which ones fit the way you work. We’re collecting several approaches because we want the papers on Hexagon to reflect a variety of writing styles and ways of working with AI.

## What is a skill?

A skill is a folder of instructions an AI assistant can use for a particular task, such as reviewing a proof or editing an introduction. The main file, `SKILL.md`, tells the assistant how to approach the task. The folder may also contain examples, reference guides, or scripts.

## How to install a skill

1. Download or clone a tagged release and pick a collection below. Follow the collection’s README when it calls for installing several skill folders together. [GitHub releases](https://github.com/mathlake/hexagon-skills/releases)
2. Copy or link each whole skill folder into one of the directories below. Start a new session and ask your assistant to use the skill by name.

| Assistant | For all your projects | For one project |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills) | `~/.agents/skills/` | `.agents/skills/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/` | `.claude/skills/` |

If your ChatGPT workspace supports Skills, you can upload a skill there. For a one-off use, attach its `SKILL.md` and any companion files to a chat and ask ChatGPT to follow them. [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)

## The collections

- **Chao Xu’s Writing Skills** covers drafting and editing mathematical and theoretical computer science papers, with an emphasis on exact attribution, concise proofs, and preserving the author’s meaning. [Collection and installation instructions](collections/chao-xu/README.md)
- **Scott Armstrong and Amélie Loher’s Mathematics Paper Skills** covers writing and polishing mathematical LaTeX, from individual statements and proofs to whole manuscripts. It also includes skills for figures and companion websites. [Collection and installation instructions](collections/armstrong-loher/README.md)
- **Haruhisa Enomoto’s Mathematics Paper Skills** pairs manuscript writing and prose editing with independent exposition review. One review mode gives a fresh reader the paper in order to see where the argument becomes hard to follow. [Collection and installation instructions](collections/enomoto/README.md)
- **Yijun Yuan’s Math Paper Rewrite** helps reorganize an existing draft around the key results and proof ideas while preserving the mathematics. [Collection and installation instructions](collections/math-paper-rewrite/README.md)
- **Yuan’s Math Paper Audit** helps check claims, proofs, computations, and citations. Its reference audit checks what a cited theorem says and whether its hypotheses hold at the point of use. [Collection and installation instructions](collections/math-paper-audit/README.md)
- **Proof Skills** covers planning a proof, refereeing a passage, applying accepted corrections, and turning a proof write-up into journal-style LaTeX. The instructions were written for Claude Code. You can also use their mathematical guidance in ChatGPT or Codex. Steps that call for particular models, separate reviewers, or a LaTeX build depend on the tools available in your session. [Collection and Claude Code installation instructions](collections/proof-skills/README.md)

The imported collections keep their upstream licenses and attribution. [Source revisions, credits, and license information](UPSTREAM.md)
