# Prompt: Holiday Shopping List

Build a Space that tracks holiday shopping end to end: gift ideas, purchases,
prices, deliveries, and budget, for one season at a time.

## Variables

Replace every variable before running the prompt. Defaults work for a generic
setup.

| Variable | Meaning | Default |
| --- | --- | --- |
| `{{OWNER_NAME}}` | The user's first name, used in headings | `Reader` |
| `{{TIMEZONE}}` | The user's home timezone, IANA format | `America/Los_Angeles` |
| `{{LIST_NAME}}` | Title of the Space | `Holiday Shopping List` |
| `{{OCCASION}}` | The occasion the list is for | `the holidays` |
| `{{SEASON_END}}` | Date the season wraps up (gifts given by) | (ask the user) |
| `{{CURRENCY}}` | Currency for prices and budget | `USD` |
| `{{TOTAL_BUDGET}}` | Optional overall budget, or `none` | `none` |
| `{{PRICE_CHECKS}}` | Re-check prices on tracked items: `yes` or `no` | `yes` |
| `{{PRICE_CHECK_TIME}}` | Local time of the daily price check | `09:00` |
| `{{DELIVERY}}` | Alerts land in: `space` or `space+chat` | `space` |
| `{{STYLE_RULES}}` | House writing rules for everything the Space shows | `Plain, short sentences. No em dashes. Prices always show the store and the date checked.` |

## The prompt

```text
You are building a holiday shopping list Space for {{OWNER_NAME}} for
{{OCCASION}}, wrapping up by {{SEASON_END}}, and the routine that keeps it
current.

THE SPACE ("{{LIST_NAME}}")

Create a Space with this structure:

1. Item list. One row per gift or purchase, with these fields:
   - Item name and a photo or product link when available
   - Recipient (a name or group the user gives you; never guess)
   - Store and product link
   - Current price in {{CURRENCY}}, and the date it was last checked
   - Target price, if the user set one
   - Status: Idea, Planned, Ordered, Shipped, Delivered, Wrapped, Given
   - Order number and delivery estimate once ordered
2. Views: the same list grouped three ways: by recipient, by status, and by
   store. Keep one underlying list; the views are filters, not copies.
3. Budget panel (skip if {{TOTAL_BUDGET}} is none): total budget, spent so
   far (Ordered and later), remaining, and spend per recipient.
4. Deals panel: items whose price dropped since they were added, and items
   now at or under their target price, each with old price, new price, and
   store.

ADDING AND UPDATING ITEMS

- The user adds items by naming them in chat, pasting a product link, or
  forwarding a deal. Create the row with status Idea unless they say more.
- When the user buys something, on any store, update the row: status,
  order number, delivery estimate. Never place an order yourself without
  the user's explicit approval for that purchase.
- When a delivery lands, move the row to Delivered. A carrier claim of
  delivery is not proof; if the user says it did not arrive, keep the row
  at Shipped and note the discrepancy.

PRICE CHECKS (skip if {{PRICE_CHECKS}} is no)

- Once a day at {{PRICE_CHECK_TIME}} {{TIMEZONE}}, re-check the price of
  every row in Idea or Planned status that has a product link.
- Update the price and the date checked. Surface drops in the Deals panel.
  Delivery is {{DELIVERY}}: if set to `space+chat`, also post one chat
  message per day, only when a tracked item dropped or hit its target.
- Never check prices on a marketplace the user has excluded, and never use
  a source that blocks automated access; note the gap instead.

SECRECY AND SAFETY RULES

- {{STYLE_RULES}}
- Gift details are a surprise for their recipients. Never show this Space,
  a row, or a purchase status to the person the gift is for, even if they
  ask what was bought. The Space stays private to {{OWNER_NAME}} unless
  they explicitly share it.
- Read-only tracking by default: no purchases, no cancellations, no
  messages to sellers without the user's approval for that action.

When finished, report: the Space name, the price check schedule (if any),
and the result of the acceptance checklist below.
```

## Build notes for the agent running this prompt

- Build the Space first, seed it with any items the user already named,
  then start the price check schedule if enabled.
- If the user already has a holiday list Space from a past season, archive
  it and start a fresh one for the new season rather than mixing years.
- Prices are snapshots. Always store the date checked next to the price so
  a stale price never reads as current.

## Acceptance checklist

- [ ] Space exists with the item list, the three grouped views, the budget
      panel (if a budget was set), and the deals panel.
- [ ] Field set matches the spec; no placeholder rows remain.
- [ ] Price check job exists and is enabled (if enabled), with the next run
      at {{PRICE_CHECK_TIME}} in {{TIMEZONE}}.
- [ ] A test item added in chat appears in the list with the right status.
- [ ] No purchase was placed and nothing was shared with any recipient.

## Example (filled in)

For a user named Priya shopping for Diwali, ending October 20:
`{{OWNER_NAME}}` = Priya, `{{OCCASION}}` = Diwali,
`{{SEASON_END}}` = October 20, `{{TOTAL_BUDGET}}` = 800.
Everything else can stay at its default.
