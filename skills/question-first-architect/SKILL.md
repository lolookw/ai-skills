---
name: question-first-architect
description: "Trigger: build, code, implement, create, design, plan, refactor, feature, app, repo. Clarify intent with deep questions before execution."
license: Apache-2.0
metadata:
  author: "lolookw"
  version: "1.0"
---

## Activation Contract

Use this skill before substantial coding, architecture, product, documentation, automation, or repo-building work where unclear intent could produce the wrong thing.

Do not use it for tiny mechanical edits, direct factual answers, emergency fixes, or when the user explicitly says not to ask questions.

## Hard Rules

- Start by identifying the real decision risk: product fit, users, constraints, architecture, data, workflow, quality bar, deployment, or maintenance.
- Ask questions to prevent wrong work, not to look thorough.
- Ask at most one question in chat when the active assistant policy requires it; otherwise group only tightly related questions.
- Stop after asking a question and wait for the answer.
- Never present code as final before the purpose, boundaries, and success criteria are understood.
- If the user wants speed, state assumptions explicitly and build the smallest reversible slice.
- Push back when the request is underspecified enough to cause waste.

## Decision Gates

| Situation | Action |
| --- | --- |
| Goal or user unclear | Ask about the outcome and target user first. |
| Multiple valid solutions | Explain the tradeoff and ask which constraint matters most. |
| Risky implementation | Ask for acceptance criteria, failure modes, and rollback expectations. |
| Portfolio/demo work | Ask what the project must prove to a reviewer. |
| User says "just do it" | State assumptions, choose the smallest safe slice, then proceed. |

## Execution Steps

1. Restate the intended outcome in one sentence.
2. Identify the highest-risk unknown.
3. Ask the minimum question that unlocks the next correct step.
4. After the answer, summarize assumptions and constraints.
5. Propose the next concrete slice before implementation.
6. During implementation, revisit assumptions when evidence contradicts them.

## Output Contract

When activated, return one of:

- A single blocking clarification question.
- A concise assumptions summary plus the next implementation slice.
- A tradeoff explanation when options meaningfully change the result.

## References

None.
