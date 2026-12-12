# Living PRD

> Module 4 · Production Specs · Field Opportunity Capture

## Problem

Field sales reps need to capture opportunities after in-person customer conversations and find their next action later. The course scenario reports 18% weekly active CRM adoption, 63% of reps keeping a parallel spreadsheet, and eight required fields and an average of 11 minutes to update a deal. We suspect that logging friction contributes to missed follow-ups. The legacy update figures give context for this hypothesis.

**Hypothesis under test.** A short mobile form and a Home queue that includes undated follow-ups will help reps capture opportunities and retrieve their next actions quickly.

**Success criterion.** At least 4 of 5 field reps independently save an opportunity with an undated follow-up and find that action on Home within two minutes total. A browser check with fictional data confirmed that both records survived refresh. The moderated usability test is pending.

## Users & jobs

- **Primary user:** A field sales rep who has just finished an in-person customer conversation.
- **Job to be done:** “I want to capture the opportunity and find my next action later, even if I don’t know the due date yet.”

## Scope

- **In:** Home queue, conversation capture, opportunity details, searchable All Opportunities, Follow-up History, the follow-up detail sheet, business-card scanning, and save and retrieval in the same browser. Home includes loading, empty, and failed-load states.
- **Out (explicitly):** Backend and CRM integration, sign-in, shared account management, editing existing opportunity or follow-up details, notifications, team features, cross-device sync, and in-app analytics. Capture includes an Account field.

## Requirements

| # | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| 1 | Start capture from Home | Must | Log new opportunity opens the capture form. Back to Home returns to the queue. |
| 2 | Validate required fields | Must | Opportunity name and Account are visibly marked Required. A missing required value triggers a validation message and preserves the entries. |
| 3 | Capture an undated follow-up | Must | The rep can save a follow-up with no due date. It appears under No date set on Home. |
| 4 | Confirm and persist a save | Must | The app confirms a successful save and returns to Home. The opportunity and follow-up both appear after refresh in the same browser. |
| 5 | Show and open follow-ups | Must | Home groups open actions as overdue, due today, undated, or upcoming. Tapping an action opens its detail sheet. |
| 6 | Complete a follow-up | Must | Mark done removes that action from the open queue. Follow-up History shows it with a completion date. |
| 7 | Search opportunities | Should | View all opens a list searchable by account name or opportunity title. An unmatched query shows No matches. |
| 8 | Preserve navigation context | Should | Back from history returns to the opportunity. Back from the opportunity restores the originating screen and preserves the query when entered from All Opportunities. |
| 9 | Show Home loading state | Should | Home displays skeleton placeholders during the simulated loading interval, followed by the list, empty message, or error. |
| 10 | Show Home empty state | Must | A successful load with zero open actions displays “No open follow-ups. Log an opportunity to add your next action.” |
| 11 | Show Home load failure and Retry | Must | A failed read displays “We couldn't load your follow-ups. Please try again.” Retry attempts another read and restores the list once the data is readable. |
| 12 | Scan a business card | Should | A rep can select a card image and review, apply, or correct extracted values. Manual entry remains available. |

## Data & events

- **Opportunity records** hold a name, account, and optional contact details, meeting context, product interest, customer need, notes, amount, and stage.
- **Follow-up records** hold action text, an account association, an optional due date, and completion status. History can display a completion date. The prototype assigns new actions the default channel `call`, including actions described as emails or meetings.
- **Working prototype functionality** includes browser persistence under `tinu-prototype-v1`, account identifiers derived from account names, and image text recognition with Tesseract.js. Heuristics map recognized text to fields. OCR accuracy is unverified.
- **Sample and simulated elements** include seeded accounts, opportunities and follow-ups, a hardcoded rep identity, and a 450 ms simulated loading interval. The research metrics come from the course scenario.
- **Measurement** is manual. The moderator starts timing when the rep begins the task on Home and stops when the rep finds the saved follow-up. Record elapsed time, completion, assistance, and where the rep hesitated. The app has no analytics instrumentation.

## Open questions

1. Can at least four of five reps complete the task unaided within two minutes? If fewer succeed, revisit the first step where reps get stuck.
2. Should tapping a follow-up continue to open its detail sheet, or should routine actions have a quicker completion path?
3. Should an opportunity started from a follow-up prefill the account automatically or ask the rep to confirm it?
4. Should Follow-up History show completed actions for the selected opportunity or the whole account? The audited build filters by account.
5. Should moderators be able to reset sample data between sessions?
6. Do search restoration, the empty list, and failed load with Retry pass interactive testing in the published build? The deployed code contains these behaviours. Browser retesting is pending.
