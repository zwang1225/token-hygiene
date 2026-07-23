---
name: token-hygiene
description: Session token-usage hygiene checklist covering when to /clear, when to /compact, and whether a task actually needs a subagent. Use when a session has run long, has covered several unrelated topics, context feels large, the user asks about token usage or cost, or before spawning a subagent for a small task.
---

## Why this exists

Personal usage data showed three patterns driving most token spend: heavy subagent
use, sessions left running 8+ hours, and sessions sitting above 150k tokens of
context. None of these need a tool to fix — they need the habit below applied
consistently.

## Before spawning a subagent

Spawn one only for genuinely broad or parallel work (multi-file search, independent
research, isolating a large exploration from the main context). Do not spawn one
for a task that's actually a single grep, a single file read, or one focused edit —
just do it directly. If you're about to spawn a subagent, first ask: could this be
one direct tool call instead?

## When to suggest /clear

Suggest it the moment the conversation's topic genuinely changes — not "eventually."
A session that drifts from task A to unrelated task B to unrelated task C is the
single biggest driver of the >150k-context and multi-hour-session patterns. If you
notice the current request has nothing to do with what the last few turns were
about, say so and suggest `/clear` before continuing.

## When to suggest /compact

Suggest it once a single task has gone deep enough that early scaffolding (initial
exploration, superseded plans, resolved back-and-forth) is no longer needed to
finish the task, but the task itself isn't done yet — so `/clear` would lose needed
state. Don't wait for the harness to force it.

## Loops and background sessions

If a `/loop` or scheduled routine is running, confirm it's still doing something
useful before letting it continue — an unattended loop polling every 20-30 minutes
for hours is a large, easy-to-forget cost. When invoked manually as `/token-hygiene`,
check for scheduled jobs in this session and ask the user whether any `/loop` in
other sessions is still needed.

## Manual invocation (`/token-hygiene`)

When the user runs this directly: report whether this conversation has covered
multiple unrelated topics (candidate for `/clear`), whether it's likely deep into
one large task (candidate for `/compact`), and remind the user to run `/cost` for
actual numbers — this skill has no way to read token counts itself.
