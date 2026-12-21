# QA report for #27

Run: job 232 · 2026-12-21T20:25:48Z

31 ACs · 31 pass · 0 fail

QA cost $2.94 · 21 min

| AC | Tests | Result | Proof | Reason |
|---|---|---|---|---|
| AC232 | `AC232: the line is between the title and the New task field`<br>`ProgressLookUITests/testAC232LineIsBetweenTitleAndAddRow` | pass | ![AC232](/mamreezaa/relay-pilot/wiki/27-qa-report/AC232.png) |  |
| AC233 | `AC233: the line shows the count, the percentage and a bar`<br>`ProgressLookUITests/testAC233LineShowsCountPercentageAndBar` | pass | ![AC233](/mamreezaa/relay-pilot/wiki/27-qa-report/AC233.png) |  |
| AC234 | `AC234: with one task the text is in the singular`<br>`TaskProgressTests/testAC234TextIsSingularForOneTask`<br>`ProgressUITests/testAC234OneTaskIsSingular` | pass | ![AC234](/mamreezaa/relay-pilot/wiki/27-qa-report/AC234.png) |  |
| AC235 | `AC235: every task counts, also one whose group no longer exists`<br>`AC235: a task whose group is gone counts, and groups do not`<br>`TaskProgressTests/testAC235CountsEveryTaskAlsoOfAMissingGroup`<br>`ProgressUITests/testAC235TaskOfAMissingGroupCounts` | pass | ![AC235](/mamreezaa/relay-pilot/wiki/27-qa-report/AC235.png) |  |
| AC236 | `AC236: the percentage is rounded down`<br>`TaskProgressTests/testAC236PercentageIsRoundedDown` | pass |  |  |
| AC237 | `AC237: the bar is filled to the rounded percentage and is full only at 100%`<br>`ProgressLookUITests/testAC237BarIsFilledToTheRoundedPercentage` | pass | ![AC237](/mamreezaa/relay-pilot/wiki/27-qa-report/AC237.png) |  |
| AC238 | `AC238: a search does not change the line`<br>`TodoListModelProgressTests/testAC238SearchDoesNotChangeTheProgress`<br>`ProgressUITests/testAC238SearchDoesNotChangeTheLine` | pass | ![AC238](/mamreezaa/relay-pilot/wiki/27-qa-report/AC238.png) |  |
| AC239 | `AC239: adding a task updates the line`<br>`ProgressUpdateUITests/testAC239AddingUpdatesTheLine` | pass | ![AC239](/mamreezaa/relay-pilot/wiki/27-qa-report/AC239.png) |  |
| AC240 | `AC240: ticking a task updates the line`<br>`ProgressUpdateUITests/testAC240CompletingUpdatesTheLine` | pass | ![AC240](/mamreezaa/relay-pilot/wiki/27-qa-report/AC240.png) |  |
| AC241 | `AC241: unticking a task updates the line` | pass | ![AC241](/mamreezaa/relay-pilot/wiki/27-qa-report/AC241.png) |  |
| AC242 | `AC242: deleting an open or a done task updates the line`<br>`ProgressUpdateUITests/testAC242DeletingUpdatesTheLine` | pass | ![AC242](/mamreezaa/relay-pilot/wiki/27-qa-report/AC242.png) |  |
| AC243 | `AC243: deleting a group updates the line and Cancel does not`<br>`ProgressUpdateUITests/testAC243DeletingAGroupUpdatesTheLineAndCancelDoesNot` | pass | ![AC243](/mamreezaa/relay-pilot/wiki/27-qa-report/AC243.png) |  |
| AC244 | `AC244: without tasks there is no progress`<br>`AC244: without tasks the line is hidden and the empty texts stay`<br>`TaskProgressTests/testAC244NoProgressWithoutTasks`<br>`TodoListModelProgressTests/testAC244NoProgressWithEmptyGroupsOnly`<br>`ProgressUpdateUITests/testAC244LineIsHiddenWithoutTasks` | pass | ![AC244](/mamreezaa/relay-pilot/wiki/27-qa-report/AC244.png) |  |
| AC245 | `AC245: the hidden line takes no space`<br>`ProgressUpdateUITests/testAC245HiddenLineTakesNoSpace` | pass | ![AC245](/mamreezaa/relay-pilot/wiki/27-qa-report/AC245.png) |  |
| AC246 | `AC246: screen readers get exactly one item for the line`<br>`TaskProgressTests/testAC246ValueHoldsPercentageAndCount`<br>`ProgressLookUITests/testAC246LineIsOneItem` | pass | ![AC246](/mamreezaa/relay-pilot/wiki/27-qa-report/AC246.png) |  |
| AC247 | `AC247: changes are not announced`<br>`ScopeTests/testAC247AppSourcesAnnounceAndAnimateNothing` | pass | ![AC247](/mamreezaa/relay-pilot/wiki/27-qa-report/AC247.png) |  |
| AC248 | `AC248: the line is no control`<br>`ProgressUITests/testAC248TapsOnTheLineDoNothing` | pass | ![AC248](/mamreezaa/relay-pilot/wiki/27-qa-report/AC248.png) |  |
| AC249 | `AC249: the line is right after a reload and the saved data keeps its format` | pass | ![AC249](/mamreezaa/relay-pilot/wiki/27-qa-report/AC249.png) |  |
| AC250 | `TodoListModelProgressTests/testAC250AnswersInTheOtherOrderCountTheListAsItIs`<br>`TodoListModelProgressTests/testAC250ProgressChangesOnlyAfterTheAnswerToAComplete`<br>`TodoListModelProgressTests/testAC250ProgressChangesOnlyAfterTheAnswerToADelete`<br>`TodoListModelProgressTests/testAC250ProgressChangesOnlyAfterTheAnswerToAGroupDelete`<br>`TodoListModelProgressTests/testAC250ProgressChangesOnlyAfterTheAnswerToAnAdd`<br>`ProgressUpdateUITests/testAC250LineWaitsForTheAnswer` | pass | ![AC250](/mamreezaa/relay-pilot/wiki/27-qa-report/AC250.png) |  |
| AC251 | `TodoListModelProgressTests/testAC251NoProgressWhileLoadingOrWhenTheServerIsDown`<br>`TodoListModelProgressTests/testAC251RejectedAddKeepsTheProgress`<br>`ProgressUpdateUITests/testAC251NoLineWhenTheServerIsDown`<br>`ProgressUpdateUITests/testAC251NoLineWhileLoading`<br>`ProgressUpdateUITests/testAC251RejectedAddKeepsTheLine` | pass | ![AC251](/mamreezaa/relay-pilot/wiki/27-qa-report/AC251.png) |  |
| AC252 | `ProgressTextSizeUITests/testAC252LongNumbersAreNotCut`<br>`ProgressTextSizeUITests/testAC252TextsGrowAndTheBarDoesNot` | pass | ![AC252](/mamreezaa/relay-pilot/wiki/27-qa-report/AC252.png) |  |
| AC253 | `ProgressTextSizeUITests/testAC253LineStaysInPlaceWhenHeightIsShort`<br>`ProgressTextSizeUITests/testAC253LineStaysUnderTheTitleWithTheKeyboardOpen`<br>`ProgressTextSizeUITests/testAC253OnlyTheListScrolls` | pass | ![AC253](/mamreezaa/relay-pilot/wiki/27-qa-report/AC253.png) |  |
| AC254 | `AC254: at 1280x800 the line matches the design` | pass | ![AC254](/mamreezaa/relay-pilot/wiki/27-qa-report/AC254.png) |  |
| AC255 | `AC255: at 375x667 the line has the same sizes and gaps` | pass | ![AC255](/mamreezaa/relay-pilot/wiki/27-qa-report/AC255.png) |  |
| AC256 | `ThemeTests/testAC256ProgressLineValues`<br>`ProgressLookUITests/testAC256LineMatchesTheStatedValues` | pass | ![AC256](/mamreezaa/relay-pilot/wiki/27-qa-report/AC256.png) |  |
| AC257 | `AC257: the logo and the task rows keep their size` | pass | ![AC257](/mamreezaa/relay-pilot/wiki/27-qa-report/AC257.png) |  |
| AC258 | `ScopeTests/testAC258ProjectHasNoPackages`<br>`ProgressUpdateUITests/testAC258NoNewRequests` | pass | ![AC258](/mamreezaa/relay-pilot/wiki/27-qa-report/AC258.png) |  |
| AC259 | `AC259: every progress test names an AC of its spec`<br>`TestConventionTests/testAC259NewIOSTestsNameTheirACAndKeepScreenshots` | pass |  |  |
| AC260 | `AC260: AC147 checks the gaps around the line, and AC222 is unchanged`<br>`TestConventionTests/testAC260ChangedSignedOffTestKeepsItsName` | pass |  |  |
| AC261 | `AC261: the README describes the line`<br>`TestConventionTests/testAC261ReadmeDescribesTheProgressLine` | pass |  |  |
| AC262 | `AC262: nothing out of scope is added`<br>`ProgressUITests/testAC262OneLineAndNothingOutOfScope` | pass | ![AC262](/mamreezaa/relay-pilot/wiki/27-qa-report/AC262.png) |  |

## Smoke test

| Step | What to do | Result | Proof | What was seen |
|---|---|---|---|---|
| Step 1 | `Web: in a new private window, add 5 tasks and tick one. Under the title the line says '1 of 5 tasks done' and '20%', and one fifth of the bar is blue.` | works | ![Step1](/mamreezaa/relay-pilot/wiki/27-qa-report/Step1.png) | `Under the title: '1 of 5 tasks done' and '20%', with one fifth of the bar blue.` |
| Step 2 | `Web: in a new private window, add 5 tasks, tick two and untick one. The line goes from '2 of 5 tasks done' and '40%' back to '1 of 5 tasks done' and '20%'.` | works | ![Step2](/mamreezaa/relay-pilot/wiki/27-qa-report/Step2.png) | `With two ticked: '2 of 5 tasks done' and '40%'. After unticking one: '1 of 5 tasks done' and '20%'.` |
| Step 3 | `Web: in a new private window, add 3 tasks and tick them one by one. The percentage goes 33%, 66%, 100%, and the bar is full only at 100%.` | works | ![Step3](/mamreezaa/relay-pilot/wiki/27-qa-report/Step3.png) | `The percentage went 33%, 66%, 100%. The bar was full only at 100%.` |
| Step 4 | `Web: in a new private window, add 'Buy milk' and 'Call mom', tick 'Call mom' and search 'milk'. Only 'Buy milk' shows, and the line still says '1 of 2 tasks done' and '50%'.` | works | ![Step4](/mamreezaa/relay-pilot/wiki/27-qa-report/Step4.png) | `Only 'Buy milk' shows, and the line still says '1 of 2 tasks done' and '50%'.` |
| Step 5 | `Web: in a new private window, create the group 'Groceries', add 3 tasks to it and 2 tasks without a group, and tick one task in the group. Delete the group and confirm. The line goes from '1 of 5 tasks done' to '0 of 2 tasks done' and '0%'.` | works | ![Step5](/mamreezaa/relay-pilot/wiki/27-qa-report/Step5.png) | `The line went from '1 of 5 tasks done' to '0 of 2 tasks done' and '0%' after the group was deleted.` |
| Step 6 | `Web: in a new private window, create the group 'Home', add one task without a group and delete that task. The line is gone, 'Home' still says 'No tasks in this group.', and the add card moves up under the title.` | works | ![Step6](/mamreezaa/relay-pilot/wiki/27-qa-report/Step6.png) | `The line is gone, 'Home' says 'No tasks in this group.', and the add card moved up from 174px to 112px.` |
| Step 7 | `Web: in a new private window, add 2 tasks, tick one and reload the page. The line still says '1 of 2 tasks done' and '50%'.` | works | ![Step7](/mamreezaa/relay-pilot/wiki/27-qa-report/Step7.png) | `After the reload the line still says '1 of 2 tasks done' and '50%'.` |
| Step 8 | `Web: in a new private window about 375px wide, add 5 tasks and tick one. The count is on the left, the percentage is on the right, the bar fills the content width, and nothing scrolls sideways.` | works | ![Step8](/mamreezaa/relay-pilot/wiki/27-qa-report/Step8.png) | `At 375px: count on the left, percentage on the right, bar as wide as the content, no sideways scroll.` |
| Step 9 | `Web: in a new private window, add 5 tasks, tick one, turn on VoiceOver on the Mac and move from the title to the next item. The line is one item, read as 'Tasks done' with '20%, 1 of 5 tasks done'.` | couldn't check | ![Step9](/mamreezaa/relay-pilot/wiki/27-qa-report/Step9.png) | `VoiceOver can't be driven here. In Chromium's accessibility tree, one item 'Tasks done' (progressbar, 20) follows the title.` |
| Step 10 | `iOS: with a freshly started backend, launch the app, add 5 tasks and tap one to complete it. The line says '1 of 5 tasks done' and '20%', and one fifth of the bar is blue. Tapping the line does nothing.` | works | ![Step10](/mamreezaa/relay-pilot/wiki/27-qa-report/Step10.png) | `'1 of 5 tasks done' and '20%', with one fifth of the bar blue. Tapping the count, percentage and bar changed nothing.` |
| Step 11 | `iOS: with a freshly started backend, launch the app, create the group 'Groceries', add 3 tasks to it and 2 without a group, and complete one task in the group. Delete the group and confirm. The line goes from '1 of 5 tasks done' to '0 of 2 tasks done' and '0%'.` | works | ![Step11](/mamreezaa/relay-pilot/wiki/27-qa-report/Step11.png) | `The line went from '1 of 5 tasks done' to '0 of 2 tasks done' and '0%' after the group was deleted.` |
| Step 12 | `iOS: with a freshly started backend, launch the app, add one task and delete it. The line shows '0 of 1 task done' and then goes away, and 'Nothing to do. Add your first task.' shows.` | works | ![Step12](/mamreezaa/relay-pilot/wiki/27-qa-report/Step12.png) | `The line said '0 of 1 task done', then went away, and 'Nothing to do. Add your first task.' shows.` |
| Step 13 | `iOS: with a freshly started backend, launch the app and add 2 tasks. Stop the backend and tap a task. "Can't reach the server" replaces the screen, and there is no line.` | works | ![Step13](/mamreezaa/relay-pilot/wiki/27-qa-report/Step13.png) | `"Can't reach the server" is the only thing on the screen. There is no line.` |
| Step 14 | `iOS: with a freshly started backend, set the largest accessibility text size in the simulator's Settings, launch the app, add 12 tasks and scroll the list. The count and the percentage can be read in full, and the line stays under the title while the list scrolls.` | works | ![Step14](/mamreezaa/relay-pilot/wiki/27-qa-report/Step14.png) | `Count and percentage show in full and stay under the title while the list scrolls. Size set with simctl, not in the Settings app.` |

## Repos

| Repo | Branch | Command | Exit |
|---|---|---|---|
| `mamreezaa/relay-pilot` | `feature/27-share-of-tasks-done` | `ci/test.sh (Vitest and 4 Playwright projects pass; Firefox does not launch: 'Could not find profile folder')` | 1 |
| `mamreezaa/relay-pilot` | `feature/27-share-of-tasks-done` | `npx playwright test -c relay-qa.playwright.config.ts --project=chromium-desktop --reporter=json` | 0 |
| `mamreezaa/relay-pilot` | `feature/27-share-of-tasks-done` | `CFFIXED_USER_HOME=<scratch folder> npx playwright test --project=firefox-desktop --project=firefox-mobile --workers=3` | 0 |
| `mamreezaa/relay-pilot-ios` | `feature/27-share-of-tasks-done` | `ci/test.sh` | 0 |
| `mamreezaa/relay-pilot-ios` | `feature/27-share-of-tasks-done` | `xcodebuild build-for-testing -scheme TodoApp (iPhone 17, iOS 27.2)` | 0 |
| `mamreezaa/relay-pilot-ios` | `feature/27-share-of-tasks-done` | `xcodebuild test-without-building, all unit and UI tests, split over 3 iPhone 17 simulators` | 0 |
