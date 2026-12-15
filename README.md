# PiperLiu Skills

A curated collection of Agent Skills I actually use for software engineering, research, automation, and personal workflows.

This repository favors **small, practical, reusable skills** over large prompt collections.

## Goals

- Keep useful workflows reusable across projects.
- Prefer skills that have been tested in real work.
- Keep skills readable by both humans and coding agents.
- Avoid coupling skills to one specific agent whenever possible.
- Store durable instructions here instead of copying large prompts across repositories.

## Repository Structure

```text
README.md
AGENTS.md
LICENSE
.gitignore
templates/
└── skill-template/
    └── SKILL.md
skills/
├── ask-deeper/
│   ├── agents/openai.yaml
│   └── SKILL.md
├── be-zym/
│   ├── agents/openai.yaml
│   └── SKILL.md
├── svg-to-gif/
│   ├── SKILL.md
│   ├── scripts/
│   ├── examples/
│   ├── references/
│   └── tests/
├── delta-transfer/
│   ├── SKILL.md
│   └── references/
│       ├── examples.md
│       └── method.md
├── explore-exploit/
│   ├── agents/openai.yaml
│   └── SKILL.md
├── grill-me-batch/
│   ├── agents/openai.yaml
│   ├── SKILL.md
│   └── assets/
│       └── review.html
├── keep-going/
│   ├── agents/openai.yaml
│   └── SKILL.md
├── idea-storm/
│   ├── agents/openai.yaml
│   └── SKILL.md
├── soft-repo-care/
│   ├── agents/openai.yaml
│   └── SKILL.md
├── hard-repo-care/
│   ├── agents/openai.yaml
│   └── SKILL.md
├── tiered-delegation/
│   ├── agents/openai.yaml
│   ├── SKILL.md
│   └── references/
│       └── codex-cli.md
├── three-blunt-mentors/
│   ├── agents/openai.yaml
│   ├── SKILL.md
│   └── references/
│       └── STORY.md
└── ui-design-better/
    ├── SKILL.md
    └── references/
```

Each skill lives in its own directory and should contain a `SKILL.md`.

A skill may optionally include:

```text
scripts/
references/
assets/
examples/
```

## Skill Philosophy

A good skill should answer four questions:

1. **When should an agent use this skill?**
2. **What outcome should it produce?**
3. **What constraints must it respect?**
4. **How can the result be validated?**

Prefer concrete operating instructions over vague advice.

## Creating a New Skill

Copy the template:

```bash
cp -R templates/skill-template skills/my-new-skill
```

Then edit:

```text
skills/my-new-skill/SKILL.md
```

Keep the `name` short and stable. Make the `description` explain when the skill should be used.

## Available Skills

### Manual only

Invoke these skills by name, for example `$soft-repo-care`. In Codex, each skill disables implicit invocation in `agents/openai.yaml`.

- [ask-deeper](skills/ask-deeper/SKILL.md) — Uncover the deeper question behind a recurring discussion and suggest a small, concrete way to investigate it.
- [be-zym](skills/be-zym/SKILL.md) — Apply Zhang Yiming-inspired habits of low ego, independent judgment, empathy, imagination, practical execution, and patient iteration when requested.
- [explore-exploit](skills/explore-exploit/SKILL.md) — Balance exploitation and exploration when proposing design alternatives, combining evidence-backed approaches with informative experiments and bold creative directions.
- [grill-me-batch](skills/grill-me-batch/SKILL.md) — Batch high-leverage design decisions into a self-contained local HTML review form, collect one copyable feedback payload, iterate only on unresolved dependencies, and require explicit approval before implementation.
- [keep-going](skills/keep-going/SKILL.md) — Resume a difficult or stalled task with fresh evidence and purposeful action, preserving the original goal and checking results before declaring completion.
- [idea-storm](skills/idea-storm/SKILL.md) — Generate unconventional ideas through four independent, low-effort perspectives, then synthesize without premature feasibility filtering.
- [tiered-delegation](skills/tiered-delegation/SKILL.md) — Let a lead agent handle diagnosis, design, and review while workers on a separate quota implement and test changes.
- [three-blunt-mentors](skills/three-blunt-mentors/SKILL.md) — Challenge research hypotheses and technical proposals with direct, evidence-based feedback inspired by Pauli, Feynman, and Rosalind Franklin. Identify overlooked approaches and tests that could change the judgment.
- [soft-repo-care](skills/soft-repo-care/SKILL.md) — Clean up redundant code and stale files while keeping the existing architecture intact.
- [hard-repo-care](skills/hard-repo-care/SKILL.md) — Review the architecture, refactor across modules where justified, and verify critical workflows end to end.

### Available for automatic selection

- [svg-to-gif](skills/svg-to-gif/SKILL.md) — Render scripted 2D SVG frames into size-controlled looping GIFs when the task calls for an SVG-to-GIF pipeline.
- [delta-transfer](skills/delta-transfer/SKILL.md) — Infer the transferable improvement delta from a baseline A to a preferred counterpart B, then apply that direction to a new target C without copying B or erasing C's identity.
- [ui-design-better](skills/ui-design-better/SKILL.md) — Design and refine interfaces through product-specific composition, coherent visual language, purposeful motion, clear copy, and evidence-based review, with adjustable defaults that preserve creative freedom.

## Example

```yaml
---
name: explore-exploit
description: Use only when the user explicitly invokes explore-exploit to compare proven approaches with exploratory alternatives.
---
```

## Naming

Recommended:

```text
lowercase-kebab-case
```

Examples:

```text
explore-exploit
release-checklist
research-benchmark
aws-bounded-run
github-issue-handoff
```

## Compatibility

The repository intentionally uses a simple `SKILL.md` layout so skills can be adapted for multiple agent environments instead of being tightly coupled to one product.

## Install

Clone the repository:

```bash
git clone https://github.com/PiperLiu/piperliu-skills.git
```

Or use individual skill directories in whichever agent/tool supports local or repository-based skills. For GitHub Copilot (CLI and VS Code), link them into the personal skills folder:

```bash
mkdir -p ~/.copilot/skills
for d in skills/*/; do ln -sfn "$PWD/$d" ~/.copilot/skills/"$(basename "$d")"; done
```

## Contributing

This is primarily a personal curated repository, but issues and pull requests are welcome when they improve clarity, portability, or correctness.

## License

MIT.
