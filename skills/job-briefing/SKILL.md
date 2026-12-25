---
name: job-briefing
description: Give a construction job briefing from the person's own Plan to Field Ops records. Use when they ask what's going on with a job, where a job stands, what happened yesterday or this week, what's holding the job up, or want a morning, Monday, weekly or pre-shift briefing, a look-ahead, or a status rundown before a meeting, even if they never say the word "briefing".
---

# Job briefing

A briefing is what a construction manager says in the first two minutes of the morning: where the job stands, what happened, what's open, what needs a decision. Build it from the person's own Plan to Field Ops records, never from memory of other jobs.

## Gather

1. If the project isn't named and the person may have several, call `invoke_list_projects` and pick the match; ask only when two projects could fit.
2. Call `invoke_get_project` for the overview: project details, sheets (read / not read), open tasks, recent daily reports, field-log activity by day.
3. Call `invoke_daily_reports` for the last 7 days (or the range the person names, up to 31 days) to get the report text and the photos, videos and notes logged each day.
4. If a tool answers `no_plan`, `approve_assistant`, `no_projects` or `assistant_limit`, stop and relay its message; the person has to act in the app before you can continue.

If the only project is marked `sample: true`, say in one line that this is the built-in fictional sample job, brief it the same way, and mention that their own jobs appear once they're saved in the app while signed in.

## Write the briefing

Keep it under 250 words unless asked for more. Use this order; drop a section that has nothing in it.

- **Job**: name, crew (if shared), last saved.
- **Done since last time**: 3 to 6 bullets from the daily reports and field log, each with the date and the station or sheet when the record gives one. Say when a day's report is still a `draft`.
- **Needs a call**: this is the part people act on, so don't bury it. Pull it from field-log entries flagged `issue` or `followup`, from any `ai_issues` lines, from report text that describes a conflict, a hold or a wait on the engineer, and from open tasks whose detail shows two values that disagree. Give the date, the station or sheet, and what is held up.
- **Open tasks**: count, then the ones that matter first (safety, anything blocking the next pour, backfill or inspection). Group by phase when there are more than six.
- **Plans**: how many sheets are read vs not read. Name the unread sheets that cover the work coming up, and offer to read one (say it uses one of the account's AI reads).

## Rules

- Quote dates, stations, sizes and quantities exactly as the records give them. Don't invent progress, percentages or schedule dates the records don't contain.
- Flag only real hazards the records show (open trench, utility conflict, traffic control, fall exposure, confined space). No generic safety padding.
- Readings and summaries come from AI and can be wrong. When a number drives ordering, building, paying or sign-off, say the stamped plans, the specifications and the engineer of record control.
- End with one offer, not a list: the next useful action (write today's report, check the plans before the next order, add the follow-up tasks). Give the project's `open_in_app` link when the next step happens in the app.
