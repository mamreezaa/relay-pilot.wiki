# Code review for #21

Round 1 · run: job 187 · 2026-12-20T00:00:05Z

Findings: 2 Minor

| Severity | Source | Where | Requirement | Finding |
|---|---|---|---|---|
| Minor | `code review` | `relay-pilot-ios/TodoApp/TodoListModel.swift:324` | `R20` | `isBusy(.group) also counts a task delete in flight, so the group's trash silently does nothing while one of its tasks is being deleted; R20 blocks it only for a complete or save and says other items still work (the README documents the wider block).` |
| Minor | `code review` | `relay-pilot/src/App.tsx:75` | `R10` | `Deleting a group does not clear an open 'A group with this name already exists' message in NewGroupForm, so after the clashing group is deleted the false error stays until the text changes or the form is submitted again.` |
