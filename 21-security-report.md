# Security check for #21

Round 1 · run: job 188 · 2026-12-20T00:01:05Z

Findings: 1 Important

| Severity | Source | Where | Requirement | Finding |
|---|---|---|---|---|
| Important | `security review` | `relay-pilot-backend/server.go:191` | `R12` | `Authorization: the new DELETE /groups/{id} (and DELETE /todos/{id}, line 145) never checks the caller, while main.go listens on all interfaces; anyone who can reach port 8090 can count through the sequential ids and permanently delete every group and task.` |
