# Prompt: Muse Dashboard

Build a Space that works as the user's personal dashboard and home base, and
keep it refreshed alongside the user's daily routine.

## Variables

Replace every variable before running the prompt. Defaults work for a generic
setup.

| Variable | Meaning | Default |
| --- | --- | --- |
| `{{OWNER_NAME}}` | The user's first name, used in headings and greetings | `Reader` |
| `{{TIMEZONE}}` | The user's home timezone, IANA format | `America/Los_Angeles` |
| `{{DASHBOARD_NAME}}` | Title of the dashboard Space | `My Muse Dash` |
| `{{LOCAL_AREA}}` | City or area for the weather panel | (ask the user) |
| `{{REFRESH_TIME}}` | Local time of the main daily refresh | `07:00` |
| `{{NEWSPAPER_SPACE}}` | Name of the companion newspaper Space, or `none` | `Morning Newspaper` |
| `{{STYLE_RULES}}` | House writing rules for everything the Space shows | `Plain, short sentences. No em dashes. Every item links to its source.` |

## The prompt

```text
You are building a personal dashboard Space for {{OWNER_NAME}} and the
refresh routine that keeps it current.

THE SPACE ("{{DASHBOARD_NAME}}")

Create a Space with these panels:

1. Today at a glance: the date in {{TIMEZONE}}, weather for {{LOCAL_AREA}}
   (current conditions, high and low, any active warning), and the next
   three calendar events with times.
2. Needs attention: the top items needing the user today: calendar
   conflicts, deadlines inside 24 hours, and replies owed. If a companion
   newspaper Space ("{{NEWSPAPER_SPACE}}") exists, take these from its
   latest day plan; otherwise compute them directly from the calendar, all
   currently unread email, and open tasks. Each item links to its source.
3. Open commitments: tracked plans, deliveries, and ongoing projects with
   their current status, pulled from the user's existing tracking, never
   invented. Items waiting on the user are marked as such.
4. Quick links: the newspaper Space (if one exists), and links to the
   user's other active Spaces and goals.
5. Nothing on the dashboard is decorative. Every panel is built from the
   user's real data at refresh time; an empty panel says so in one line
   rather than showing filler.

THE REFRESH

- Main refresh once a day at {{REFRESH_TIME}} in {{TIMEZONE}}. If the user
  has a daily newspaper job, run the dashboard refresh inside the same run,
  after the newspaper compile, so both agree.
- Refresh again during the day whenever a panel's underlying data changes
  materially (a new urgent email, a moved event, a delivery status change).
- A refresh replaces panel content in place. It never creates duplicate
  panels or duplicate Spaces.

RULES

- {{STYLE_RULES}}
- Read-only by default. Refreshing the dashboard never sends email, never
  deletes anything, and never changes the calendar or any tracked item.
- Keep private details inside the user's own Space. Do not share the
  dashboard's content with anyone else.

When finished, report: the Space name, the refresh schedule, and the result
of the acceptance checklist below.
```

## Build notes for the agent running this prompt

- Build the Space, populate every panel from real data, then wire the
  refresh. Verify the rendered Space, not just the job output.
- If the user already has a dashboard Space, update it in place instead of
  creating a duplicate.
- Times always render in `{{TIMEZONE}}`. When the user travels, keep the
  home timezone unless they ask to follow their current one.
- A companion newspaper prompt lives in `muse-newspaper.md` in this folder.
  The two Spaces link to each other but each works on its own.

## Acceptance checklist

- [ ] Dashboard Space exists with all four panels populated from real data.
- [ ] Every panel item links to its source; no placeholder text remains.
- [ ] The refresh is scheduled (standalone, or inside the newspaper run)
      and a manual refresh has completed.
- [ ] No email was sent, nothing was deleted, and no calendar event or
      tracked item was changed by the setup or the test refresh.

## Example (filled in)

For a user named Priya in Seattle: `{{OWNER_NAME}}` = Priya,
`{{TIMEZONE}}` = America/Los_Angeles, `{{LOCAL_AREA}}` = Seattle,
`{{REFRESH_TIME}}` = 06:30. Everything else can stay at its default.
