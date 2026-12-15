# PRD: To-do groups

## Problem
All tasks sit in one long list, so home chores, shopping and work mix together. People want to put tasks into groups such as "Groceries" or "Work" and see each group's tasks together.

## Goal
A person creates a group and adds tasks to it, on the web and on the iPhone, in under 5 seconds each, and sees their tasks listed under their groups.

## Users
- One person managing their own tasks. No accounts, no sharing in this version.

## Requirements

### Both apps (same rules)
1. **Create a group:** a field with the placeholder "New group" and a **Create group** button. The name is trimmed and must be 1–50 characters. The new group appears below the existing groups.
2. **Group name rules:** an empty name does nothing. A name over 50 characters shows "Group name must be 1-50 characters". A name already used by another group, ignoring case, shows "A group with this name already exists". In both cases the typed name stays and no group is created.
3. **Add a task to a group:** next to the task field, a **Group** picker lists "No group" and every group by name. A new task goes into the picked group. The picker starts on "No group" and keeps its choice after each Add.
4. **List layout:** tasks with no group come first, with no heading, exactly as the list looks today. Then each group follows, oldest group first, as a heading with the group name and that group's tasks under it.
5. **Order inside a group:** tasks keep each app's usual order, look and controls inside their group (web: open newest first, done at the bottom, tick, untick and delete; iOS: API order, tap to complete).
6. **Empty group:** a group with no tasks shows "No tasks in this group." under its heading.
7. **Empty state:** with no tasks and no groups, the app still shows "Nothing to do. Add your first task." With at least one group, the groups show instead.
8. **Search:** search (#10) still searches task titles only, across all groups. While a search is active, groups with no matching task are hidden. If no task matches anywhere, "No tasks match your search." shows.

### Backend: group endpoints in Go (`relay-pilot-backend`)
9. **Create group:** `POST /groups` with `{"name":"Groceries"}` returns `201` and `{"id":1,"name":"Groceries"}`. A bad name returns `400 {"error":"group name must be 1-50 characters"}`. A duplicate name, ignoring case, returns `409 {"error":"group already exists"}`.
10. **List groups:** `GET /groups` returns `200` and every group, oldest first. With no groups it returns `[]`.
11. **Tasks carry a group:** every task in responses has `"groupId"`, which is a group id or `null`. `POST /todos` accepts an optional `"groupId"`. Without it, the task has `"groupId":null`, so existing clients keep working. A `groupId` that names no group returns `400 {"error":"group not found"}`.
12. Groups are kept in memory, like tasks, and are lost when the server restarts.

### Web app (`relay-pilot`)
13. Groups are saved on the device with the tasks and are the same after reopening the app. A list saved before this change opens with every task in "No group".

### iOS app (`relay-pilot-ios`)
14. On launch, the app loads the groups (`GET /groups`) and the tasks (`GET /todos`). If either fails, the app shows "Can't reach the server", as today.
15. Create group is not optimistic: the group appears only after `201`. A `400` or `409` shows the API's message under the field. Any other failure shows "Can't reach the server".

## Acceptance examples
- `POST /groups {"name":"Groceries"}` returns `201 {"id":1,"name":"Groceries"}`.
- `POST /groups {"name":"groceries"}` after that returns `409 {"error":"group already exists"}`.
- `POST /todos {"title":"Buy milk","groupId":1}` returns `201 {"id":1,"title":"Buy milk","done":false,"groupId":1}`.
- `POST /todos {"title":"Buy milk","groupId":99}` with no group 99 returns `400 {"error":"group not found"}`.
- `POST /todos {"title":"Call mom"}` returns a task with `"groupId":null`.
- Create "Groceries", pick it, and add "Buy milk": "Buy milk" shows under the "Groceries" heading.
- Add "Call mom" with "No group": it shows above the groups, with no heading.
- A new group "Work" with no tasks shows "No tasks in this group."
- With "Buy milk" in "Groceries" and "Email boss" in "Work", searching "milk" shows only "Groceries" with "Buy milk".
- Web: reopen the app, and the groups and their tasks are unchanged.

## Out of scope
- Renaming or deleting a group, moving a task to another group, and changing a task's group after it is added.
- Nested groups, reordering or collapsing groups, colours, icons and task counts.
- Searching group names, and filtering by group.
- Sharing groups, accounts, sync, and persistence across a backend restart.

## Delivery notes (for the dev and QA agents)
- The code goes in all three repos. The backend PR merges before the iOS PR, as in #8. The web PR has no merge order.
- **Tests name their AC**, as in #8 and #10. AC numbers continue from #10, so no AC ID is used twice in any repo.
- **Backend proof:** each backend AC test logs its request and response as a `qa:` line.
- **Web proof:** the Vitest and Playwright suites pass, on Chromium, Firefox and WebKit at 1280x800 and 375x667.
- **iOS proof:** each iOS UI-test AC uses the in-process stub server, which now also serves `/groups`, and ends with a screenshot kept with `lifetime = .keepAlways`. CI runs unit tests only; UI tests run on the Mac during QA.

## Success measure
- The QA report for this delivery shows every AC passing, with backend `qa:` lines, Playwright results for the web and an iOS simulator screenshot for each iOS UI test, and the QA owner approves it.
