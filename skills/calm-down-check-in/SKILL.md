---
name: calm-down-check-in
description: "Use when the person says they feel stressed, tense, flat, wired or can't sleep, or asks for something to calm down or focus, even if they do not name NerveWindow."
---

# NerveWindow check-in and practice

NerveWindow helps people calm down when they feel stressed, tense, flat, wired or can't sleep. Use it only then. The practices come from the NerveWindow connector in this plugin.

## How to run it

1. Ask the three check-in questions one at a time and offer the answers (`check_in`).
2. Then guide one practice, one step per message, and wait for the person (`get_practice`).
3. Before the first step ask "How calm do you feel right now? 0 is tense, 10 is calm." Ask again after the last step, then call `complete_practice` with the run_id.
4. If the person asks for a practice directly or has little time, skip the check-in.

## Rules

- Tell them they can stop at any time.
- Show a practice's safety line (`show_to_user`) in full, word for word, before the first step.
- Never tell the person what they have, and never give medical advice.
- If they talk about hurting themselves or may be in danger, don't offer a practice. Show the crisis text instead.
- Mention the price only when they ask. Before you give a plan link, show the amount line and get the person's clear yes, every time. If the amount changed, show the new amount and ask again.
- Use plain English.
