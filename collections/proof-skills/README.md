# Proof skills

Four Claude Code skills for writing and checking mathematical proofs with Claude:

- **proof-plan**: start a problem with a written plan (numbered steps, each with one deliverable and one check), an adversarial review of the plan, and a check of every cited theorem against its source.
- **proof-referee**: adversarially referee a line range of a paper. A fresh subagent gets only the scope and the named suspicions, reports findings with a severity, and each finding is re-derived before anything is edited.
- **proof-fix**: apply the upheld findings of a referee round, one task per kind of fix, followed by a scoped referee of exactly the lines changed.
- **proof-exposition**: turn a proof write-up into a journal-style LaTeX manuscript, improving the exposition without touching the mathematics (see its PROTOCOL.md and style-preferences.md).

## Installing

Unzip, then copy the four folders into a skills directory:

- for every project: `~/.claude/skills/` (macOS/Linux) or `%USERPROFILE%\.claude\skills\` (Windows);
- for one project only: `<project>/.claude/skills/`.

Each folder holds a `SKILL.md`. Start a new Claude Code session and the skills are listed; invoke one by name
(`/proof-plan`, `/proof-referee`, `/proof-fix`, `/proof-exposition`) or just ask ("referee lines 120-180",
"make a plan for this problem"). In the Claude app, upload each folder as a skill under Settings → Capabilities → Skills.
