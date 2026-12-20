# QA report for #22

Run: job 216 · 2026-12-20T17:47:04Z

19 ACs · 19 pass · 0 fail

QA cost $2.08 · 34 min

| AC | Tests | Result | Proof | Reason |
|---|---|---|---|---|
| AC213 | `AC213: the logo is a white tick on blue with rounded corners` | pass | ![AC213](/mamreezaa/relay-pilot/wiki/22-qa-report/AC213.png) |  |
| AC214 | `AC214: the SVG file holds exactly the mark` | pass | ![AC214](/mamreezaa/relay-pilot/wiki/22-qa-report/AC214.png) |  |
| AC215 | `AppIconTests/testAC215BuiltAppNamesItsIcon` | pass |  |  |
| AC216 | `AppIconUITests/testAC216HomeScreenShowsTheMark` | pass | ![AC216](/mamreezaa/relay-pilot/wiki/22-qa-report/AC216.png) |  |
| AC217 | `AppIconTests/testAC217IconImageIsTheMarkWithoutTransparency` | pass |  |  |
| AC218 | `AppIconTests/testAC218AppNameStaysTodoApp`<br>`AppIconUITests/testAC218AppOpensWithoutALogo` | pass | ![AC218](/mamreezaa/relay-pilot/wiki/22-qa-report/AC218.png) |  |
| AC219 | `AC219: the logo is left of the title at 1280x800` | pass | ![AC219](/mamreezaa/relay-pilot/wiki/22-qa-report/AC219.png) |  |
| AC220 | `AC220: the logo is left of the title at 375x667 and nothing scrolls sideways` | pass | ![AC220](/mamreezaa/relay-pilot/wiki/22-qa-report/AC220.png) |  |
| AC221 | `AC221: the logo stays in place in every state of the page` | pass | ![AC221](/mamreezaa/relay-pilot/wiki/22-qa-report/AC221.png) |  |
| AC222 | `AC222: the title keeps its look and nothing below it moves` | pass | ![AC222](/mamreezaa/relay-pilot/wiki/22-qa-report/AC222.png) |  |
| AC223 | `AC223: screen readers get only To-do and the logo is no control` | pass | ![AC223](/mamreezaa/relay-pilot/wiki/22-qa-report/AC223.png) |  |
| AC224 | `AC224: the page links both icons and keeps its title` | pass | ![AC224](/mamreezaa/relay-pilot/wiki/22-qa-report/AC224.png) |  |
| AC225 | `AC225: each icon link returns a real image` | pass | ![AC225](/mamreezaa/relay-pilot/wiki/22-qa-report/AC225.png) |  |
| AC226 | `AC226: the PNG fallback is 32x32 with the mark and transparent corners` | pass | ![AC226](/mamreezaa/relay-pilot/wiki/22-qa-report/AC226.png) |  |
| AC227 | `AC227: the logo and the icons come from the app, and the logo is the SVG tab icon` | pass | ![AC227](/mamreezaa/relay-pilot/wiki/22-qa-report/AC227.png) |  |
| AC228 | `repo > AC228: the logo adds no dependency`<br>`AppIconTests/testAC228ProjectHasNoPackageOrBuildScript` | pass |  |  |
| AC229 | `repo > AC229: every logo test names an AC of its spec, and the header screenshots are taken`<br>`TestConventionTests/testAC229NewIOSTestsNameTheirACAndKeepScreenshots` | pass |  |  |
| AC230 | `repo > AC230: AC212 allows only the logo` | pass |  |  |
| AC231 | `AC231: no manifest and no Apple touch icon`<br>`AppIconTests/testAC231NoDarkOrTintedIconAndEmptyLaunchScreen` | pass | ![AC231](/mamreezaa/relay-pilot/wiki/22-qa-report/AC231.png) |  |

## Smoke test

| Step | What to do | Result | Proof | What was seen |
|---|---|---|---|---|
| Step 1 | `iOS: install the app and go to the home screen. The blue icon with the white tick shows, with 'TodoApp' under it. Keep the screenshot for the QA report.` | works | ![Step1](/mamreezaa/relay-pilot/wiki/22-qa-report/Step1.png) | `The home screen shows the blue icon with the white tick, with 'TodoApp' under it.` |
| Step 2 | `iOS: search for 'TodoApp' on the iPhone and open the list of apps in Settings. The same icon shows in both.` | works | ![Step2](/mamreezaa/relay-pilot/wiki/22-qa-report/Step2.png) | `Search shows TodoApp as top hit with the blue tick icon. The Apps list in Settings shows the same icon.` |
| Step 3 | `iOS: open the app. The screens look the same as before, with no logo and no new launch screen.` | works | ![Step3](/mamreezaa/relay-pilot/wiki/22-qa-report/Step3.png) | `The app opens on 'To-do' with the usual fields and list, with no logo. No app code or launch screen setting changed in the branch.` |
| Step 4 | `Web: open the page in a wide window. The logo is left of 'To-do' and centred on it, and the add card is where it was before.` | works | ![Step4](/mamreezaa/relay-pilot/wiki/22-qa-report/Step4.png) | `At 1280 wide the logo is left of 'To-do', both centred at 68 px. The add card starts at 112 px, the place the spec gives.` |
| Step 5 | `Web: open the page at phone width. The logo and 'To-do' are on one line, and nothing scrolls sideways.` | works | ![Step5](/mamreezaa/relay-pilot/wiki/22-qa-report/Step5.png) | `At 375 wide the logo and 'To-do' are on one line. The page is exactly as wide as the window, so nothing scrolls sideways.` |
| Step 6 | `Web: look at the browser tab in Chrome, Firefox and Safari. The mark shows next to 'To-do'. If an old or blank icon shows, try a private window first.` | couldn't check |  | `No real browser tab was seen: the test browser has no visible tab. The title is 'To-do', and both icon links return real images.` |
| Step 7 | `Web: with a screen reader on, the page heading is read as 'To-do' only.` | couldn't check |  | `No screen reader was run. In Chromium's accessibility tree the heading is 'To-do' only, and the logo is not in it.` |
| Step 8 | `Web: click the logo. Nothing happens.` | works | ![Step8](/mamreezaa/relay-pilot/wiki/22-qa-report/Step8.png) | `After a click on the logo the page, its address and the saved data are the same, and no window opened.` |
| Step 9 | `Web: edit a task, then open the delete question for a group with tasks. The logo stays in place both times.` | works | ![Step9](/mamreezaa/relay-pilot/wiki/22-qa-report/Step9.png) | `The logo stays in exactly the same place while a task is edited and while the question about Groceries is open.` |
| Step 10 | `Compare the web logo, the tab icon and the iPhone icon side by side. They show the same tick and the same blue.` | works | ![Step10](/mamreezaa/relay-pilot/wiki/22-qa-report/Step10.png) | `Same tick and blue in the web logo, the tab icon files (not a real tab) and the iPhone icon. iOS adds light shading to the tick.` |
| Step 11 | ``Both PRs pass CI, the web PR lists AC212 as its only changed test, and `relay-pilot-backend` has no change.`` | works | `relay-pilot PR 25 (merged into the feature branch): relay-ci SUCCESS`<br>`relay-pilot-ios PR 20 (merged into the feature branch): relay-ci SUCCESS`<br>`PR 25: "AC212 in e2e/delete.spec.ts is the only existing test that changed"`<br>`Diff of e2e/delete.spec.ts: only the logo check in AC212 changed`<br>`relay-pilot-backend: no branch and no PR for #22, last change is the #21 release` | `Both PRs passed CI. The web PR names AC212 as the only existing test that changed. The backend has no #22 branch or PR.` |

## Repos

| Repo | Branch | Command | Exit |
|---|---|---|---|
| `mamreezaa/relay-pilot` | `feature/22-app-icon-and-web-logo` | `ci/test.sh` | 1 |
| `mamreezaa/relay-pilot` | `feature/22-app-icon-and-web-logo` | `npx vitest run` | 0 |
| `mamreezaa/relay-pilot` | `feature/22-app-icon-and-web-logo` | `npx playwright test -c relay-qa.playwright.config.ts --project=chromium-desktop` | 0 |
| `mamreezaa/relay-pilot-backend` | `main` | `ci/test.sh` | 0 |
| `mamreezaa/relay-pilot-ios` | `feature/22-app-icon-and-web-logo` | `ci/test.sh` | 0 |
| `mamreezaa/relay-pilot-ios` | `feature/22-app-icon-and-web-logo` | `xcodebuild build-for-testing -scheme TodoApp` | 0 |
| `mamreezaa/relay-pilot-ios` | `feature/22-app-icon-and-web-logo` | `xcodebuild test-without-building -xctestrun TodoApp_iphonesimulator27.3-arm64.xctestrun` | 0 |
