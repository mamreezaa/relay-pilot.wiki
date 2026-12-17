# Security check for #17

Round 1 · run: job 152 · 2026-12-17T18:29:55Z

Findings: 1 Minor

| Severity | Source | Where | Requirement | Finding |
|---|---|---|---|---|
| Minor | `security review` | `relay-pilot-backend/server.go:116` | `R11` | `Authorization: the new PATCH /todos/{id} and /groups/{id} check no caller, like the existing routes, and the server listens on all interfaces, so anyone who can reach the port can overwrite any title or group name by its sequential id.` |
