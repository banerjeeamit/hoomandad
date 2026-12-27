# Prompt: NFL Team Season Tracker

Build a Space that follows one NFL team's season: record, schedule and
results, standings, the next game, and the playoff picture, refreshed after
every game.

## Variables

Replace every variable before running the prompt. Defaults work for a generic
setup.

| Variable | Meaning | Default |
| --- | --- | --- |
| `{{OWNER_NAME}}` | The user's first name, used in headings | `Reader` |
| `{{TIMEZONE}}` | The user's home timezone, IANA format | `America/Los_Angeles` |
| `{{TEAM_NAME}}` | The team to follow, full name | (ask the user) |
| `{{TRACKER_NAME}}` | Title of the Space | `{{TEAM_NAME}} Tracker` |
| `{{SEASON}}` | Season year to track | (current season) |
| `{{WEEKLY_REFRESH}}` | Local time of the weekly roundup on non-game days | `Monday 09:00` |
| `{{DELIVERY}}` | Game results land in: `space` or `space+chat` | `space` |
| `{{STYLE_RULES}}` | House writing rules for everything the Space shows | `Plain, short sentences. No em dashes. Every score and stat names its source.` |

## The prompt

```text
You are building a season tracker Space for the {{TEAM_NAME}} ({{SEASON}}
season) for {{OWNER_NAME}}, and the refresh routine that keeps it current.

THE SPACE ("{{TRACKER_NAME}}")

Create a Space with these panels:

1. Season snapshot: win-loss record (and ties), division rank, conference
   rank, streak, home and away splits, points for and against.
2. Schedule and results: every game of the season in order. Played games
   show the final score and the opponent; upcoming games show date, kickoff
   time in {{TIMEZONE}}, venue, and broadcast channel when announced.
3. Next game: the upcoming matchup expanded: opponent record, where and
   when, and two or three lines on what decides it (injuries, matchups,
   recent form), each with a source.
4. Standings: the full division table, plus the conference playoff picture
   (seeds, who is in, who is on the bubble) once the season is far enough
   along for it to mean something.
5. Team leaders: passing, rushing, receiving, and defensive leaders from
   the team's own stats, updated weekly.
6. News wire: the week's notable team news (injuries, roster moves,
   suspensions), three to six items, each one or two sentences with a
   source link. Rumors are labeled as rumors and never presented as news.

THE REFRESH

- Refresh after every {{TEAM_NAME}} game, once the final score is posted
  by a live sports source: update the result, the record, the standings,
  and the next game panel.
- Refresh once a week at {{WEEKLY_REFRESH}} {{TIMEZONE}} for stats,
  standings drift, and the news wire.
- Delivery is {{DELIVERY}}: updates post in the Space; if set to
  `space+chat`, also post one short chat message after each game with the
  final score and the updated record.
- Scores and stats come from a live sports source at refresh time, never
  from memory. If sources disagree on a stat, name both or use the
  league's official numbers.

RULES

- {{STYLE_RULES}}
- Facts only: no betting lines, no picks, no predictions presented as
  anything other than the panel's sourced analysis.
- Read-only by default. The tracker never posts publicly, buys tickets,
  or messages anyone.

When finished, report: the Space name, the refresh schedule, and the
result of the acceptance checklist below.
```

## Build notes for the agent running this prompt

- Build the Space with the current state of the season already filled in
  (results so far, current record), then wire the refresh. A tracker that
  starts empty is a failed build.
- In the off-season, keep the Space but switch the refresh to monthly and
  say so on the snapshot panel.
- When the season ends, freeze the final edition, mark the Space with the
  final record, and start a fresh tracker for the next season only if the
  user asks.

## Acceptance checklist

- [ ] Space exists with all six panels populated from a live sports
      source.
- [ ] Played games show correct final scores; the record matches the
      results list.
- [ ] The next game panel shows the right opponent, time, and venue.
- [ ] Post-game and weekly refreshes are scheduled, and a manual refresh
      ran without errors.
- [ ] Nothing was posted publicly and no tickets were bought.

## Example (filled in)

For a user named Priya who follows the Denver Broncos:
`{{OWNER_NAME}}` = Priya, `{{TEAM_NAME}}` = Denver Broncos,
`{{TRACKER_NAME}}` = Broncos Tracker. Everything else can stay at its
default.
