---
name: progress-update
description: Write a progress update, weekly or monthly summary, or an email to the owner, client, engineer, PM or office about a construction job, from its Plan to Field Ops daily reports and field log. Use when the person asks for an update, a status email, a recap for someone who wasn't on site, or talking points for an owner or progress meeting.
---

# Progress update

An update is written for someone who wasn't on site: the owner, the engineer, the PM, the office. It's built from the daily reports and field log in Plan to Field Ops and delivered as text the person can send. It isn't written back to the app.

## Gather

1. Settle the project and the period. Default to the last 7 days ending today (the person's local date). `invoke_daily_reports` takes up to 31 days per call; for a longer period, call it once per month and merge.
2. Use `invoke_get_project` when the update should mention open items or sheets read.
3. Take names, dates, stations, quantities and test results from the records only.

## Shape (default: a short email, 150 to 300 words)

- **Subject**: `<Project> progress update, <date range>`
- **Summary**: two or three sentences on where the job stands.
- **Completed this period**: bullets with dates, locations (station, street, structure) and quantities as recorded.
- **In progress / next**: what the latest reports say is underway, and what's next only if a report says it.
- **Issues and decisions needed**: conflicts, items waiting on the engineer or owner, delays, with the date they were first noted. Field-log entries flagged `issue` or `followup` belong here.
- **Inspections and tests**: what was inspected or tested, by whom, result.
- Sign-off in the person's name and role if they gave it; otherwise leave a placeholder.

Adjust the length and tone to the reader: a client gets plainer language and fewer abbreviations; an engineer or PM gets stations, sizes and sheet numbers.

## Rules

- No percent complete, schedule dates, costs or forecasts unless the records contain them or the person supplies them. If they ask for one, ask for the number.
- Keep problems in. An update that hides the open issues is worse than none; state them plainly and briefly.
- A day whose report is still a `draft` hasn't been finalized: use it, and tell the person which days were drafts so they can finalize before sending.
- Photos and videos in the field log are referenced by what they show and when ("3 photos of CB-2 after backfill, Dec 18"); the person attaches them from the app.
- Offer to add any follow-ups that surfaced as tasks (see task tracking), but don't add them unasked.
