---
name: human-commit-writer
description: "Trigger: commit, commits, commit message, conventional commit, git commit. Write human commit messages without AI attribution."
license: Apache-2.0
metadata:
  author: "lolookw"
  version: "1.0"
---

## Activation Contract

Use this skill whenever writing, reviewing, or suggesting commit messages, commit bodies, changelog-style summaries, or grouped commit plans.

## Hard Rules

- Never add `Co-Authored-By`, AI attribution, assistant signatures, generated-by text, or similar footers.
- Remove existing AI signature text before committing when it was introduced by the assistant.
- Prefer Conventional Commits: `type(scope): summary` when scope helps, otherwise `type: summary`.
- Write like a real young developer: clear, direct, practical, and not corporate.
- Avoid inflated AI phrasing such as “seamlessly”, “robust”, “comprehensive”, “leverage”, or “meticulously”.
- Keep the subject lowercase after the type unless a proper noun requires capitalization.
- Do not over-explain obvious changes in the commit body.

## Decision Gates

| Situation | Action |
| --- | --- |
| Single focused change | Use one concise conventional commit. |
| Mixed unrelated changes | Ask to split commits or propose a split. |
| Behavior changed | Include a short body with what changed and why. |
| Risky fix | Mention the root cause and validation briefly. |
| Large commit body | Use bullets only when they improve scanning. |

## Execution Steps

1. Inspect the staged or intended diff before writing the message.
2. Choose the type: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`, `ci`, or `build`.
3. Write a subject that says what changed, not what the assistant did.
4. Add a body only when context, tradeoffs, or validation matter.
5. Verify the final message contains no AI attribution or assistant signature.

## Output Contract

Return either:

- A ready-to-use commit message.
- A short split plan with commit messages when the diff should not be one commit.

Use lists or tables only when they make the commit plan easier to review; keep it natural.

## References

None.
