# Spec validation for #21

Round 3 · run: job 199 · 2026-12-20T00:28:32Z

Findings: none

Met: 75 of 75 requirements and acceptance criteria

| Requirement | Result | Where | Evidence |
|---|---|---|---|
| R1 | met | `relay-pilot/src/TaskList.tsx:45` | `Web tasks and headings render TrashButton right after PencilButton, named 'Delete <text>' and replacing the ×; iOS rows and headings do the same with IconButton 'trash'.` |
| R2 | met | `relay-pilot/src/TaskList.tsx:45` | `One click dispatches 'delete' for an open or done task with no question; on iOS one tap calls deleteTodo. Neither app has an undo.` |
| R3 | met | `relay-pilot/src/useGroupDelete.ts:36` | `A group with count 0 is deleted at once without a question; iOS requestGroupDelete does the same when taskCount is 0.` |
| R4 | met | `relay-pilot/src/DeleteDialog.tsx:53` | `Title, singular/plural text and the buttons Cancel, then red Delete group match the spec; confirming removes the group and all its tasks. iOS uses the same copy in an alert.` |
| R5 | met | `relay-pilot/src/useGroupDelete.ts:35` | `The count comes from all tasks, not the filtered list; iOS counts the loaded todos in the model and sends no request.` |
| R6 | met | `relay-pilot/src/useGroupDelete.ts:40` | `Cancel only clears the question and returns the focus, with no dispatch or storage write; iOS cancelGroupDelete only clears the open question.` |
| R7 | met | `relay-pilot/src/App.tsx:76` | `The group leaves the options and a picked deleted group resets the picker to '' (No group); iOS sets selectedGroupID to nil.` |
| R8 | met | `relay-pilot/src/App.tsx:78` | `Pencil and trash are not rendered for the edited item, and the edit is dropped only when its task is in the deleted group; iOS does this with closeEditOfDeletedItem.` |
| R9 | met | `relay-pilot/src/grouping.ts:24` | `After deletes listContent still yields the empty, no-match and empty-group texts, and filtering keeps the order; iOS TodoGrouping and removeAll behave the same.` |
| R10 | met | `relay-pilot-backend/store.go:183` | `The deleted group leaves s.groups, so addGroup no longer finds its name; the web and iOS name checks also use only the remaining groups.` |
| R11 | met | `relay-pilot-backend/server.go:165` | `DELETE /todos/{id} runs store.deleteTodo through byID and answers 200 with the deleted task.` |
| R12 | met | `relay-pilot-backend/store.go:184` | `deleteGroup removes the group and every task with its groupId under one held mutex and returns the group with 200.` |
| R13 | met | `relay-pilot-backend/server.go:80` | `byID answers 404 {"error":"not found"} for a non-numeric, unknown or already deleted id on both DELETE routes and never reads the body.` |
| R14 | met | `relay-pilot-backend/store.go:50` | `The delete methods never touch nextID or nextGroupID, which only go up, so ids are not used again.` |
| R15 | met | `relay-pilot-backend/server.go:222` | `The fallbacks for /todos/{id} and /groups/{id} set Allow to 'DELETE, PATCH' and answer 405 {"error":"method not allowed"}.` |
| R16 | met | `relay-pilot/src/App.tsx:26` | `Effects save the changed tasks and groups right after a delete under the same two keys; storage.ts and its format are unchanged.` |
| R17 | met | `relay-pilot/src/DeleteDialog.tsx:22` | `alertdialog with name and description, focus on Cancel, manual Tab circle, Esc cancels, presses behind are ignored and a repeated Enter is blocked; focus returns to the trash.` |
| R18 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:250` | `The trash is its own borderless button that calls deleteTodo only; no swipeActions, onDelete or EditButton exists in the app sources.` |
| R19 | met | `relay-pilot-ios/TodoApp/GroupQuestionAlert.swift:13` | `Uses the standard SwiftUI .alert with a .cancel button and a .destructive button and no custom styling.` |
| R20 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:320` | `Items are removed only after the 200; isBusy/isBeingDeleted block taps on the item, its group and its tasks, other items work, and the lists are not loaded again.` |
| R21 | met | `relay-pilot-ios/TodoApp/APIClient.swift:117` | `Deletes have no rejected statuses, so any non-200, unreadable body or other id throws serverUnreachable and the model shows serverDown.` |
| R22 | met | `relay-pilot/src/App.css:240` | `.icon-button is 44x44px in #5F5F66 with an 18px outline svg; pencil and trash stand side by side with no gap on tasks and headings.` |
| R23 | met | `relay-pilot/src/App.css:358` | `A fixed dimmed layer with 240px top and 24px side padding holds a white card of at most 440px (327px at 375px); the layer scrolls in a low window.` |
| R24 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:207` | `IconButton 'trash' in #5F5F66 with at least 44x44 is the last item of each row and heading, 20 from the screen edge, and the pencil is left of it.` |
| R25 | met | `relay-pilot-ios/README.md:84` | `All three repos carry their part and the merge-order check for #21 is documented; the web app makes no network call. The release PRs are not merged yet, so QA confirms the real order.` |
| R26 | met | `relay-pilot-ios/TodoAppTests/TestConventionTests.swift:255` | `New tests in all repos name an AC from 167 on (AC37 keeps its own), backend tests log qa: lines, Playwright has 6 projects, and iOS UI tests use the stub and keep screenshots.` |
| R27 | met | `relay-pilot/e2e/edit.spec.ts:660` | `Only expectations made impossible by the trash buttons and DELETE changed in the three repos; AC IDs stay and the slice PRs list the changed tests.` |
| R28 | met | `relay-pilot-ios/README.md:104` | `The iOS README covers the trash, question, AC208 and UI-test ACs; the backend README has both DELETE calls and the web README has a 'Deleting' section.` |
| R29 | met | `relay-pilot/src/App.tsx:93` | `The delivery adds only trash buttons and the question; no undo, restore, multi-delete, move, sync or logo exists in either app.` |
| AC167 | met | `relay-pilot/src/GroupHeading.tsx:26` | `Each task and heading renders exactly one trash button directly after its pencil, named 'Delete <text>'; iOS does the same in TodoListView.swift.` |
| AC168 | met | `relay-pilot/src/tasks.ts:46` | `'delete' removes the open or done task at once with no question; iOS sends one DELETE /todos/{id} per tap and removes the task on the 200.` |
| AC169 | met | `relay-pilot/src/App.tsx:74` | `An empty group is removed without a question and without touching the task list; iOS deletes it directly when taskCount is 0.` |
| AC170 | met | `relay-pilot/src/App.tsx:71` | `Only confirming the question runs deleteGroup, which removes 'Groceries' and its open and done tasks and leaves 'Call mom' and 'Home'; iOS does so after the alert and the 200.` |
| AC171 | met | `relay-pilot/src/DeleteDialog.tsx:55` | `Count 1 gives "Its 1 task will be deleted too. This can't be undone."; iOS Copy.deleteGroupText does the same.` |
| AC172 | met | `relay-pilot/src/useGroupDelete.ts:35` | `The count uses the unfiltered tasks, so a search for 'milk' still says 3, and the delete takes the hidden tasks too; iOS counts the loaded list with no second GET.` |
| AC173 | met | `relay-pilot/src/useGroupDelete.ts:40` | `Cancel changes neither tasks nor groups, so nothing is written to storage; iOS only clears the question and sends no DELETE.` |
| AC174 | met | `relay-pilot/src/App.tsx:76` | `The picker resets only if the deleted group was picked, and its options come from the remaining groups; iOS does this at TodoListModel.swift:240.` |
| AC175 | met | `relay-pilot/src/TaskList.tsx:39` | `The edited row or heading renders EditForm instead of text, pencil and trash, while the other items keep theirs; iOS swaps in EditLine.` |
| AC176 | met | `relay-pilot/src/App.tsx:78` | `Deleting another task, an empty group, or cancelling the question leaves the edit state with 'Oat milk' untouched; iOS closes an edit only if its item is gone.` |
| AC177 | met | `relay-pilot/src/useItemEdit.ts:72` | `deleteGroup calls drop() when the edited task is in the group, so the field closes and the text is lost; iOS closes the edit when the 200 arrives.` |
| AC178 | met | `relay-pilot/src/App.tsx:169` | `A task delete leaves the groups alone, so the heading 'Work' stays with 'No tasks in this group.' under it; iOS shows emptyText.` |
| AC179 | met | `relay-pilot/src/App.tsx:157` | `With no tasks and no groups left listContent is 'empty' and 'Nothing to do. Add your first task.' shows; iOS shows the same text.` |
| AC180 | met | `relay-pilot/src/grouping.ts:27` | `While searching, no visible task gives 'No tasks match your search.' after a task or group delete; iOS TodoGrouping returns noMatch the same way.` |
| AC181 | met | `relay-pilot/src/App.tsx:75` | `The deleted group is gone from the list the name check uses, so 'groceries' is created last; the backend POST /groups with the old name returns 201.` |
| AC182 | met | `relay-pilot-backend/store.go:111` | `deleteTodo cuts out the one task in place and returns it as {"id":1,"title":"Buy milk","done":false,"groupId":1}; the order stays and an empty list is [].` |
| AC183 | met | `relay-pilot-backend/store.go:184` | `deleteGroup removes open and done tasks with that groupId, keeps ungrouped ones, and answers 200 {"id":1,"name":"Groceries"}.` |
| AC184 | met | `relay-pilot-backend/store.go:176` | `The delete of group and tasks, and the group check plus insert in add, each hold the same mutex, so a POST gets 201 or 400 and no orphan task is ever listed.` |
| AC185 | met | `relay-pilot-backend/server.go:83` | `Non-numeric ids fail Atoi and unknown or deleted ids fail the store lookup; both give 404 {"error":"not found"} and change nothing.` |
| AC186 | met | `relay-pilot-backend/server.go:80` | `byID uses only the path id and never reads the body, so 'not json' or {"id":2} has no effect.` |
| AC187 | met | `relay-pilot-backend/store.go:128` | `New ids come from counters that deletes never lower, so after deleting task 3 comes id 4 and after deleting group 2 comes id 3.` |
| AC188 | met | `relay-pilot-backend/server.go:226` | `GET, POST and PUT on one task or group give the JSON 405 with 'DELETE, PATCH', also for abc; DELETE /todos still gives 'GET, HEAD, POST'.` |
| AC189 | met | `relay-pilot/src/App.tsx:28` | `The remaining entries are saved unchanged under the same two keys right after the delete and loaded again on reload; no other key is used.` |
| AC190 | met | `relay-pilot/src/DeleteDialog.tsx:19` | `Cancel takes the focus on mount, Tab and Shift+Tab switch by hand between the two buttons, and <main> is inert.` |
| AC191 | met | `relay-pilot/src/useGroupDelete.ts:31` | `Esc and Cancel close the question and the focus returns to the group's trash button by id; a press on the layer is prevented and has no click handler.` |
| AC192 | met | `relay-pilot/src/DeleteDialog.tsx:31` | `A repeated Enter keydown is prevented in the dialog, so it stays open; a fresh Enter presses the focused Cancel and deletes nothing.` |
| AC193 | met | `relay-pilot/src/DeleteDialog.tsx:48` | `One role=alertdialog element is named by its h2 title and described by its text paragraph.` |
| AC194 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:250` | `Rows have no swipe actions, and the trash button only calls deleteTodo; the tap area that completes lies behind the buttons.` |
| AC195 | met | `relay-pilot-ios/TodoApp/GroupQuestionAlert.swift:14` | `System alert with the stated title and text, 'Cancel' with role .cancel and 'Delete group' with role .destructive, and no other button.` |
| AC196 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:189` | `A second tap, complete or edit is refused while the id is in deletingTodoIDs; the task is removed only after the 200 and the view shows no waiting state.` |
| AC197 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:236` | `After the 200 the model removes the group and its tasks locally; it sends no task DELETE and no further GET.` |
| AC198 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:312` | `Tasks of a group in deletingGroupIDs count as being deleted, so complete, edit, delete and rename do nothing, while 'Call mom' can still be deleted.` |
| AC199 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:324` | `isBusy covers a complete or save in flight for the task, and for a group any busy task in it, so no DELETE is sent and no question opens until the answer.` |
| AC200 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:122` | `A late 201 whose groupId is in deletedGroupIDs is not added to the list; a 400 sets addError, which shows 'group not found' under the task field.` |
| AC201 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:200` | `Every delete failure (404, 500, timeout, unreadable body, other id) sets serverDown, which shows only "Can't reach the server"; groups do the same at line 243.` |
| AC202 | met | `relay-pilot/src/TrashButton.tsx:37` | `18px svg with the stated path, stroke width 2 and currentColor #5F5F66 in a 44px button, 0px after the pencil and 4px from name to pencil; the × path is gone.` |
| AC203 | met | `relay-pilot/src/App.css:369` | `The card, layer, title, text and button values (440px, 240px, 16px, 24px, 18px/600, 15px, 44px, 10px, 8px and the colours) are as stated, with the buttons right-aligned.` |
| AC204 | met | `relay-pilot/src/App.css:364` | `24px side padding leaves 327px at 375px with both buttons on one line, and overflow-wrap: anywhere wraps the 50 x 'W' title inside the card.` |
| AC205 | met | `relay-pilot/src/App.css:365` | `The layer is fixed to the window, so the top stays at 240px when the page is scrolled, and its overflow: auto lets both buttons be reached at 375x300.` |
| AC206 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:213` | `The trash is the last 44-wide item with 4 + 16 = 20 to the screen edge and the pencil directly before it, both #5F5F66; row and heading heights stay 48 and 44.` |
| AC207 | met | `relay-pilot-ios/TodoApp/EditLine.swift:57` | `Both buttons keep at least 44x44 beside a text that wraps in the remaining width, so they do not overlap it; the UI test covers the long texts and accessibility large.` |
| AC208 | met | `relay-pilot-ios/ci/check_merge_order.py:70` | `Exits 0 once the backend PR merged first, and the README has the #21 commands; the web AC105 test is unchanged. The #21 release PRs do not exist yet, so QA must run it then.` |
| AC209 | met | `relay-pilot-ios/TodoAppTests/TestConventionTests.swift:255` | `Convention tests enforce AC names of 167 or more and kept screenshots; the backend logs the qa: line via doRequest, and ci/test.sh runs Playwright on all 6 projects (PR CI is green).` |
| AC210 | met | `relay-pilot/e2e/edit.spec.ts:660` | `AC166 expects exactly the five named buttons, the other changed tests keep their AC IDs, and the slice PRs of all three repos list their changed tests.` |
| AC211 | met | `relay-pilot-backend/README.md:47` | `Both curl DELETE examples are in the backend README (lines 47 and 71); the web and iOS READMEs describe trash and question, and the iOS one lists AC208 and the new UI-test ACs.` |
| AC212 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:203` | `Apart from Add, Create group and the picker, only a pencil and a trash exist per item, with no swipe action, undo or restore; the web page shows the plain 'To-do' heading without a logo.` |

No findings.
