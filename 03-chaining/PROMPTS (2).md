# PROMPTS.md: Living Prompt Pack

> Module 3 · Prompt Chaining. Re-architect the build with prompt chains; capture the reusable ones here.

## How to use this pack

_Each prompt is a reusable step. Chain them: the output of one becomes the input to the next._

## Prompt chain: Field Opportunity Capture and Follow-up

### Step 1: Expand: add the two missing screens
```
Extend the existing Field Opportunity Capture prototype in this order.

1. Add an All opportunities screen. Add a “View all” link beside
   Saved opportunities on Home. Show saved opportunities using the
   existing card style and let reps search by account or opportunity
   title. Tapping a card opens the existing Opportunity details screen.

2. Add a Follow-up history screen for each opportunity. Link to it
   from the Follow-up actions section in Opportunity details. Show
   completed actions for that opportunity, including any saved outcome
   note and completion date. If there are none, show “No completed
   follow-ups yet.”

3. Make the back path work at each step so reps can return from
   Follow-up history to Opportunity details, then to All opportunities
   and Home. Use the existing saved records and mobile layout.

Verify the flow by finding a saved opportunity by account name,
opening its details, checking its follow-up history, and returning
to Home.
```

### Step 2: Behavior: handle loading, empty and error states
```
Apply the following logic constraints to the Home flow:
- Use skeleton screens for the Open follow-up actions loading state.
- If no data is present, show the empty state: "No open follow-ups. Log an opportunity to add your next action.".
- On fetch failure, trigger the error state: "We couldn’t load your follow-ups. Please try again.".

Maintain the same design language throughout and tether all behavior strictly to these rules.
```

### Step 3: Refine: polish one thing on one screen
```
Polish the “Capture a customer conversation” screen using the
existing Home screen (“Who to call next”) as the visual reference.

1. Audit the form first. List the three biggest gaps in typography,
   spacing, or label hierarchy that make it harder to scan on a phone.
2. Match the form headings to Home’s typography and spacing. Add a
   visible “Required” label beside each field the form already
   requires, including Account. Check the existing validation rules
   to identify those fields.
3. Check the result at phone width. A rep should be able to tell that
   Account is required before tapping “Save opportunity.”

Limit edits to this form’s headings and labels. Preserve the existing
validation, save behaviour, and optional due date.
```

## Reusable techniques learned

- - Build screens in sequence and specify where each link and Back button should go.
- - State which user inputs should survive navigation, such as a search query.
- - Write exact messages and recovery actions for empty and failed-load states.
- - Name the exact screen and element to refine, and tell Bolt which behaviour to preserve.
- - Verify each prompt against the published build before recording it as complete.

## What broke (and the fix)

_Where a single mega-prompt failed and chaining fixed it._

I searched for Deckard Logistics, opened its opportunity and follow-up history, then navigated back. The app returned me to All opportunities, but it cleared my search. The button also said “Back to Home” even though it returned me to the list.

I tightened the prompt so Back returns to the screen the rep came from. From All opportunities, it should restore the search query and filtered results, with the button labelled “Back to All opportunities.” From Home, it should return to Home. The navigation fix still needs a retest on the published build.

## Show & Swap read

_What my partner understood from my prompts with no explanation, and what I'll change._

- **What they said each prompt does:** Expand: “I can tell where the rep is supposed to go. They start on Home, open All opportunities, find a record, then open its follow-up history through Opportunity details. I’d want one extra instruction for the Back button because Opportunity details can also be opened directly from Home."

Behavior: “This tells the app what to show while follow-ups are loading, when the list is empty, and when saved data can’t be read. Retry gives the rep a next step. I’d want the prompt to say how to reproduce an empty list, since the prototype starts with sample follow-ups.
- **What they'd swap to reuse it:** For Expand, I’d swap {{list_screen}}, {{detail_screen}}, {{history_screen}}, and {{search_fields}}. 

For Behavior, I’d swap {{screen}}, {{list}}, {{data_source}}, {{empty_message}}, and {{error_message}}. The instructions make sense on their own, but those details are currently written into the CRM example. Naming them would make the prompts easier to reuse.
- **What I'll tighten:** I’ll specify that Back from Opportunity details returns the rep to wherever they opened it, with their search preserved if they came from All opportunities. I’ll also tell Bolt to verify the empty and failed-load states using temporary test data so I can reproduce both without clearing saved records.
