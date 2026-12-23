# Code review for #30

Round 1 · run: job 252 · 2026-12-23T14:24:58Z

Findings: 2 Minor

| Severity | Source | Where | Requirement | Finding |
|---|---|---|---|---|
| Minor | `code review` | `relay-pilot-android/app/src/debug/AndroidManifest.xml:4` | `R3` | `The network security config that allows plain HTTP exists only in the debug source set, so a release build of the app blocks every request to its http:// address and always shows "Can't reach the server".` |
| Minor | `code review` | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/MainActivity.kt:17` | `R2` | ``Not asked for: a debug build also takes its server address from the `serverUrl` start-intent extra of the exported activity, though the spec makes the address a build setting only.`` |
