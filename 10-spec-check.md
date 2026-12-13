# Spec validation for #10

Round 1 · run: job 52 · 2026-12-13T22:40:28Z

Findings: none

Met: 38 of 38 requirements and acceptance criteria

| Requirement | Result | Where | Evidence |
|---|---|---|---|
| R1 | met | `relay-pilot/src/App.tsx:59` | `The delivery changes only relay-pilot (one commit, PR #11) and relay-pilot-ios (one commit, PR #6); both filter locally and neither adds a GET /todos?q= call.` |
| R2 | met | `relay-pilot/src/App.tsx:82` | `An input type=search with placeholder and aria-label 'Search tasks' is rendered after </form>, outside it and before the list; handleSubmit still focuses inputRef (line 39).` |
| R3 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:31` | `A plain TextField(Copy.searchPlaceholder) with id search-field sits after the Add row and add-error, above the list; there is no .searchable, .toolbar or clear button.` |
| R4 | met | `relay-pilot-ios/TodoApp/TodoSearch.swift:13` | `iOS trims with .whitespacesAndNewlines and matches with range(of:options:.caseInsensitive); web (src/search.ts:5-8) uses trim() and toLowerCase().includes; inner spaces kept, no diacritic folding.` |
| R5 | met | `relay-pilot/src/App.tsx:59` | `Web filters sortTasks(tasks) and renders the same li/checkbox/delete markup; iOS filters API-order todos and reuses TodoRow with strikethrough and tap-to-complete.` |
| R6 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:42` | `When todos exist but none match, iOS shows Copy.noMatch with id no-match instead of the List; web shows 'No tasks match your search.' with no ul (src/App.tsx:91-92).` |
| R7 | met | `relay-pilot/src/search.ts:6` | `An empty or whitespace-only trimmed query returns every task on web (and on iOS, TodoSearch.swift:12), so clearing the field shows the full list again.` |
| R8 | met | `relay-pilot/src/App.tsx:89` | `tasks.length === 0 is checked before the no-match branch on web, and TodoSearch.content returns .empty for [] before filtering on iOS (TodoSearch.swift:17).` |
| R9 | met | `relay-pilot/src/App.tsx:12` | `The query is plain useState and only tasks go to saveTasks (line 25); iOS searchText is a stored model var with no persistence.` |
| R10 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:54` | `add() appends the created todo and clears only draft, leaving searchText alone; web handleSubmit never touches query, so the filter hides non-matches and no-match shows when needed.` |
| R11 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:27` | `listContent filters the .loaded todos in memory with TodoSearch.content and makes no APIClient call; web filters React state (src/App.tsx:59).` |
| R12 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:8` | `The .loading and .serverDown cases render only a ProgressView or the server-down text; the search field exists only in the .loaded branch.` |
| R13 | met | `relay-pilot/src/App.tsx:109` | `Titles render as plain text with no <mark>, and neither app adds fuzzy or accent-insensitive matching, done/open filters, sort controls or saved searches.` |
| R14 | met | `relay-pilot-ios/TodoAppTests/TodoSearchTests.swift:8` | `Pure TodoSearch.filter is unit-tested in TodoAppTests (run by ci/test.sh); UI tests are testAC<n> with stub server and keepScreenshot; web uses Vitest plus Playwright titles 'AC<n>:' with n>=38.` |
| AC38 | met | `relay-pilot/src/App.tsx:59` | `Each repo has one feature commit/PR (web #11, iOS #6) that filters on the device; nothing calls a backend q parameter (backend repo was not available here to inspect).` |
| AC39 | met | `relay-pilot/src/App.tsx:82` | `Exactly one input type=search with placeholder and aria-label 'Search tasks', placed after </form> (not inside it), after the add input and before ul[aria-label=Tasks].` |
| AC40 | met | `relay-pilot/src/App.tsx:82` | `The search input is outside the form and has no submit handler, so Enter adds nothing; handleSubmit calls inputRef.current.focus() after Add (line 39).` |
| AC41 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:31` | `A plain TextField with placeholder 'Search tasks' and id search-field sits below new-task-field and above todo-list and adds no button; TodoApp/ has no .searchable or .toolbar.` |
| AC42 | met | `relay-pilot-ios/TodoApp/TodoSearch.swift:13` | `A case-insensitive substring match on both apps (web src/search.ts:8 lowercases both sides), so 'milk' and 'MILK' each keep only 'Buy milk'.` |
| AC43 | met | `relay-pilot/src/search.ts:5` | `The query is trimmed at the ends only, so ' milk ' matches 'Buy milk' and 'buy milk' matches nothing, which shows the no-match text; iOS does the same (TodoSearch.swift:11).` |
| AC44 | met | `relay-pilot-ios/TodoApp/TodoSearch.swift:13` | `No diacritic option or localizedStandardContains; the raw stored title is matched, so 'Café'/'cafe' gives [] and 'Buy\nmilk' matches 'milk' but not 'buy milk'; unit-tested on both apps.` |
| AC45 | met | `relay-pilot/src/App.tsx:96` | `Done tasks are not excluded by the filter and keep className 'task done' on web; iOS keeps TodoRow's checkmark.circle.fill symbol and strikethrough.` |
| AC46 | met | `relay-pilot/src/App.tsx:59` | `The filter runs on sortTasks output on every render, so tick/untick/delete dispatches re-sort and re-filter while the query state stays 'buy'.` |
| AC47 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:75` | `complete() replaces the todo in place in API order, and the filtered List keeps that order; the row tap still calls model.complete, which POSTs /todos/{id}/complete.` |
| AC48 | met | `relay-pilot/src/App.tsx:91` | `No match renders only 'No tasks match your search.' and no ul on web; iOS renders the no-match Text in place of todo-list (TodoListView.swift:42).` |
| AC49 | met | `relay-pilot/src/search.ts:6` | `An empty query returns all tasks, so emptying the field re-shows 'Buy milk' and 'Call mom' on both apps (iOS TodoSearch.swift:12).` |
| AC50 | met | `relay-pilot-ios/TodoApp/TodoSearch.swift:12` | `A whitespace-only query trims to empty and returns all todos, so both tasks show with no no-match text; web does the same (src/search.ts:6).` |
| AC51 | met | `relay-pilot-ios/TodoApp/TodoSearch.swift:17` | `An empty todo list returns .empty before filtering, so 'milk' shows the empty-state text; on web, tasks.length === 0 is checked first (src/App.tsx:89).` |
| AC52 | met | `relay-pilot/src/App.tsx:25` | `Only saveTasks(tasks) writes to localStorage (key todo-list.v1); the query useState starts at '' on reload, so the field is empty and all tasks show.` |
| AC53 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:18` | `searchText starts as '' and is never stored, so after a relaunch search-field is empty and rows 1 and 2 show.` |
| AC54 | met | `relay-pilot/src/App.tsx:36` | `handleSubmit adds the task and resets only the add input, so query 'milk' stays and 'Call dad' is filtered out until the query is cleared.` |
| AC55 | met | `relay-pilot/src/App.tsx:91` | `After Add, tasks.length is 1 and shown is empty for 'milk', so 'No tasks match your search.' renders and the query stays 'milk'.` |
| AC56 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:54` | `add() appends the 201 todo and clears only draft; searchText stays 'milk', so only todo-title-1 shows, and rows 1-3 show once it is cleared.` |
| AC57 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:25` | `Search is a computed listContent over in-memory state with no side effects or client call, so typing and clearing sends nothing beyond the launch GET /todos.` |
| AC58 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:11` | `The .serverDown case shows only 'Can't reach the server' and .loading only a ProgressView, so search-field does not exist.` |
| AC59 | met | `relay-pilot/src/App.tsx:109` | `The web title renders with no <mark> and no filter/sort/recent controls; iOS adds only a TextField, so app.buttons.count stays 1 (Add).` |
| AC60 | met | `relay-pilot/e2e/search.spec.ts:53` | `The e2e titles all start with AC>=38, including the 5 PRD examples, across the 6 Playwright projects; new iOS tests are testAC>=38, and UI tests use startServer/closedPortURL and keepScreenshot. Not run here.` |
| AC61 | met | `relay-pilot-ios/TodoAppTests/TodoSearchTests.swift:15` | `testAC42/testAC44 call the pure TodoSearch.filter directly in TodoAppTests, which ci/test.sh runs with -only-testing:TodoAppTests; the CI log was not available to confirm the pass.` |

No findings.
