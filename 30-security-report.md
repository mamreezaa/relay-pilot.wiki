# Security check for #30

Round 1 · run: job 253 · 2026-12-23T14:26:09Z

Findings: 2 Minor

| Severity | Source | Where | Requirement | Finding |
|---|---|---|---|---|
| Minor | `security review` | `relay-pilot-android/app/src/main/kotlin/com/relaypilot/todo/ServerAddress.kt:7` | `R2` | `Input validation: a debug build uses the exported activity's serverUrl extra unchecked, skipping the build's loopback-only rule; another app on the device can start it with an https address of its own, show fake tasks and receive the titles typed.` |
| Minor | `security review` | `relay-pilot-android/testserver/main.go:238` | `R26` | `Unsafe process use: every test copy of the backend inherits the whole environment of the Gradle caller though it only needs PORT, so tokens set in a developer or CI shell are readable by that separately built server; pass a minimal environment.` |
