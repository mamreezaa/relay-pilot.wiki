# PRD: Share of tasks done

**Design:** [To-do app design: web and iOS](https://claude.ai/artifact/7iUZCWuKoQ67wizassdQYc). See the screens "Web: progress" and "iPhone: progress". The link opens only for people the design is shared with, so the requirements below also describe it in words.

## Problem
A person can't see how far along they are without counting the ticked tasks themselves.

## Goal
At a glance, on the web and on the iPhone, a person sees how many of their tasks are done, as a number and as a percentage.

## Users
- One person managing their own tasks. No accounts, no sharing in this version.

## Requirements

### Both apps (same rules)
1. **Where:** a progress line sits right under the "To-do" title, above the add controls. The design shows its exact place.
2. **What it shows:**
   - On the left, the count: "1 of 5 tasks done". With one task: "1 of 1 task done".
   - On the right, the percentage: "20%".
   - Under them, a bar in the accent colour, filled to the percentage.
3. **What counts:** every task in the list, done or open, in a group or in no group. Groups themselves don't count.
4. **Rounding:** the percentage is rounded down to a whole number, so 100% shows only when every task is done. 1 of 3 shows 33%, 2 of 3 shows 66%.
5. **Search doesn't change it:** the line counts all tasks, including the ones a search hides.
6. **Always current:** the line updates at once when a task is added, ticked, unticked or deleted, or when a group is deleted with its tasks.
7. **No tasks:** with no tasks at all, the line is hidden, also when there are empty groups. The current empty texts stay as they are.
8. **Screen readers** read the line as one item, for example "Tasks done, 20%, 1 of 5 tasks done".
9. The line is for reading only: it is not a button and nothing happens when it is tapped or clicked.

### Web app (`relay-pilot`)
10. The count comes from the list kept on the device. The saved format does not change.

### iOS app (`relay-pilot-ios`)
11. The count comes from the list the app got from the backend. It changes only when the app's list changes: after a task is completed, added or deleted with a `2xx` answer, not while the request is in flight.
12. The line keeps working at larger text sizes: the count and the percentage may wrap, but they are never cut off.

### Backend
13. No change. The apps work out the count themselves.

## Acceptance examples
- With 5 tasks and 1 done: "1 of 5 tasks done" and "20%", and the bar is one fifth full.
- Tick a second task: "2 of 5 tasks done" and "40%".
- Untick it on the web: back to "1 of 5 tasks done" and "20%".
- With 3 tasks and 2 done: "66%".
- With every task done: "100%" and a full bar.
- With 1 task, not done: "0 of 1 task done" and "0%", and the bar is empty.
- Delete the last task, leaving only an empty group "Home": the line is hidden.
- Search "milk" so that only 1 task shows: the line still says "1 of 5 tasks done".
- Delete the group "Groceries" with its 3 tasks, 1 of them done, from 5 tasks: "0 of 2 tasks done" and "0%".

## Out of scope
- A percentage for each group.
- Counting by date, streaks, history or charts.
- A setting to hide the line.
- Any backend change, and syncing between the web and the iPhone.

## Delivery notes (for the dev and QA agents)
- The code goes in `relay-pilot` and `relay-pilot-ios` only. The two have no merge order.
- **Design:** follow the design for the line's place, text, sizes and colours. Everything else keeps the look that is live today, logo included.
- Tests that check the gap between the title and the add card, such as AC147 in `e2e/look.spec.ts`, will need the progress line in between. Update only that expectation, keep the test's AC ID and its other checks, and list every changed test in the PR.
- **Tests name their AC**, as before. AC numbers continue after the last one used by any earlier issue (AC231 in #22).
- **Web proof:** the Vitest and Playwright suites pass, on Chromium, Firefox and WebKit at 1280x800 and 375x667.
- **iOS proof:** each iOS UI-test AC uses the in-process stub server and ends with a screenshot kept with `lifetime = .keepAlways`.

## Success measure
- The QA report for this delivery shows every AC passing, with Playwright results for the web and an iOS simulator screenshot for each iOS UI test, and the QA owner approves it.
