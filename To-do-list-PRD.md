# PRD: To-do list

## Problem
People keep tasks in their heads or on paper and forget them. They need one simple place to write tasks down and tick them off.

## Goal
A person can add, complete and remove tasks in under 5 seconds each, and their list is still there tomorrow.

## Users
- One person managing their own tasks (no sharing, no teams in this version).

## Requirements
1. **Add a task:** type a title (1–200 characters) and press Enter; it appears at the top of the list.
2. **Complete a task:** tick a task; it shows as done (struck through) and moves to the bottom.
3. **Undo:** untick a done task; it becomes open again.
4. **Delete a task:** remove a task; it disappears from the list.
5. **Keep the list:** the list is saved and is the same after closing and reopening the app.
6. **Empty state:** with no tasks, show "Nothing to do. Add your first task."

## Acceptance examples
- Add "Buy milk" → the list shows "Buy milk" as open.
- Tick "Buy milk" → it shows as done at the bottom.
- Reopen the app → "Buy milk" is still there and still done.
- A title of 201 characters → not added; message "Keep it under 200 characters."

## Out of scope
- Due dates, reminders, priorities, tags.
- Accounts, sync between devices, sharing.

## Success measure
- 80% of test users add and complete 3 tasks without help.
