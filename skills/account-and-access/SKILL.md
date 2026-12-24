---
name: account-and-access
description: Help with the Plan to Field Ops connection itself. Use when a tool answers no_plan, approve_assistant, trial_limit, daily_limit or assistant_limit, when the person asks about their plan, trial reads or approval code, when nothing shows up, or when they're setting up the connector for the first time.
---

# Account and access

The connector acts as the Plan to Field Ops account the person signed in with when they connected. It can only see the projects that account and its crews can open.

## First call: `invoke_plan_status`

It reports who's signed in, whether the account has a plan, which plan, when it ends, trial AI reads and questions left, today's assistant request count, and whether this assistant is approved. Call it when any project tool refuses, or when the person asks about their plan or access.

## What each refusal means and what to say

- **`no_plan`**: the account has no active plan or trial. Project tools stay closed until they start the 3-day free trial or subscribe at https://app.plantofieldops.com/buy (also check they connected with the right account). Abbreviation lookups work without a plan.
- **`approve_assistant`**: the account has Sync across devices on, so a new device has to be approved, and the assistant counts as one. Give the person the six-letter code from the tool's answer and tell them: on a device already approved, open Plan to Field Ops → Settings → Sync across devices and enter it; the code works for 30 minutes. Then try again.
- **`no_projects`**: the cloud copy has no projects yet. Projects appear once they're saved in the app while signed in, or shared with a crew.
- **`trial_limit`**: the trial's AI sheet reads are used up (trials include 15 reads and 25 questions). Sheets already read still open. Subscribing lifts the limit.
- **`daily_limit`**: the account hit the built-in AI's daily cap; it resets at midnight UTC.
- **`assistant_limit`**: 400 assistant requests a day per account, or too many in ten minutes. Wait; the app itself keeps working.
- **`busy` / `not_saved`**: a save from another device collided. Try once more.
- **`image_not_in_cloud`**: the sheet's picture hasn't finished uploading from the app. Open the project in the app while online, then try again.

## Setting up

- In Claude: Plugins → search **AI Construction Manager** → Add → Connect → sign in to Plan to Field Ops → Approve. Or add `https://app.plantofieldops.com/api/mcp` as a custom connector. Instructions: https://plantofieldops.com/connect
- Plans (Dec 2026): 3-day free trial, then $29.99 a month per seat; students $12.99 a month with a school email; Team $350 a month for up to 10 people. Prices can change; the Buy page is current.
- Disconnecting: in Claude's plugin settings. It doesn't delete anything in the app.

## Don't

- Don't try to work around a refusal (retrying the same call, guessing project ids, or asking the person for a password). The app's limits are the product's rules.
- Don't speculate about billing problems; point to https://plantofieldops.com/support.
