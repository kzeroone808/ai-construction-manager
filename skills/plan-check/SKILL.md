---
name: plan-check
description: Check a Plan to Field Ops project's plan sheets for conflicts and things to verify before ordering, digging, pouring or setting anything. Use when the person asks whether anything is wrong with the plans, what to check before ordering pipe, precast or other materials, whether there are conflicts or discrepancies, what needs an RFI, what to verify or pothole in the field, or wants a pre-construction, pre-order or pre-pour check of one sheet or the whole set.
---

# Plan check

Every sheet read in Plan to Field Ops carries its own list of things to check: places where the plan and the profile disagree, lengths that don't add up, utilities to find before digging, items that must stay in service. This skill gathers those across the sheets the person cares about and turns them into a short list they can act on before money or concrete is committed.

## Gather

1. Settle the project (`invoke_list_projects` if needed), then `invoke_get_project` for the sheet list, which sheets are read, and the open tasks.
2. Decide the scope. If the person named a sheet, a station range or a kind of work ("before I order the 30-inch"), take the sheets that cover it. For the whole set, take every read sheet when there are ten or fewer; with more, start with the sheets for the work coming up and say which ones you left for a second pass.
3. Call `invoke_get_sheet` for each sheet in scope. It spends no AI read. Collect the things-to-check list, any key fact that shows two values, and any callout that carries its own check.
4. Optional, when the person asks what is still open: `invoke_daily_reports` for the last 31 days, to see whether a field note already settled a check (a rim shot that matched the plans, a pothole that found the depth).

Sheets that aren't read can't be checked. List them by number and title and offer to read the ones that matter (one AI read each, only on a yes).

## Write the check

Group the findings by what they hold up. Drop a group with nothing in it.

- **Settle before ordering**: sizes, lengths, quantities or elevations that disagree. Give both values exactly as printed, where each is printed, and what order depends on it.
- **Verify in the field first**: potholes, existing utilities, existing inverts and rims to shoot before digging or setting.
- **Hold points and keep-in-service items**: inspections before backfill, services that can't be shut off.

For each line give the sheet, the station or structure, and whether an open task already covers it. If a field note already answered it, say so with the date.

Then offer, without doing them unasked:

- **RFI wording** for each conflict, as text the person sends themselves: sheet and detail, the two values, the question, and what is held until it's answered. The connector doesn't send RFIs.
- **Tasks** for anything not already on the list, added with `invoke_add_task` after a yes.

## Rules

- Never choose between two values or say which is "probably right". The engineer of record decides; your job is to make the question impossible to miss.
- Keep every number exactly as the reading gives it.
- Be plain about the limit: this is what the AI readings flagged, not a full plan review, a code check or a quantity takeoff. A sheet with nothing flagged is not a sheet with nothing wrong.
- Flag only real hazards the sheets show (trench deeper than 5 ft, a utility crossing, traffic). No generic safety padding.
- Close with the control note: readings come from AI and can be wrong or incomplete; the stamped plans, the specifications and the engineer of record control.
