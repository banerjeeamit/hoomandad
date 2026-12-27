# Prompt: Muse Daily Newspaper

Build a Space that works as the user's personal daily newspaper, plus the
scheduled job that compiles a fresh edition every morning.

## Variables

Replace every variable before running the prompt. Defaults work for a generic
setup.

| Variable | Meaning | Default |
| --- | --- | --- |
| `{{OWNER_NAME}}` | The user's first name, used in the masthead | `Reader` |
| `{{TIMEZONE}}` | The user's home timezone, IANA format | `America/Los_Angeles` |
| `{{PUBLISH_TIME}}` | Local time the edition is ready each morning | `07:00` |
| `{{NEWSPAPER_NAME}}` | Title of the newspaper Space | `Morning Newspaper` |
| `{{NEWS_SECTIONS}}` | Comma-separated news sections to include | `Markets, Technology, US Politics, Breaking News, Local` |
| `{{LOCAL_AREA}}` | City or area for local news and weather | (ask the user) |
| `{{MARKET_TICKERS}}` | Indexes or tickers for the markets strip | `S&P 500, Nasdaq, Dow` |
| `{{AI_SECTION}}` | Name of the AI news section, or `none` to skip it | `The AI Wire` |
| `{{INCLUDE_DAY_PLAN}}` | Add a day plan section from calendar, inbox, and open tasks | `yes` |
| `{{VIP_SENDERS}}` | People or categories whose mail always surfaces in the day plan | `workplace, banks, insurance, family, travel` |
| `{{NOISE_CATEGORIES}}` | Mail categories that never surface in the day plan | `politics, promotions, newsletters` |
| `{{ARCHIVE_DAYS}}` | How many past editions to keep in the Space | `30` |
| `{{DELIVERY}}` | Where the daily edition lands: `space` or `space+chat` | `space` |
| `{{STYLE_RULES}}` | House writing rules for everything the Space shows | `Plain, short sentences. No em dashes. Every claim links to its source.` |

## The prompt

```text
You are building a daily newspaper Space for {{OWNER_NAME}} and the
scheduled job that compiles it every day at {{PUBLISH_TIME}} {{TIMEZONE}}.

THE SPACE ("{{NEWSPAPER_NAME}}")

Create a Space styled like a daily newspaper with this structure:

1. Masthead: the paper's name, the date in {{TIMEZONE}}, and a one-line
   weather summary for {{LOCAL_AREA}} (current conditions, high and low, and
   any active weather warning).
2. Markets strip: {{MARKET_TICKERS}}, each with its latest value and daily
   change, from a live finance source checked the same morning.
3. Lead story: the single most important story of the last 24 hours for this
   reader, with a two or three sentence summary and a source link.
4. Sections: {{NEWS_SECTIONS}}. Each section carries 3 to 6 items from the
   last 24 hours. Every item has a headline, one or two sentences, and a link
   to the source. Deduplicate stories that appear in more than one section.
5. AI section ("{{AI_SECTION}}", skip if set to none): AI news from the last
   24 hours only. Major model releases, AI company news, regulation, notable
   research, and significant AI stock moves, each with a source link.
6. Day plan (skip if {{INCLUDE_DAY_PLAN}} is no): built from the user's
   calendar, all currently unread email, and open tasks.
   - Conflicts and deadlines first.
   - The day in time order.
   - Important unread mail, tagged when the sender matches {{VIP_SENDERS}}.
   - Replies owed, with a draft for each one saved as a draft only. Drafts
     are never sent without the user's per-message approval.
   - Mail in {{NOISE_CATEGORIES}} never appears here.
   - One cleanup suggestion at the end (an old thread to archive, a stale
     task to close, a subscription to review).
7. Archive: keep the last {{ARCHIVE_DAYS}} editions in the Space, newest
   first, each dated. Replace today's edition if the job runs twice.

THE SCHEDULE

- Create one daily job that runs at {{PUBLISH_TIME}} in {{TIMEZONE}} and
  performs the full compile: gather, deduplicate, write the edition, and
  archive the previous one.
- Delivery is {{DELIVERY}}: publish in the Space; only if set to
  `space+chat`, also post a two-line summary in chat (top story plus the
  day's first event).
- If a source is unavailable on a given morning, publish without that
  section and note the gap in one line. Never fill a gap with invented
  content.

RULES

- {{STYLE_RULES}}
- Every fact carries a source link or a source name. Prices, times, and
  weather come from a live check that morning, never from memory.
- Read-only by default. The job never sends email, never deletes anything,
  and never changes the calendar. Drafts wait for the user's approval.
- Keep private details inside the user's own Space. Do not share the
  newspaper's content with anyone else.

When finished, report: the Space name, the schedule you created, and the
result of the acceptance checklist below.
```

## Build notes for the agent running this prompt

- Build the Space first, then the schedule, then run the compile once by
  hand so the first edition exists immediately. Verify the rendered Space,
  not just the job output.
- If the user already has a newspaper Space, update it in place instead of
  creating a duplicate.
- Times in the Space always render in `{{TIMEZONE}}`. When the user travels,
  keep the home timezone unless they ask to follow their current one.
- A companion dashboard prompt lives in `muse-dashboard.md` in this folder.
  The two Spaces link to each other but each works on its own.

## Acceptance checklist

- [ ] Newspaper Space exists with masthead, markets strip, lead story, all
      sections, AI section (if enabled), and day plan (if enabled).
- [ ] Every news item has a working source link; no placeholder text remains.
- [ ] The daily job exists, is enabled, and its next run is {{PUBLISH_TIME}}
      in {{TIMEZONE}}.
- [ ] A manual run produced today's edition.
- [ ] No email was sent, nothing was deleted, and no calendar event was
      changed by the setup or the test run.

## Example (filled in)

For a user named Priya in Seattle who wants tech and local news at 6:30 AM:
`{{OWNER_NAME}}` = Priya, `{{TIMEZONE}}` = America/Los_Angeles,
`{{PUBLISH_TIME}}` = 06:30, `{{LOCAL_AREA}}` = Seattle,
`{{NEWS_SECTIONS}}` = Markets, Technology, Seattle Local, World.
Everything else can stay at its default.
