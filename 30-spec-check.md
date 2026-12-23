# Spec validation for #30

Round 2 · run: job 259 · 2026-12-23T15:18:33Z

Findings: none

Met: 69 of 69 requirements and acceptance criteria

| Requirement | Result | Where | Evidence |
|---|---|---|---|
| R1 | met | `relay-pilot-android/app/build.gradle.kts:27` | `Kotlin/Compose app with minSdk 29; on GitHub the backend repo has no #30 branch and its newest main commit is from #21.` |
| R2 | met | `relay-pilot-android/app/build.gradle.kts:10` | `serverUrl build property, default http://localhost:8090, localhost or 127.0.0.1 with any port; no settings screen; README gives the adb reverse step.` |
| R3 | met | `relay-pilot-android/app/src/debug/res/xml/network_security_config.xml:3` | `Cleartext HTTP is allowed for localhost and 127.0.0.1, the only hosts the build accepts. This is in the debug build, the one the README installs; a release build has no HTTP permission.` |
| R4 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:46` | `The view model loads GET /todos on creation; TaskList shows one row per task in the order of the answer.` |
| R5 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:176` | `Done draws a white tick on a filled circle and the title uses a line-through style; open draws only an outline.` |
| R6 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:158` | `TaskRow has no click handler and shows only circle and title; the group isn't parsed.` |
| R7 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:73` | `ListState.Loading shows a 32 dp progress indicator in the list's place.` |
| R8 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:78` | `The text shows only for a loaded, empty list.` |
| R9 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:45` | `load() is called only on creation, by retry() and after a save without a loaded list; all state is in the view model, so turning keeps it.` |
| R10 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:57` | `Add and the keyboard's Done both call add(), which POSTs, appends the returned task after a 201 and empties the field; the button is always enabled.` |
| R11 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:58` | `The title is trimmed, and add() returns when nothing is left.` |
| R12 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:59` | `add() returns while a save runs; the row is added only from the server's 201 answer.` |
| R13 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:72` | `The server's error text of a 400 becomes the message under the field; draft and list stay; there is no length check in the app.` |
| R14 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:53` | `The message is cleared when the text changes and after a successful add.` |
| R15 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/ServerDown.kt:32` | `Failed state shows cloud, text and Try again in the list's place; the field and Add are drawn above it in every state; retry() loads again through the spinner.` |
| R16 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:74` | `A failed add sets "Can't reach the server" as the message; draft and list aren't touched, so no Try again shows with a loaded list.` |
| R17 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:68` | `When the list wasn't loaded before the save, load() cancels a running load and loads the whole list; the draft is already empty if that fails.` |
| R18 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoClient.kt:66` | `The whole request is limited to 10 s; other statuses, connection errors and JSON errors all throw and end as Failed or the message.` |
| R19 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:63` | `Title, field and Add are the fixed top part of the one screen in all states, with the stated sizes.` |
| R20 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/Theme.kt:14` | `One set of fixed colours, no use of the phone's dark mode; the bars' icons are always dark.` |
| R21 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/Theme.kt:30` | `All text styles use the packed Inter family in 400, 500, 600 and 700; the OFL licence is in res/raw and ships with the app.` |
| R22 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:131` | `Titles have no line limit; the LazyColumn scrolls below the fixed top part and goes to the last row after an add, above the keyboard through imePadding.` |
| R23 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:173` | `Circles are described as Done or Open, the field has the hint "New task", the message is a polite live region, and texts are in sp with minimum heights only.` |
| R24 | met | `relay-pilot-android/app/src/main/AndroidManifest.xml:7` | `Label "To-do" and an adaptive icon with a white tick on #2F5BEA.` |
| R25 | met | `relay-pilot-android/ci/emulator-tests.sh:50` | `Runs all emulator tests per given emulator and keeps pictures and results per Android version; tests save a picture for each AC with a screen. The runs themselves are QA's; not run here.` |
| R26 | met | `relay-pilot-android/testserver/main.go:118` | `Each test gets a new process built from the backend, with empty data, and fills it through the API.` |
| R27 | met | `relay-pilot-android/ci/test.sh:5` | `Runs only testDebugUnitTest; the README has the emulator test command and the adb reverse step.` |
| R28 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:158` | `Rows are read-only and the only actions are Add, the field and Try again; no out-of-scope feature exists.` |
| AC1 | met | `relay-pilot-android/app/build.gradle.kts:27` | `minSdk is 29, checked on the installed app by the test for AC1; the backend repo on GitHub has no commit for #30.` |
| AC2 | met | `relay-pilot-android/app/build.gradle.kts:33` | `The address goes into BuildConfig.SERVER_URL, which MainActivity uses; default port 8090, -PserverUrl=http://localhost:9000 for another.` |
| AC3 | met | `relay-pilot-android/app/src/debug/res/xml/network_security_config.xml:4` | `The default (debug) build may use plain HTTP to localhost, so GET /todos is allowed on Android 10 and newer.` |
| AC4 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:146` | `One row per task, in the order of the server's array.` |
| AC5 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:177` | `Open: outline circle and plain title. Done: white tick on a #2F5BEA circle and a struck-through title.` |
| AC6 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoClient.kt:26` | `Only id, title and done are read, so a grouped task is a normal row and the group's name shows nowhere.` |
| AC7 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:159` | `The row, circle and title have no click handler, so a tap sends nothing and changes nothing.` |
| AC8 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:73` | `While loading only the spinner shows below the field; the empty text needs a loaded, empty list.` |
| AC9 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:78` | `Shows exactly "Nothing to do. Add your first task." centred in the space below the field, without rows.` |
| AC10 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:46` | `One load on creation; there is no timer, resume or refresh that loads again.` |
| AC11 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:30` | `List, typed text and message are in the view model, which survives turning; it loads only when created.` |
| AC12 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:68` | `Appends the task from the 201 to the end and empties the field, so the placeholder shows again.` |
| AC13 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/AddTask.kt:99` | `The keyboard's Done calls the same add as the button.` |
| AC14 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:58` | `The trimmed title is sent as {"title":"Oat milk"} and the row shows the server's answer.` |
| AC15 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:59` | `An empty trimmed title returns before any request or message; the button has no disabled state.` |
| AC16 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:59` | `Taps during a save return at once, and the row appears only after the server's answer.` |
| AC17 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoClient.kt:52` | `The 400's error text is passed on unchanged and shows under the field; the 201 characters and the list stay.` |
| AC18 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:53` | `Any change of the text clears the message; the next add with 200 characters is sent and appended.` |
| AC19 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:82` | `A failed load shows cloud, text and Try again below the field, without rows; field and Add stay usable.` |
| AC20 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:80` | `retry() sets the loading state, so the spinner replaces the message, and then the loaded tasks show.` |
| AC21 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:98` | `A failed retry ends in Failed again, so the message and a working Try again show again.` |
| AC22 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:74` | `The message shows under the field; draft and loaded list are unchanged, so there is no Try again.` |
| AC23 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:68` | `After the save from the failed state the whole list is loaded, in the server's order, and the field is empty.` |
| AC24 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:65` | `The field is emptied after the 201, before the load; its 500 then shows the server-down screen.` |
| AC25 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoClient.kt:32` | `Every status but 200 or 201 and unreadable JSON throw, also a 400 without a readable error text; loads show the server-down screen, adds the message.` |
| AC26 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoClient.kt:66` | `withTimeoutOrNull ends the whole request after 10 s, without waiting for the blocked thread; until then the spinner shows.` |
| AC27 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/AddTask.kt:44` | `Title 32 sp bold at 16; field 56 high, 12 corners, 1 outline, 16 sp; Add 8 beside it, 48 high, round, 15 sp semibold, 16 from the edge.` |
| AC28 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:149` | `One card with 16 corners and 16 margins; rows at least 56 high with 24 circle, 16 gap, 16 sp title; a 1 dp line above every row but the first.` |
| AC29 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/ServerDown.kt:39` | `Centred column: 40 cloud #5F5F66, 16 sp text #1A1A1A, Try again 48 high, round, 1 dp #2F5BEA outline, no fill, 15 sp semibold.` |
| AC30 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/Theme.kt:15` | `All listed colours have the stated values as constants and don't depend on dark mode.` |
| AC31 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/AddTask.kt:86` | `Error 2 dp #B3261E comes before focus 2 dp #2F5BEA, else 1 dp #8A8A90; the message is 13 sp #B3261E.` |
| AC32 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/Theme.kt:31` | `The four packed files are Inter in 400, 500, 600 and 700 (checked in the files); the licence is in the neighbouring res/raw, as res/font takes only fonts.` |
| AC33 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:165` | `The list title has no line limit or ellipsis; the field is singleLine and stays 56 high.` |
| AC34 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:131` | `The list scrolls alone and goes to the last row after an add; imePadding ends it above the open keyboard.` |
| AC35 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/AddTask.kt:48` | `Texts are in sp and Add, field and rows have only minimum heights, so they grow and Add can be tapped.` |
| AC36 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/AddTask.kt:58` | `The message's box is a polite live region and takes no focus; circles are "Open" and "Done", the field's hint is "New task".` |
| AC37 | met | `relay-pilot-android/app/src/main/res/drawable/ic_launcher_foreground.xml:9` | `The scaled tick with its stroke reaches about 26 of the allowed 33 from the centre, white on #2F5BEA; the label is "To-do".` |
| AC38 | met | `relay-pilot-android/ci/emulator-tests.sh:64` | `Gives results and pictures (for AC12 too) in a folder named after each Android version. The QA report itself isn't in the repo and wasn't checked here.` |
| AC39 | met | `relay-pilot-android/testserver/main.go:123` | `Every start launches an empty real server on a free port, mapped with adb reverse; the test for AC5 adds and completes its tasks through the API.` |
| AC40 | met | `relay-pilot-android/ci/test.sh:5` | `Runs the unit tests only; README commands run the emulator tests, whose helper sets adb reverse. Read, not run here.` |
| AC41 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:159` | `With a list only the field and Add are controls; rows have no swipe, long press or click, and no count of done tasks exists.` |

No findings.
