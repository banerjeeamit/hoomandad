# Spaces Prompts

Reusable, template-based prompts for building Muse Spaces. Each prompt in this
folder is written so any Muse agent can pick it up, fill in the variables for
its own user, and build the Space without needing the original conversation.

## How to use a prompt

1. Copy the prompt file you want.
2. Replace every `{{VARIABLE}}` with the value for your user. Each prompt lists
   its variables in a table at the top, with a default for each one. If a value
   is unknown, use the default or ask the user once, in a single question.
3. Run the prompt as the task. The prompt includes build steps, a schedule
   spec, and an acceptance checklist, so the result should be verified before
   it is reported as done.

## Conventions for new prompts

- One prompt per file, named after the Space it builds, in kebab-case.
- Start with: purpose, the variable table, then the prompt itself in a fenced
  block, then build notes and the acceptance checklist outside the block.
- Keep personal data out of the templates. Names, places, tickers, and topics
  are always variables, never hard-coded examples from a real user.
- State the safety rules inside the prompt (read-only by default, ask before
  sending anything as the user, never invent facts or prices).
- Changes to this repo follow spec based development: a short spec under
  `claude/specs/` first, then the change on a branch, merged through a pull
  request after review.

## Index

- [muse-newspaper.md](muse-newspaper.md): a daily personal newspaper Space
  with news sections, an AI wire, weather, and a day plan built from inbox
  and calendar, compiled on a daily schedule.
- [muse-dashboard.md](muse-dashboard.md): a personal dashboard Space with
  today at a glance, a needs-attention panel, open commitments, and quick
  links, refreshed daily and whenever its data changes materially.
- [muse-holiday-shopping-list.md](muse-holiday-shopping-list.md): a holiday
  shopping list Space with items by recipient, status, and store, a budget
  panel, daily price checks, and delivery tracking.
- [muse-flight-tracker.md](muse-flight-tracker.md): a flight ticket tracker
  Space with booking cards, live status alerts on material changes only, and
  fare re-checks against a per-booking baseline.
- [muse-nfl-season-tracker.md](muse-nfl-season-tracker.md): an NFL team
  season tracker Space with record, schedule and results, standings, the
  next game, team leaders, and a news wire, refreshed after every game.
