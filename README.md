# AI Construction Manager

A virtual construction manager inside Claude, powered by [Plan to Field Ops](https://plantofieldops.com): your own plan sheets explained in plain English, conflicts flagged before you order, daily reports written from your field notes, task lists the whole crew sees, and a morning briefing on where each job stands.

It is built for the people who run work from the plans every day: inspectors, foremen, superintendents, project engineers, small contractors and construction students.

## What you can ask

- "Brief me on the Pualani Street job." → where the job stands, what got done this week, what's open, what needs a call.
- "What does sheet C-3 show? Explain it for a new laborer."
- "Anything I should check on these plans before I order the pipe?" → the conflicts and field checks the readings flagged, with the sheet for each, and RFI wording if you want it.
- "Where are the storm drain manholes, and what are their rim and invert elevations?"
- "What does SDMH stand for on this set?"
- "Add to today's daily report: set CB-2, crew of 4, 6 hours, backfilled to subgrade."
- "Add a task: confirm the sewer crossing at Sta 11+40 before backfill."
- "Write the weekly update for the owner."

## What's in the plugin

- **Connector**: the Plan to Field Ops MCP server at `https://app.plantofieldops.com/api/mcp` (remote, HTTPS, OAuth 2.0). You sign in with your own Plan to Field Ops account, and Claude acts as you: it only sees the projects you and your crews can already open.
- **Skills** that teach Claude how a construction manager uses those tools:
  - `job-briefing`: a status briefing from the project's records
  - `daily-report`: turn field notes into a report entry and save it
  - `plan-questions`: answer plan questions from the read sheets, with the sheet each fact came from
  - `plan-check`: gather the conflicts and things to verify before ordering, digging or setting, and draft the RFI wording
  - `task-tracking`: add, check off and triage tasks
  - `progress-update`: write an owner, client or PM update from the daily reports
  - `account-and-access`: setup, plans, trial limits and what each refusal means

## Tools the connector provides

| Tool | Does | Changes data |
| --- | --- | --- |
| `plan_status` | Your plan, trial reads left, approval state | No |
| `list_projects` | Projects you and your crews can open | No |
| `get_project` | Overview: sheets, open tasks, recent reports, field activity | No |
| `get_sheet` | Plain-English reading of a sheet already read, with its things-to-check list | No |
| `search_plans` | Where something appears across the read sheets | No |
| `daily_reports` | Reports and field log for a date range (up to 31 days) | No |
| `lookup_abbreviations` | Spell out plan abbreviations, with the set's own legend | No |
| `read_sheet` | Start reading a not-yet-read sheet with the app's AI; the reading is saved to the sheet about a minute later (uses one AI read) | Yes |
| `add_task` | Add a task to the project's list | Yes |
| `update_task` | Check a task off or reopen it | Yes |
| `write_daily_report` | Append to a day's report, or start a draft | Yes |

Claude sees these with an `invoke_` prefix (for example `invoke_get_sheet`). Nothing can be deleted through the connector, and a report marked final can't be changed.

## Install

- **Claude (web, desktop, mobile, Cowork)**: open **Plugins**, search for **AI Construction Manager**, choose **Add**, then **Connect** and sign in with your Plan to Field Ops account. Plugins you add on claude.ai also sync to Claude Code.
- **Claude Code, straight from this repository**:

```text
/plugin marketplace add kzeroone808/ai-construction-manager
/plugin install ai-construction-manager@plantofieldops
```

Then run `/mcp` and sign in when the `plan-to-field-ops` server asks.

## Try it without your own plans

A new account with no projects sees a built-in sample job, a fictional storm drain replacement with its sheets read, tasks, photos and a daily report, so every skill has something to work on from the first minute. Your own jobs take its place once you save them in the app while signed in.

## What you need

A Plan to Field Ops account. New accounts get a 3-day free trial; after that it's a monthly seat (student and team plans available). Current pricing is on the [Buy page](https://app.plantofieldops.com/buy). Looking up abbreviations works with any account.

## What this plugin runs, sends and fetches

This plugin contains only Markdown skills, this README, a license, an icon and two JSON files. It has no scripts, hooks, commands, agents or local servers, and it installs nothing.

The only network connection it declares is the remote MCP server at `https://app.plantofieldops.com/api/mcp`, with OAuth sign-in handled by Base44's authorization server at `app.base44.com` (the platform Plan to Field Ops runs on). What Claude reads through the connector is returned to your Claude conversation under your own Claude account. Plan to Field Ops does not receive your Claude conversation; it receives only the tool calls Claude makes and the inputs you give them. Each account can make up to 400 connector requests a day.

Full details: [Privacy Policy](https://plantofieldops.com/privacy) · [Terms](https://plantofieldops.com/terms) · [Setup guide](https://plantofieldops.com/connect) · [Support](https://plantofieldops.com/support)

## Important

Readings and summaries come from AI and can be wrong or incomplete. The stamped plans, the project specifications and the engineer of record control. Check numbers against the sheet before ordering, building, paying or signing off.

## License

The files in this repository are released under the MIT License (see `LICENSE`). "Plan to Field Ops", "AI Construction Manager" and the logo are trademarks of Plan to Field Ops and are not covered by that license. The Plan to Field Ops service and its server code are separate, proprietary, and governed by the [Terms of Service](https://plantofieldops.com/terms).
