# Code review for #21

Round 3 · run: job 197 · 2026-12-20T00:24:32Z

Findings: 2 Minor

| Severity | Source | Where | Requirement | Finding |
|---|---|---|---|---|
| Minor | `code review` | `relay-pilot-backend/main.go:33` |  | `localOnly answers 403 to every non-loopback caller on all endpoints, which the spec does not ask for; an iOS app pointed at another machine through its documented API_BASE_URL now always shows "Can't reach the server".` |
| Minor | `code review` | `relay-pilot/src/TrashButton.tsx:23` | `R2` | `The dialog ignores the second click of a double-click, but the trash button does not: when the next item's trash moves under the pointer, a double-click deletes that task or empty group too, with no undo.` |
