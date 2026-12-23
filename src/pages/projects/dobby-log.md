---
layout: ../../layouts/Project.astro
title: dobby-log
line: A work diary your coding agent writes for you, plus a dashboard with a weekly growth coach and a resume bank.
repo: https://github.com/jiayuezyn/dobby-log
demo: /demos/dobby-log/dobby-viewer.html
---

## The problem

Coding agents do a lot of work in a day, and by Friday nobody remembers what was done, why, or what is still open.

## What it does

After each real piece of work, the agent runs one shell command and appends a short entry: **what** changed, **why**, and what comes **next**. A dashboard is built from those entries:

- **Today**: the next move, open threads, and a 14-day rhythm.
- **Log**: every entry, searchable, with each day's end-of-day conclusion.
- **Growth**: a weekly coach. One strength, one stretch and one experiment, backed by a scoreboard against last week and a map of the skill areas you actually worked in.
- **Career**: a resume bank. Done work that carries proof, such as a number, a before and after, or a real check, is scored and turned into resume bullets you can copy.

```sh
sh scripts/dlog "Fix login redirect" --status done \
  --what "guard added" --why "callers unified" --next "watch errors" --agent me --rebuild
```

## Try it

The demo above runs on made-up data. To run it yourself:

```sh
git clone https://github.com/jiayuezyn/dobby-log && cd dobby-log
sh scripts/dlog init --demo
open dashboard/dobby-viewer.html
```

## Why I built this

<!-- TODO: two or three sentences in your own words. -->
