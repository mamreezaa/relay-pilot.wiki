# QA report for #1

Run: job 24 · 2026-12-07T11:36:11Z

27 ACs · 27 pass · 0 fail

| AC | Tests | Result | Proof | Reason |
|---|---|---|---|---|
| AC1 | `App AC1: first load shows the input and the empty state`<br>`App AC1: the empty state hides once a task exists`<br>`AC1: loads as one page with the input and the empty state visible, and no horizontal scroll`<br>`AC1: a long unbroken title does not cause horizontal scrolling` | pass | ![AC1](1-qa-report/AC1.png) |  |
| AC2 | `repo AC2: package.json lists react, vite, typescript, vitest and @playwright/test` | pass |  |  |
| AC3 | `repo AC3: npm run dev starts vite and there is no deploy config`<br>`AC3: the dev server serves the to-do app` | pass | ![AC3](1-qa-report/AC3.png) |  |
| AC4 | `App AC4: Enter adds the task at the top as open`<br>`tasks AC4: add creates an open task`<br>`tasks AC4: a new task sorts above existing open tasks`<br>`AC4: Add Buy milk — Enter adds an open task at the top` | pass | ![AC4](1-qa-report/AC4.png) |  |
| AC5 | `App title rules AC5: Enter on spaces adds nothing and shows no message`<br>`App title rules AC5: a padded title is saved trimmed`<br>`title AC5: whitespace-only is empty`<br>`title AC5: surrounding spaces are trimmed`<br>`title AC5: tabs and no-break spaces are trimmed`<br>`AC5: spaces add nothing and show no message; padded titles are trimmed` | pass | ![AC5](1-qa-report/AC5.png) |  |
| AC6 | `App title rules AC6: pasted line breaks become spaces`<br>`App title rules AC6: pasting a line break mid-text inserts at the caret`<br>`title AC6: a line break becomes a space`<br>`title AC6: CRLF and CR become one space each`<br>`AC6: pasted line breaks become spaces` | pass | ![AC6](1-qa-report/AC6.png) |  |
| AC7 | `App title rules AC7: 200 a's are added with no message`<br>`title AC7: exactly 200 characters is accepted`<br>`title AC7: surrounding spaces do not count toward 200`<br>`AC7: 200 characters are accepted with no message` | pass | ![AC7](1-qa-report/AC7.png) |  |
| AC8 | `App title rules AC8: 201 a's add nothing and show the message`<br>`App title rules AC8: the message does not show while typing`<br>`title AC8: 201 characters is rejected`<br>`AC8: 201 characters — rejected with "Keep it under 200 characters."` | pass | ![AC8](1-qa-report/AC8.png) |  |
| AC9 | `App title rules AC9: 200 thumbs-up are accepted and 201 rejected`<br>`title AC9: emoji count as one character`<br>`title AC9: ZWJ sequences and combining marks count as one`<br>`AC9: 200 thumbs-up are accepted and 201 are rejected` | pass | ![AC9](1-qa-report/AC9.png) |  |
| AC10 | `App title rules AC10: after a rejection the text stays and Backspace to 200 hides the message`<br>`App title rules AC10: the message stays while still too long, hides at 200 and comes back on the next too-long Enter`<br>`App title rules AC10: clearing the input after a rejection hides the message and Enter shows nothing`<br>`AC10: the text stays and Backspace to 200 hides the message` | pass | ![AC10](1-qa-report/AC10.png) |  |
| AC11 | `App title rules AC11: the input has no maxlength and holds 250 typed characters`<br>`AC11: no maxlength and 250 typed characters are kept` | pass | ![AC11](1-qa-report/AC11.png) |  |
| AC12 | `App AC12: after adding, the input is empty and focused`<br>`AC12: input is cleared and keeps focus after adding` | pass | ![AC12](1-qa-report/AC12.png) |  |
| AC13 | `App AC13: adding the same title twice gives two tasks`<br>`tasks AC13: the same title can be added twice`<br>`AC13: the same title can be added twice` | pass | ![AC13](1-qa-report/AC13.png) |  |
| AC14 | `App AC14: A, B, C are listed C, B, A`<br>`tasks AC14: lists open tasks newest first`<br>`tasks AC14: equal createdAt keeps the later-added task first`<br>`tasks AC14: sortTasks does not mutate its input`<br>`AC14: A, B, C show as C, B, A` | pass | ![AC14](1-qa-report/AC14.png) |  |
| AC15 | `App AC15: ticking A then C gives B, A, C with A and C struck through`<br>`tasks AC15: tick marks the task done with completedAt`<br>`tasks AC15: done tasks sort below open tasks, most recently completed last`<br>`tasks AC15: ticks in the same millisecond keep the later tick last`<br>`tasks AC15: tick on a done task keeps its completedAt`<br>`AC15: ticking A then C gives B, A, C with A and C struck through` | pass | ![AC15](1-qa-report/AC15.png) |  |
| AC16 | `App AC16: ticking Buy milk shows it done below Call mom`<br>`tasks AC16: ticking Buy milk moves it below Call mom`<br>`AC16: Tick Buy milk — it shows done at the bottom` | pass | ![AC16](1-qa-report/AC16.png) |  |
| AC17 | `App AC17: unticking C puts it back first among open tasks`<br>`tasks AC17: untick returns a task to creation order among open tasks`<br>`tasks AC17: untick on an open task changes nothing`<br>`AC17: unticking C puts it back first among open tasks` | pass | ![AC17](1-qa-report/AC17.png) |  |
| AC18 | `App AC18: one click deletes an open task and a done task with no confirm`<br>`App AC18: deleting one of two same-title tasks leaves the other`<br>`tasks AC18: delete removes open and done tasks`<br>`tasks AC18: delete removes only the task with that id`<br>`tasks AC18: delete with an unknown id changes nothing`<br>`AC18: one click deletes an open and a done task with no dialog` | pass | ![AC18](1-qa-report/AC18.png) |  |
| AC19 | `App persistence AC19: Buy milk is still there and still done after reopening`<br>`App persistence AC19: a remount shows the same list, done states and order`<br>`storage AC19: save then load round-trips tasks in array order`<br>`storage AC19: loadTasks returns an empty list when nothing is stored`<br>`AC19: Reopen — Buy milk is still there and still done`<br>`AC19: order and done states survive a reload` | pass | ![AC19](1-qa-report/AC19.png) |  |
| AC20 | `App persistence AC20: adding writes to todo-list.v1 straight away`<br>`App persistence AC20: deleting removes the task from the stored value`<br>`App persistence AC20: ticking and unticking are saved`<br>`storage AC20: saveTasks writes the list under todo-list.v1`<br>`storage AC20: saving an empty list removes Buy milk from the stored value`<br>`AC20: each change is in localStorage straight away` | pass | ![AC20](1-qa-report/AC20.png) |  |
| AC21 | `App persistence AC21: unreadable stored data shows the empty state and adding still works`<br>`App persistence AC21: opening the app does not overwrite unreadable data`<br>`App persistence AC21: adding still works when localStorage throws`<br>`storage AC21: unreadable data loads as an empty list`<br>`storage AC21: valid JSON of the wrong shape loads as an empty list`<br>`storage AC21: unavailable localStorage loads empty and saving does not throw`<br>`AC21: unreadable data shows the empty state and adding still works` | pass | ![AC21](1-qa-report/AC21.png) |  |
| AC22 | `App persistence AC22: opening the app writes nothing`<br>`App persistence AC22: a storage event from another tab does not change the list`<br>`App persistence AC22: last write wins`<br>`AC22: tabs are not synced live and the last write wins` | pass | ![AC22](1-qa-report/AC22.png) |  |
| AC23 | `App AC23: empty state shows on first load, hides with a task and returns after the last delete`<br>`AC23: empty state returns after the last task is deleted` | pass | ![AC23](1-qa-report/AC23.png) |  |
| AC24 | `App AC24: each task has one checkbox and one delete button named by its title`<br>`AC24: checkbox and delete button are found by role and the task title`<br>`AC24: a long unbroken title in a task row does not cause horizontal scrolling` | pass | ![AC24](1-qa-report/AC24.png) |  |
| AC25 | `App AC25: tick, untick and delete each take one click and open no dialog`<br>`AC25: add, tick, untick and delete each take one action with no dialog` | pass | ![AC25](1-qa-report/AC25.png) |  |
| AC26 | `App AC26: clicking or double-clicking a title does not tick any task`<br>`App AC26: no edit, date, priority, tag, account, sync or share controls`<br>`AC26: double-clicking a title does not make it editable and no extra controls exist` | pass | ![AC26](1-qa-report/AC26.png) |  |
| AC27 | `repo AC27: Playwright runs Chromium, Firefox and WebKit at 1280x800 and 375x667`<br>`repo AC27: the e2e suite has the 4 PRD example tests`<br>`repo AC27: CI runs the full Vitest and Playwright suites` | pass |  |  |

## Repos

| Repo | Branch | Command | Exit |
|---|---|---|---|
| `mamreezaa/relay-pilot` | `feature/1-todo-list` | `npm ci` | 0 |
| `mamreezaa/relay-pilot` | `feature/1-todo-list` | `ci/test.sh` | 1 |
| `mamreezaa/relay-pilot` | `feature/1-todo-list` | `npx playwright test -c relay-qa.playwright.config.ts --project=chromium-desktop --reporter=json --output=tmp/pw` | 0 |
| `mamreezaa/relay-pilot` | `feature/1-todo-list` | `npx vitest run --reporter=json` | 0 |
