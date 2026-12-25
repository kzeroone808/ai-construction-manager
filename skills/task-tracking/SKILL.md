---
name: task-tracking
description: Add, check off, reopen and prioritize tasks on a Plan to Field Ops project. Use when the person wants a task, to-do, punch list item or follow-up added, something marked done, asks what's open or what's left on a job, what to hit first, or wants action items pulled out of daily reports, field notes or a plan check.
---

# Task tracking

Tasks live on the project's task list in Plan to Field Ops and show up for the whole crew. Everything you add is marked as added through an AI assistant.

## Tools

- `invoke_get_project` → open tasks with their phase, station and related sheet.
- `invoke_add_task` → title (a few words, imperative: "Confirm sewer crossing at Sta 11+40"), optional detail, phase, station and sheet.
- `invoke_update_task` → `done` or `open`, with the person's local date for when it was done. If more than one task matches, the tool changes nothing and returns the matches: ask which one and pass its `task_id`.

## Adding

- One task per thing to do. Split "order pipe and schedule the inspection" into two.
- Put the where in the task: station, structure id, street or sheet, so a crew member can find it without context.
- Reuse the project's own phase names. Read them from `invoke_get_project` and put the new task in the phase it belongs to, instead of inventing a near-duplicate ("Storm drain" next to "Storm drain, C-2").
- Put the reason in the detail when it comes from the plans: the note or detail number and the sheet ("C-2 note 4").
- When you pull follow-ups out of a daily report, a field note or a plan check, show the proposed tasks first and add them only after the person agrees. Never bulk-add without a yes.
- Don't duplicate an open task that already covers the same item; say it's already there.

## Checking off

- Use the date the work was done, the person's local date, `YYYY-MM-DD`; default to their today.
- Confirm the exact task before checking it off when the person's words could fit more than one.
- If the task is already done, say so instead of reporting a change.

## Triage ("what's open?", "what should we hit first?")

Order open tasks by: safety → anything blocking the next operation (pour, backfill, inspection, paving) → items waiting on the engineer or owner → the rest by phase. Say why the top three are on top. A task whose detail shows two values that disagree is waiting on the engineer, so it goes above the work that depends on it. Don't invent due dates the records don't have.

## Limits

- You can't delete tasks or edit their text from here; the app does that. Give the project's `open_in_app` link when the person needs to.
- A `busy` or `not_saved` answer means the project was being saved from another device at that moment: try once more, then tell the person.
