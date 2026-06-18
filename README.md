# AI Skills

Personal runtime instructions for AI coding assistants.

This repository stores reusable skills that can be copied into Codex, adapted into Claude Project Instructions, or shared across projects when a workflow becomes worth repeating.

## Skills

| Skill | Purpose |
| --- | --- |
| `question-first-architect` | Clarify intent, constraints, tradeoffs, and success criteria before substantial coding or design work. |
| `human-commit-writer` | Write clear conventional commit messages without AI attribution or assistant-signature noise. |

## Layout

```text
skills/
└── <skill-name>/
    └── SKILL.md
```

Each `SKILL.md` is the source of truth. Keep skills short, imperative, and focused on runtime behavior.

## Install locally for Codex

Copy a skill into your Codex skills directory:

```bash
cp -R skills/question-first-architect ~/.codex/skills/
```

Then restart the session so the assistant can see the new skill list.

## Use with Claude

Claude does not use Codex `SKILL.md` activation automatically. Copy the relevant instructions into a Claude Project's custom instructions or reference the file from your project documentation.

## Principles

- Skills are for repeated behavior, not one-off notes.
- Ask questions to avoid wrong work, not to create bureaucracy.
- Keep artifacts professional and language-neutral unless the project says otherwise.
