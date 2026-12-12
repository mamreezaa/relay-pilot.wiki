# Code review for #8

Round 1 · run: job 37 · 2026-12-12T19:05:54Z

Findings: 2 Minor

| Severity | Source | Where | Requirement | Finding |
|---|---|---|---|---|
| Minor | `code review` | `relay-pilot-ios/TodoApp/TodoListModel.swift:48` | `R18` | `add() never checks whether draft changed while the POST was in flight: on 201 it sets draft = "" and wipes text typed meanwhile, and on 400 it shows the error for text the user has already edited.` |
| Minor | `code review` | `relay-pilot-backend/server.go:22` | `R10` | `ServeMux's path-cleaning redirect is not wrapped, so a non-canonical path such as GET //todos or /todos/./ gets a 301 with a text/html body instead of a JSON response.` |
