# QA report for #30

Run: job 256 · 2026-12-23T15:10:53Z

41 ACs · 40 pass · 1 fail

QA cost $1.56 · 6 min

| AC | Tests | Result | Proof | Reason |
|---|---|---|---|---|
| AC1 | `testAC1AppOpensAndItsLowestVersionIsAndroid10` | pass | ![AC1](/mamreezaa/relay-pilot/wiki/30-qa-report/AC1.png) |  |
| AC2 | `testAC2AppUsesTheAddressItWasBuiltWith`<br>`AC2 without an extra the built address counts`<br>`AC2 a debug build takes the address from the start intent`<br>`AC2 without a setting the address is localhost 8090`<br>`AC2 a release build ignores the start intent` | pass | ![AC2](/mamreezaa/relay-pilot/wiki/30-qa-report/AC2.png) |  |
| AC3 | `testAC3PlainHttpToTheServerWorks` | pass | ![AC3](/mamreezaa/relay-pilot/wiki/30-qa-report/AC3.png) |  |
| AC4 | `testAC4TasksShowOldestFirst`<br>`testAC4ALongListScrollsToItsLastTask`<br>`testAC4TextIsAsHighAsInTheDesign`<br>`AC4 the tasks are loaded once at launch`<br>`AC4 tasks keep the server's order`<br>`AC4 titles stay exactly as the server has them` | pass | ![AC4](/mamreezaa/relay-pilot/wiki/30-qa-report/AC4.png) |  |
| AC5 | `testAC5DoneTasksHaveATickAndAreStruckThrough` | pass | ![AC5](/mamreezaa/relay-pilot/wiki/30-qa-report/AC5.png) |  |
| AC6 | `testAC6ATaskInAGroupIsANormalRow` | pass | ![AC6](/mamreezaa/relay-pilot/wiki/30-qa-report/AC6.png) |  |
| AC7 | `testAC7TappingARowDoesNothing` | pass | ![AC7](/mamreezaa/relay-pilot/wiki/30-qa-report/AC7.png) |  |
| AC8 | `testAC8TheSpinnerShowsUntilTheServerAnswers` | pass | ![AC8](/mamreezaa/relay-pilot/wiki/30-qa-report/AC8.png) |  |
| AC9 | `testAC9AnEmptyListShowsItsText` | pass | ![AC9](/mamreezaa/relay-pilot/wiki/30-qa-report/AC9.png) |  |
| AC10 | `testAC10TheAppDoesNotLoadAgainByItself` | pass | ![AC10](/mamreezaa/relay-pilot/wiki/30-qa-report/AC10.png) |  |
| AC11 | `testAC11TurningThePhoneKeepsEverything` | pass | ![AC11](/mamreezaa/relay-pilot/wiki/30-qa-report/AC11.png) |  |
| AC12 | `testAC12AnAddedTaskIsTheLastRow`<br>`AC12 an added task is the last one and the field is empty` | pass | ![AC12](/mamreezaa/relay-pilot/wiki/30-qa-report/AC12.png) |  |
| AC13 | `testAC13DoneOnTheKeyboardAddsTheTask` | pass | ![AC13](/mamreezaa/relay-pilot/wiki/30-qa-report/AC13.png) |  |
| AC14 | `testAC14SpacesAroundTheTitleAreRemoved`<br>`AC14 spaces around the title are removed`<br>`AC14 the title is sent as JSON` | pass | ![AC14](/mamreezaa/relay-pilot/wiki/30-qa-report/AC14.png) |  |
| AC15 | `testAC15AnEmptyTitleDoesNothing`<br>`AC15 an empty title does nothing` | pass | ![AC15](/mamreezaa/relay-pilot/wiki/30-qa-report/AC15.png) |  |
| AC16 | `testAC16RepeatedTapsAddTheTaskOnce`<br>`AC16 repeated adds save once and the task shows after the answer`<br>`AC16 a broken connection doesn't send the task twice` | pass | ![AC16](/mamreezaa/relay-pilot/wiki/30-qa-report/AC16.png) |  |
| AC17 | `testAC17InLandscapeTheMessageStaysAboveTheKeyboard`<br>`testAC17ARefusedTitleShowsTheServersMessage`<br>`AC17 a refused title keeps the text and the list`<br>`AC17 a refused title gives the server's text` | pass | ![AC17](/mamreezaa/relay-pilot/wiki/30-qa-report/AC17.png) |  |
| AC18 | `testAC18TheMessageGoesWhenTheTextIsEdited`<br>`AC18 the message goes when the text changes`<br>`AC18 the message goes when the same text is added after all` | pass | ![AC18](/mamreezaa/relay-pilot/wiki/30-qa-report/AC18.png) |  |
| AC19 | `testAC19TheServerDownScreenShows` | pass | ![AC19](/mamreezaa/relay-pilot/wiki/30-qa-report/AC19.png) |  |
| AC20 | `testAC20TryAgainLoadsTheTasks`<br>`AC20 Try again shows the spinner and then the tasks` | pass | ![AC20](/mamreezaa/relay-pilot/wiki/30-qa-report/AC20.png) |  |
| AC21 | `testAC21TryAgainCanFailAgain`<br>`AC21 Try again can fail and be repeated` | pass | ![AC21](/mamreezaa/relay-pilot/wiki/30-qa-report/AC21.png) |  |
| AC22 | `testAC22AFailedAddKeepsTheTextAndTheList` | pass | ![AC22](/mamreezaa/relay-pilot/wiki/30-qa-report/AC22.png) |  |
| AC23 | `testAC23AnAddFromTheServerDownScreenShowsTheWholeList`<br>`AC23 a task added after a failed load brings up the whole list` | pass | ![AC23](/mamreezaa/relay-pilot/wiki/30-qa-report/AC23.png) |  |
| AC24 | `testAC24WhenTheLoadAfterAnAddFailsTheFieldIsEmpty`<br>`AC24 when the load after an add fails the field is empty` | pass | ![AC24](/mamreezaa/relay-pilot/wiki/30-qa-report/AC24.png) |  |
| AC25 | `testAC25ErrorAnswersToALoadShowTheServerDownScreen`<br>`testAC25ErrorAnswersToAnAddShowTheMessage`<br>`AC25 other error statuses and unreadable answers are failures` | pass | ![AC25](/mamreezaa/relay-pilot/wiki/30-qa-report/AC25.png) |  |
| AC26 | `testAC26NoAnswerCountsAsServerDown`<br>`AC26 an add without an answer fails after the time limit`<br>`AC26 a load without an answer fails after the time limit`<br>`AC26 the time limit is for the whole answer` | pass | ![AC26](/mamreezaa/relay-pilot/wiki/30-qa-report/AC26.png) |  |
| AC27 | `testAC27TheTopHasItsSizesInEveryState` | pass | ![AC27](/mamreezaa/relay-pilot/wiki/30-qa-report/AC27.png) |  |
| AC28 | `testAC28TheListIsOneCard` | pass | ![AC28](/mamreezaa/relay-pilot/wiki/30-qa-report/AC28.png) |  |
| AC29 | `testAC29TheServerDownContentHasItsSizes` | pass | ![AC29](/mamreezaa/relay-pilot/wiki/30-qa-report/AC29.png) |  |
| AC30 | `testAC30TheColoursMatchAlsoInDarkMode` | fail | ![AC30](/mamreezaa/relay-pilot/wiki/30-qa-report/AC30.png) | ``fails on Android 10: testAC30TheColoursMatchAlsoInDarkMode: night mode expected 32 but was 16. The test's `cmd uimode night yes` is refused there (needs MODIFY_DAY_NIGHT_MODE), so dark mode isn't test`` |
| AC31 | `testAC31TheOutlineShowsTheFieldsState` | pass | ![AC31](/mamreezaa/relay-pilot/wiki/30-qa-report/AC31.png) |  |
| AC32 | `testAC32InterComesFromTheAppItself` | pass | ![AC32](/mamreezaa/relay-pilot/wiki/30-qa-report/AC32.png) |  |
| AC33 | `testAC33ALongTitleWrapsInTheListOnly` | pass | ![AC33](/mamreezaa/relay-pilot/wiki/30-qa-report/AC33.png) |  |
| AC34 | `testAC34AnAddedTaskIsVisibleAboveTheKeyboard`<br>`AC34 the list scrolls to the end once per added task` | pass | ![AC34](/mamreezaa/relay-pilot/wiki/30-qa-report/AC34.png) |  |
| AC35 | `testAC35TextFollowsThePhonesTextSize` | pass | ![AC35](/mamreezaa/relay-pilot/wiki/30-qa-report/AC35.png) |  |
| AC36 | `testAC36ScreenReadersGetTheNamesAndTheMessage` | pass | ![AC36](/mamreezaa/relay-pilot/wiki/30-qa-report/AC36.png) |  |
| AC37 | `testAC37TheHomeScreenShowsNameAndIcon` | pass | ![AC37](/mamreezaa/relay-pilot/wiki/30-qa-report/AC37.png) |  |
| AC38 | `AC38 a failure on one version doesn't stop the other`<br>`AC38 the pictures and results of both Android versions are kept`<br>`AC38 a command without pictures or results counts as failed` | pass |  |  |
| AC39 | `testAC39ATaskOnPort8090NeverShows`<br>`testAC39EveryStartGivesAnEmptyServerOnAPortOtherThan8090`<br>`testAC39TheProxyCountsRequests` | pass | ![AC39](/mamreezaa/relay-pilot/wiki/30-qa-report/AC39.png) |  |
| AC40 | `AC40 ci script runs the unit tests and nothing that needs an emulator` | pass |  |  |
| AC41 | `testAC41ThereAreNoOtherControls` | pass | ![AC41](/mamreezaa/relay-pilot/wiki/30-qa-report/AC41.png) |  |

## Smoke test

Smoke test: not run, because tests failed.

## Repos

| Repo | Branch | Command | Exit |
|---|---|---|---|
| `mamreezaa/relay-pilot-backend` | `main` | `ci/test.sh` | 0 |
| `mamreezaa/relay-pilot-backend` | `main` | `go test -v ./...` | 0 |
| `mamreezaa/relay-pilot-android` | `feature/30-todo-list-for-android` | `ci/test.sh` | 0 |
| `mamreezaa/relay-pilot-android` | `feature/30-todo-list-for-android` | `ci/emulator-tests.sh emulator-5554 --continue (Android 17)` | 0 |
| `mamreezaa/relay-pilot-android` | `feature/30-todo-list-for-android` | `ci/emulator-tests.sh emulator-5554 --continue (Android 10)` | 1 |
