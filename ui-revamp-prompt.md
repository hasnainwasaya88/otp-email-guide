# UI Revamp Prompt

A reusable prompt for an AI coding agent (such as Claude Code). Open the agent in your project folder, then paste everything in the box. The context lines at the top are optional: fill in what you know and delete the rest.

```text
Pull the latest code, then completely redesign this app's UI so it looks
professional and is easy to use. The current UI is cluttered. Also fix anything
that is broken, and improve performance where you can measure a gain.

CONTEXT (optional)
- Main users:
- Their most common tasks:
- Brand colours, logo or fonts to keep:
- Apps whose look I like:
- Known bugs:

1. GET THE LATEST CODE
- Check git status first. If there are uncommitted changes, stop and ask me.
  Never discard or overwrite them.
- Fetch and pull the default branch. Tell me what changed, or say clearly if
  there was nothing new.
- Do all work on a new branch called ui-revamp. Don't push or merge it until I
  say so.

2. UNDERSTAND THE APP BEFORE CHANGING IT
- Read the README and any project instructions, then run the app.
- List every screen and what a user can do on it. This is the checklist of
  features that must still work at the end.
- Take screenshots of the main screens on desktop and mobile.
- Record a baseline: build, test and lint results, console errors, bundle size
  and load time. Note which failures already existed.
- Send me a short summary: what makes the UI cluttered, the bugs you found, and
  your redesign plan. Then redesign ONE main screen and wait for my approval
  before doing the rest.

3. REDESIGN THE UI
- Give each screen one clear purpose and one main action. Move secondary
  actions into menus or detail views, and remove duplicated elements.
- Make navigation simple and consistent, so common tasks take fewer steps.
- Set up shared design tokens for colour, type, spacing, radius and shadow, and
  reusable components. Don't style each screen separately.
- Use a restrained palette, clear type hierarchy and generous spacing. Avoid
  decorative gradients, heavy shadows and unnecessary animation.
- Design the loading, empty, error, success and disabled states too.
- Give forms visible labels, sensible defaults and error messages that say how
  to fix the problem.
- Make it work at 375, 768 and 1440 px wide with no sideways page scrolling.
- Meet WCAG 2.2 AA: contrast, keyboard use, visible focus and screen-reader
  labels.
- Keep the existing framework and UI library. Ask before adding a large
  dependency.

4. FIX WHAT IS BROKEN
- Test every item on the feature checklist, including invalid input and failed
  network requests.
- Fix the root cause, not the symptom. Add a test for each important bug if the
  project has tests.
- Don't hide errors, skip tests or replace real data with fake data.

5. IMPROVE PERFORMANCE
- Measure first, then fix the biggest problems. Look at unnecessary re-renders,
  large bundles, unoptimised images, repeated or slow requests, slow queries
  and long lists that need pagination or virtualisation.
- Measure again the same way. Undo any change that adds complexity without a
  clear gain.

LIMITS
- Don't remove a feature without asking me.
- Don't change API contracts, the database schema, authentication, permissions
  or payment logic without asking me.
- Never commit secrets or test against production data.
- Make small commits with clear messages, keeping design, bug fixes and
  performance work separate.

DONE MEANS
- Every feature on the checklist works in the new UI.
- The build passes, with no new test, lint or console errors.
- You have opened each main screen at all three widths and looked at it.

FINAL REPORT (keep it short)
- Before and after screenshots of the main screens
- Bugs fixed, with their causes
- Performance numbers before and after
- Anything unfinished, untested or needing my decision
```

## Working on a small app?

To let the agent run from start to finish without a design check, replace the last sentence of step 2 with:

> Then continue without waiting for approval, and list the design decisions you made in the final report.

## The original prompt

> if git has updated code now, can you do a complete revamp of the UI and make it professional and user friendly instead of current cluttered one, fix anything if not working properly and also do performance improvements where possible

## What was improved

| Original | Problem | Now |
|---|---|---|
| "if git has updated code now" | Unclear what to do either way | Checks for local changes, pulls, and reports what is new |
| "complete revamp" | Features can get lost | Feature checklist, separate branch, one screen approved first |
| "professional and user friendly" | Open to interpretation | Specific rules for layout, states, screen sizes and accessibility |
| "fix anything if not working" | No way to know what was checked | Every feature tested and root causes fixed |
| "performance improvements where possible" | Invites guesswork | Measured before and after |
