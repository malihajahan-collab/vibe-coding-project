# Engineering Handoff Note

> Module 4 · Production Specs · Field Opportunity Capture

## What this is

Field Opportunity Capture is a mobile CRM prototype for field sales reps. A rep can log a new opportunity after a customer conversation, save a next action without choosing a due date, and retrieve it from Home. The published build now includes sign-in and hosted data calls. The usability target is four of five reps completing capture and retrieval independently within two minutes. The moderated test is pending. [Published prototype](https://internal-tool-protot-33it.bolt.host/)

## Architecture (plain language)

- **Frontend:** Vite, React, TypeScript, and Tailwind. The five screens are Home, Capture a Customer Conversation, Opportunity Details, All Opportunities, and Follow-up History. A follow-up opens a detail sheet. The source audit identified screen code under `src/screens/`, application orchestration in `src/App.tsx`, and shared logic under `src/lib/`. Check the Bolt source for exact post-refactor filenames.
- **Backend / data:** The published client includes email-and-password sign-in and sign-up and uses a Supabase-compatible client for the hosted database. It reads opportunities and follow-ups, calls `save_opportunity_with_follow_ups` when saving, and updates `follow_ups` when a rep marks an action done. Confirm provider ownership, schema, access policies, and Storage status in Bolt Settings. The earlier prototype used the browser key `tinu-prototype-v1`.
- **Key flows:** Sign in → Home → capture opportunity → add an undated action → save → find the action on Home. Reps can search All Opportunities, view details and history, and use Mark done on an open follow-up. Card text recognition uses Tesseract.js and lets the rep review extracted fields.

## What's solid vs. what's duct tape

| Area | State | Notes |
|---|---|---|
| Core capture workflow | Verified on earlier browser-only build | A fictional opportunity and its undated action appeared on Home and survived refresh. Repeat this check signed in on the hosted build. |
| Hosted sign-in and data access | Present in published client | Sign-in, sign-up, save RPC, and completion calls are visible in the deployed code. Authenticated execution and cross-account isolation remain unverified. |
| Search and history | Partially verified | Earlier walkthroughs verified search, history, and completion display. The deployed code contains search-aware Back navigation. Retest the full return path. |
| Home empty and error states | Verification pending | Check zero open actions, failed loading, and recovery through Retry in the hosted build. |
| Business-card scanning and measurement | Prototype limitations | OCR field mapping uses heuristics. The two-minute usability test is timed by a moderator. |

## Risks & assumptions for the team

- Verify row ownership and database policies using two fictional accounts. Confirm that the save RPC keeps the opportunity and initial actions consistent on failure.
- Confirm whether earlier browser records stay separate or have an explicit migration path. Check how the hosted build handles first-time accounts and any sample records.
- Decide whether Follow-up History should show actions for one opportunity or the entire account. The earlier audited build filtered by account.
- Confirm how card images are handled before using real cards. Hosted image storage and its permissions were not verified.

## How to run it

Open the project in Bolt or use an exported source checkout with the project's hosted backend configuration. For a local checkout, use the commands documented in the project README and confirm them against the current package scripts.

```bash
npm install
npm run dev
npm run typecheck
npm run build
```

Use a fictional test account to verify sign-in, save, refresh, completion, and history against the published app.
