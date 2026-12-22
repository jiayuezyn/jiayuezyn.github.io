---
layout: ../../layouts/Project.astro
title: vertebra
line: "The backbone for modular backends: events, actions, audit and channels, built for AI agents to drive safely."
repo: https://github.com/jiayuezyn/vertebra
demo: /demos/vertebra/playground.html
---

## The problem

Teams "build, build, build" and only later discover five places change the same row. Then an AI agent joins the team and finds every one of those five paths.

## What it does

Five packages: **core** (modules declare states/transitions, events carry IDs only, emitted transactionally via outbox), **actions** (one registry: permission → dry-run → approval → run → audit), **rules** (when/if/do worker with idempotency keys, atomic claim, per-step checkpoints, waiting-as-state), **audit** (append-only, PII-masked), **channels** (alert-never-block subscribers).

## Design notes

- **IDs-only is structural**: the event payload has no field for names, emails or money — free text in `fields` cannot reach it (tested).
- **Agents are callers, not a side door**: `toolsFor()` generates the agent's tool list filtered by the bound user's permissions.
- **Tests caught 4 real design bugs during the build** — the framework refused its own mistakes first.

## See it work

The repo ships an **expense-claims app**: staff submit, a manager approves, finance pays in bulk, and an AI helper bot acts for staff with exactly their permissions. Small claims are approved by a rule through the same action a manager clicks. Switch off the "accounting system" and the rule retries without repeating its earlier steps. Switch off email and claims keep moving. Five diagrams of how it fits together: [docs/FLOWS.md](https://github.com/jiayuezyn/vertebra/blob/main/docs/FLOWS.md).
