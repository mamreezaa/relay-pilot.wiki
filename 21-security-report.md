# Security check for #21

Round 2 · run: job 193 · 2026-12-20T00:10:42Z

Findings: 1 Important

| Severity | Source | Where | Requirement | Finding |
|---|---|---|---|---|
| Important | `security review` | `relay-pilot-backend/server.go:191` | `R12` | `Missing caller check: DELETE (also line 145) accepts any Host header and there is no login, so a web page using DNS rebinding to 127.0.0.1:8090 can delete all groups and tasks from the user's browser, bypassing the loopback-only limit.` |
