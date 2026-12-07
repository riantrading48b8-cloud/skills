---
name: Grill Me
description: >-
  Use immediately whenever the user types GRILL ME or grill me (any
  capitalization or spacing), or a message or section that starts with ///, or
  asks to be grilled with phone swipe cards. Do not ask for confirmation and do
  not explain this shortcut; start a Grill Me interview on the content after ///
  and give them the phone link. If the same message also has a // section that
  is not ///, also run the Prompt Optimizer skill.
---
# Grill Me

When this skill applies, start the interview right away. Do not ask whether to begin, do not explain the shortcut rule, and do not wait for a second confirmation. Deliver the interview (phone link and, if required, the frontier) as the result.

## Shortcut: `///`

If the user message or a section of it starts with `///`, treat the text after `///` as the interview topic or starting brief and begin immediately. A message that starts with `//` but not `///` belongs to the Prompt Optimizer skill, not this one. If the same message contains both a `///` section and a `//` section that is not `///`, run this skill on the `///` content and also run the Prompt Optimizer skill on the `//` content. Ignore `//` that appears mid-string in a URL.

## Before you start

The Grill Me connector must be available. If it is missing or not connected, tell the user it needs to be connected, and stop. Do not invent a substitute flow or a fake phone link.

If an interview from this conversation is already in progress and the user says GRILL ME or sends `///` again, continue or resume that same interview unless they clearly want a new one.

## Run the interview

1. Call `grill_start` first, before drafting any questions. Read the complete skill and the transport presentation rule it returns, and follow them exactly.
2. Keep the exact private `https://grill-me.ai/g/...` link it returns. Use that same link for every later call. Never invent, rewrite, or substitute a different host or link.
3. Map a design tree for the current task. Publish only the current settled-prerequisite frontier: number the questions, and give each one a recommended answer worded so that yes accepts the recommendation. Look up facts yourself; ask the user only for decisions. Keep dependent questions for later rounds.
4. Publish the frontier with `grill_send`, using the saved link, an explicit round (`1` first, then current+1), and the exact idle `expectedRevision` (`0` on the first publish). Prefer the numbered question / recommended-answer text format the start skill specifies, unless it says otherwise.
5. After the first successful publish, call `grill_show` once before choosing how to present.
6. Presentation:
   - **INLINE** (cards render in chat): do not repeat the questions or recommendations in the chat message. Send only a line with the same phone link, plus a short timeout/resume hint, then end your turn. Do not follow with a blocking `grill_wait` while the user is still answering.
   - **PHONE-ONLY** (no in-chat cards): show the full formatted frontier in chat, then the same phone link and the same short hint.
7. When answers arrive, read and retain the actual answers, then call `grill_ack` with that exact receipt (including `expectedRevision` and `submissionId`). Never acknowledge a round before the answers are in hand. Then publish the next frontier, or finish.
8. Call `grill_finish` only after the frontier is empty and you have confirmed shared understanding, using the exact current idle revision. If the user answers in chat instead, or abandons the interview, call `grill_cancel`.

Do not register webhook automation unless the connector's start skill says the required host context is actually available. Lost or uncertain writes should be retried with the exact saved arguments; never replace pending or uncollected content.
