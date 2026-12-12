# Security check for #8

Round 1 · run: job 38 · 2026-12-12T19:06:50Z

Findings: 3 Important, 5 Minor

| Severity | Source | Where | Requirement | Finding |
|---|---|---|---|---|
| Important | `govulncheck` | `relay-pilot-backend/go.mod` |  | `stdlib@v1.27.4 · GO-2026-7038 · fixed in v1.27.5 · default branch not scanned` |
| Important | `govulncheck` | `relay-pilot-backend/go.mod` |  | `stdlib@v1.27.4 · GO-2026-7052 · fixed in v1.27.5 · default branch not scanned` |
| Important | `security review` | `relay-pilot-backend/server.go:17` | `R5` | `Title length is checked only as 200 grapheme clusters, and one cluster can carry unlimited combining marks, so a ~1 MB title passes; with no cap on task count (store.go add), any caller reaching the port can grow memory without bound (input validation).` |
| Minor | `govulncheck` | `relay-pilot-backend/go.mod` |  | `stdlib@v1.27.4 · GO-2026-7037 · fixed in v1.27.5 · vulnerable code not called` |
| Minor | `govulncheck` | `relay-pilot-backend/go.mod` |  | `stdlib@v1.27.4 · GO-2026-7039 · fixed in v1.27.5 · vulnerable code not called` |
| Minor | `govulncheck` | `relay-pilot-backend/go.mod` |  | `stdlib@v1.27.4 · GO-2026-7049 · fixed in v1.27.5 · vulnerable code not called` |
| Minor | `govulncheck` | `relay-pilot-backend/go.mod` |  | `stdlib@v1.27.4 · GO-2026-7051 · fixed in v1.27.5 · vulnerable code not called` |
| Minor | `security review` | `relay-pilot-backend/main.go:20` | `R11` | `http.ListenAndServe binds all interfaces with no ReadHeaderTimeout/ReadTimeout, so the unauthenticated API is reachable from the network and slow clients can hold connections open indefinitely (hardening, input validation).` |
