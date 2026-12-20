# Code review for #21

Round 2 · run: job 192 · 2026-12-20T00:09:39Z

Findings: 2 Minor

| Severity | Source | Where | Requirement | Finding |
|---|---|---|---|---|
| Minor | `code review` | `relay-pilot-backend/main.go:14` | `R27` | `The server now binds to 127.0.0.1 only, which this spec does not ask for: other devices (a real iPhone via API_BASE_URL) can no longer reach it, and signed-off AC17 and security test expectations changed though no delete rule made them impossible.` |
| Minor | `code review` | `relay-pilot/src/App.tsx:75` | `R10` | `Deleting a group does not clear a 'name already exists' error already showing under the New group or rename field, so the message stays although the name is free, until the text changes or is submitted again.` |
