# Spec validation for #13

Round 1 · run: job 95 · 2026-12-16T02:39:08Z

Findings: 1 Minor

Met: 68 of 68 requirements and acceptance criteria

| Requirement | Result | Where | Evidence |
|---|---|---|---|
| R1 | met | `relay-pilot/src/NewGroupForm.tsx:40` | `A valid trimmed name of 1-50 graphemes is appended after the existing groups and the field clears; iOS does the same after a 201 (TodoListModel.swift:120).` |
| R2 | met | `relay-pilot/src/groupName.ts:15` | `Empty is ignored; too-long and duplicate names (trimmed, lowercased, accents kept) return errors with the specified texts and keep the text; iOS GroupName.check runs the same checks before sending.` |
| R3 | met | `relay-pilot/src/App.tsx:81` | `The Group select lists 'No group' then groups in creation order, starts empty, is held only in component state and sets the new task's groupId; iOS GroupPicker does the same.` |
| R4 | met | `relay-pilot/src/grouping.ts:29` | `Tasks with no or unknown group form the ungrouped list, then one section per group in order; iOS TodoGrouping.swift:27 does the same and the view draws headings.` |
| R5 | met | `relay-pilot/src/TaskList.tsx:15` | `Group lists reuse the same sorted tasks and tick, untick and delete controls; iOS sections reuse TodoRow with tap to complete in API order.` |
| R6 | met | `relay-pilot/src/App.tsx:124` | `A group section with no tasks renders 'No tasks in this group.' under its heading, also after its last task is deleted; iOS does so at TodoListView.swift:69.` |
| R7 | met | `relay-pilot/src/grouping.ts:24` | `The empty state is returned only when there are no tasks and no groups, before the query is looked at; iOS TodoGrouping.swift:22 matches.` |
| R8 | met | `relay-pilot/src/grouping.ts:27` | `Titles only are filtered; an active search with no visible task gives no-match, groups without a match are dropped and a whitespace query is inactive; iOS matches.` |
| R9 | met | `relay-pilot-backend/server.go:92` | `POST /groups validates the name, checks duplicates and inserts under one lock, and returns 201, 400 or 409; JSON 405 and 404 fallbacks are registered.` |
| R10 | met | `relay-pilot-backend/server.go:113` | `GET /groups returns 200 with a non-nil copy of the groups in insertion order, so an empty store gives [].` |
| R11 | met | `relay-pilot-backend/store.go:13` | `Todo has a nullable groupId as its last JSON field; POST /todos checks the title first, then rejects any non-integer or unknown groupId without storing a task.` |
| R12 | met | `relay-pilot-backend/store.go:26` | `Groups live only in the in-memory store struct created by newHandler; nothing is written to disk.` |
| R13 | met | `relay-pilot/src/storage.ts:73` | `Groups load from and save to their own localStorage key; invalid group data gives no groups, and tasks load separately and are never dropped for a bad groupId.` |
| R14 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:54` | `Launch sends GET /todos and GET /groups once each, becomes loaded only when both succeed and shows server-down if either fails; a missing groupId decodes as nil.` |
| R15 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:99` | `createGroup ignores taps while in flight, appends only after a 201, shows the API message for 400 or 409 and sets serverDown on any other failure.` |
| R16 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:87` | `Add sends the title and the picked groupId, which is left out of the JSON when nil; a 400 message is shown under the task field and the draft is kept.` |
| R17 | met | `relay-pilot/src/App.tsx:100` | `The New group form is separate, after the add form and before the search field, which is directly above the list; iOS uses the same order, only in the loaded state (TodoListView.swift:33).` |
| R18 | met | `relay-pilot-backend/go.mod:5` | `All three repos carry code, go.mod still requires only uniseg and the web app makes no network call; the backend-first merge to main is still to come and is checked by the iOS ci/check_merge_order.py.` |
| R19 | met | `relay-pilot-ios/TodoAppTests/TestConventionTests.swift:103` | `New tests carry AC IDs, backend helpers log qa: lines, Playwright has 6 projects, the iOS stub serves /groups and unit tests cover name rules, grouping and search; tests were read, not run here.` |
| R20 | met | `relay-pilot-ios/TodoAppUITests/ScopeUITests.swift:24` | `Changed signed-off tests keep their names and only alter expectations or stub setup that groups make impossible; all are on the spec's list and in the PR descriptions.` |
| R21 | met | `relay-pilot/src/tasks.ts:10` | `Task actions are only add, tick, untick and delete, and groups can only be created; no rename, delete, move, reorder, collapse, count or filter exists in any repo.` |
| AC62 | met | `relay-pilot/src/NewGroupForm.tsx:40` | `Create trims the name, appends the group below the others and clears the field; iOS posts the trimmed name and appends the created group (TodoListModel.swift:118).` |
| AC63 | met | `relay-pilot/src/groupName.ts:16` | `The trimmed name is counted with Intl.Segmenter graphemes and rejected above 50; iOS uses Swift Character count at GroupName.swift:17.` |
| AC64 | met | `relay-pilot/src/NewGroupForm.tsx:35` | `An empty or whitespace-only name returns before any group or message is made; iOS returns before sending a request (TodoListModel.swift:104).` |
| AC65 | met | `relay-pilot/src/NewGroupForm.tsx:62` | `The length message shows under the field with the text kept, and an edit to a valid name clears it; iOS clears the error on any edit (TodoListModel.swift:24).` |
| AC66 | met | `relay-pilot/src/groupName.ts:18` | `Names are compared trimmed and lowercased with accents kept, so ' groceries ' is a duplicate and 'Café' is allowed next to 'Cafe'; iOS does the same at GroupName.swift:19.` |
| AC67 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:103` | `GroupName.check runs against the loaded groups first; too-long and duplicate names set the local text and return before client.createGroup is called.` |
| AC68 | met | `relay-pilot/src/App.tsx:86` | `'No group' is the first option, then groups oldest first; the choice starts empty, is not touched by createGroup and is not saved; iOS GroupPicker.swift:24 matches.` |
| AC69 | met | `relay-pilot/src/App.tsx:44` | `The picked group ID is put on the new task and submit does not reset the picker; iOS sends selectedGroupID and never resets it (TodoListModel.swift:87).` |
| AC70 | met | `relay-pilot/src/App.tsx:117` | `The ungrouped list renders first with no heading, followed by the group sections in creation order; iOS does the same at TodoListView.swift:66.` |
| AC71 | met | `relay-pilot/src/grouping.ts:29` | `A task whose groupId is not among the known group IDs goes into the ungrouped list above the groups; iOS does the same at TodoGrouping.swift:27.` |
| AC72 | met | `relay-pilot/src/grouping.ts:31` | `Sections filter the already sorted tasks (open newest first, done last) and use the same tick and delete controls; tick and untick keep the groupId.` |
| AC73 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:141` | `A tap sends one complete request and the returned task, with its groupId, replaces the old one at the same index; the row shows checkmark.circle.fill and strikethrough.` |
| AC74 | met | `relay-pilot/src/App.tsx:124` | `'No tasks in this group.' shows under the heading exactly when the section has no tasks, so adding hides it and deleting brings it back; iOS shows it at TodoListView.swift:70.` |
| AC75 | met | `relay-pilot/src/grouping.ts:24` | `The empty state needs zero tasks and zero groups whatever the query is; once 'Work' exists its section with the empty-group text shows; iOS matches.` |
| AC76 | met | `relay-pilot/src/grouping.ts:32` | `During an active search, sections without a matching task are filtered out; iOS does the same at TodoGrouping.swift:30.` |
| AC77 | met | `relay-pilot/src/grouping.ts:27` | `An active search with no visible task returns no-match, also with groups and no tasks, and only that text renders; iOS handles both at TodoGrouping.swift:19 and 23.` |
| AC78 | met | `relay-pilot/src/search.ts:12` | `Only task titles are matched, and a query that trims to empty returns every task and leaves all groups showing; iOS TodoSearch matches.` |
| AC79 | met | `relay-pilot/src/App.tsx:39` | `Adding a task or creating a group never changes the query state, and the list is recomputed with it so non-matches stay hidden until it is cleared; iOS matches.` |
| AC80 | met | `relay-pilot-backend/server.go:110` | `Returns 201 with the stored id and trimmed name; only name is decoded, so a sent id is ignored.` |
| AC81 | met | `relay-pilot-backend/server.go:96` | `Unreadable JSON and a missing or non-string name return the exact 400 text, as do empty or over-50-grapheme names at line 101; 50 pass.` |
| AC82 | met | `relay-pilot-backend/store.go:86` | `strings.EqualFold on trimmed names finds case-only duplicates, which the handler answers with 409 'group already exists'; accents still differ.` |
| AC83 | met | `relay-pilot-backend/store.go:90` | `The separate nextGroupID is incremented only after validation and the duplicate check pass, so rejected requests use no ID and task IDs are independent.` |
| AC84 | met | `relay-pilot-backend/store.go:83` | `addGroup holds one mutex across the duplicate check and the insert, so only one of many simultaneous requests can succeed.` |
| AC85 | met | `relay-pilot-backend/server.go:120` | `Other methods on /groups get a JSON 405 with Allow 'GET, HEAD, POST', and /groups/1 falls to the catch-all JSON 404 at line 128.` |
| AC86 | met | `relay-pilot-backend/store.go:100` | `listGroups returns a non-nil slice copy in insertion order, so GET /groups gives [] when empty and oldest first otherwise.` |
| AC87 | met | `relay-pilot-backend/store.go:53` | `The task is stored with its groupId, and create, list and complete all return that stored task with groupId as the last field.` |
| AC88 | met | `relay-pilot-backend/server.go:31` | `An absent or null groupId is parsed as a nil pointer, which is written as "groupId":null.` |
| AC89 | met | `relay-pilot-backend/server.go:64` | `groupId is checked after the title; non-integers fail here and unknown IDs fail in store.add before an ID or task is made, both as 400 'group not found'.` |
| AC90 | met | `relay-pilot-backend/server.go:48` | `Each process start builds a new empty in-memory store, so groups are gone after a restart.` |
| AC91 | met | `relay-pilot/src/App.tsx:14` | `Groups and tasks are read from localStorage on start and saved on change, with group order, groupId and done state kept.` |
| AC92 | met | `relay-pilot/src/App.tsx:27` | `Tasks without a groupId load ungrouped; both save effects skip the initially loaded values, so nothing is written until a change is made.` |
| AC93 | met | `relay-pilot/src/storage.ts:75` | `Invalid group data loads as no groups without touching tasks, and a non-string groupId such as 42 is dropped while its task is kept (line 57).` |
| AC94 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:54` | `Both requests are sent once in a task group and the state stays loading, which shows the progress view, until both results have arrived.` |
| AC95 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:61` | `A failure of either launch request sets serverDown, whose view holds only the 'Can't reach the server' text.` |
| AC96 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:101` | `isCreatingGroup blocks further taps while a request is in flight, and the group is appended only after the 201 is decoded.` |
| AC97 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:124` | `A 400 or 409 error message is set as groupError and shown as is under the field; the name is kept and any edit clears the message.` |
| AC98 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:126` | `Any failure other than a readable 400 or 409, including a 500, a timeout or a 201 with bad JSON, sets serverDown, which replaces the whole screen.` |
| AC99 | met | `relay-pilot-ios/TodoApp/APIClient.swift:131` | `The body encodes title and an optional groupId that is left out when nil, so 'No group' sends exactly the title.` |
| AC100 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:93` | `A 400 sets addError to the API message, shown under the add row, while the draft and the list stay unchanged.` |
| AC101 | met | `relay-pilot/src/NewGroupForm.tsx:47` | `New group has its own form between the add form and the search field, so Enter submits only that form, and focus returns to the cleared field.` |
| AC102 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:33` | `The New group row sits between the add row and the search field inside the loaded case only, so no group control exists when the server is down.` |
| AC103 | met | `relay-pilot/src/App.css:85` | `Headings wrap anywhere and the picker is capped at 40% of the row (line 95) with a shrinkable input, so a 50 x 'W' name does not widen the page.` |
| AC104 | met | `relay-pilot-ios/ci/check_merge_order.py:68` | `The checker exits 0 only when the backend merged first, with AC104 tests; the #13 PRs into main do not exist yet, so the real order must be confirmed at release.` |
| AC105 | met | `relay-pilot/tests/repo.test.ts:82` | `A grep of the non-test files in src finds none of the five banned strings, and this test guards it; the backend go.mod requires only uniseg.` |
| AC106 | met | `relay-pilot-ios/TodoAppTests/TestConventionTests.swift:123` | `Names, kept screenshots, unit-only CI, backend qa: logging and the 6 Playwright projects are in place; passing results come from the slice PRs, not from a run in this check.` |
| AC107 | met | `relay-pilot-ios/TodoAppTests/TestConventionTests.swift:135` | `The diffs change only listed signed-off tests with their AC names kept, including the AC4 and AC57 expectations, and each slice PR description lists its changed tests.` |
| AC108 | met | `relay-pilot/src/App.tsx:122` | `The heading holds only the group name and the only controls are Create group, the picker and the per-task tick and Delete; iOS has only Add, Create group and the picker.` |

| Severity | Source | Where | Requirement | Finding |
|---|---|---|---|---|
| Minor | `spec validation` | `relay-pilot-backend/coverage_test.go:31` |  | `Already on main, not from this delivery: main deleted .github/workflows/ci.yml (#9), but TestAC18 here and upgrade_test.go:90 still read it, so go test will fail once this branch is merged with main.` |
