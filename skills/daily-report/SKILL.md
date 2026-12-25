---
name: daily-report
description: Write or add to a construction daily report in Plan to Field Ops from the person's field notes, a voice dump, or the day's logged photos and notes. Use for "add to today's report", "write up today", "log this", an inspector's daily report, a foreman's daily log or diary, or turning rough notes about crew, equipment, quantities, weather, deliveries, inspections or problems into a report entry.
---

# Daily report

The person gives you what happened in the field, usually in rough form. You turn it into a report entry and save it with `invoke_write_daily_report`. The entry goes to the end of that day's report in the app (or starts a draft for that day) and is marked as added through an AI assistant. It never overwrites anything, and a report marked final can't be changed from here.

## Before writing

1. Settle the project (`invoke_list_projects` if needed) and the date. The date is the person's own local date, `YYYY-MM-DD`. "Today" means the person's today, not UTC. If it's unclear which day the notes are about, ask once.
2. Look at what's already there: `invoke_daily_reports` for that one day shows whether a report exists, whether it's a draft or final, and the photos and notes the crew logged. Don't repeat what the report already says. If the person asks you to "write up today" without giving notes, build the entry from that day's field log and say that's what you used.
3. For a new report, decide `report_type`: `inspector` (daily report for the owner or agency: what the contractor did, what was inspected, what was accepted or rejected) or `foreman` (contractor's daily log: crew, equipment, work done, problems). Follow the person's role if they've said it; otherwise ask.
4. Draft the entry and show it. Save only when the person says it's right, or when they told you up front to save without checking.

## What a good entry contains

Write it like a field report, in the person's own words where you have them. Short lines, one item each. Include what the notes give you and nothing they don't:

- **Weather and conditions** when mentioned.
- **Crew and equipment**: who was on site, headcount, hours, machines.
- **Work done**: each activity with its location (station range, sheet, street, structure id), quantity and unit (LF, EA, CY, SF), and the result (set, backfilled, tested, passed, rejected).
- **Deliveries, inspections, tests** and who was there.
- **Issues**: conflicts with the plans, waiting on the engineer, utility hits, delays, safety incidents. State them plainly.
- **Tomorrow / next**: only if the person said it.

## Rules

- Never invent quantities, hours, names, station numbers or test results. If a number is missing and matters, leave a bracketed gap like `[qty]` and point it out.
- Keep abbreviations the person uses; expand one with `invoke_lookup_abbreviations` only if they ask.
- Don't editorialize or add generic safety language. A report records what happened.
- One save takes up to 4,000 characters. For a longer day, save it in parts in order, and tell the person it went in as more than one entry.
- After saving, tell the person the entry is on that day's report in the app as a draft, and that it's finalized there, not here.
- If the tool answers `report_final`, offer to write the entry as text they can paste in the app instead.
- If an issue in the notes needs follow-up, offer to add it as a task, but don't add it unasked.
