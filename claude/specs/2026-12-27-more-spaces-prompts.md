# Spec: Three more spaces prompts (shopping list, flight tracker, NFL tracker)

Date: 2026-12-27
Status: Implemented in the same pull request as this spec
Repo: banerjeeamit/hoomandad, folder `claude/spaces-prompts/`
Base: master (PR #2, the split, was merged before this work started).

## Goal

Add template prompts for three more Spaces the user runs, so any Muse agent
can rebuild them for its own user:

- A holiday shopping list (the pattern used for Thanksgiving and holiday
  gift tracking).
- A flight ticket tracker (bookings, live status, price watch).
- An NFL team season tracker (record, schedule, standings, next game).

## Changes

- Add `muse-holiday-shopping-list.md`.
- Add `muse-flight-tracker.md`.
- Add `muse-nfl-season-tracker.md`.
- Update the folder `README.md` index with the three new files.

## Rules carried over

- One file per Space, same shape as the existing prompts: purpose, variable
  table with defaults, the prompt in a fenced block, build notes, acceptance
  checklist, and a small filled-in example.
- Templates stay generic: no personal info or PII, no real team, store, or
  booking examples from a real user. User specifics are `{{VARIABLES}}`.
- Safety rules inside each prompt: read-only tracking by default, never
  rebook, buy, or send anything without approval, confirmation codes and
  gift details stay inside the owner's private Space.

## Acceptance criteria

- All three files render as valid Markdown and follow the folder
  conventions.
- The README index lists all five prompt files.
- The pull request is merged only after review.
