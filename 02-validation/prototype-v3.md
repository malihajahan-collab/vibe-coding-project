# Prototype (v3): The Build That Tests the Hypothesis

> Module 2 · Validation. The prototype is a hypothesis test, not a demo.

## Link

https://internal-tool-protot-33it.bolt.host/

## What it tests

_Tie it back to the validation brief: which assumption does this prototype put in front of a user?_

Can field sales reps quickly log a new opportunity on their phone after an in-person customer conversation and find the follow-up on Home when they haven’t decided on a due date?

Success signal: At least 4 of 5 reps independently save a new opportunity with an undated follow-up and find that action on Home within two minutes total.
Build check: I saved a fictional opportunity with an undated follow-up on the published prototype. Both appeared on Home and were still there after refreshing. The five-rep usability test is pending.

## Context injected (no placeholders)

- **Real user quotes on screen:** - “It's faster to keep my deals in a spreadsheet than to fight the CRM's eight required fields.” — Account executive, 2 logins per month
- “I never know where the thing I need lives. Every screen looks like a settings page.” — Sales rep, onboarded but inactive
- “If it could just tell me who to call next, I'd open it every morning.” — SDR, occasional user
- **Domain metrics on screen:** - 18% weekly active adoption across licensed seats.
- 8 required fields to log a single deal update.
- 11 minutes on average to update a deal, against a 2-minute target.
- 63% of reps keep a spreadsheet alongside the CRM.

## Iteration log (v1 → v3)

| Version | Change | Why |
|---|---|---|
| v1 | Built a mobile opportunity form and a Home screen with a “New opportunity” button and upcoming follow-ups. | Give reps a clear place to capture a customer conversation and see dated next steps. |
| v2 | Replaced “Upcoming follow-ups” with “Open follow-ups,” including overdue and undated actions. Added a panel for logging outcomes and marking actions done. | Keep next steps visible when a rep has yet to pick a date, and let reps act on follow-ups from Home. |
| v3 | Built the “Who to call next” Home screen, added an explicit “No date” option, and fixed a bug that caused newly saved opportunities and follow-ups to disappear on refresh. | Make the capture-and-find workflow reliable enough to test whether reps can complete it independently within two minutes. |
