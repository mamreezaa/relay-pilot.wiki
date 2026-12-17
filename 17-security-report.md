# Security check for #17

Round 2 · run: job 159 · 2026-12-17T19:29:07Z

Findings: 1 Minor

| Severity | Source | Where | Requirement | Finding |
|---|---|---|---|---|
| Minor | `security review` | `relay-pilot-backend/server.go:116` | `R11` | `Authorization: the new PATCH routes (tasks and groups) check no caller while main.go listens on all interfaces, so anyone on the same network can overwrite any title or group name by its sequential id; accounts are out of scope, so binding to loopback by default would limit this.` |
