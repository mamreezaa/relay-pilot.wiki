# Spec validation for #21

Round 2 · run: job 194 · 2026-12-20T00:13:29Z

Findings: 2 Important

Met: 73 of 75 requirements and acceptance criteria

| Requirement | Result | Where | Evidence |
|---|---|---|---|
| R1 | met | `relay-pilot/src/TaskList.tsx:45` | `Tasks and headings (GroupHeading.tsx:26; iOS TodoListView.swift:207,250) render one trash button right after the pencil, labelled Delete plus the text; it replaces the × on the web.` |
| R2 | met | `relay-pilot/src/TaskList.tsx:45` | `The trash button dispatches the delete directly with no question or undo; iOS calls model.deleteTodo on the tap.` |
| R3 | met | `relay-pilot/src/useGroupDelete.ts:36` | `A group with 0 tasks is deleted at once without opening the question; iOS requestGroupDelete does the same (TodoListModel.swift:210).` |
| R4 | met | `relay-pilot/src/DeleteDialog.tsx:53` | `The question has the specified title, singular/plural text, Cancel then red Delete group; confirming deletes the group and all its tasks. iOS uses the same copy in an alert.` |
| R5 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:209` | `The number comes from the full loaded list with no request; the web counts from all tasks, not the filtered list (useGroupDelete.ts:35).` |
| R6 | met | `relay-pilot/src/useGroupDelete.ts:42` | `cancel() only clears the question and sets the focus target; iOS cancelGroupDelete only clears the question.` |
| R7 | met | `relay-pilot/src/App.tsx:76` | `The group is removed from the picker options and a picked deleted group resets to No group; iOS sets selectedGroupID to nil (TodoListModel.swift:240).` |
| R8 | met | `relay-pilot/src/App.tsx:78` | `An edit is dropped only when its task is in the deleted group; edited items render the form instead of the pencil and trash. iOS does this in closeEditOfDeletedItem.` |
| R9 | met | `relay-pilot/src/grouping.ts:24` | `listContent picks the empty, no-match or list view from the remaining items, empty groups keep their text, and deletes only filter so order is kept; iOS TodoGrouping does the same.` |
| R10 | met | `relay-pilot-backend/store.go:183` | `The group leaves the list that the duplicate check reads, so its name is free; web and iOS also check against their remaining groups.` |
| R11 | met | `relay-pilot-backend/server.go:145` | `The route calls store.deleteTodo through byID, which answers 200 with the deleted task.` |
| R12 | met | `relay-pilot-backend/store.go:175` | `The group and its tasks are removed under one lock; add() checks the group under the same lock, so no task outlives its group.` |
| R13 | met | `relay-pilot-backend/server.go:80` | `byID answers 404 not found for a non-numeric id or an id the store does not find, and never reads the body; both DELETE routes use it.` |
| R14 | met | `relay-pilot-backend/store.go:50` | `nextID and nextGroupID only go up, and neither delete method touches them.` |
| R15 | met | `relay-pilot-backend/server.go:202` | `The fallbacks on /todos/{id} and /groups/{id} answer the JSON 405 with Allow: DELETE, PATCH.` |
| R16 | met | `relay-pilot/src/App.tsx:28` | `Effects write the changed tasks and groups to the same two keys right after the delete; storage.ts is unchanged.` |
| R17 | met | `relay-pilot/src/DeleteDialog.tsx:23` | `The alertdialog focuses Cancel, cycles Tab between its buttons, cancels on Esc, ignores repeated Enter and presses behind it; focus then returns to the trash button.` |
| R18 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:251` | `Only the trash button calls delete; the row tap area lies behind the buttons, and no swipeActions, onDelete or EditButton exists in the app.` |
| R19 | met | `relay-pilot-ios/TodoApp/GroupQuestionAlert.swift:13` | `Uses the SwiftUI alert with a cancel-role and a destructive-role button and no custom styling.` |
| R20 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:320` | `Items are removed only after the 200; busy checks block the item, its group and tasks while requests run, other items still work, and nothing is loaded again.` |
| R21 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:193` | `Any error from the delete sets serverDown; APIClient maps any non-200 status, an unreadable body or another id to an error (APIClient.swift:117-148).` |
| R22 | met | `relay-pilot/src/TrashButton.tsx:37` | `The trash button shares the 44x44 icon-button style and #5F5F66 colour with the pencil, has the 18x18 outline icon, and sits next to the pencil without a gap.` |
| R23 | met | `relay-pilot/src/App.css:364` | `A fixed, scrollable dim layer puts the white card 240px from the top, at most 440px wide and 327px at 375px; both buttons can be scrolled to.` |
| R24 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:250` | `IconButton with symbol trash is the last control in rows and headings, at least 44x44 in #5F5F66, with the pencil directly left of it.` |
| R25 | met | `relay-pilot-ios/README.md:84` | `All three repos hold code, the README and script check the backend-before-iOS order, and the web source has no network call. The merges to main are not done yet, so the real order is still to be confirmed.` |
| R26 | met | `relay-pilot-ios/TodoAppTests/TestConventionTests.swift:259` | `New tests name ACs from 167 on, backend AC tests log qa: lines, Playwright has 6 projects, and the iOS UI tests use the stub with both DELETE routes and keep screenshots.` |
| R27 | not met · Important | `relay-pilot-backend/main_test.go:28` | `TestAC17 and five TestSecurity tests (security_test.go:429-667) now expect 127.0.0.1:<port> instead of :<port>; nothing in this PRD made the old address impossible, so more than the allowed expectations changed.` |
| R28 | met | `relay-pilot-backend/README.md:70` | `The backend README shows both DELETE calls; the web and iOS READMEs describe the trash button and question, and iOS adds the AC208 check and UI-test ACs.` |
| R29 | met | `relay-pilot/src/App.tsx:96` | `The header is plain text without a logo, and no undo, restore, bulk delete, clear-done, move or sync control or code was added in any repo.` |
| AC167 | met | `relay-pilot/src/GroupHeading.tsx:26` | `Each heading and each task (TaskList.tsx:45) has one trash button directly after its pencil, named Delete plus its text; iOS does the same at TodoListView.swift:207 and 250.` |
| AC168 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:186` | `One tap sends one DELETE /todos/{id} for an open or done task with no question and removes it on 200; the web dispatches delete on one click.` |
| AC169 | met | `relay-pilot/src/useGroupDelete.ts:36` | `An empty group is deleted with no question and the task list is not touched (App.tsx:74); iOS deletes it directly at TodoListModel.swift:210.` |
| AC170 | met | `relay-pilot/src/App.tsx:74` | `The group and its open and done tasks are removed only after Delete group is pressed; until then the list stays behind the dialog. iOS does it in confirmGroupDelete.` |
| AC171 | met | `relay-pilot/src/DeleteDialog.tsx:55` | `A count of 1 gives "Its 1 task will be deleted too. This can't be undone."; iOS Copy.deleteGroupText has the same rule.` |
| AC172 | met | `relay-pilot/src/useGroupDelete.ts:35` | `The count uses all tasks and ignores the search, and the delete removes the hidden ones too; iOS counts the loaded list and sends no GET.` |
| AC173 | met | `relay-pilot/src/useGroupDelete.ts:40` | `Cancel changes no task or group state, so nothing is written to storage; on iOS cancelGroupDelete sends no request.` |
| AC174 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:240` | `The choice resets to No group only when the deleted group was picked, and the picker lists the remaining groups; the web does it at App.tsx:76.` |
| AC175 | met | `relay-pilot/src/TaskList.tsx:39` | `The edited task or group (GroupHeading.tsx:20) shows the edit form instead of its pencil and trash, others keep theirs; iOS shows EditLine instead.` |
| AC176 | met | `relay-pilot/src/App.tsx:78` | `The edit is dropped only for a task in the deleted group, so other deletes and Cancel keep the open text; iOS closes only an edit whose item is gone.` |
| AC177 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:333` | `After the group delete the edit of one of its tasks is closed and its text dropped; the web calls editing.drop() at App.tsx:78.` |
| AC178 | met | `relay-pilot/src/App.tsx:169` | `Deleting the last task leaves the groups alone, so the heading stays with the empty-group text; iOS shows the same text at TodoListView.swift:51.` |
| AC179 | met | `relay-pilot/src/App.tsx:157` | `With no tasks and no groups left the empty state shows; iOS TodoGrouping returns .empty in the same case.` |
| AC180 | met | `relay-pilot/src/grouping.ts:27` | `A running search with no visible remaining task shows the no-match text, and clearing it shows the rest; iOS returns .noMatch.` |
| AC181 | met | `relay-pilot-backend/store.go:124` | `The name check reads only existing groups, so POST /groups after the delete gives 201; web and iOS check their remaining groups and add the new one last.` |
| AC182 | met | `relay-pilot-backend/store.go:111` | `Removes the task in place, keeping the order, and returns it with 200; list() returns a non-nil slice, so an empty list is [].` |
| AC183 | met | `relay-pilot-backend/store.go:184` | `Removes the group and every task with its groupId, open or done, returns the group with 200, and leaves other tasks alone.` |
| AC184 | met | `relay-pilot-backend/store.go:47` | `add() checks the group and inserts under the same mutex that deleteGroup holds for both removals, so a POST gives 201 or 400 and no task of group 1 remains.` |
| AC185 | met | `relay-pilot-backend/server.go:85` | `An id that is not a number or not found, also after an earlier delete, gives 404 {"error":"not found"} and changes nothing, for tasks and groups.` |
| AC186 | met | `relay-pilot-backend/server.go:78` | `The handler uses only the path id and never reads the request body, so not json or {"id":2} has no effect.` |
| AC187 | met | `relay-pilot-backend/store.go:128` | `New ids come from counters that deletes never lower, so the next task is 4 and the next group is 3 in the example.` |
| AC188 | met | `relay-pilot-backend/server.go:205` | `GET, POST and PUT on both item paths, also with abc, reach a fallback with the JSON 405 and Allow: DELETE, PATCH; DELETE /todos keeps GET, HEAD, POST.` |
| AC189 | met | `relay-pilot/src/App.tsx:33` | `The filtered tasks and groups are written as before to todo-list.v1 and todo-list.groups.v1, and no other key is used.` |
| AC190 | met | `relay-pilot/src/DeleteDialog.tsx:19` | `Cancel takes the focus on open, Tab and Shift+Tab switch between the two buttons, and main is inert while the dialog is open (App.tsx:95).` |
| AC191 | met | `relay-pilot/src/useGroupDelete.ts:31` | `Cancel and Esc close the dialog and focus the trash button of the group; a press on the dimmed layer is prevented and closes nothing (DeleteDialog.tsx:45).` |
| AC192 | met | `relay-pilot/src/DeleteDialog.tsx:31` | `A repeated Enter is prevented in the dialog, so a held key answers nothing; a new Enter on Cancel closes it. TrashButton ignores repeats too.` |
| AC193 | met | `relay-pilot/src/DeleteDialog.tsx:48` | `One alertdialog is labelled by its title and described by its text through aria-labelledby and aria-describedby.` |
| AC194 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:260` | `The complete tap area is behind the buttons, so the trash tap sends only DELETE; the app declares no swipe action.` |
| AC195 | met | `relay-pilot-ios/TodoApp/GroupQuestionAlert.swift:17` | `A system alert shows the title, the text and exactly Cancel (cancel role) and Delete group (destructive role).` |
| AC196 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:190` | `The id is marked before the request; further trash, row and pencil taps are ignored, the task goes only after 200, and the view shows no waiting sign.` |
| AC197 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:236` | `After the 200 of one DELETE /groups/{id}, the group and its tasks are removed locally; no GET or task DELETE is sent.` |
| AC198 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:308` | `Tasks of a group in deletion, and the group itself, are blocked for complete, pencil, save and trash; other tasks can still be deleted.` |
| AC199 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:323` | `isBusy blocks the trash of the task and of its group while a complete or title save runs; after the answer it works again.` |
| AC200 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:122` | `A late 201 for a deleted group is not added to the list; a 400 message goes to addError, shown under the task field.` |
| AC201 | met | `relay-pilot-ios/TodoApp/APIClient.swift:121` | `404, 500, a timeout, an unreadable body or another id all throw, and the model replaces the screen with only the server-down text, for tasks and groups.` |
| AC202 | met | `relay-pilot/src/App.css:240` | `The button is 44x44 in #5F5F66 with a centred 18x18 icon, stroke 2 and the stated path; the heading has a 4px margin before the pencil, and the × path is gone.` |
| AC203 | met | `relay-pilot/src/App.css:369` | `The card, layer, text and button styles match the stated sizes and colours: 440px, 240px from the top, 16px corners, 24px padding, 44px buttons with an 8px gap.` |
| AC204 | met | `relay-pilot/src/App.css:380` | `At 375px the layer padding leaves 327px, both buttons fit on one line, and overflow-wrap: anywhere wraps a 50 x W title inside the card.` |
| AC205 | met | `relay-pilot/src/App.css:358` | `The layer is fixed to the window, so the page scroll does not move the dialog, and overflow: auto lets both buttons be scrolled into view at 375x300.` |
| AC206 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:210` | `The trash is the last 44x44 button, 16+4 from the screen edge, with the pencil touching it in the same #5F5F66; row 48 and heading 44 minimum heights are unchanged.` |
| AC207 | met | `relay-pilot-ios/TodoApp/EditLine.swift:57` | `The buttons keep at least 44x44 beside a text that wraps in the remaining width, so they stay inside the window and off the text.` |
| AC208 | met | `relay-pilot-ios/ci/check_merge_order.py:70` | `The script exits 0 only when the backend merged first, and the web AC105 test is unchanged. The merges to main are still to come, so the real PR data must be checked then.` |
| AC209 | met | `relay-pilot-backend/qa_test.go:51` | `doRequest logs the exact qa: line for DELETE /groups/1; Playwright defines the 6 projects and every new iOS UI test is testAC167 or higher with a screenshot. Judged by reading, not by running.` |
| AC210 | not met · Important | `relay-pilot-backend/main_test.go:37` | `Web AC166 and the PR lists are right, but PR #20 changed the address in TestAC17 and five TestSecurity tests because the server now listens on 127.0.0.1 only; this spec did not make those expectations impossible.` |
| AC211 | met | `relay-pilot-ios/README.md:11` | `The iOS README describes the trash button, the question, AC208 and the new UI-test ACs; the web README has a Deleting section and the backend README shows both curl DELETE calls.` |
| AC212 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:207` | `The rows and headings add only the trash button, so the buttons are exactly the listed ones; no undo, restore or swipe control exists and the web title has no logo.` |

| Severity | Source | Where | Requirement | Finding |
|---|---|---|---|---|
| Important | `spec validation` | `relay-pilot-backend/main_test.go:28` | `R27` | `TestAC17 and five TestSecurity tests (security_test.go:429-667) now expect 127.0.0.1:<port> instead of :<port>; nothing in this PRD made the old address impossible, so more than the allowed expectations changed.` |
| Important | `spec validation` | `relay-pilot-backend/main_test.go:37` | `AC210` | `Web AC166 and the PR lists are right, but PR #20 changed the address in TestAC17 and five TestSecurity tests because the server now listens on 127.0.0.1 only; this spec did not make those expectations impossible.` |
