# Spec validation for #21

Round 1 · run: job 189 · 2026-12-20T00:03:41Z

Findings: none

Met: 75 of 75 requirements and acceptance criteria

| Requirement | Result | Where | Evidence |
|---|---|---|---|
| R1 | met | `relay-pilot/src/TaskList.tsx:45` | `Every task row and group heading renders one TrashButton named 'Delete <text>' right after its pencil; the web × is gone and iOS does the same in TodoListView.swift:207 and :250.` |
| R2 | met | `relay-pilot/src/TaskList.tsx:45` | `One click dispatches the delete of an open or done task with no question; iOS calls deleteTodo directly from the trash tap.` |
| R3 | met | `relay-pilot/src/useGroupDelete.ts:36` | `A group whose task count is 0 is deleted at once without a question; iOS does the same in requestGroupDelete.` |
| R4 | met | `relay-pilot/src/DeleteDialog.tsx:53` | `The dialog shows the stated title, singular or plural text, then Cancel and the red Delete group, which removes the group with all its tasks; iOS uses the same wording in its alert.` |
| R5 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:209` | `The count comes from all loaded tasks of the group, not the filtered list, and no request is sent; the web counts from the full task list too (useGroupDelete.ts:35).` |
| R6 | met | `relay-pilot/src/useGroupDelete.ts:40` | `Cancel only clears the question and returns the focus; on iOS cancelGroupDelete only clears the question.` |
| R7 | met | `relay-pilot/src/App.tsx:76` | `The picker lists only existing groups and the picked id is reset when that group is deleted; iOS resets selectedGroupID in TodoListModel.swift:240.` |
| R8 | met | `relay-pilot/src/App.tsx:78` | `The edited item renders only the edit form, other deletes leave the edit alone, and deleting the edited task's group drops the edit; iOS uses closeEditOfDeletedItem.` |
| R9 | met | `relay-pilot/src/grouping.ts:24` | `Empty, no-match and empty-group texts come from the remaining tasks and groups, and deletes only filter the arrays so the order stays; iOS groups the same way.` |
| R10 | met | `relay-pilot-backend/store.go:183` | `The deleted group leaves the list the name check reads, so its name can be used again; web and iOS check new names against their remaining groups.` |
| R11 | met | `relay-pilot-backend/server.go:145` | `DELETE /todos/{id} removes the task and answers 200 with it.` |
| R12 | met | `relay-pilot-backend/store.go:175` | `deleteGroup removes the group and every task in it under one lock and returns the group, which the handler answers with 200.` |
| R13 | met | `relay-pilot-backend/server.go:78` | `byID answers 404 {"error":"not found"} for a non-numeric, unknown or deleted id on both endpoints and never reads the body.` |
| R14 | met | `relay-pilot-backend/store.go:50` | `Ids come from counters that only go up, and neither delete method touches them.` |
| R15 | met | `relay-pilot-backend/server.go:202` | `The fallbacks on /todos/{id} and /groups/{id} answer the JSON 405 with Allow: DELETE, PATCH.` |
| R16 | met | `relay-pilot/src/App.tsx:26` | `Effects write the changed tasks and groups to the same two localStorage keys right after the delete, in the unchanged format.` |
| R17 | met | `relay-pilot/src/DeleteDialog.tsx:45` | `Hand-built alertdialog: focus starts on Cancel, Tab stays inside, Esc cancels, focus returns to the trash, page behind is inert, presses on the layer do nothing and a repeated Enter is ignored.` |
| R18 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:250` | `Only the trash button calls a delete; the sources have no swipe action, and the button is its own control, so its tap does not reach the row's complete gesture.` |
| R19 | met | `relay-pilot-ios/TodoApp/GroupQuestionAlert.swift:13` | `The question is a SwiftUI system alert with a button of role cancel and one of role destructive.` |
| R20 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:186` | `Items go only after the 200, busy checks block taps on the item, its group's tasks and the trash during a complete or save, and a group delete edits the local lists without loading them again.` |
| R21 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:242` | `Every error of a delete sets server-down, and APIClient.sendForSameItem treats 404, an unreadable 200 body and another id as unreachable.` |
| R22 | met | `relay-pilot/src/App.css:240` | `The trash is a 44x44 icon-button with an 18x18 outline icon in #5F5F66, next to the pencil with no gap on tasks and headings.` |
| R23 | met | `relay-pilot/src/App.css:358` | `A fixed dimmed layer with 240px top and 24px side padding holds a white card of at most 440px; the layer scrolls in a low window and both buttons fit one line at 375px.` |
| R24 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:250` | `The symbol trash is an IconButton of at least 44x44 in #5F5F66 placed last in rows and headings, 20 from the right screen edge, with the pencil left of it.` |
| R25 | met | `relay-pilot/tests/repo.test.ts:82` | `All three repos carry code and the web sources make no network call; the script in the iOS repo checks the merge order, which can only be confirmed once the feature branches reach main.` |
| R26 | met | `relay-pilot-ios/TodoAppTests/TestConventionTests.swift:255` | `New tests name ACs from 167, backend tests log qa: lines, Playwright has the 6 projects, and iOS UI tests use the stub server with both DELETE routes and keep screenshots.` |
| R27 | met | `relay-pilot/e2e/edit.spec.ts:660` | `Signed-off tests change only in the expectations the delete makes impossible, keep their AC IDs, and are listed in the descriptions of PRs web #23, backend #19 and iOS #18.` |
| R28 | met | `relay-pilot-ios/README.md:11` | `The iOS README describes the trash, the question, AC208 and the new UI-test ACs; the web README has a Deleting section and the backend README both DELETE calls.` |
| R29 | met | `relay-pilot/src/TrashButton.tsx:17` | `Only the trash button and the question were added; the diffs of all three repos hold no undo, restore, bulk delete, move, sync or logo.` |
| AC167 | met | `relay-pilot/src/GroupHeading.tsx:26` | `Each heading and each task (TaskList.tsx:45) has one trash right after its pencil, named 'Delete <text>'; iOS builds the same order in TodoListView.swift.` |
| AC168 | met | `relay-pilot/src/TaskList.tsx:45` | `A click deletes the open or done task with no question; on iOS deleteTodo sends one DELETE /todos/{id} per task.` |
| AC169 | met | `relay-pilot/src/useGroupDelete.ts:36` | `With 0 tasks the group is deleted at once and the tasks are not touched; iOS sends the DELETE straight away in requestGroupDelete.` |
| AC170 | met | `relay-pilot/src/useGroupDelete.ts:46` | `The question opens with the stated texts over the still visible list, and only Delete group removes the group and its open and done tasks; iOS deletes only in confirmGroupDelete.` |
| AC171 | met | `relay-pilot/src/DeleteDialog.tsx:55` | `A count of 1 gives "Its 1 task will be deleted too. This can't be undone."; iOS builds the same text in Copy.swift:29.` |
| AC172 | met | `relay-pilot/src/useGroupDelete.ts:35` | `The count and the delete use all tasks of the group whatever the search is; iOS counts the loaded list, so there is no second GET /todos.` |
| AC173 | met | `relay-pilot/src/useGroupDelete.ts:40` | `Cancel changes neither tasks nor groups, so nothing is written to storage; on iOS it only clears the question and sends no DELETE.` |
| AC174 | met | `relay-pilot/src/App.tsx:76` | `Deleting the picked group resets the picker to 'No group' and another pick stays; iOS does this in TodoListModel.swift:240 and lists only the remaining groups.` |
| AC175 | met | `relay-pilot/src/TaskList.tsx:39` | `The edited task or group shows only the edit form, without pencil and trash, while all other items keep theirs; iOS swaps in EditLine the same way.` |
| AC176 | met | `relay-pilot/src/App.tsx:78` | `The edit is dropped only when its own task is in the deleted group, so deleting another task, an empty group or pressing Cancel keeps 'Oat milk'.` |
| AC177 | met | `relay-pilot/src/App.tsx:78` | `Deleting the group of the edited task drops the edit and its text, and a new edit starts with that item's own text; iOS closes it in closeEditOfDeletedItem.` |
| AC178 | met | `relay-pilot/src/App.tsx:168` | `A group without tasks stays and shows 'No tasks in this group.'; iOS shows the same text through emptyText.` |
| AC179 | met | `relay-pilot/src/grouping.ts:24` | `With no tasks and no groups left the content is empty and 'Nothing to do. Add your first task.' shows; iOS TodoGrouping does the same.` |
| AC180 | met | `relay-pilot/src/grouping.ts:27` | `During a search with no remaining match the content is no-match, and clearing the search shows the rest; iOS returns noMatch in the same cases.` |
| AC181 | met | `relay-pilot-backend/store.go:183` | `After DELETE /groups/1 the name check no longer finds the group, so POST /groups answers 201; web and iOS check only their remaining groups and add the new one last.` |
| AC182 | met | `relay-pilot-backend/store.go:106` | `deleteTodo removes and returns the task and keeps the others in order; an empty list is encoded as [].` |
| AC183 | met | `relay-pilot-backend/store.go:184` | `deleteGroup removes the group and all tasks with its id, open or done, and the handler answers 200 with the group.` |
| AC184 | met | `relay-pilot-backend/store.go:176` | `Group and tasks go under the same lock that add, list and listGroups take, so a POST gets 201 or 400 and no later list shows a task of the deleted group.` |
| AC185 | met | `relay-pilot-backend/server.go:80` | `A non-numeric id fails Atoi and an unknown or already deleted id is not found by the store; each answers 404 {"error":"not found"} and changes nothing.` |
| AC186 | met | `relay-pilot-backend/server.go:78` | `byID uses only the path id and never reads the body, so 'not json' or {"id":2} has no effect.` |
| AC187 | met | `relay-pilot-backend/store.go:128` | `nextGroupID and nextID (line 50) are only increased on create and never changed by a delete, so the next ids are 3 and 4 as in the example.` |
| AC188 | met | `relay-pilot-backend/server.go:206` | `Other methods on one task or group, also with id abc, answer the JSON 405 with Allow: DELETE, PATCH; /todos keeps GET, HEAD, POST.` |
| AC189 | met | `relay-pilot/src/App.tsx:74` | `A delete filters the arrays without changing the entries left and saves them under the two existing keys, so a reload shows the same state.` |
| AC190 | met | `relay-pilot/src/DeleteDialog.tsx:18` | `The dialog focuses Cancel when it mounts and moves Tab and Shift+Tab by hand between its two buttons, with main inert behind it.` |
| AC191 | met | `relay-pilot/src/useGroupDelete.ts:28` | `Cancel and Esc close the question and the focus returns to the group's trash after the commit; a press on the dimmed layer is prevented and has no click action.` |
| AC192 | met | `relay-pilot/src/DeleteDialog.tsx:31` | `A repeated Enter keydown is prevented inside the dialog, and on the trash button, so a held key answers nothing; a fresh Enter presses Cancel.` |
| AC193 | met | `relay-pilot/src/DeleteDialog.tsx:48` | `One element has the role alertdialog, labelled by the title and described by the text.` |
| AC194 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:250` | `The trash is a borderless button that only calls deleteTodo, and no swipe action exists, so a swipe shows nothing and a trash tap sends no complete.` |
| AC195 | met | `relay-pilot-ios/TodoApp/GroupQuestionAlert.swift:14` | `The alert has the stated title and text and exactly Cancel (role cancel) and Delete group (role destructive).` |
| AC196 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:190` | `The id is marked as being deleted before the request, which blocks more trash taps, complete and pencil, and the task is removed only after the 200 with nothing new on screen.` |
| AC197 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:236` | `After the 200 the group and its tasks are removed from the local lists; lists are loaded only once, at launch.` |
| AC198 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:308` | `isBeingDeleted also covers the tasks of a group being deleted, so row, pencil, trash and rename do nothing, while 'Call mom' can still be deleted.` |
| AC199 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:320` | `isBusy is true during a complete or save of the item or of a task in the group, so the trash sends nothing and opens no question until the answer.` |
| AC200 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:122` | `A late Add whose groupId was deleted is not added to the list, and a 400 shows the server's 'group not found' under the task field.` |
| AC201 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:200` | `Any thrown error sets server-down, which replaces the whole screen and closes the question; the client throws for 404, 500, timeout, an unreadable body and another id.` |
| AC202 | met | `relay-pilot/src/TrashButton.tsx:37` | `The icon has the stated path, 18x18 size, stroke width 2 and #5F5F66 in a 44x44 button; no gap to the pencil, 4px after the group name, and the × path is gone.` |
| AC203 | met | `relay-pilot/src/App.css:369` | `Card, layer, texts and buttons carry the stated sizes, colours, corners and gaps, with Delete group at the right inner edge and Cancel 8px to its left.` |
| AC204 | met | `relay-pilot/src/App.css:364` | `24px side padding gives a 327px card at 375px, both buttons fit on one line, and overflow-wrap: anywhere wraps a name of 50 x 'W' inside the dialog.` |
| AC205 | met | `relay-pilot/src/App.css:359` | `The layer is fixed to the window, so the dialog is 240px from its top at any scroll position, and overflow: auto lets both buttons be reached at 375x300.` |
| AC206 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:256` | `The 16 list margin and 4 button margin put the 44x44 trash 20 from the right edge, the pencil ends where it starts, both are #5F5F66, and row and heading heights stay 48 and 44.` |
| AC207 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:243` | `The text takes the remaining width and wraps, while both buttons keep at least 44x44 beside it, so they stay inside the window and apart at large text sizes.` |
| AC208 | met | `relay-pilot-ios/ci/check_merge_order.py:70` | `The script exits 0 when the backend PR merged before the iOS PR, and the web AC105 test is unchanged; the real order is still to be confirmed, as no #21 PR to main exists yet.` |
| AC209 | met | `relay-pilot-backend/delete_group_test.go:17` | `The AC183 test logs the stated qa: line, Playwright defines the 6 projects, and the new iOS UI tests are named testAC167 or higher with a screenshot; read in code, suites not run here.` |
| AC210 | met | `relay-pilot/e2e/edit.spec.ts:660` | `AC166 expects exactly the five stated buttons, the other signed-off tests keep their IDs, and each slice PR description lists its changed tests.` |
| AC211 | met | `relay-pilot-backend/README.md:44` | `The backend README has both curl DELETE calls, the web and iOS READMEs describe the trash and the question, and the iOS one lists AC208 and the new UI-test ACs.` |
| AC212 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:207` | `Only the two trash buttons join the existing controls; no swipe, undo or restore control exists in either app, and the web title is plain 'To-do' without a logo.` |

No findings.
