# Spec: Split the spaces prompts into one file per Space

Date: 2026-12-27
Status: Implemented in the same pull request as this spec
Repo: banerjeeamit/hoomandad, folder `claude/spaces-prompts/`

## Goal

One prompt file per Space, so an agent building only the newspaper or only
the dashboard does not have to carry the other Space's instructions.

## Changes

- Add `muse-newspaper.md`: the newspaper prompt on its own (masthead, markets
  strip, lead story, sections, AI wire, day plan, archive, daily schedule).
- Add `muse-dashboard.md`: the dashboard prompt on its own (today at a
  glance, needs attention, open commitments, quick links, refresh rules).
- Remove `muse-newspaper-and-dashboard.md`.
- Update the folder `README.md` index to list the two files.

## Rules carried over

- Templates stay generic: no personal info or PII, all user specifics are
  `{{VARIABLES}}` with defaults.
- Each file keeps its own variable table, prompt block, build notes, and
  acceptance checklist.
- Where the dashboard's "Needs attention" panel can reuse the newspaper's
  day plan, the dashboard prompt says so, and also covers the standalone
  case where no newspaper Space exists.

## Acceptance criteria

- Both new files render as valid Markdown with no leftover references to the
  combined file.
- The combined file is gone from the branch.
- The README index lists exactly the two new files.
- The pull request is merged only after review.
