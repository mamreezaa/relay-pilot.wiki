# Spec validation for #27

Round 1 · run: job 231 · 2026-12-21T20:04:22Z

Findings: none

Met: 52 of 52 requirements and acceptance criteria

| Requirement | Result | Where | Evidence |
|---|---|---|---|
| R1 | met | `relay-pilot/src/App.tsx:101` | `The line is rendered between the h1 and .add-card; on iOS TodoListView puts ProgressLine between title and controls.` |
| R2 | met | `relay-pilot/src/ProgressLine.tsx:8` | `Builds '1 of 5 tasks done' / '1 of 1 task done', the percentage on the right and an accent bar below; iOS ProgressLine and Copy.progressCount do the same.` |
| R3 | met | `relay-pilot/src/progress.ts:10` | `Counts the whole tasks array without looking at groups, so tasks of missing groups count; iOS TaskProgress counts all loaded todos the same way.` |
| R4 | met | `relay-pilot/src/progress.ts:14` | `floor(done*100/total) gives the text and the fill width; iOS uses the integer division done * 100 / total for both.` |
| R5 | met | `relay-pilot/src/App.tsx:101` | `The line gets the unfiltered tasks, not the searched content; iOS model.progress reads the loaded todos and not listContent.` |
| R6 | met | `relay-pilot/src/App.tsx:101` | `The line is derived from the reducer state on every render, with no transition; iOS derives it from the observed loaded list, with no animation and no untick.` |
| R7 | met | `relay-pilot/src/ProgressLine.tsx:6` | `Renders nothing without tasks, so main's 24px gap is all that is left; iOS progress is nil without todos and the empty texts are untouched.` |
| R8 | met | `relay-pilot/src/ProgressLine.tsx:19` | `One progressbar named 'Tasks done' with aria-valuetext, texts aria-hidden, no live region; iOS exposes one element through accessibilityRepresentation.` |
| R9 | met | `relay-pilot/src/ProgressLine.tsx:12` | `Plain divs without handler, link or tabindex; the iOS view has no gesture, button or button trait.` |
| R10 | met | `relay-pilot/src/App.tsx:18` | `The count comes from the tasks state loaded by loadTasks and saved by saveTasks; storage.ts, its keys and the Task type are unchanged.` |
| R11 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:54` | `progress is computed from the .loaded todos, which change only after the awaited API answer; it is nil while loading and when the server is down.` |
| R12 | met | `relay-pilot-ios/TodoApp/ProgressLine.swift:19` | `The texts have no line limit and take their full height, and the count wraps first; the line is outside the List in a stack held at the top.` |
| R13 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:56` | `The count is worked out locally from the loaded list; APIClient.swift is unchanged and the web app has no request at all.` |
| R14 | met | `relay-pilot/src/App.css:82` | `15px/22px texts in #5F5F66 and #1A1A1A 600, 8px gap, 8px bar with radius 4, track #DCDCD6 and fill #2F5BEA; main's 24px gap is above and below, with no media query.` |
| R15 | met | `relay-pilot-ios/TodoApp/Theme.swift:159` | `Bar height 6, radius 3 and gap 6, track #DCDCE2, the Inter 15 fonts and 12/16 margins come from Theme and are used in ProgressLine and TodoListView.` |
| R16 | met | `relay-pilot/src/App.css:76` | `Only new .progress* rules and --track are added; no existing web style changes, and iOS adds only the line and a top-aligned frame.` |
| R17 | met | `relay-pilot/package.json:13` | `package.json and the lock file are not in the diff, project.yml neither; the change is in the two app repos only.` |
| R18 | met | `relay-pilot/e2e/progress.spec.ts:96` | `New tests name AC232+ and keep screenshots, with rounding unit tests in both apps. Not run by me; PR #28 says the older web tests were not run on Firefox, so QA must run all 6 projects.` |
| R19 | met | `relay-pilot/e2e/look.spec.ts:234` | `Only AC147's title-to-card check became two 24px checks; in iOS only testAC155TitleAndControlsAreInOrder's gap check became 12 and 12, and both PRs list it.` |
| R20 | met | `relay-pilot/README.md:41` | `A short 'Progress' section describes the line; the iOS README has a paragraph on it at line 21.` |
| R21 | met | `relay-pilot/src/ProgressLine.tsx:12` | `Only one overall line is added in each app: no per-group percentage, history, chart, setting or sync.` |
| AC232 | met | `relay-pilot/src/App.tsx:101` | `The line comes after the h1 'To-do' and before .add-card, which holds the 'New task' field; iOS has the order title, ProgressLine, controls.` |
| AC233 | met | `relay-pilot/src/ProgressLine.tsx:26` | `For 1 of 5 it shows '1 of 5 tasks done' left, '20%' right and a fill 20% wide from the left; iOS sizes the fill by percent/100.` |
| AC234 | met | `relay-pilot/src/ProgressLine.tsx:8` | `Uses 'task' only when total is 1, giving '0 of 1 task done' 0% and '1 of 1 task done' 100%; iOS Copy.progressCount does the same.` |
| AC235 | met | `relay-pilot/src/progress.ts:10` | `tasks.length ignores groups and groupId, so 5 tasks give 5 and an orphan sixth gives 1 of 6 and 16%; iOS uses todos.count.` |
| AC236 | met | `relay-pilot/src/progress.ts:14` | `Multiplies before dividing and floors: 33, 66, 58, 0, 99, 100; the same six cases are unit tested in both apps against the same integer rule.` |
| AC237 | met | `relay-pilot/src/ProgressLine.tsx:26` | `The fill width is the rounded percent of the bar, so 66% of 720px is 475px and 100% is full; iOS uses the same rounded percent.` |
| AC238 | met | `relay-pilot/src/App.tsx:101` | `The query only feeds listContent; the line gets all tasks, also when nothing matches; iOS model.progress ignores searchText.` |
| AC239 | met | `relay-pilot/src/tasks.ts:20` | `Add appends an open task and the line re-renders to 1 of 6 and 16%; iOS appends the created todo after the answer.` |
| AC240 | met | `relay-pilot/src/tasks.ts:32` | `Tick sets done, so the line shows 2 of 5, 40% and a 40% fill; iOS complete() sets done from the answer.` |
| AC241 | met | `relay-pilot/src/tasks.ts:40` | `Untick sets done to false, and the line derived from tasks goes back to 1 of 5 and 20%.` |
| AC242 | met | `relay-pilot/src/tasks.ts:46` | `Delete filters the task out whether open or done, giving 1 of 4 25% and then 0 of 3 0%; iOS deleteTodo removes it after the answer.` |
| AC243 | met | `relay-pilot/src/useGroupDelete.ts:40` | `Cancel only closes the question; confirm deletes the group and its tasks, giving 0 of 2 and 0%; iOS cancelGroupDelete and deleteGroup do the same.` |
| AC244 | met | `relay-pilot/src/ProgressLine.tsx:6` | `No line at zero tasks, with 'No tasks in this group.' and 'Nothing to do. Add your first task.' still rendered; it returns with the next add; iOS behaves the same.` |
| AC245 | met | `relay-pilot/src/ProgressLine.tsx:6` | `No element is left in the flex column, so the card is 24px below the title at 112; iOS leaves out the view, so title padding 4 plus stack gap 8 is 12.` |
| AC246 | met | `relay-pilot/src/ProgressLine.tsx:24` | `One progressbar named 'Tasks done' with '20%, 1 of 5 tasks done' and aria-hidden texts, nothing named 'Progress'; iOS represents the line as one labelled element.` |
| AC247 | met | `relay-pilot/src/ProgressLine.tsx:12` | `No aria-live, status or alert on the line or its ancestors; the iOS sources hold no announcement call and no updatesFrequently trait.` |
| AC248 | met | `relay-pilot/src/ProgressLine.tsx:12` | `The parts have no handlers and cannot take focus, so the first Tab goes to 'New task'; the iOS line has no gesture and sends no request.` |
| AC249 | met | `relay-pilot/src/storage.ts:4` | `Only the two existing keys are used and Task and Group have no new field; after a reload the line is computed from loadTasks.` |
| AC250 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:184` | `The list, and so the line, changes only after the awaited answer in complete, add, deleteTodo and deleteGroup; nothing is optimistic.` |
| AC251 | met | `relay-pilot-ios/TodoApp/TodoListModel.swift:55` | `progress is nil unless loaded and the line is only in the .loaded branch; a rejected add sets addError and leaves the list as it is.` |
| AC252 | met | `relay-pilot-ios/TodoApp/ProgressLine.swift:19` | `Texts scale with the text style and wrap at full height without a line limit, and the bar has a fixed height of 6; the screenshots still need QA's look.` |
| AC253 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:84` | `Title and line are outside the List in a top-aligned stack with minimum height 0, so scrolling or an open keyboard does not move them.` |
| AC254 | met | `relay-pilot/src/App.css:98` | `48+40+24 puts the line at 112, 22+8 the bar at 142 and 8+24 the card at 174; width 720, fill 144, stated fonts and colours, no transition.` |
| AC255 | met | `relay-pilot/src/App.css:76` | `The line fills the content width of 327 from 24 to 351 with the same heights and gaps at 375px; a 20% fill is 65px and the card is at 174.` |
| AC256 | met | `relay-pilot-ios/TodoApp/TodoListView.swift:32` | `12 above (4+8) and 12 below (4+8), side margins of 16, 6 gap and 6 high bar filled to percent; ThemeTests check the fonts, colours and radius.` |
| AC257 | met | `relay-pilot/src/App.css:238` | `The 64px rows, the 40x40 logo and the 48px top padding are untouched; the existing look and logo tests are unchanged apart from the two named gap checks.` |
| AC258 | met | `relay-pilot-ios/project.yml:9` | `No packages and project.yml, APIClient.swift and package.json are unchanged; the backend's PR list has none for #27; completing a task sends one POST only.` |
| AC259 | met | `relay-pilot/e2e/progress.spec.ts:96` | `Titles are 'AC233: …' and testAC233…, and each new iOS UI test keeps a screenshot. Runs not repeated by me; PR #28 says the older tests were not run on Firefox, QA must run all 6 projects.` |
| AC260 | met | `relay-pilot/e2e/look.spec.ts:234` | `AC147 expects 24 and 24, iOS testAC155TitleAndControlsAreInOrder 12 and 12; AC222 is unchanged and each PR lists its one changed test.` |
| AC261 | met | `relay-pilot/README.md:41` | `States count, percentage and bar, rounding down, search and hiding without tasks; the iOS README says the same and adds the new UI-test ACs to its list.` |
| AC262 | met | `relay-pilot/src/App.tsx:101` | `The line is rendered once, outside the group sections, with one percentage and no new button, switch or setting; the same holds on iOS.` |

No findings.
