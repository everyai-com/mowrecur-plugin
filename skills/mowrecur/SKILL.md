---
name: mowrecur
description: Plan recurring lawn care with MowRecur's tools (mow schedule, quote season, compare providers, build service request, care calendar, mow reminders). Use when someone asks for help with any of these.
---

# MowRecur

The plugin connects the `mowrecur` MCP server. Pick the tool that matches the question:

- **Mow schedule** (`mow_schedule`): List every mow date in a season on a chosen weekday (default saturday), every 1-4 weeks, from season start to season end (max 40 dates), with the cut count.
- **Quote season** (`quote_season`): Total a mowing season's cost from number of cuts x price per cut plus optional one-off extras (aeration, cleanup...), with line items.
- **Compare providers** (`compare_providers`): Rank 2-6 lawn-care providers from the user's own numbers: monthly cost (price per cut x visits per month) and rating, scored 50/50, and name the top pick.
- **Build service request** (`build_service_request`): Draft a message the user can send to a lawn-care provider asking for a quote on a recurring service, with start date, frequency, name and optional phone and lot size.
- **Care calendar** (`care_calendar`): Return a month-by-month US lawn-care task calendar (feeding, weed control, aeration, watering, winterizing) for cool-season or warm-season grass.
- **Mow reminders** (`mow_reminders`): Compute reminder times (UTC ISO datetimes) before each of up to 12 mow dates, assuming a 09:00 UTC mow; default 24h and 2h before.

## How to answer
- Lead with the tool's answer, then the figures that matter.
- Prices and times are estimates; say so, and never invent a figure a tool did not return.
- Nothing is booked, sent or paid on anyone's behalf; drafts are for the person to send.
