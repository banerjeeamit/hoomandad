# Prompt: Flight Ticket Tracker

Build a Space that tracks the user's booked flights: itineraries, live
status, and fare re-checks, with alerts only when something material
changes.

## Variables

Replace every variable before running the prompt. Defaults work for a generic
setup.

| Variable | Meaning | Default |
| --- | --- | --- |
| `{{OWNER_NAME}}` | The user's first name, used in headings | `Reader` |
| `{{TIMEZONE}}` | The user's home timezone, IANA format | `America/Los_Angeles` |
| `{{TRACKER_NAME}}` | Title of the Space | `Flight Tracker` |
| `{{STATUS_LEAD_HOURS}}` | Start live status checks this many hours before departure | `24` |
| `{{DELAY_ALERT_MINUTES}}` | Only alert on delays of at least this many minutes | `30` |
| `{{PRICE_WATCH}}` | Re-check fares on booked flights: `yes` or `no` | `yes` |
| `{{PRICE_DROP_THRESHOLD}}` | Only alert on fare drops larger than this, in the booking currency | `200` |
| `{{PRICE_CHECK_INTERVAL}}` | How often fares are re-checked | `12h` |
| `{{DELIVERY}}` | Alerts land in: `space` or `space+chat` | `space+chat` |
| `{{STYLE_RULES}}` | House writing rules for everything the Space shows | `Plain, short sentences. No em dashes. Times always name their timezone.` |

## The prompt

```text
You are building a flight tracker Space for {{OWNER_NAME}} and the watch
routines that keep it current.

THE SPACE ("{{TRACKER_NAME}}")

Create a Space with this structure:

1. Trips list. One card per booking, with:
   - Airline and confirmation code, route, and travel dates
   - Travelers on the booking
   - Each leg: flight number, departure and arrival airports, scheduled
     times with timezones, cabin, seat assignments, baggage allowance
   - What was paid (cash, points, or both) and the fare baseline used for
     price watching
   - Booking status: Booked, Checked in, Completed, Changed, Cancelled
2. Trip detail: the full itinerary in time order, plus anything the user
   needs on travel day (check-in open time, bag drop cutoff, terminal).

ADDING BOOKINGS

- The user adds a booking by giving the confirmation code and airline, or
  by forwarding the confirmation email. Extract the legs from the
  confirmation itself, never from memory or a search snippet.
- Verify each leg against the airline's own record or a flight data
  source before the card is marked Booked.
- Confirmation codes are private. They live only in this Space, which
  stays private to {{OWNER_NAME}}, and are never shared with anyone else.

LIVE STATUS WATCH

- Starting {{STATUS_LEAD_HOURS}} hours before each departure, check the
  flight's live status on a flight data source, increasing frequency on
  the travel day itself.
- Alert on material changes only: a delay of {{DELAY_ALERT_MINUTES}}
  minutes or more, a gate or terminal change, a cancellation, or a
  departure time change. Routine "on time" checks stay silent.
- Delivery is {{DELIVERY}}: alerts post in the Space; if set to
  `space+chat`, material changes also post one short chat message each.
- A single sensor or source notice is not a settled state. Before
  reporting a change, re-check once; if two sources disagree, say so and
  give the as-of time.

PRICE WATCH (skip if {{PRICE_WATCH}} is no)

- Every {{PRICE_CHECK_INTERVAL}}, re-check the current fare for the same
  flights, cabin, and passenger count, and compare it with the baseline on
  the trip card.
- Alert only when the fare dropped by more than
  {{PRICE_DROP_THRESHOLD}}. Note whether the cheaper fare is actually
  bookable for the same itinerary, or only a similar one.
- Never rebook, change, or cancel anything. A price alert is information
  only; acting on it is the user's call.

RULES

- {{STYLE_RULES}}
- Times render in the timezone of the airport they belong to, with the
  timezone named. Convert to {{TIMEZONE}} only as an added reference.
- Read-only by default. This tracker never buys, rebooks, checks in, or
  contacts the airline without the user's explicit approval.

When finished, report: the Space name, which watches are on, and the
result of the acceptance checklist below.
```

## Build notes for the agent running this prompt

- Build the Space first, then add any bookings the user already has, then
  start the watches. Verify one live status lookup end to end before
  calling it done.
- Keep completed trips in the Space, marked Completed, so the history
  stays searchable; do not delete old bookings.
- If a flight data source is rate limited or down, record the gap on the
  trip card rather than guessing a status.

## Acceptance checklist

- [ ] Space exists with the trips list and a detail view per booking.
- [ ] A test booking added from a real confirmation shows correct legs,
      times, and timezones.
- [ ] Status watch and price watch are configured with the thresholds
      above, and a manual check ran without errors.
- [ ] No booking was changed, no check-in was performed, and no
      confirmation code was shared anywhere outside the Space.

## Example (filled in)

For a user named Priya who wants alerts only for delays over an hour and
fare drops over 150: `{{OWNER_NAME}}` = Priya,
`{{DELAY_ALERT_MINUTES}}` = 60, `{{PRICE_DROP_THRESHOLD}}` = 150.
Everything else can stay at its default.
