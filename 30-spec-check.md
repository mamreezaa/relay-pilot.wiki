# Spec validation for #30

Round 1 · run: job 254 · 2026-12-23T14:29:07Z

Findings: 2 Minor

Met: 69 of 69 requirements and acceptance criteria

| Requirement | Result | Where | Evidence |
|---|---|---|---|
| R1 | met | `relay-pilot-android/app/build.gradle.kts:27` | `Kotlin and Compose app with minSdk 29; the delivery changes only relay-pilot-android and the test helper builds the backend outside its folder.` |
| R2 | met | `relay-pilot-android/app/build.gradle.kts:10` | `Gradle property serverUrl, default http://localhost:8090, allows only localhost or 127.0.0.1; no settings screen, and the README gives adb reverse.` |
| R3 | met | `relay-pilot-android/app/src/debug/res/xml/network_security_config.xml:3` | `Allows plain HTTP to localhost and 127.0.0.1, the only hosts the build setting accepts, in the debug build that the README builds and installs.` |
| R4 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:46` | `Loads GET /todos when the view model is created; the list shows one row per task in the order of the answer.` |
| R5 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:175` | `Draws an outlined circle for an open task, a blue one with a white tick for a done task, whose title style is struck through.` |
| R6 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:158` | `A row has no click, swipe or long-press handler, and the group in the server's answer is never read or shown.` |
| R7 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:73` | `While the list state is Loading, a small 32 dp spinner shows in the area below the field.` |
| R8 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:77` | `Shows the exact empty text only for a loaded list without tasks, so never before the server has answered.` |
| R9 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:87` | `load() is called only at creation, from Try again and after an add without a loaded list; the view model keeps list, text and message on rotation.` |
| R10 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:57` | `Add and the keyboard's Done key both call add(), which posts the title, appends the returned task and empties the field; the button is never disabled.` |
| R11 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:58` | `The title is trimmed, and an empty one returns before any request.` |
| R12 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:59` | `The task is appended only after the 201, and add() returns at once while a save is running.` |
| R13 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:71` | `A 400 with an error text sets that text unchanged as the message and leaves field and list alone; the app has no length check.` |
| R14 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:53` | `The message is cleared when the text changes and after a successful add.` |
| R15 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/ServerDown.kt:32` | `A failed load shows cloud, message and Try again in place of the list, with field and Add above still usable; Try again sets Loading and loads again.` |
| R16 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:73` | `Any failure of an add other than a refusal sets "Can't reach the server" under the field and keeps text and list; no Try again is added.` |
| R17 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:68` | `If the list wasn't loaded when the add started, the whole list is loaded after the save; a failed load then shows server down with an empty field.` |
| R18 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoClient.kt:66` | `The whole request is limited to 10 seconds, and other statuses, connection errors and unreadable bodies end as failures that show "Can't reach the server".` |
| R19 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:63` | `Title, field and Add are placed above the part that changes with the state, so they are the same in every state, with the stated sizes.` |
| R20 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/Theme.kt:14` | `One fixed set of colours with the spec's values; no dark variant exists and the window theme is always light.` |
| R21 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/Theme.kt:30` | `Every text style uses Inter from four packed fonts (weights 400, 500, 600, 700 read from the files); the licence ships in res/raw.` |
| R22 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:131` | `Titles have no line limit and wrap; the list scrolls by itself and goes to the last row after an add, above the keyboard in portrait.` |
| R23 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/AddTask.kt:95` | `Text sizes are in sp with minimum heights only; the circles have "Open"/"Done", the field the hint "New task", and the message is a polite live region.` |
| R24 | met | `relay-pilot-android/app/src/main/AndroidManifest.xml:8` | `Label "To-do" and an adaptive icon with the iPhone icon's white tick on #2F5BEA, scaled to the visible part of Android's icon.` |
| R25 | met | `relay-pilot-android/ci/emulator-tests.sh:50` | `Runs all emulator tests per given emulator and keeps pictures per Android version; every AC with a screen has a picture call. The runs themselves belong to QA.` |
| R26 | met | `relay-pilot-android/testserver/main.go:123` | `Each test start launches a new process of the real server on a free port, empty, and the tests fill it through its API.` |
| R27 | met | `relay-pilot-android/ci/test.sh:5` | `Runs only testDebugUnitTest; the README gives the emulator test commands and the adb reverse step.` |
| R28 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:63` | `The screen holds only title, field, Add and the list or its states; no code for completing, editing, deleting, groups, search or a share of tasks done.` |
| AC1 | met | `relay-pilot-android/app/build.gradle.kts:27` | `minSdk is 29 and the launcher activity uses nothing newer without a fallback; the delivery has no change for the backend repo.` |
| AC2 | met | `relay-pilot-android/app/build.gradle.kts:33` | `The build setting goes into BuildConfig.SERVER_URL, default http://localhost:8090, and MainActivity uses it when no test address is passed.` |
| AC3 | met | `relay-pilot-android/app/src/debug/res/xml/network_security_config.xml:4` | `The network security config permits plain HTTP to localhost on any port on every Android version, so the default debug build can load from port 8090.` |
| AC4 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoClient.kt:23` | `Keeps the order of the server's array, and the list draws one row for each entry from top to bottom.` |
| AC5 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:176` | `Done: blue circle with a white tick and a struck-through title; open: only a grey outline and a plain title.` |
| AC6 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoClient.kt:26` | `Only id, title and done are read, so a task in a group is a normal row at its place and the group's name shows nowhere.` |
| AC7 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:159` | `The row, its circle and its title have no click handler, so a tap changes nothing and sends nothing.` |
| AC8 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:73` | `The spinner shows below the field while loading; the empty text belongs to the loaded state only and replaces it after the answer.` |
| AC9 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:78` | `Shows exactly "Nothing to do. Add your first task." centred in the space between the field and the navigation bar, without rows.` |
| AC10 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:46` | `The list is loaded once at creation; there is no timer, resume hook or other automatic reload.` |
| AC11 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/MainActivity.kt:14` | `The view model survives the rotation with list, typed text and message, and doesn't load again; an unchanged text doesn't clear the message.` |
| AC12 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:68` | `After the 201 the returned task is appended to the list and the field is emptied, so the placeholder "New task" shows again.` |
| AC13 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/AddTask.kt:99` | `The Done key calls the same add function as the button.` |
| AC14 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:58` | `The title is trimmed before it is sent, and the body is a JSON object with only the title.` |
| AC15 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:59` | `An empty or blank title returns before a request or message; the Add button has no disabled state.` |
| AC16 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:59` | `While the first save runs, further taps return at once, and the row appears only from the server's answer; the POST isn't resent by the client.` |
| AC17 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoClient.kt:52` | `The server's error text from the 400 is passed on unchanged and shown under the field; the typed text and the list stay.` |
| AC18 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:53` | `Deleting a character changes the text and clears the message; the next add with 200 characters is sent and appended without a message.` |
| AC19 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:82` | `A failed first load shows the crossed-out cloud, "Can't reach the server" and Try again below the field, without rows; the field stays editable.` |
| AC20 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:80` | `Try again sets the state to Loading, which shows the spinner instead of the message, and then shows the loaded tasks.` |
| AC21 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:98` | `A load that fails again returns to the server-down state, whose button can be tapped again.` |
| AC22 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:74` | `Sets "Can't reach the server" as the message under the field; the text and the loaded list stay, and Try again belongs only to a failed load.` |
| AC23 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:68` | `After the save from the server-down screen the field is emptied and the whole list is loaded, in the server's order.` |
| AC24 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoViewModel.kt:65` | `The field is emptied after the 201, and the failed load that follows shows the server-down content below it.` |
| AC25 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoClient.kt:32` | `Any status but 200 and unreadable JSON fail the load; for an add, 500 and a 400 without readable error text give "Can't reach the server".` |
| AC26 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoClient.kt:66` | `One 10-second limit covers the whole request, so the spinner shows until then and the server-down screen follows.` |
| AC27 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/AddTask.kt:43` | `Title 32 sp bold at 16; field 56 high, corners 12, outline 1, text 16 sp; Add 8 beside it, 48 high, round, 15 sp semibold, 16 from the edge.` |
| AC28 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:143` | `One card with corners 16, 16 from the edges and below the field; rows at least 56, circle in a 24 box, gap 16, 16 sp title, 1 high line only between rows.` |
| AC29 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/ServerDown.kt:39` | `Centred in this order: 40 wide cloud in #5F5F66, 16 sp #1A1A1A text, and a 48 high round button with a 1 wide blue outline, no fill and 15 sp semibold blue text.` |
| AC30 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/Theme.kt:15` | `All colours are the spec's hex values, fixed in one object and independent of the phone's dark theme.` |
| AC31 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/AddTask.kt:86` | `Outline 2 wide #B3261E with a message, else 2 wide #2F5BEA with focus, else 1 wide #8A8A90; the message is 13 sp #B3261E.` |
| AC32 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/Theme.kt:31` | `The four Inter fonts are app resources with weights 400, 500, 600 and 700, used by all styles without network; the licence is in the neighbouring res/raw.` |
| AC33 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:165` | `The title in a row has no line limit or ellipsis and wraps; the field is single-line with a height of 56.` |
| AC34 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:131` | `Only the list scrolls in portrait; after an add it goes to the last row, and the screen ends at the keyboard, so the row is above it.` |
| AC35 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/AddTask.kt:48` | `Text sizes are in sp, and field, button and rows have only minimum heights, so they grow with the text and Add stays tappable.` |
| AC36 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/AddTask.kt:58` | `The message sits in a polite live region that is always there; the circles are described as Open or Done and the field has the hint "New task".` |
| AC37 | met | `relay-pilot-android/app/src/main/res/drawable/ic_launcher_foreground.xml:14` | `White tick on #2F5BEA; scaled, it reaches about 26 of the 33 allowed from the centre, and the label is "To-do".` |
| AC38 | met | `relay-pilot-android/ci/emulator-tests.sh:64` | `Runs the tests on each given version and keeps results and pictures (also qa-AC12) in a folder named after the version; the QA report itself is only made in QA.` |
| AC39 | met | `relay-pilot-android/testserver/main.go:230` | `Every test starts its own empty server on a free port, fills it through the API, and resets it afterwards; the app gets that server's address.` |
| AC40 | met | `relay-pilot-android/ci/test.sh:5` | `Runs only the unit tests, without an emulator; the README has adb reverse and connectedDebugAndroidTest, which starts the test server helper itself.` |
| AC41 | met | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/AddTask.kt:46` | `Add and the field are the only controls next to the list; rows have no gestures, and no count of done tasks exists.` |

| Severity | Source | Where | Requirement | Finding |
|---|---|---|---|---|
| Minor | `spec validation` | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/TodoScreen.kt:131` |  | `R22 wants the new row in view after an add, also with the keyboard open. In landscape with the keyboard open only the inner list scrolls, not the screen around it, so the new row stays behind the keyboard until the user scrolls (the S2 task plan chose this).` |
| Minor | `spec validation` | `relay-pilot-android/app/src/main/AndroidManifest.xml:6` |  | `The network security config exists only in src/debug. A release build has the same http address but no permission for plain HTTP, so it would always show "Can't reach the server" (R3). The README says to use only the debug build.` |
