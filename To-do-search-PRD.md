# PRD: To-do search

## Problem
As the list grows, finding one task means scrolling through all of them. People want to type a few letters and see only the tasks that match.

## Goal
A person finds any task in their list by typing part of its title, on the web and on the iPhone, in under 5 seconds.

## Users
- One person managing their own tasks. No accounts, no sharing in this version.

## Requirements

### Both apps (same rules)
1. **Search field:** a single-line field with the placeholder "Search tasks", above the list.
2. **Match:** as the person types, the list shows only the tasks whose title contains the search text. Matching ignores case ("milk" finds "Buy Milk") and leading and trailing spaces. Open and done tasks are both searched.
3. **Order and controls:** matching tasks keep their usual order and look, and they work as usual while a search is active.
4. **No match:** if no task matches, the app shows "No tasks match your search." instead of the list.
5. **Clear:** emptying the search field shows the full list again. A search of only spaces shows the full list.
6. **Empty list:** with no tasks at all, the app still shows "Nothing to do. Add your first task.", not the no-match message.
7. The search is not saved. After reopening the app, the field is empty and the full list shows.

### Web app (`relay-pilot`)
8. The search filters the tasks already on the page. Adding a task that doesn't match the search keeps it hidden until the search is cleared.

### iOS app (`relay-pilot-ios`)
9. The search filters the tasks the app already loaded. It sends no request to the API.
10. While "Can't reach the server" is showing, there is no search field.

## Acceptance examples
- With "Buy milk" and "Call mom", typing "milk" shows only "Buy milk".
- Typing "MILK" also shows only "Buy milk".
- With "Buy milk" done, typing "milk" shows it, still struck through.
- Typing "xyz" shows "No tasks match your search."
- Clearing the field shows "Buy milk" and "Call mom" again.
- On iOS, typing "milk" sends no request to the server.

## Out of scope
- Search on the backend (`GET /todos?q=`), and any change to `relay-pilot-backend`.
- Fuzzy or typo-tolerant matching, accent-insensitive matching, highlighting the matched text.
- Filters by done or open, sorting, saved or recent searches.

## Delivery notes (for the dev and QA agents)
- The code goes in `relay-pilot` (web) and `relay-pilot-ios`. `relay-pilot-backend` has no changes, so there is no merge order between the two repos.
- **Tests name their AC**, as in #8: `testAC<n>…` on iOS, and the AC ID in the test title on the web.
- **Web proof:** the Vitest and Playwright suites pass, on Chromium, Firefox and WebKit at 1280x800 and 375x667, as for #1.
- **iOS proof:** each iOS UI-test AC uses the in-process stub server and ends with a screenshot kept with `lifetime = .keepAlways`. CI runs unit tests only; UI tests run on the Mac during QA.

## Success measure
- The QA report for this delivery shows every AC passing, with Playwright results for the web and an iOS simulator screenshot for each iOS UI test, and the QA owner approves it.
