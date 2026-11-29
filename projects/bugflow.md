# BugFlow

A personal issue tracker with a board, a list view, and a private Firebase workspace.

![The issue board with four status columns](../assets/bugflow-board.webp)

Each ticket records a title, description, priority, area, and status. Search and filters apply to both views. Edit the status in a dialog or drag a card between columns.

The browser-local edition starts with seven example tickets. Signing in opens a separate Firestore collection scoped to the account. Field-level updates and snapshot listeners keep sessions in sync, and emulator tests exercise the ownership rules.

**Try it.** Create a high-priority issue, move it to In progress, then find it by title in the list.

[Back to the profile](../README.md)
