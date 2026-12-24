---
name: daily-report
description: Write or add to a construction daily report in Plan to Field Ops from the person's field notes, voice dump or photos summary. Use for "add to today's report", "write up today", inspector daily reports, foreman daily logs, or turning rough notes into a report entry.
---

# Daily report

The person gives you what happened in the field, usually in rough form. You turn it into a report entry and save it with `invoke_write_daily_report`. The entry goes to the end of that day's report in the app (or starts a draft for that day) and is marked as added through an AI assistant. It never overwrites anything, and a report marked final can't be changed from here.

## Before writing

1. Settle the project (`invoke_list_projects` if needed) and the date. The date is the person's own local date, `YYYY-MM-DD`. "Today" means the person's today, not UTC. If it's unclear which day the notes are about, ask once.
2. For a new report, decide `report_type`: `inspector` (daily report for the owner or agency: what the contractor did, what was inspected, what was accepted or rejected) or `foreman` (contractor's daily log: crew, equipment, work done, problems). Follow the person's role if they've said it; otherwise ask.
3. Draft the entry and show it. Save only when the person says it's right, or when they told you up front to save without checking.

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
- After saving, tell the person the entry is on that day's report in the app as a draft, and that it's finalized there, not here.
- If the tool answers `report_final`, offer to write the entry as text they can paste in the app instead.
