# PRD: To-do API and iOS app

## Problem
People want their to-do list on their phone. The list should live on a server, so a later web or second app can share it.

## Goal
A person opens the iPhone app, sees their tasks, adds one and ticks one off. Each action shows on screen in under a second against a local server.

## Users
- One person managing their own tasks. No accounts, no sharing in this version.

## Requirements

### Backend: a to-do API in Go (`relay-pilot-backend`)
1. **Create:** `POST /todos` with `{"title":"Buy milk"}` returns `201` and `{"id":1,"title":"Buy milk","done":false}`. Titles are 1–200 characters after trimming. Anything else returns `400` and `{"error":"title must be 1-200 characters"}`.
2. **List:** `GET /todos` returns `200` and every task, oldest first. With no tasks it returns `[]`.
3. **Complete:** `POST /todos/{id}/complete` returns `200` and the task with `"done":true`. An unknown id returns `404` and `{"error":"not found"}`.
4. Listens on port `8090` by default; the `PORT` environment variable overrides it. Tasks are kept in memory.

### iOS app: SwiftUI (`relay-pilot-ios`)
5. **List:** on launch the app shows the tasks from the API, one row per task with its title. An open task has an empty circle; a done task has a checkmark and its title struck through.
6. **Empty state:** with no tasks, the app shows "Nothing to do. Add your first task."
7. **Add:** a text field with the placeholder "New task" and an **Add** button. Adding "Buy milk" shows it at the bottom of the list. An empty title does nothing.
8. **Complete:** tapping an open task marks it done through the API, and the row shows the checkmark.
9. **Server down:** if the API can't be reached, the app shows "Can't reach the server" instead of the list.
10. The API base URL defaults to `http://localhost:8090`. The launch environment variable `API_BASE_URL` overrides it, so UI tests can point the app at a test server.

## Acceptance examples
- `POST /todos {"title":"Buy milk"}` returns `201 {"id":1,"title":"Buy milk","done":false}`.
- `POST /todos {"title":""}` returns `400 {"error":"title must be 1-200 characters"}`.
- `POST /todos/99/complete` with no task 99 returns `404 {"error":"not found"}`.
- With the backend running and empty, the app shows "Nothing to do. Add your first task."
- Type "Buy milk" and tap **Add**: the list shows "Buy milk" with an empty circle.
- Tap "Buy milk": it shows a checkmark and a struck-through title.
- With the backend stopped, the app shows "Can't reach the server".

## Out of scope
- Delete, edit, due dates, reminders, sorting options.
- Accounts, sync, sharing, persistence across a server restart.
- App Store release, icons, dark-mode polish.

## Delivery notes (for the dev and QA agents)
- **Tests name their AC.** Every acceptance criterion has a test whose name carries the AC ID, for example `TestAC2CreateRejectsEmptyTitle` or `testAC6AddShowsTaskInList()`. A comment alone doesn't count.
- **Backend proof:** each backend AC test logs its request and response with `t.Logf("qa: POST /todos {\"title\":\"Buy milk\"} → 201 {...}")`. The QA report shows these `qa:` lines.
- **iOS proof:** each iOS UI-test AC ends with a screenshot that is kept even when the test passes:
  ```swift
  let shot = XCTAttachment(screenshot: XCUIApplication().screenshot())
  shot.lifetime = .keepAlways
  add(shot)
  ```
- **iOS project:** generate it with XcodeGen (`project.yml` committed; the `.xcodeproj` may be committed too). It has an app target, a unit-test target and a UI-test target, targeting iOS 27.2 and the iPhone 17 simulator. UI tests start the backend themselves or use a stub server, and pass its URL in `API_BASE_URL`.
- **CI:** `relay-pilot-ios` runs `ci/test.sh` on `macos-latest` if it exists. That runner's Xcode and simulators differ from the Mac's. The script installs XcodeGen with `brew` if it is missing, picks an available iPhone simulator instead of hard-coding one, and runs the unit tests. UI tests may run on the Mac only (in QA).

## Success measure
- The QA report for this delivery shows every AC passing, with an iOS simulator screenshot and backend request/response lines, and the QA owner approves it.
