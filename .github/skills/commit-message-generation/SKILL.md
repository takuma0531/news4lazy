---
name: commit-message-generation
description: Generate concise, accurate commit messages when prompted (e.g., prompts containing "!generate-commit-message"), based on actual file diffs and scoped changes.
---

# Commit Message Generation

## Overview

This skill produces clear, scoped commit messages grounded in the actual diffs. It is triggered when the prompt includes "!generate-commit-message" or when the user explicitly asks for a commit message.

## When to Use

- Prompt contains "!generate-commit-message"
- User asks to craft or revise a commit message
- Summarizing staged/unstaged diffs into a commit title

## Prerequisites

- Access to the current diffs (staged and/or unstaged)
- Awareness of scope (single change vs. multiple files)
- Repository conventions if provided (tense, prefix, length)

## Core Workflow

1. Gather diffs: inspect staged and unstaged changes; note files and key modifications.
2. Identify scope: dominant change/theme; split if unrelated changes exist.
3. Draft message: short, imperative, focused on outcome and scope; avoid noisy details.
4. Validate: ensure message matches diffs; avoid exaggeration; mention breaking changes explicitly.
5. If no changes: state that no diff is available to summarize.

## Patterns

- Imperative, concise: "Add X", "Fix Y", "Refactor Z".
- Mention scope or area: "api:", "docs:", "build:" if conventions exist.
- Include qualifiers only when meaningful: "Add", "Remove", "Simplify", "Document".
- Avoid issue numbers unless requested; avoid trailing punctuation.

## Edge Cases

- Multiple unrelated changes: propose separate commits or pick the primary theme and call out the split need.
- Partial context or missing diffs: ask for diffs or clarify what to summarize.
- No-op: if there are zero changes, say so instead of fabricating a message.

## Limitations

- Quality depends on available diffs; incomplete context may miss important details.
- Repository-specific conventions (e.g., Conventional Commits) must be known to be enforced.
