# Code review for #13

Round 1 · run: job 93 · 2026-12-16T02:35:26Z

Findings: 2 Minor

| Severity | Source | Where | Requirement | Finding |
|---|---|---|---|---|
| Minor | `code review` | `relay-pilot-ios/TodoApp/TodoListModel.swift:121` | `R15` | `createGroup() ignores edits made while the request is in flight: a late 201 clears a new name the user has started typing, and a late 400/409 shows its message under text that is no longer the rejected name.` |
| Minor | `code review` | `relay-pilot-ios/TodoApp/TodoListModel.swift:120` | `R12` | `The created group is appended without checking its ID; if the backend restarted while the app was open, IDs start at 1 again, so two groups share an ID and tasks of one show under both headings until relaunch.` |
