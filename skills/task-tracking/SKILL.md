---
name: task-tracking
description: Add, check off and triage tasks on a Plan to Field Ops project. Use when the person wants a task added, marked done or reopened, asks what's open on a job, or wants follow-up items pulled out of daily reports and field notes.
---

# Task tracking

Tasks live on the project's task list in Plan to Field Ops and show up for the whole crew. Everything you add is marked as added through an AI assistant.

## Tools

- `invoke_get_project` → open tasks with their phase, station and related sheet.
- `invoke_add_task` → title (a few words, imperative: "Confirm sewer crossing at Sta 11+40"), optional detail, phase (a work group such as Drainage, Utilities, Grading, Paving, Punch list), station and sheet.
- `invoke_update_task` → `done` or `open`, with the person's local date for when it was done. If more than one task matches, the tool changes nothing and returns the matches: ask which one and pass its `task_id`.

## Adding

- One task per thing to do. Split "order pipe and schedule the inspection" into two.
- Put the where in the task: station, structure id, street or sheet, so a crew member can find it without context.
- When you pull follow-ups out of a daily report or a sheet's "things to check" list, show the proposed tasks first and add them only after the person agrees. Never bulk-add without a yes.
- Don't duplicate an open task that already covers the same item; say it's already there.

## Checking off

- Use the date the work was done, the person's local date, `YYYY-MM-DD`; default to their today.
- Confirm the exact task before checking it off when the person's words could fit more than one.
- If the task is already done, say so instead of reporting a change.

## Triage ("what's open?", "what should we hit first?")

Order open tasks by: safety → anything blocking the next operation (pour, backfill, inspection, paving) → items waiting on the engineer or owner → the rest by phase. Say why the top three are on top. Don't invent due dates the records don't have.

## Limits

- You can't delete tasks or edit their text from here; the app does that.
- A `busy` or `not_saved` answer means the project was being saved from another device at that moment: try once more, then tell the person.
