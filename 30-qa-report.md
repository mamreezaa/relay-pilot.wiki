# QA report for #30

Run: job 260 · 2026-12-23T15:33:32Z

41 ACs · 41 pass · 0 fail

QA cost $2.95 · 15 min

| AC | Tests | Result | Proof | Reason |
|---|---|---|---|---|
| AC1 | `testAC1AppOpensAndItsLowestVersionIsAndroid10` | pass | ![AC1](/mamreezaa/relay-pilot/wiki/30-qa-report/AC1.png) |  |
| AC2 | `AC2 a debug build takes the address from the start intent`<br>`AC2 a release build ignores the start intent`<br>`AC2 without a setting the address is localhost 8090`<br>`AC2 without an extra the built address counts`<br>`testAC2AppUsesTheAddressItWasBuiltWith` | pass | ![AC2](/mamreezaa/relay-pilot/wiki/30-qa-report/AC2.png) |  |
| AC3 | `testAC3PlainHttpToTheServerWorks` | pass | ![AC3](/mamreezaa/relay-pilot/wiki/30-qa-report/AC3.png) |  |
| AC4 | `AC4 tasks keep the server's order`<br>`AC4 the tasks are loaded once at launch`<br>`AC4 titles stay exactly as the server has them`<br>`testAC4ALongListScrollsToItsLastTask`<br>`testAC4TasksShowOldestFirst`<br>`testAC4TextIsAsHighAsInTheDesign` | pass | ![AC4](/mamreezaa/relay-pilot/wiki/30-qa-report/AC4.png) |  |
| AC5 | `testAC5DoneTasksHaveATickAndAreStruckThrough` | pass | ![AC5](/mamreezaa/relay-pilot/wiki/30-qa-report/AC5.png) |  |
| AC6 | `testAC6ATaskInAGroupIsANormalRow` | pass | ![AC6](/mamreezaa/relay-pilot/wiki/30-qa-report/AC6.png) |  |
| AC7 | `testAC7TappingARowDoesNothing` | pass | ![AC7](/mamreezaa/relay-pilot/wiki/30-qa-report/AC7.png) |  |
| AC8 | `testAC8TheSpinnerShowsUntilTheServerAnswers` | pass | ![AC8](/mamreezaa/relay-pilot/wiki/30-qa-report/AC8.png) |  |
| AC9 | `testAC9AnEmptyListShowsItsText` | pass | ![AC9](/mamreezaa/relay-pilot/wiki/30-qa-report/AC9.png) |  |
| AC10 | `testAC10TheAppDoesNotLoadAgainByItself` | pass | ![AC10](/mamreezaa/relay-pilot/wiki/30-qa-report/AC10.png) |  |
| AC11 | `testAC11TurningThePhoneKeepsEverything` | pass | ![AC11](/mamreezaa/relay-pilot/wiki/30-qa-report/AC11.png) |  |
| AC12 | `AC12 an added task is the last one and the field is empty`<br>`testAC12AnAddedTaskIsTheLastRow` | pass | ![AC12](/mamreezaa/relay-pilot/wiki/30-qa-report/AC12.png) |  |
| AC13 | `testAC13DoneOnTheKeyboardAddsTheTask` | pass | ![AC13](/mamreezaa/relay-pilot/wiki/30-qa-report/AC13.png) |  |
| AC14 | `AC14 spaces around the title are removed`<br>`AC14 the title is sent as JSON`<br>`testAC14SpacesAroundTheTitleAreRemoved` | pass | ![AC14](/mamreezaa/relay-pilot/wiki/30-qa-report/AC14.png) |  |
| AC15 | `AC15 an empty title does nothing`<br>`testAC15AnEmptyTitleDoesNothing` | pass | ![AC15](/mamreezaa/relay-pilot/wiki/30-qa-report/AC15.png) |  |
| AC16 | `AC16 a broken connection doesn't send the task twice`<br>`AC16 repeated adds save once and the task shows after the answer`<br>`testAC16RepeatedTapsAddTheTaskOnce` | pass | ![AC16](/mamreezaa/relay-pilot/wiki/30-qa-report/AC16.png) |  |
| AC17 | `AC17 a refused title gives the server's text`<br>`AC17 a refused title keeps the text and the list`<br>`testAC17ARefusedTitleShowsTheServersMessage`<br>`testAC17InLandscapeTheMessageStaysAboveTheKeyboard` | pass | ![AC17](/mamreezaa/relay-pilot/wiki/30-qa-report/AC17.png) |  |
| AC18 | `AC18 the message goes when the same text is added after all`<br>`AC18 the message goes when the text changes`<br>`testAC18TheMessageGoesWhenTheTextIsEdited` | pass | ![AC18](/mamreezaa/relay-pilot/wiki/30-qa-report/AC18.png) |  |
| AC19 | `testAC19TheServerDownScreenShows` | pass | ![AC19](/mamreezaa/relay-pilot/wiki/30-qa-report/AC19.png) |  |
| AC20 | `AC20 Try again shows the spinner and then the tasks`<br>`testAC20TryAgainLoadsTheTasks` | pass | ![AC20](/mamreezaa/relay-pilot/wiki/30-qa-report/AC20.png) |  |
| AC21 | `AC21 Try again can fail and be repeated`<br>`testAC21TryAgainCanFailAgain` | pass | ![AC21](/mamreezaa/relay-pilot/wiki/30-qa-report/AC21.png) |  |
| AC22 | `testAC22AFailedAddKeepsTheTextAndTheList` | pass | ![AC22](/mamreezaa/relay-pilot/wiki/30-qa-report/AC22.png) |  |
| AC23 | `AC23 a task added after a failed load brings up the whole list`<br>`testAC23AnAddFromTheServerDownScreenShowsTheWholeList` | pass | ![AC23](/mamreezaa/relay-pilot/wiki/30-qa-report/AC23.png) |  |
| AC24 | `AC24 when the load after an add fails the field is empty`<br>`testAC24WhenTheLoadAfterAnAddFailsTheFieldIsEmpty` | pass | ![AC24](/mamreezaa/relay-pilot/wiki/30-qa-report/AC24.png) |  |
| AC25 | `AC25 other error statuses and unreadable answers are failures`<br>`testAC25ErrorAnswersToALoadShowTheServerDownScreen`<br>`testAC25ErrorAnswersToAnAddShowTheMessage` | pass | ![AC25](/mamreezaa/relay-pilot/wiki/30-qa-report/AC25.png) |  |
| AC26 | `AC26 a load without an answer fails after the time limit`<br>`AC26 an add without an answer fails after the time limit`<br>`AC26 the time limit is for the whole answer`<br>`testAC26NoAnswerCountsAsServerDown` | pass | ![AC26](/mamreezaa/relay-pilot/wiki/30-qa-report/AC26.png) |  |
| AC27 | `testAC27TheTopHasItsSizesInEveryState` | pass | ![AC27](/mamreezaa/relay-pilot/wiki/30-qa-report/AC27.png) |  |
| AC28 | `testAC28TheListIsOneCard` | pass | ![AC28](/mamreezaa/relay-pilot/wiki/30-qa-report/AC28.png) |  |
| AC29 | `testAC29TheServerDownContentHasItsSizes` | pass | ![AC29](/mamreezaa/relay-pilot/wiki/30-qa-report/AC29.png) |  |
| AC30 | `testAC30TheColoursMatchAlsoInDarkMode` | pass | ![AC30](/mamreezaa/relay-pilot/wiki/30-qa-report/AC30.png) |  |
| AC31 | `testAC31TheOutlineShowsTheFieldsState` | pass | ![AC31](/mamreezaa/relay-pilot/wiki/30-qa-report/AC31.png) |  |
| AC32 | `testAC32InterComesFromTheAppItself` | pass | ![AC32](/mamreezaa/relay-pilot/wiki/30-qa-report/AC32.png) |  |
| AC33 | `testAC33ALongTitleWrapsInTheListOnly` | pass | ![AC33](/mamreezaa/relay-pilot/wiki/30-qa-report/AC33.png) |  |
| AC34 | `AC34 the list scrolls to the end once per added task`<br>`testAC34AnAddedTaskIsVisibleAboveTheKeyboard` | pass | ![AC34](/mamreezaa/relay-pilot/wiki/30-qa-report/AC34.png) |  |
| AC35 | `testAC35TextFollowsThePhonesTextSize` | pass | ![AC35](/mamreezaa/relay-pilot/wiki/30-qa-report/AC35.png) |  |
| AC36 | `testAC36ScreenReadersGetTheNamesAndTheMessage` | pass | ![AC36](/mamreezaa/relay-pilot/wiki/30-qa-report/AC36.png) |  |
| AC37 | `testAC37TheHomeScreenShowsNameAndIcon` | pass | ![AC37](/mamreezaa/relay-pilot/wiki/30-qa-report/AC37.png) |  |
| AC38 | `AC38 a command without pictures or results counts as failed`<br>`AC38 a failure on one version doesn't stop the other`<br>`AC38 the pictures and results of both Android versions are kept` | pass |  |  |
| AC39 | `testAC39ATaskOnPort8090NeverShows`<br>`testAC39EveryStartGivesAnEmptyServerOnAPortOtherThan8090`<br>`testAC39TheProxyCountsRequests` | pass | ![AC39](/mamreezaa/relay-pilot/wiki/30-qa-report/AC39.png) |  |
| AC40 | `AC40 ci script runs the unit tests and nothing that needs an emulator` | pass |  |  |
| AC41 | `testAC41ThereAreNoOtherControls` | pass | ![AC41](/mamreezaa/relay-pilot/wiki/30-qa-report/AC41.png) |  |

## Smoke test

| Step | What to do | Result | Proof | What was seen |
|---|---|---|---|---|
| Step 1 | ``Android: restart the server, run `adb reverse tcp:8090 tcp:8090`, `curl -d '{"title":"Buy milk"}' localhost:8090/todos`, `curl -d '{"title":"Call mum"}' localhost:8090/todos` and `curl -X POST localhost:8090/todos/2/complete`, then open the app. "Buy milk" shows with an empty circle, and below it "Call mum" with a tick, struck through.`` | works | ![Step1](/mamreezaa/relay-pilot/wiki/30-qa-report/Step1.png) | `"Buy milk" has an empty circle; below it "Call mum" has a white tick in a blue circle and is struck through.` |
| Step 2 | ``Android: restart the server, run `adb reverse tcp:8090 tcp:8090` and open the app. "Nothing to do. Add your first task." shows and there are no rows.`` | works | ![Step2](/mamreezaa/relay-pilot/wiki/30-qa-report/Step2.png) | `"Nothing to do. Add your first task." shows below the field, and there are no rows.` |
| Step 3 | ``Android: restart the server, run `adb reverse tcp:8090 tcp:8090`, open the app, type " Oat milk " and tap Add. "Oat milk" is the last row, the field is empty, and `curl localhost:8090/todos` shows `"title":"Oat milk"`.`` | works | ![Step3](/mamreezaa/relay-pilot/wiki/30-qa-report/Step3.png) | `"Oat milk" is the only and last row, the field shows "New task" again, and the server has "title":"Oat milk" without the spaces.` |
| Step 4 | ``Android: restart the server, run `adb reverse tcp:8090 tcp:8090`, open the app, type three spaces and tap Add. Nothing changes, no message shows, and `curl localhost:8090/todos` prints `[]`.`` | works | ![Step4](/mamreezaa/relay-pilot/wiki/30-qa-report/Step4.png) | `After Add the three spaces are still in the field, nothing else changed, no message shows, and the server prints [].` |
| Step 5 | ``Android: restart the server, run `adb reverse tcp:8090 tcp:8090`, open the app, put 201 letters in the field, tap Add, and then delete one letter. After Add, "title must be 1-200 characters" shows in red under the field and the text is still there; after the deletion the message is gone.`` | works | ![Step5](/mamreezaa/relay-pilot/wiki/30-qa-report/Step5.png) | `"title must be 1-200 characters" shows in red under the field with all 201 letters still there; after one deletion the message is gone.` |
| Step 6 | ``Android: stop the server and open the app; then start the server, run `adb reverse tcp:8090 tcp:8090` and `curl -d '{"title":"Buy milk"}' localhost:8090/todos`, and tap Try again. First "Can't reach the server" shows with a crossed-out cloud and Try again, and after the tap "Buy milk" shows.`` | works | ![Step6](/mamreezaa/relay-pilot/wiki/30-qa-report/Step6.png) | `First the crossed-out cloud, "Can't reach the server" and Try again showed; after the tap "Buy milk" shows.` |
| Step 7 | ``Android: restart the server, run `adb reverse tcp:8090 tcp:8090` and `curl -d '{"title":"Buy milk"}' localhost:8090/todos`, open the app, stop the server, type "Oat milk" and tap Add. "Can't reach the server" shows in red under the field, "Oat milk" is still in the field and "Buy milk" is still listed.`` | works | ![Step7](/mamreezaa/relay-pilot/wiki/30-qa-report/Step7.png) | `"Can't reach the server" shows in red under the field, "Oat milk" is still in the field and "Buy milk" is still listed.` |
| Step 8 | ``Android: stop the server and open the app; then start the server, run `adb reverse tcp:8090 tcp:8090` and `curl -d '{"title":"Buy milk"}' localhost:8090/todos`, type "Oat milk" in the app and tap Add. "Buy milk" and "Oat milk" show in this order and the server-down message is gone.`` | works | ![Step8](/mamreezaa/relay-pilot/wiki/30-qa-report/Step8.png) | `"Buy milk" and "Oat milk" show in this order, the field is empty and the server-down message is gone.` |
| Step 9 | ``Android: restart the server, run `adb reverse tcp:8090 tcp:8090` and `curl -d '{"title":"Buy milk"}' localhost:8090/todos`, open the app, type "Eggs" without adding it, and turn the emulator to landscape. "Buy milk" is still listed and "Eggs" is still in the field.`` | works | ![Step9](/mamreezaa/relay-pilot/wiki/30-qa-report/Step9.png) | `In landscape "Buy milk" is still listed and "Eggs" is still in the field.` |
| Step 10 | `Android: open the list of all apps on the phone. The app is called "To-do" and its icon is a complete white tick on blue.` | works | ![Step10](/mamreezaa/relay-pilot/wiki/30-qa-report/Step10.png) | `In the list of all apps the app is called "To-do" and its icon is a complete white tick on blue.` |

## Repos

| Repo | Branch | Command | Exit |
|---|---|---|---|
| `mamreezaa/relay-pilot-backend` | `main` | `ci/test.sh (go vet, go test -v ./...)` | 0 |
| `mamreezaa/relay-pilot-android` | `feature/30-todo-list-for-android` | `ci/test.sh` | 0 |
| `mamreezaa/relay-pilot-android` | `feature/30-todo-list-for-android` | `ci/emulator-tests.sh emulator-5556 -PbackendDir=<ws>/repos/relay-pilot-backend (Android 17)` | 0 |
| `mamreezaa/relay-pilot-android` | `feature/30-todo-list-for-android` | `ci/emulator-tests.sh emulator-5554 -PbackendDir=<ws>/repos/relay-pilot-backend (Android 10, run 1: 47 of 48, AC41 test: testserver helper picked a port another program held on 127.0.0.1; server start timed out before the app opened)` | 1 |
| `mamreezaa/relay-pilot-android` | `feature/30-todo-list-for-android` | `ci/emulator-tests.sh emulator-5554 -PbackendDir=<ws>/repos/relay-pilot-backend (Android 10, run 2: 47 of 48, AC12 test: testserver helper picked a port another program held on 127.0.0.1; server start timed out before the app opened)` | 1 |
| `mamreezaa/relay-pilot-android` | `feature/30-todo-list-for-android` | `ci/emulator-tests.sh emulator-5554 -PbackendDir=<ws>/repos/relay-pilot-backend (Android 10, run 3, nothing changed: 48 of 48; this run counts)` | 0 |
