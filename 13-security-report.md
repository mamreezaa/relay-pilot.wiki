# Security check for #13

Round 1 · run: job 94 · 2026-12-16T02:36:27Z

Findings: 1 Minor

| Severity | Source | Where | Requirement | Finding |
|---|---|---|---|---|
| Minor | `security review` | `relay-pilot-backend/server.go:24` | `R9` | `Input validation: the group name is limited only in grapheme clusters, so one letter plus ~1 MB of combining marks passes as 1 character; an unauthenticated caller can store many such names and bloat memory and every GET /groups response. Add a byte limit.` |
