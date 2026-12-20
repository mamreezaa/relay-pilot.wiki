# Spec validation for #22

Round 1 · run: job 215 · 2026-12-20T17:12:34Z

Findings: none

Met: 34 of 34 requirements and acceptance criteria

| Requirement | Result | Where | Evidence |
|---|---|---|---|
| R1 | met | `relay-pilot/public/favicon.svg:3` | `One mark: a #FFFFFF round-capped tick on a solid #2F5BEA square, with no text, gradient or shadow; the iOS PNG shows the same tick and blue.` |
| R2 | met | `relay-pilot/public/favicon.svg:1` | `The SVG is the PRD's mark as written (view box, rect rx 230, tick path, stroke 112, round caps and joins); both PNGs have its pixels at the checked points.` |
| R3 | met | `relay-pilot-ios/TodoApp/Assets.xcassets/AppIcon.appiconset/Contents.json:4` | `The AppIcon set in the app target holds the mark, and the project XcodeGen generates sets ASSETCATALOG_COMPILER_APPICON_NAME to AppIcon, so iOS uses it everywhere.` |
| R4 | met | `relay-pilot-ios/TodoApp/Assets.xcassets/AppIcon.appiconset/Contents.json:2` | `One asset catalog with one AppIcon set that lists a single 1024x1024 PNG; the file is 8-bit RGB without alpha and its corners are solid blue.` |
| R5 | met | `relay-pilot-ios/TodoApp/Info.plist:9` | `The delivery changes no Swift app file and not Info.plist, so the screens are the same and the name stays the product name, TodoApp.` |
| R6 | met | `relay-pilot/src/App.tsx:97` | `The 40x40 logo is rendered unconditionally in the h1, which is a centred flex row with a 12px gap and no width breakpoint, so it is the same in every state.` |
| R7 | met | `relay-pilot/src/App.css:60` | `The h1 keeps its text, font, 32px size and 40px line height; the 40px logo fits in that line, so nothing below moves.` |
| R8 | met | `relay-pilot/src/App.tsx:97` | `The logo is an <img> with alt="" inside the h1, with no link, button or handler around it, so the heading name is only 'To-do'.` |
| R9 | met | `relay-pilot/index.html:7` | `index.html keeps the title 'To-do' and links the 32x32 PNG fallback and the SVG icon; the PNG has the mark and transparent corners.` |
| R10 | met | `relay-pilot/index.html:8` | `The SVG tab icon is /favicon.svg, the same local file the logo uses, and the PNG is local too; nothing comes from another site.` |
| R11 | met | `relay-pilot/package.json:13` | `package.json, the lockfile and project.yml are unchanged, the PNGs are committed files, and neither app's change needs the other to merge first.` |
| R12 | met | `relay-pilot/ci/test.sh:5` | `CI runs the full Vitest and Playwright suites on the 6 browser and size projects (relay-ci succeeded on PR #25); new tests name AC213 or later and header screenshots are attached.` |
| R13 | met | `relay-pilot/e2e/delete.spec.ts:603` | `Only AC212's logo check changed: one <img> on the page, inside the h1, and still 0 <svg> in or before the title; other test changes only add tests.` |
| R14 | met | `relay-pilot-ios/TodoAppTests/AppIconTests.swift:34` | `A TodoAppTests unit test, which ci/test.sh runs, reads CFBundleIconName from the built app; a UI test also keeps the home screen screenshot for QA.` |
| R15 | met | `relay-pilot/index.html:7` | `The head gains only the two icon links, with no manifest or Apple touch icon; iOS has no in-app logo, launch screen, new name or dark or tinted icon.` |
| AC213 | met | `relay-pilot/src/App.tsx:97` | `Draws the SVG at 40x40 on the #F6F6F3 page: tick white at (17, 27), blue at (4, 20), and the rx 230 corner leaves (0, 0) in the page colour.` |
| AC214 | met | `relay-pilot/public/favicon.svg:2` | `The file has view box 0 0 1024 1024 and exactly one rect and one path with the spec's values, and no text, gradient or filter.` |
| AC215 | met | `relay-pilot-ios/TodoAppTests/AppIconTests.swift:34` | `The test reads CFBundleIcons, CFBundlePrimaryIcon, CFBundleIconName from Bundle.main and expects 'AppIcon', which the build adds from the icon set.` |
| AC216 | met | `relay-pilot-ios/TodoAppUITests/AppIconUITests.swift:27` | `The app ships the AppIcon set, and the UI test finds the 'TodoApp' icon on the home screen, checks its blue and white pixels and keeps qa-AC216 for QA.` |
| AC217 | met | `relay-pilot-ios/TodoApp/Assets.xcassets/AppIcon.appiconset/Contents.json:4` | `The set lists one image, AppIcon.png; read directly, it is 1024x1024 RGB without alpha, with the five blue and three white pixels exactly as stated.` |
| AC218 | met | `relay-pilot-ios/TodoApp/Info.plist:9` | `CFBundleName is the product name TodoApp and there is no CFBundleDisplayName; no Swift app file and no existing iOS test was changed.` |
| AC219 | met | `relay-pilot/src/App.css:61` | `Flex row, centred, 12px gap: in the 768px main with 48px/24px padding the 40x40 logo is at (280, 48) and the text starts at 332, both centred at 68.` |
| AC220 | met | `relay-pilot/src/App.css:72` | `The logo does not shrink and no breakpoint changes the h1, so at 375 px it is 40x40 at (24, 48) on one line with the text at 76, with no sideways overflow.` |
| AC221 | met | `relay-pilot/src/App.tsx:97` | `The one <img> is in the h1 outside every condition; the delete question only makes main inert and lays a fixed layer over it, so the logo stays in place.` |
| AC222 | met | `relay-pilot/src/App.css:65` | `The h1 keeps 32px, 700, 40px line height, Inter and #1A1A1A; its row is still 40px high and full width, so the add card stays at 112 and AC147 is unchanged.` |
| AC223 | met | `relay-pilot/src/App.tsx:97` | `The empty alt keeps the logo out of the heading's name and the img role; it is in no link or button and not focusable, so 'New task' gets the first Tab.` |
| AC224 | met | `relay-pilot/index.html:7` | `The title is 'To-do' and the head has exactly two rel="icon" links: image/png with sizes 32x32 and image/svg+xml.` |
| AC225 | met | `relay-pilot/index.html:8` | `Both links point at real files in public/, which Vite serves from /; the test checks status, content type and body and so fails on the HTML fallback.` |
| AC226 | met | `relay-pilot/index.html:7` | `The linked public/favicon-32.png, read directly, is 32x32 RGBA with four fully transparent corners, (4, 16) #2F5BEA and (13, 22) #FFFFFF.` |
| AC227 | met | `relay-pilot/src/App.tsx:97` | `The logo's src is /favicon.svg, the same address as the SVG icon link, and the PNG link is also root-relative; the AC161 test is unchanged.` |
| AC228 | met | `relay-pilot/package.json:13` | `PR #25 (relay-pilot) and PR #20 (relay-pilot-ios) exist, the backend has no PR for #22, and package.json and project.yml are unchanged.` |
| AC229 | met | `relay-pilot/e2e/logo.spec.ts:149` | `All new web and iOS test titles start with an AC from this spec; qa-AC219 and qa-AC220 are attached at their sizes, and CI ran both suites on all 6 projects with success.` |
| AC230 | met | `relay-pilot/e2e/delete.spec.ts:603` | `AC212 expects exactly one <img>, inside the h1, and 0 <svg>; names, delete step and undo check are unchanged, and PR #25 lists it as the only changed test.` |
| AC231 | met | `relay-pilot/index.html:7` | `The head has only the two icon links, no manifest or Apple touch icon; the AppIcon set has no appearances entry and UILaunchScreen is still an empty dict.` |

No findings.
