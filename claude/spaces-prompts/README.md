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

## Index

- [muse-newspaper-and-dashboard.md](muse-newspaper-and-dashboard.md): a daily
  personal newspaper Space (news sections, an AI wire, weather, and a day plan
  built from inbox and calendar) plus a personal dashboard Space (today at a
  glance, important mail, open commitments, quick links), refreshed on a daily
  schedule.
