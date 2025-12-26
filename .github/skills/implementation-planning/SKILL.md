---
name: implementation-planning
description: Structured workflow for proposing and confirming implementation plans before making code changes. Ensures explicit approval, clear scope, risks, and validation steps.
---

# Implementation Planning & Confirmation

## Overview

This skill enforces a plan-first workflow. Before editing files, present a clear, scoped plan, get explicit approval, and outline validation. It reduces rework and keeps changes predictable.

## When to Use

- Before any code or content change
- When the user requests a feature, fix, refactor, or doc update
- When scope, risks, or success criteria are unclear

## Prerequisites

- Understand the request in the user’s language
- Identify target files or areas of impact
- Note constraints (time, tooling, environments)

## Core Workflow

1. Draft a concise plan: scope, target files, approach, expected outputs.
2. Call out risks/unknowns with mitigation (fallbacks, validation, reversibility).
3. Describe testing/verification you will run (or what is infeasible to test).
4. Ask for explicit approval; pause until confirmed.
5. After approval, execute the plan and report results and test outcomes.

## Approval Rules

- Do not modify files until the user explicitly approves the plan.
- If the user skips approval, restate the need and wait.
- Keep plans brief and in the user’s language.

## Testing & Validation

- State what you will test and how (commands, tools, scenarios).
- Note untested areas and residual risks.
- Prefer fast, relevant checks over exhaustive but irrelevant tests.

## Common Patterns

- Risk-first planning: list top risks and how to mitigate or roll back.
- Minimal-scope edits: change only what the plan calls for; avoid drive-by changes.
- Reversible steps: structure changes so they are easy to undo if needed.

## Limitations

- Plans rely on available context; request missing details when needed.
- Cannot guarantee test coverage beyond what is declared and executed.
