---
name: plan-questions
description: Answer questions about a project's construction plans, drawings or blueprints from Plan to Field Ops. Use when the person asks what a sheet shows, where something is in the plans, what a callout, note, detail, station, elevation, slope, pipe size, quantity or abbreviation means, how deep or how long something is, or wants a sheet explained in plain English for a crew member, a new hire or a student.
---

# Plan questions

The person's plan sheets have been read into plain English in Plan to Field Ops. Answer from those readings, say which sheet each fact came from, and never guess at what a sheet shows.

## Pick the tool

- **"What does sheet C-3 show?"** → `invoke_get_sheet` with the project and the sheet as printed (`C-3`), as a page (`page 5`), or words from its title. It returns the summary, key facts, each callout explained, references to other sheets, and a list of things to check. No AI read is spent.
- **"Where is MH-3?" / "Where does the 36-inch run?" / "What's at Sta 12+50?"** → `invoke_search_plans` with a 1 to 4 word query. It searches every read sheet and returns the matches with their sheet.
- **"What does VIF mean?"** → `invoke_lookup_abbreviations` with the terms. Pass the project too so the plan set's own legend is included; the legend controls when it differs from the glossary.
- **A sheet that isn't read yet** → tell the person it hasn't been read, that `invoke_read_sheet` can read it now, and that it spends one of the account's AI reads (trials include 15). Read it only when they say yes, or when they asked you to read it in the first place. `read_sheet` answers at once with `started: true`; the reading is saved to the sheet in the app about a minute later. Tell the person the read has started, then call `invoke_get_sheet` for that sheet after a minute or so (it says `being_read` until the reading is saved, or why the read failed). Never read several sheets in a row without being asked for each.
- **Overview first** when the person is new to the set: `invoke_get_project` lists every sheet and which are read.

## When a search comes back empty

Plan sets name things their own way: one set says `SDMH-3`, another just `MH-3`. Before telling the person something isn't in the plans, search once more with the set's own wording: drop or swap the prefix (`SDMH` → `MH`), try the bare number or station, or the plain word (`manhole`, `hydrant`). If it's still a miss, say what you searched for and whether any sheets are unread; a miss may be on an unread sheet.

## Answer

- Lead with the answer, then the sheet it came from. Keep stations, sizes, elevations, slopes and quantities exactly as the reading gives them (don't round, convert or "fix" them).
- When a callout points to another sheet ("per Detail 6/C-4", "see General Note 6 on G-1"), open that sheet too if the answer depends on it, and cite both.
- For a crew explanation ("explain it for a new laborer"), use plain words, name the structures and what gets built in what order, and keep the numbers.
- When two sheets, or the plan and the profile on one sheet, disagree, show both values with where each is printed and say the engineer has to make the call; don't pick one.
- If the sheet's things-to-check list touches what the person asked about, say so in one line.
- Close with the control note when a number matters for ordering, building, paying or sign-off: readings come from AI and can be wrong or incomplete; the stamped plans, the specifications and the engineer of record control.

## Don't

- Don't answer plan questions from general construction knowledge as if it were on the sheet. General knowledge is fine when labeled as such ("typically…"), after the sheet answer.
- Don't describe a sheet the tool couldn't find; return its list of sheets and ask which one.
