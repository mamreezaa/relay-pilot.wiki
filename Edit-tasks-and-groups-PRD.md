# PRD: Edit tasks and groups

## Problem
Once a task or a group is created, its text is fixed. To fix a typo, people have to delete the task and add it again on the web. On the iPhone, and for any group, they can't fix it at all.

## Goal
A person corrects a task title or a group name in place, on the web and on the iPhone, in under 5 seconds, without losing the task's place, group or done state.

## Users
- One person managing their own tasks. No accounts, no sharing in this version.

## Requirements

### Both apps (same rules)
1. **Edit button:** every task, open or done, and every group heading has a pencil button. Its accessible name includes the text, such as "Edit Buy milk" or "Rename Groceries". "No group" tasks have no heading, so there is nothing to rename there.
2. **Edit in place:** the button replaces the text with a text field that holds the current text, selected and focused, with **Save** and **Cancel** next to it. On the iPhone, Cancel is an × button with the accessible name "Cancel".
3. **Save and cancel:** Save or Enter/Return saves. Cancel keeps the old text. On the web, Esc also cancels.
4. **One at a time:** only one task or group is in edit mode. Starting another edit drops the unsaved text of the first.
5. **Empty text:** Save is disabled while the field is empty or holds only spaces, and Enter does nothing.
6. **Task title rules:** the same as for adding a task: trimmed, 1–200 characters. A longer title is not saved and shows the app's current message under the field: "Keep it under 200 characters." on the web, "title must be 1-200 characters" on the iPhone.
7. **Group name rules:** the same as for creating a group: trimmed, 1–50 characters, unique ignoring case. Errors show under the field: "Group name must be 1-50 characters" or "A group with this name already exists". The iPhone checks these rules before it sends anything, as it does for a new group. A group may keep its own name or change only its case ("groceries" to "Groceries").
8. **After an error:** the field stays open with the typed text. The message hides the same way as for the add fields: on the web when the text becomes valid, on the iPhone on any edit.
9. **Nothing else changes:** a saved edit keeps the task's order, group and done state, and the group's place in the list. A renamed group also shows its new name in the Group picker, and stays picked if it was picked.
10. **Search:** search uses the new title as soon as it is saved. If an edited task no longer matches the active search, it is hidden until the search changes.

### Backend: edit endpoints in Go (`relay-pilot-backend`)
11. **Edit a task:** `PATCH /todos/{id}` with `{"title":"Oat milk"}` returns `200` and the updated task. A bad or missing title returns `400 {"error":"title must be 1-200 characters"}`. Only the title changes; other fields, such as `done` and `groupId`, are ignored.
12. **Rename a group:** `PATCH /groups/{id}` with `{"name":"Food"}` returns `200` and the updated group. A bad or missing name returns `400 {"error":"group name must be 1-50 characters"}`. A name used by another group, ignoring case, returns `409 {"error":"group already exists"}`.
13. An unknown or non-numeric id returns `404 {"error":"not found"}` on both endpoints, whatever the body is.
14. Any other method on `/todos/{id}` and `/groups/{id}` returns `405 {"error":"method not allowed"}`, as on the other known paths.

### Web app (`relay-pilot`)
15. Edits are saved on the device straight away, like every other change, and are the same after reopening the app. Lists saved before this change open as they are.
16. Line breaks pasted into the edit field become spaces, as in the add fields. The Delete button is hidden while a task is being edited.

### iOS app (`relay-pilot-ios`)
17. Tapping an open task still completes it. Only the pencil button starts an edit, and tapping the pencil never completes the task.
18. Save is not optimistic: the new text shows only after `200`. While the request is in flight, further taps on Save are ignored.
19. A `400` or `409` shows the API's message under the field, and the field stays open. Any other failure, including `404`, shows "Can't reach the server", as today.
20. Saving text that has not changed closes the field and sends no request.

## Acceptance examples
- `PATCH /todos/1 {"title":"  Oat milk  "}` on the open task "Buy milk" in group 1 returns `200 {"id":1,"title":"Oat milk","done":false,"groupId":1}`.
- `PATCH /todos/1 {"title":"Oat milk","done":true}` leaves the task open.
- `PATCH /todos/1 {"title":""}` returns `400 {"error":"title must be 1-200 characters"}`, and the title is unchanged.
- `PATCH /todos/99 {"title":"x"}` with no task 99 returns `404 {"error":"not found"}`.
- `PATCH /groups/1 {"name":"Food"}` returns `200 {"id":1,"name":"Food"}`.
- With groups "Groceries" (1) and "Work" (2), `PATCH /groups/1 {"name":"work"}` returns `409 {"error":"group already exists"}`, and `PATCH /groups/1 {"name":"groceries"}` returns `200`.
- Edit "Buy milk" to "Oat milk" and press Enter: "Oat milk" shows in the same place, in the same group.
- Edit a done task: it stays done and struck through.
- Change the text, then Cancel: the old text is back.
- Rename "Groceries" to "Work" when "Work" exists: "A group with this name already exists" shows, and the field still holds "Work".
- Rename "Groceries" to "Food": the heading and the Group picker both show "Food".
- Web: edit a task and reopen the app: the new title is still there.

## Out of scope
- Deleting a group, deleting a task on the iPhone, and moving a task to another group.
- Undo, edit history, and editing several items at once.
- Syncing edits between the web and the iPhone. The web still keeps its own list.
- Restyling either app.

## Delivery notes (for the dev and QA agents)
- The code goes in all three repos. The backend merges before the iOS app. The web has no merge order.
- **This replaces earlier scope rules.** #1 (R21, AC26), #8 (AC37) and #13 (R21, AC85, AC108) rule out editing titles and group names, or test that the new paths don't exist. Update only the parts of their tests that this PRD changes, and keep their other checks (no delete group, move, reorder, due dates and so on):
  - Backend: `TestAC37DeleteAndPatchTaskReturn404` in `routes_test.go`. `PATCH /todos/{id}` now works, and `DELETE /todos/{id}` becomes `405`. In `groups_test.go`, the AC85 test expects `404` for `GET` and `POST /groups/1`; both become `405`.
  - Web: the AC26 tests in `src/App.test.tsx` and `e2e/tick-delete.spec.ts` (no "edit" control), and the AC108 checks in `src/App.groups.test.tsx` and `e2e/groups.spec.ts`.
  - iOS: `ScopeTests.swift` (no `PATCH` in the client), and the UI tests that expect exactly 3 buttons or no "Rename" control.
- **Tests name their AC**, as before. AC numbers continue after AC108 (#13), so no AC ID is used twice in any repo.
- **Backend proof:** each backend AC test logs its request and response as a `qa:` line.
- **Web proof:** the Vitest and Playwright suites pass, on Chromium, Firefox and WebKit at 1280x800 and 375x667.
- **iOS proof:** each iOS UI-test AC uses the in-process stub server, which now also serves both `PATCH` endpoints, and ends with a screenshot kept with `lifetime = .keepAlways`. UI tests run on the Mac during QA.

## Success measure
- The QA report for this delivery shows every AC passing, with backend `qa:` lines, Playwright results for the web and an iOS simulator screenshot for each iOS UI test, and the QA owner approves it.
