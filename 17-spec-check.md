# Spec validation for #17

Round 2 · run: job 160 · 2026-12-17T19:32:33Z

Findings: none

Met: 88 of 88 requirements and acceptance criteria

| Requirement | Result | Where | Evidence |
|---|---|---|---|
| R1 | met | `relay-pilot/src/PencilButton.tsx:26` | `Every task row and group heading renders one pencil named 'Edit <title>' or 'Rename <name>', next to the h2 and not in it; iOS does the same with IconButton in TodoListView.swift.` |
| R2 | met | `relay-pilot/src/useItemEdit.ts:30` | `The pencil swaps the text for EditForm, focuses the field and selects all of it, with Save and Cancel beside it; iOS EditField.takeFocus does the same and × is labelled 'Cancel'.` |
| R3 | met | `relay-pilot/src/useItemEdit.ts:39` | `Save/Enter store the trimmed text, Cancel/Esc drop it, and closing puts focus on the item's pencil when it is on the page; iOS saveEdit and cancelEdit match.` |
| R4 | met | `relay-pilot/src/useItemEdit.ts:19` | ``One edit state in App holds kind, id and text, so a new start replaces it and no other action clears it; iOS keeps one `edit` in the model.`` |
| R5 | met | `relay-pilot/src/EditForm.tsx:45` | `Save is disabled while the normalised text is empty and save() returns on 'empty'; iOS uses canSaveEdit for both the button and Return.` |
| R6 | met | `relay-pilot/src/itemEdit.ts:49` | `Titles go through checkTitle (trimmed, 1-200 graphemes) with the web message; iOS has no local length check, sends the title and shows the API's message.` |
| R7 | met | `relay-pilot/src/itemEdit.ts:54` | `Names use checkGroupName (1-50, case-insensitive, accent-sensitive) against all other groups; iOS does the same with GroupName.check before sending.` |
| R8 | met | `relay-pilot/src/useItemEdit.ts:48` | `On the web the message is re-evaluated on each change and goes when the text is valid; the iOS editText setter clears it on any edit and Save sets it again.` |
| R9 | met | `relay-pilot/src/tasks.ts:44` | `The edit action maps in place and replaces only title; a rename replaces only name and the picker stores the id, so order, group, done state and pick stay. iOS likewise.` |
| R10 | met | `relay-pilot/src/App.tsx:76` | `The visible list is derived from the saved titles and the query on each render, so a renamed task matches or hides at once; iOS listContent is computed the same way.` |
| R11 | met | `relay-pilot-backend/server.go:116` | `Decodes only title, writes 400 'title must be 1-200 characters' for every bad or oversized body, and setTitle changes only the title and returns 200.` |
| R12 | met | `relay-pilot-backend/store.go:141` | `Checks the other groups with EqualFold and renames under one lock; the handler maps it to 200, 400 or 409 with the spec's messages.` |
| R13 | met | `relay-pilot-backend/server.go:119` | `Both PATCH handlers parse and look up the id and write 404 'not found' before the body is read (groups at line 160).` |
| R14 | met | `relay-pilot-backend/server.go:192` | `Fallbacks without a method on /todos/{id} and /groups/{id} write the JSON 405 with Allow: PATCH for any id; /todos/ and /groups/ fall to the 404 handler.` |
| R15 | met | `relay-pilot/src/useItemEdit.ts:62` | `Changed text updates state and the effects write the same two storage keys; unchanged text only closes the field, so nothing is written.` |
| R16 | met | `relay-pilot/src/EditForm.tsx:16` | `The edit field joins pasted line breaks with spaces; TaskList renders EditForm in place of the pencil and Delete only for the edited task.` |
| R17 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:242` | `The pencil is its own button beside the row's tap area and only starts an edit; the rest of the row completes, and the edit line has no tap gesture.` |
| R18 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:213` | `The list changes only after the 200 and only the title is taken; isSavingEdit makes Save, typing, × and the pencils return early until the answer.` |
| R19 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:223` | `A 400 or 409 with a message keeps the field open with that text; every other failure sets state to .serverDown, which replaces the whole screen.` |
| R20 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:188` | `Trimmed text equal to the current title or name closes the edit before any request is made.` |
| R21 | met | `relay-pilot/src/App.css:22` | `The stylesheet sets the design's colours, card, fields, rows, headings and icon buttons; the add rows are flex rows that do not wrap at 375px, and Delete is an × svg with its aria-label.` |
| R22 | met | `relay-pilot/src/App.css:256` | `The edit form is a wrapping flex row: one line with the message below at desktop, and at 600px or less a full-width field, then message, then both buttons. Tasks and groups share it.` |
| R23 | met | `relay-pilot-ios/TodoApp/Theme.swift:61` | `All design colours, sizes and Inter fonts sit in Theme and are used by the views; fonts scale with the text size, the picker stays a native menu and 'To-do' shows only when loaded.` |
| R24 | met | `relay-pilot-ios/TodoApp/EditLine.swift:17` | `One HStack holds the icon (tasks only), field, × and Save, with the error text below it in the same VStack.` |
| R25 | met | `relay-pilot/src/App.css:5` | `Inter is loaded with @font-face from bundled woff2 files; iOS bundles four Inter ttf files listed under UIAppFonts. No remote font URL exists.` |
| R26 | met | `relay-pilot/src/App.css:173` | `Empty and no-match texts keep their wording and use Inter and the muted colour, add errors use #B3261E; iOS note() and message() do the same and the loading state is unchanged.` |
| R27 | met | `relay-pilot-ios/ci/check_merge_order.py:62` | `Code is in all three repos, the merge-order check refuses an iOS merge before the backend's, only APIClient.swift calls the PATCH endpoints and the web source has no network call.` |
| R28 | met | `relay-pilot-ios/TodoAppTests/TestConventionTests.swift:208` | `New tests in all repos name an AC, backend tests log qa: lines, Playwright keeps 6 projects, and iOS UI tests use StubServer (PATCH included) and keep screenshots.` |
| R29 | met | `relay-pilot-backend/routes_test.go:45` | `Compared with main, only tests on the spec's list changed in the three repos, and each keeps its AC ID and other checks; the slice PRs list them.` |
| R30 | met | `relay-pilot/src/TaskList.tsx:46` | `The only new controls are the pencils, Save and Cancel; no repo has group delete, iPhone task delete, move, undo, history, multi-edit or sync, and the backend answers DELETE with 405.` |
| AC109 | met | `relay-pilot/src/GroupHeading.tsx:15` | `One 'Rename <name>' pencil follows the h2, which holds only the name; TaskList renders one 'Edit <title>' per task, open or done. iOS rows and headings have one IconButton each.` |
| AC110 | met | `relay-pilot/src/EditForm.tsx:38` | `The field is named 'Task title' or 'Group name', holds the current text, is focused and fully selected on start, with Save and Cancel; the iOS labels and selection match.` |
| AC111 | met | `relay-pilot/src/EditForm.tsx:20` | `Save and Enter both submit the form, which stores the trimmed text and closes; on iOS the Save button and Return both call saveEdit.` |
| AC112 | met | `relay-pilot/src/EditForm.tsx:29` | `Esc and the Cancel button drop the edit state, so the saved text shows again; on iOS × calls cancelEdit.` |
| AC113 | met | `relay-pilot/src/useItemEdit.ts:35` | `Starting another edit replaces the single edit state, so the first text is dropped and one field is open; iOS startEdit does the same.` |
| AC114 | met | `relay-pilot/src/App.tsx:67` | ``The edit lives in App, not in the row, so adding, creating, clicking or a search that unmounts the row leaves it; the iOS model keeps `edit` the same way.`` |
| AC115 | met | `relay-pilot/src/useItemEdit.ts:56` | `Empty or blank text disables Save and returns without a message; iOS canSaveEdit guards the button and saveEdit, so no PATCH is sent.` |
| AC116 | met | `relay-pilot/src/title.ts:23` | `201 characters give 'Keep it under 200 characters.' under the field and the text stays; length counts graphemes, so 200 emoji are saved.` |
| AC117 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:210` | `A long title has no local check and is sent once as PATCH /todos/1; the 400 message becomes edit.error under the field and the text stays.` |
| AC118 | met | `relay-pilot/src/itemEdit.ts:61` | `Taken names (ignoring case and outer spaces) and 51 characters give the two exact messages and keep the text; iOS returns before sending with the same Copy strings.` |
| AC119 | met | `relay-pilot/src/groupName.ts:18` | `Duplicates compare lower-cased names of the other groups only, so a case change of the own name and 'Café' next to 'Cafe' are saved; iOS GroupName.check matches.` |
| AC120 | met | `relay-pilot/src/useItemEdit.ts:47` | `While a message shows, each change re-checks the text: 201 keeps the message, 200 clears it, and the field stays open.` |
| AC121 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:54` | `Any text change clears the message, and only saveEdit sets it again, so retyping the 'k' shows nothing until Save.` |
| AC122 | met | `relay-pilot/src/tasks.ts:44` | `The edited task keeps its array place, groupId, done and completedAt, so order and strike-through stay; iOS replaces only title at its index.` |
| AC123 | met | `relay-pilot/src/App.tsx:63` | `The rename maps in place; heading and picker options read the new name, and the pick is stored by id so it and the tasks stay. iOS renames groups[index].` |
| AC124 | met | `relay-pilot/src/App.tsx:143` | `The filter runs on the new title after the save, so 'milk' gives the no-match text and 'rice' shows 'Buy rice'; iOS groupedContent does the same.` |
| AC125 | met | `relay-pilot-backend/store.go:96` | `The handler trims the title and setTitle changes it in place, returning the same id, done and groupId with 200; GET /todos keeps the position.` |
| AC126 | met | `relay-pilot-backend/server.go:124` | `The PATCH body struct has only title, so done, groupId and id are ignored, and a done task stays done.` |
| AC127 | met | `relay-pilot-backend/server.go:59` | `Empty, blank, missing, null, number, malformed, 201-grapheme and over-1-MiB bodies all reach this 400 before the store is touched; 200 emoji pass.` |
| AC128 | met | `relay-pilot-backend/store.go:153` | `The trimmed name is written at the group's own index and returned with 200, so GET /groups keeps ids and order.` |
| AC129 | met | `relay-pilot-backend/server.go:71` | `Empty, missing, number, malformed, 51-grapheme and over-1-MiB bodies reach this 400 before the store is touched; 50 emoji pass.` |
| AC130 | met | `relay-pilot-backend/store.go:149` | `The duplicate check ignores case and skips the group itself, so 'work' gives 409 and 'groceries' on its own group gives 200.` |
| AC131 | met | `relay-pilot-backend/store.go:144` | `The lookup, duplicate check and rename run while the store's mutex is held, so only one of 50 concurrent renames to 'Food' succeeds and the rest get 409.` |
| AC132 | met | `relay-pilot-backend/server.go:160` | `A non-numeric or unknown id returns 404 'not found' before the body is read, for groups here and for tasks at line 119.` |
| AC133 | met | `relay-pilot-backend/server.go:196` | `Other methods on /groups/{id} and /todos/{id} return the JSON 405 with Allow: PATCH for any id; a path with no id matches only '/', which returns the 404.` |
| AC134 | met | `relay-pilot/src/App.tsx:26` | `A changed list is written at once under the same keys; the edit spreads the old item and replaces only title or name, and the list is loaded from storage on reopening.` |
| AC135 | met | `relay-pilot/src/itemEdit.ts:41` | `Text equal after trimming is 'unchanged', so nothing is dispatched and the stored string is not rewritten; isTask accepts tasks without groupId.` |
| AC136 | met | `relay-pilot/src/useJoinedPaste.ts:26` | `A paste with line breaks is joined with spaces and replaces the selection; the task and group edit fields both use this hook.` |
| AC137 | met | `relay-pilot/src/TaskList.tsx:38` | `Only the edited task renders the form instead of its pencil and Delete; a group edit leaves editedTask null, so all Delete buttons show.` |
| AC138 | met | `relay-pilot/src/useItemEdit.ts:29` | `After a save or cancel the layout effect focuses the element with the item's pencil id, which then has the new name.` |
| AC139 | met | `relay-pilot/src/TaskList.tsx:27` | `The checkbox stays in edit mode and ticking changes only done state and order; the row is keyed by id and the text lives in App, so the edit stays and Save keeps it done.` |
| AC140 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:221` | `In edit mode the row is an EditLine without a tap gesture, so the icon sends nothing; after Cancel the row's onTapGesture completes the task.` |
| AC141 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:186` | `Repeated taps return while a save runs, so one PATCH with only title or name is sent, and the title changes only after the 200.` |
| AC142 | met | `relay-pilot-ios/TodoApp/EditField.swift:73` | `The field refuses changes during a save, and cancelEdit and startEdit return early, so the text and the single field stay until the answer.` |
| AC143 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:163` | `A completion answer changes only done and an edit answer changes only title, so both count in either order.` |
| AC144 | met | `relay-pilot-ios/TodoApp/APIClient.swift:120` | `For edits a 400 or 409 carries the API's error text, which saveEdit puts under the still open field with the typed text.` |
| AC145 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:23` | `404, 500, a timeout and an unreadable 200 become serverUnreachable and .serverDown, where only this text is rendered, for tasks and groups.` |
| AC146 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:188` | `A trailing space is trimmed, the text equals the saved one and the edit closes with no request, for tasks and groups.` |
| AC147 | met | `relay-pilot/src/App.css:98` | `Page #F6F6F3, content 720px (768 less padding), 32px/700 title, 24px gaps, card with #E6E6E1 border, 16px corners and 20px padding, and a #ECECE7 line between the rows.` |
| AC148 | met | `relay-pilot/src/App.css:72` | `Fields and picker are 44px, 16px text, white, #D4D4CD border, 10px corners; placeholders #76766F; Create group is 44px, accent border, 15px/600; search has a magnifier.` |
| AC149 | met | `relay-pilot/src/App.css:189` | `ul is the white card with 16px corners, rows have min-height 64px and a #ECECE7 top line, a 20px checkbox with the accent colour, a 16px title, and done is #6B6B66 struck through.` |
| AC150 | met | `relay-pilot/src/App.css:237` | `Pencil and Delete are 44x44px svg buttons in that order with aria-labels and no visible 'Delete'; h2 is 15px/600, and .empty-group has the dashed border, 16px corners and muted text.` |
| AC151 | met | `relay-pilot/src/App.css:117` | `The add rows are non-wrapping flex rows with a shrinking field and a fixed 128px control; titles, headings and edit fields can shrink or break, so nothing is wider than 375px.` |
| AC152 | met | `relay-pilot/src/App.css:264` | `At desktop the checkbox, flexible 2px #2F5BEA field, blue Save and white Cancel share one line, all 44px with 10px corners; a rename uses the same form without a checkbox.` |
| AC153 | met | `relay-pilot/src/App.css:337` | `At 600px or less the field takes the full row right of the checkbox (or the whole list width), the message follows and the buttons, with order 1, share the line below.` |
| AC154 | met | `relay-pilot/src/EditForm.tsx:41` | `An error sets aria-invalid and aria-describedby, a 2px #B3261E border and a 14px #B3261E role=alert message; a disabled Save has 45% opacity.` |
| AC155 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:80` | `The title (Inter-Bold 34) is first in the .loaded stack, then add row, New group row, search and list; the loading and server-down cases do not render it.` |
| AC156 | met | `relay-pilot-ios/TodoApp/GroupPicker.swift:54` | `The picker is white with accent text and capped at 112; fields are 44 high, white (search #E4E4E9) with 10 corners, Add is filled and Create group has only a 1pt accent border.` |
| AC157 | met | `relay-pilot-ios/TodoApp/CardRow.swift:30` | `Rows form white cards with 12 corners and #E8E8EC lines, 16 from the edges; rows are 48 high and icon, title, heading, pencil and empty-text values come from Theme as stated.` |
| AC158 | met | `relay-pilot-ios/TodoApp/Theme.swift:25` | `Every font scales relative to a text style, rows have a minimum and not a fixed height, and the pencil keeps at least a 44x44 tap area.` |
| AC159 | met | `relay-pilot-ios/TodoApp/EditLine.swift:22` | `The line is icon (empty for a group), 44-high field with a 2pt accent border, 44x44 × and Save as accent text without a fill.` |
| AC160 | met | `relay-pilot-ios/TodoApp/EditField.swift:33` | `An error turns the border #B3261E and shows the 13pt #B3261E message under the line, above the tasks; a disabled Save is drawn at 45% opacity.` |
| AC161 | met | `relay-pilot/src/App.css:46` | `The page font starts with Inter from the bundled files, with no external URL; on iOS, FontTests loads every font listed in UIAppFonts from the app bundle.` |
| AC162 | met | `relay-pilot/src/App.css:299` | `The add errors are #B3261E under their field; the empty and no-match texts keep their wording and inherit Inter. iOS uses Theme.Fonts.note and message with the same texts.` |
| AC163 | met | `relay-pilot-ios/ci/check_merge_order.py:70` | `Returns 0 only when the backend merged first (also with the iOS PR still open); the web's AC105 test is unchanged and src has no network call. The real #17 merge is not done yet.` |
| AC164 | met | `relay-pilot-backend/rename_group_test.go:25` | `This request goes through doRequest, which logs the quoted qa: line; Playwright has the 6 projects, and every new iOS UI test is named testAC109 or later and keeps a screenshot.` |
| AC165 | met | `relay-pilot/src/App.test.tsx:169` | `AC24 expects exactly 'Edit Buy milk' and 'Delete Buy milk' and one checkbox; in all repos only the listed signed-off tests differ from main, and the slice PRs list them.` |
| AC166 | met | `relay-pilot/src/TaskList.tsx:47` | `The web renders only Create group, Rename, Edit and Delete buttons outside edit mode; iOS renders only Add, Create group, the picker and the pencils, with no swipe actions.` |

No findings.
