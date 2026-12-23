# PRD: To-do list for Android

**Design:** [To-do app design: web, iOS and Android](https://claude.ai/artifact/7iUZCWuKoQ67wizassdQYc). See the row "To-do on Android" with the screens "Android: list", "Android: no tasks", "Android: title refused" and "Android: server down". They use the iPhone app's colours and font (Inter), with Android's status bar, an outlined text field and round buttons. The link opens only for people the design is shared with.

## Problem
The to-do list works on the web and on the iPhone. People with an Android phone can't use it.

## Goal
A person opens the Android app, sees the tasks on their to-do server and adds one.

## Users
- One person managing their own tasks. No accounts.

## Requirements
1. **Native Android app:** in Kotlin with Jetpack Compose. It runs on Android 10 and newer.
2. **List:** at launch the app shows all tasks of the to-do server, oldest first, one row per task with its title. A done task has a tick and its title is struck through; an open task has an empty circle.
3. **Empty list:** without tasks the app shows "Nothing to do. Add your first task."
4. **Add:** a text field with the placeholder "New task" and an **Add** button. Adding "Buy milk" shows it at the end of the list once the server has saved it, and the field is empty again. Spaces around the title are removed. An empty title does nothing.
5. **Title refused:** when the server refuses a title, its message shows under the field and the text stays.
6. **Server down:** when the tasks can't be loaded, the app shows "Can't reach the server" and a **Try again** button. When adding fails because the server can't be reached, the same message shows under the field and the text stays.
7. **Server address:** the app uses the existing to-do server, `http://localhost:8090` by default. A test version of the app can use another address.

The to-do server already has what this needs and doesn't change.

## Acceptance examples
- The server has "Buy milk" (open) and "Call mum" (done): the app shows "Buy milk" with an empty circle and "Call mum" with a tick, struck through.
- No tasks: "Nothing to do. Add your first task."
- Type "Oat milk" and tap **Add**: "Oat milk" is the last row, and the server's list has it too.
- Type only spaces and tap **Add**: nothing happens.
- Type a title of 201 characters and tap **Add**: "title must be 1-200 characters" shows under the field, and the text is still there.
- The server is stopped: "Can't reach the server". Start it and tap **Try again**: the tasks show.

## Out of scope
- Completing, editing and deleting tasks, groups, search and the share of tasks done. Tasks that are in a group show as normal rows.
- Google Play, tablets, real phones, notifications, offline use.

## Success measure
- The QA report shows every acceptance criterion passed, with a picture from the Android emulator for each one that has a screen, and the QA owner approves it.
