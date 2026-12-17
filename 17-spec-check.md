# Spec validation for #17

Round 1 · run: job 153 · 2026-12-17T18:33:45Z

Findings: 4 Important

Met: 84 of 88 requirements and acceptance criteria

| Requirement | Result | Where | Evidence |
|---|---|---|---|
| R1 | met | `relay-pilot/src/PencilButton.tsx:26` | `One pencil per task ('Edit <title>') and per heading ('Rename <name>'), placed beside the h2; iOS does the same with IconButton in TodoListView.swift:202 and :241.` |
| R2 | met | `relay-pilot/src/useItemEdit.ts:29` | `The pencil swaps the text for a focused, fully selected field with Save and Cancel; iOS does it in EditField.swift:58-67, with an xmark button labelled 'Cancel'.` |
| R3 | met | `relay-pilot/src/useItemEdit.ts:53` | `Submit (Save or Enter) stores the trimmed text, Cancel and Esc drop it, and focus goes to the item's pencil if it is on the page; iOS saves and cancels in TodoListModel.swift:176-227.` |
| R4 | met | `relay-pilot/src/useItemEdit.ts:19` | ``A single edit state in App: start() replaces it, and only save or cancel clears it, so adding, searching and ticking keep it; iOS keeps one `edit` in the model.`` |
| R5 | met | `relay-pilot/src/EditForm.tsx:45` | `Save is disabled for blank text and save() returns on 'empty'; iOS uses canSaveEdit in TodoListModel.swift:60 and :186.` |
| R6 | met | `relay-pilot/src/itemEdit.ts:45` | `Web reuses checkTitle (trim, 1-200 graphemes) and its message; iOS sends the long title and shows the API's 400 message (TodoListModel.swift:210, :223).` |
| R7 | met | `relay-pilot/src/itemEdit.ts:54` | `checkGroupName runs on the other groups only (1-50, case-insensitive, accents differ); iOS runs GroupName.check the same way before sending (TodoListModel.swift:193).` |
| R8 | met | `relay-pilot/src/useItemEdit.ts:46` | `After an error the field stays open and the message is recomputed on each change until valid; iOS clears it on any edit (TodoListModel.swift:54) and sets it again on Save.` |
| R9 | met | `relay-pilot/src/tasks.ts:44` | `An edit maps only the title (App.tsx:63 only the group name) in place, and the picker is keyed by group id; iOS changes only title or name by index (TodoListModel.swift:213, :219).` |
| R10 | met | `relay-pilot/src/App.tsx:76` | `The list content is derived from current tasks and the query on each render, so a saved title is searched at once; iOS computes groupedContent the same way.` |
| R11 | met | `relay-pilot-backend/server.go:116` | `PATCH /todos/{id} decodes only title, validates it, returns 400 for every bad body or a body over 1 MiB, and setTitle changes only Title.` |
| R12 | met | `relay-pilot-backend/store.go:141` | `renameGroup checks other groups with EqualFold and renames under one lock; the handler maps the results to 200, 400, 409 and 404.` |
| R13 | met | `relay-pilot-backend/server.go:119` | `Both PATCH handlers parse the id and check that it exists before reading the body, and answer 404 'not found' otherwise (groups at line 160).` |
| R14 | met | `relay-pilot-backend/server.go:192` | `Method-less fallbacks on /todos/{id} and /groups/{id} return 405 with Allow: PATCH; the paths without an id fall through to the 404 handler.` |
| R15 | met | `relay-pilot/src/useItemEdit.ts:62` | `Only a changed text reaches the state and is written by the existing effects under the same keys and format; an unchanged save only closes the field.` |
| R16 | met | `relay-pilot/src/EditForm.tsx:43` | `The edit field uses useJoinedPaste, which turns line breaks into spaces, and TaskList.tsx:38 drops Delete only for the edited task.` |
| R17 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:240` | `The row's tap gesture completes; the pencil is a separate button that only starts an edit, and the edit line has no completing gesture.` |
| R18 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:204` | `isSavingEdit blocks Save, typing, cancel and other pencils until the answer; only a 200 changes the title or name, and then only that field.` |
| R19 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:222` | `A 400 or 409 with a message sets the edit error and keeps the field; every other failure, 404 included, sets serverDown.` |
| R20 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:188` | `If the trimmed text equals the current text, the edit closes before any request is built.` |
| R21 | met | `relay-pilot/src/App.css:22` | `The stylesheet carries the design's colours, sizes, cards, rows and headings; Delete is an x svg with its aria-label, and the add rows stay flex rows at 375px.` |
| R22 | met | `relay-pilot/src/App.css:335` | `The edit form is one flex line with the message wrapped below; at 600px or less the field is 100% wide, then the message, then Save and Cancel.` |
| R23 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:29` | `The loaded state alone shows the title; Theme holds the design's values with scaling fonts, the picker stays a native UIMenu button and the icons stay SF Symbols.` |
| R24 | met | `relay-pilot-ios/TodoApp/EditLine.swift:17` | `One HStack holds the icon (tasks only), field, x and Save, and the error text is placed under that stack.` |
| R25 | met | `relay-pilot/src/App.css:1` | `Inter is loaded by @font-face from src/fonts with its licence; iOS bundles four Inter TTFs listed in Info.plist under UIAppFonts.` |
| R26 | met | `relay-pilot/src/App.tsx:141` | `The empty, no-match and add-field error texts are unchanged and take the new font and colours; iOS styles them through Theme (TodoListView.swift:23, :144, :152).` |
| R27 | met | `relay-pilot-ios/ci/check_merge_order.py:48` | `Code is in all three repos, the web source has no network call, and the script enforces backend before iOS. The PRs into main do not exist yet, so QA must confirm the real order.` |
| R28 | not met · Important | `relay-pilot-backend/edit_task_test.go:91` | `Not every test of new behaviour names its AC: TestPatchTitleKeepsHTMLCharactersReadable and TestRenameGroupKeepsHTMLCharactersReadable (rename_group_test.go:154) test the new PATCH responses with no AC number.` |
| R29 | not met · Important | `relay-pilot-ios/TodoAppTests/TestConventionTests.swift:139` | `Three signed-off tests (two AC106, one AC107) were rewritten to use helpers, though neither pencil nor restyle made them impossible, and the spec does not list them. Their checks are the same and PR #15 lists them.` |
| R30 | met | `relay-pilot/src/TaskList.tsx:41` | `The task row adds only the pencil next to Delete; no repo adds group deletion, iPhone task deletion, moving, undo, history, bulk edit or sync.` |
| AC109 | met | `relay-pilot/src/GroupHeading.tsx:14` | `The h2 holds only the group name and one 'Rename' pencil follows it; each task row has one 'Edit' pencil, open or done; iOS matches in TodoListView.swift:202 and :241.` |
| AC110 | met | `relay-pilot/src/useItemEdit.ts:30` | `The opened field ('Task title' or 'Group name') is focused and selected, with Save and Cancel beside it; iOS selects the whole text in EditField.swift:65.` |
| AC111 | met | `relay-pilot/src/EditForm.tsx:18` | `The form's submit, from Save or Enter, saves the trimmed text and closes the field; iOS does it from the button and from Return (EditField.swift:85).` |
| AC112 | met | `relay-pilot/src/EditForm.tsx:29` | `Esc and the Cancel button call cancel(), which drops the edit without touching the tasks; on iOS the x calls cancelEdit (TodoListModel.swift:176).` |
| AC113 | met | `relay-pilot/src/useItemEdit.ts:35` | `start() overwrites the single edit state, so the first item shows its saved text again and the field holds 'Work'; iOS does this in TodoListModel.swift:172.` |
| AC114 | met | `relay-pilot/src/App.tsx:67` | `The edit lives in App, not in the row, so it survives add, create group, outside clicks and a search that hides the row; iOS keeps it in the model.` |
| AC115 | met | `relay-pilot/src/EditForm.tsx:45` | `Save is disabled for empty or blank text, Enter returns on 'empty' without a message, and iOS saveEdit stops at canSaveEdit before any PATCH.` |
| AC116 | met | `relay-pilot/src/itemEdit.ts:49` | `A title over 200 graphemes yields 'Keep it under 200 characters.' and the text stays; 200 emoji count as 200 and are saved.` |
| AC117 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:210` | `A task title is sent without a local length check; the 400 message is shown under the field and the typed text is kept.` |
| AC118 | met | `relay-pilot/src/itemEdit.ts:61` | `Taken names, also ' work ', and 51 characters give the two stated messages and keep the text; iOS returns the same messages before sending (TodoListModel.swift:194-199).` |
| AC119 | met | `relay-pilot/src/itemEdit.ts:54` | `The group itself is left out of the duplicate check, so a case change is saved, and 'Café' differs from 'Cafe'; iOS filters by id in the same way.` |
| AC120 | met | `relay-pilot/src/useItemEdit.ts:47` | `While an error shows, each change is checked again: 201 characters keep the message, 200 clear it, and the field stays open.` |
| AC121 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:54` | `Any text change clears the error, and only saveEdit sets it again, so retyping 'Work' shows no message until Save.` |
| AC122 | met | `relay-pilot/src/tasks.ts:44` | `The edit action replaces only title, so createdAt, completedAt, done and groupId, and with them order and strike-through, stay; iOS sets only title by index.` |
| AC123 | met | `relay-pilot/src/App.tsx:63` | `The rename maps the name in place, and picker and tasks use the group id, so order, pick and tasks stay; iOS does it in TodoListModel.swift:219.` |
| AC124 | met | `relay-pilot/src/App.tsx:76` | `The search filters the updated tasks on the same render, so 'Buy rice' leaves 'milk' with the no-match text and is found by 'rice'.` |
| AC125 | met | `relay-pilot-backend/store.go:96` | `setTitle stores the trimmed title in place and returns the task, so done, groupId and list position are unchanged.` |
| AC126 | met | `relay-pilot-backend/server.go:123` | `The request struct has only a title field, so done, groupId and id in the body are ignored.` |
| AC127 | met | `relay-pilot-backend/server.go:59` | `Empty, blank, missing, null, non-string, malformed, over-long and over-1-MiB bodies all reach the same 400 before setTitle; 200 emoji pass.` |
| AC128 | met | `relay-pilot-backend/store.go:153` | `The trimmed name is written to the group's own slot, so the id and list order are unchanged.` |
| AC129 | met | `relay-pilot-backend/server.go:71` | `Every listed bad body, 51 emoji and a body over 1 MiB return 400 'group name must be 1-50 characters' before the rename; 50 emoji pass.` |
| AC130 | met | `relay-pilot-backend/store.go:149` | `The case-insensitive comparison skips the group's own id, so 'work' gives 409 and 'groceries' on group 1 gives 200.` |
| AC131 | met | `relay-pilot-backend/store.go:142` | `The duplicate check and the rename run under one mutex, so only one of the concurrent renames to 'Food' can succeed.` |
| AC132 | met | `relay-pilot-backend/server.go:119` | `An id that does not parse or exist returns 404 before the body is read, on /todos/{id} and /groups/{id} (line 160).` |
| AC133 | met | `relay-pilot-backend/server.go:193` | `Any other method on the two id paths gets 405 with Allow: PATCH whatever the id is; GET /todos/ and /groups/ reach the 404 handler.` |
| AC134 | met | `relay-pilot/src/App.tsx:61` | `The edit updates only title or name in state, and the existing effects write it at once under the same two keys, so a reload shows it.` |
| AC135 | met | `relay-pilot/src/itemEdit.ts:41` | `' Buy milk ' trims to the stored title and counts as unchanged, so nothing is dispatched and the stored string is not rewritten.` |
| AC136 | met | `relay-pilot/src/useJoinedPaste.ts:26` | `Pasted line breaks are replaced by spaces over the selection in the shared edit form, for task titles and group names.` |
| AC137 | met | `relay-pilot/src/TaskList.tsx:38` | `Only the row of the edited task renders the form in place of its pencil and Delete; a group rename leaves every Delete button.` |
| AC138 | met | `relay-pilot/src/useItemEdit.ts:39` | `Closing the edit marks the item's id-based pencil as the focus target, which the layout effect focuses after the new text is rendered.` |
| AC139 | met | `relay-pilot/src/TaskList.tsx:30` | `The checkbox stays active in edit mode and only dispatches tick; the row moves, and the edit, keyed by id in App, keeps its text.` |
| AC140 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:221` | `In edit mode the row is an EditLine without a tap gesture, so the icon sends nothing; in normal mode a tap on the title completes the task.` |
| AC141 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:186` | `A running save blocks further saves, and the title changes only after the 200; the bodies are {"title":...} and {"name":...}.` |
| AC142 | met | `relay-pilot-ios/TodoApp/EditField.swift:73` | `The field refuses changes while isSavingEdit is true, and cancelEdit and startEdit return early, so the field keeps 'Oat milk'.` |
| AC143 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:163` | `A completion's answer changes only done and an edit's answer only title, so both count in either order.` |
| AC144 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:223` | `A 409 or 400 body becomes APIError.rejected, whose message is set on the open edit while the typed text stays.` |
| AC145 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:225` | `404, 500, a timeout and an undecodable 200 become serverUnreachable, which sets serverDown; that screen shows only the one text.` |
| AC146 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:188` | `A trailing space is trimmed, the text equals the saved one, and the edit closes without a request, for tasks and groups.` |
| AC147 | met | `relay-pilot/src/App.css:49` | `main is 768px with 24px side padding (720px of content) and 24px gaps; page, h1, add card and divider have the stated values.` |
| AC148 | met | `relay-pilot/src/App.css:72` | `Fields and picker are 44px, 16px text, 1px #D4D4CD, 10px corners; placeholders #76766F; Create group and the magnifier follow the stated values.` |
| AC149 | met | `relay-pilot/src/App.css:180` | `Each list is one white card with 16px corners, 64px rows, #ECECE7 lines, 20px checkboxes and the stated open and done title styles.` |
| AC150 | met | `relay-pilot/src/App.css:237` | `Icon buttons are 44x44; Delete is an x svg with only an aria-label; the heading is 15px/600 with its pencil next to it, and the empty box is dashed as stated.` |
| AC151 | met | `relay-pilot/src/App.css:147` | `Below 600px the side controls are 128px in unwrapped flex rows, and min-width 0 with overflow-wrap keeps long titles and names inside the page.` |
| AC152 | met | `relay-pilot/src/App.css:264` | `The form is one flex line of 44px controls with 10px corners, a 2px #2F5BEA field border, a blue Save and a bordered white Cancel, for tasks and groups.` |
| AC153 | met | `relay-pilot/src/App.css:336` | `In the narrow layout the field has a 100% basis, the message follows, and the buttons have order 1 so they share the line below.` |
| AC154 | met | `relay-pilot/src/EditForm.tsx:40` | `An error sets aria-invalid and aria-describedby on the field and role alert on the message, with red 2px border and 14px text; a disabled Save has opacity 0.45.` |
| AC155 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:28` | `Only the loaded state renders the title (Inter-Bold 34), then the add row, New group row, search field and list; loading and server-down have no title.` |
| AC156 | met | `relay-pilot-ios/TodoApp/Theme.swift:61` | `Screen, fields, search, picker (cap 112), Add and Create group take the stated colours and sizes from Theme through the box field, picker and button styles.` |
| AC157 | met | `relay-pilot-ios/TodoApp/CardRow.swift:30` | `Rows form white cards with 12 corners and #E8E8EC lines, 16 from the edges; row height, icons, title, heading and empty-text values match Theme.` |
| AC158 | met | `relay-pilot-ios/TodoApp/Theme.swift:25` | `Every font is created relative to a text style, so titles grow with the system size, and the pencil keeps at least a 44x44 tap area.` |
| AC159 | met | `relay-pilot-ios/TodoApp/EditLine.swift:17` | `Icon, field (44 high, 2pt #2F5BEA border), 44x44 x and fill-less Save stand in this order; a rename passes no icon.` |
| AC160 | met | `relay-pilot-ios/TodoApp/EditField.swift:33` | `The border turns #B3261E with an error, the 13pt red message sits under the line in the heading's row, and a disabled Save has 45% opacity.` |
| AC161 | met | `relay-pilot/src/App.css:46` | `The body font starts with Inter, served from src/fonts; iOS FontTests.swift:6 loads every font file listed in Info.plist.` |
| AC162 | met | `relay-pilot/src/App.tsx:141` | `The empty and no-match texts are unchanged in Inter, and the 201-character message shows in #B3261E under the task field; iOS keeps its texts in Copy.` |
| AC163 | met | `relay-pilot-ios/ci/check_merge_order.py:67` | `The script exits 0 when the backend PR merged first, and the AC105 web test is unchanged. The PRs into main are not open yet, so QA must run it on the real data.` |
| AC164 | not met · Important | `relay-pilot-backend/edit_task_test.go:91` | `The qa line and the iOS test names are right, but two new backend tests for the PATCH endpoints name no AC (here and rename_group_test.go:154), so the naming rule is broken and they cannot be traced to an AC.` |
| AC165 | not met · Important | `relay-pilot-ios/TodoAppTests/TestConventionTests.swift:139` | `The listed tests keep their AC IDs, but three signed-off tests not on the list (two AC106, one AC107) also changed; it is a refactor to shared helpers with the same checks, not an impossible expectation.` |
| AC166 | met | `relay-pilot/src/PencilButton.tsx:22` | `With one task in one group the web buttons are exactly the four named; iOS renders only Add, Create group, the picker and the two pencils, with no swipe actions.` |

| Severity | Source | Where | Requirement | Finding |
|---|---|---|---|---|
| Important | `spec validation` | `relay-pilot-backend/edit_task_test.go:91` | `R28` | `Not every test of new behaviour names its AC: TestPatchTitleKeepsHTMLCharactersReadable and TestRenameGroupKeepsHTMLCharactersReadable (rename_group_test.go:154) test the new PATCH responses with no AC number.` |
| Important | `spec validation` | `relay-pilot-ios/TodoAppTests/TestConventionTests.swift:139` | `R29` | `Three signed-off tests (two AC106, one AC107) were rewritten to use helpers, though neither pencil nor restyle made them impossible, and the spec does not list them. Their checks are the same and PR #15 lists them.` |
| Important | `spec validation` | `relay-pilot-backend/edit_task_test.go:91` | `AC164` | `The qa line and the iOS test names are right, but two new backend tests for the PATCH endpoints name no AC (here and rename_group_test.go:154), so the naming rule is broken and they cannot be traced to an AC.` |
| Important | `spec validation` | `relay-pilot-ios/TodoAppTests/TestConventionTests.swift:139` | `AC165` | `The listed tests keep their AC IDs, but three signed-off tests not on the list (two AC106, one AC107) also changed; it is a refactor to shared helpers with the same checks, not an impossible expectation.` |
