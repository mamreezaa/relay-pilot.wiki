# PRD: Delete tasks and groups

**Design:** [To-do app design: web and iOS](https://claude.ai/artifact/7iUZCWuKoQ67wizassdQYc). See the screens "Web", "iPhone", "Web: delete a group" and "iPhone: delete a group". The link opens only for people the design is shared with, so the requirements below also describe it in words.

## Problem
Groups can be created and renamed but never removed, so old ones pile up. On the iPhone, tasks can't be removed either: a finished or mistaken task stays in the list for good.

## Goal
A person removes a task or a whole group, on the web and on the iPhone, in under 5 seconds, and can't wipe out a group full of tasks with one wrong tap.

## Users
- One person managing their own tasks. No accounts, no sharing in this version.

## Requirements

### Both apps (same rules)
1. **Delete button:** every task, open or done, and every group heading has a trash button right after its pencil. Its accessible name includes the text, such as "Delete Buy milk" or "Delete Groceries". On the web, the trash icon replaces the current × on tasks.
2. **Delete a task:** one click or tap deletes the task, with no confirmation and no undo, as on the web today.
3. **Delete an empty group:** a group with no tasks is deleted straight away, with no confirmation.
4. **Delete a group that has tasks:** the app asks first. Deleting the group also deletes all its tasks, open and done.
   - Title: `Delete "Groceries"?`
   - Text: "Its 3 tasks will be deleted too. This can't be undone." With one task: "Its 1 task will be deleted too. This can't be undone."
   - Buttons: **Cancel**, then **Delete group** in red.
5. **The count is the whole group:** during a search, the number includes the group's tasks that the search hides, because they are deleted too.
6. **Cancel** closes the question and changes nothing.
7. **Group picker:** a deleted group leaves the picker. If it was picked, the picker goes back to "No group".
8. **While editing:** the pencil and trash buttons are hidden on the task or group being edited. Deleting something else leaves that edit open, unless the task being edited is in the deleted group; then the edit ends and its unsaved text is dropped.
9. **What shows afterwards:** the current texts stay.
   - A group whose last task is deleted stays and shows "No tasks in this group."
   - With no tasks and no groups left, "Nothing to do. Add your first task." shows.
   - During a search, if no remaining task matches, "No tasks match your search." shows.
10. **Name is free again:** after a group is deleted, a new group can use its name.

### Backend: delete endpoints in Go (`relay-pilot-backend`)
11. **Delete a task:** `DELETE /todos/{id}` returns `200` and the deleted task.
12. **Delete a group:** `DELETE /groups/{id}` returns `200` and the deleted group, and deletes every task in that group. The group and its tasks go in one step, so no request ever sees a task whose group is gone.
13. An unknown, already deleted or non-numeric id returns `404 {"error":"not found"}` on both endpoints. A request body is ignored.
14. Ids of deleted tasks and groups are never used again while the server runs.
15. Other methods on `/todos/{id}` and `/groups/{id}` still return `405 {"error":"method not allowed"}`. The `Allow` header now lists `DELETE` and `PATCH`.

### Web app (`relay-pilot`)
16. A delete is saved on the device straight away, and is still in effect after reopening the app. The saved format does not change.
17. The question is a dialog over the page. It opens with the focus on Cancel and keeps the focus inside. Esc works as Cancel. After Cancel, the focus returns to the group's trash button.

### iOS app (`relay-pilot-ios`)
18. Only the trash button deletes. There is no swipe to delete, and tapping the trash button never completes the task.
19. The question is a standard iOS alert with the text and buttons above. The design shows its wording and button order, not its exact look.
20. Delete is not optimistic: the task or group goes away only after `200`. While the request is in flight, further taps on that item do nothing. After a group is deleted, the app removes the group and all its tasks without loading the lists again.
21. Any failure, including `404`, shows "Can't reach the server", as for Complete and Save today.

## Acceptance examples
- `DELETE /todos/1` on the open task "Buy milk" in group 1 returns `200 {"id":1,"title":"Buy milk","done":false,"groupId":1}`, and `GET /todos` no longer lists it. The same request again returns `404 {"error":"not found"}`.
- With tasks "Buy milk" and "Eggs" in "Groceries" (1) and "Call mom" in no group, `DELETE /groups/1` returns `200 {"id":1,"name":"Groceries"}`. `GET /groups` then returns `[]`, and `GET /todos` lists only "Call mom".
- `DELETE /groups/99` with no group 99, and `DELETE /groups/abc`, return `404 {"error":"not found"}`.
- After task 3, the newest, is deleted, the next new task gets id 4.
- Press the trash button on "Buy milk": it goes away at once, with no question.
- Press the trash button on "Home", which is empty: the heading goes away at once, with no question.
- Press the trash button on "Groceries", which has 3 tasks: `Delete "Groceries"?` shows with "Its 3 tasks will be deleted too. This can't be undone." Cancel leaves everything as it was. **Delete group** removes the heading and the 3 tasks.
- Search "milk" so that only 1 of the 3 "Groceries" tasks shows, then press the group's trash button: the question still says 3 tasks.
- Pick "Groceries" in the Group picker, then delete "Groceries": the picker shows "No group".
- Web: delete "Groceries" and reopen the app: the group and its tasks are still gone.
- iPhone: stop the backend, then delete a task: "Can't reach the server" shows.

## Out of scope
- Undo, a trash folder, and restoring deleted items.
- Deleting several tasks or groups at once, and "clear done tasks".
- Keeping a group's tasks when the group is deleted, and moving a task to another group.
- Syncing deletes between the web and the iPhone. The web still keeps its own list.

## Delivery notes (for the dev and QA agents)
- The code goes in all three repos. The backend merges before the iOS app. The web has no merge order.
- **Design:** follow the design for the trash icon, its place, and the web dialog. Everything else keeps the look shipped in #17.
- **This replaces earlier scope rules.** #8 (AC37), #13 (AC108) and #17 (R14, R16, R30, AC133, AC166) rule out deleting groups, or deleting tasks on the iPhone. Update only the expectations this PRD makes impossible, keep each test's AC ID and its other checks, and list every changed test in the PR. Known ones:
  - Backend: the AC37 test in `routes_test.go`, and the AC133 tests in `edit_task_test.go` and `rename_group_test.go` (`DELETE` returns `405`, `Allow` is only `PATCH`).
  - Web: AC108 in `src/App.groups.test.tsx` and `e2e/groups.spec.ts`, AC166 in `src/App.edit.test.tsx` and `e2e/edit.spec.ts` (exact list of buttons), and any check of the × icon in `e2e/look.spec.ts`.
  - iOS: AC37 in `ScopeTests.swift` (no `DELETE` in the client) and `ScopeUITests.swift` ("Delete" is a banned word), and the UI tests that count buttons or ban "Delete" in `GroupListUITests.swift`, `GroupControlsUITests.swift` and `SearchUITests.swift`. The bans on swipe actions and `EditButton` stay.
- **Tests name their AC**, as before. AC numbers continue after AC166 (#17), so no AC ID is used twice in any repo.
- **Backend proof:** each backend AC test logs its request and response as a `qa:` line.
- **Web proof:** the Vitest and Playwright suites pass, on Chromium, Firefox and WebKit at 1280x800 and 375x667.
- **iOS proof:** each iOS UI-test AC uses the in-process stub server, which now also serves both `DELETE` endpoints, and ends with a screenshot kept with `lifetime = .keepAlways`. UI tests run on the Mac during QA.

## Success measure
- The QA report for this delivery shows every AC passing, with backend `qa:` lines, Playwright results for the web and an iOS simulator screenshot for each iOS UI test, and the QA owner approves it.
