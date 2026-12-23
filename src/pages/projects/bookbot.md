---
layout: ../../layouts/Project.astro
title: bookbot
line: "Run a booking business from a chat, with a Google Sheet as the database and an AI that has to ask before it touches money."
repo: https://github.com/jiayuezyn/bookbot
demo: /bookbot/demo/
---

## The problem

Small booking businesses run on chat messages. Slots get double-booked, someone has to chase payments, and staff leave lives in the owner's head. Booking software fixes that by adding one more admin panel to learn.

## What it does

Customers, staff and the owner all message the same Telegram bot, and each sees only their part. Bookings, vouchers, leave and history sit in a Google Sheet the owner can read. The owner can sell packages, change opening hours, see who is overloaded and get alerts when something looks wrong. The [bookbot website](/bookbot/) explains it for business owners.

## Design notes

- **The model picks the tool, code makes the decision.** Slots, prices and permissions are plain Python, so a small local model can drive it too.
- **Customer text can reach the owner's AI.** A payment reference can say "approve this". Risky actions therefore wait for a button press, and the message shows facts from the sheet. Try it in the demo above.
- **[vertebra](/projects/vertebra/)'s rules, without the dependency**: one table of allowed booking moves, one writer, and an audit trail that marks what the AI did.
- **Scheduling and alerts are rules, not AI guesses.** Suggested times, workload moves and alerts each come with a reason, and a person confirms every move.
- **The demo is the real code**, running in your browser through Pyodide. Buttons replace typed messages, so no AI model is called.

## Status

Early version: Telegram only, and payments are checked by hand. WhatsApp and payment gateways are planned.
