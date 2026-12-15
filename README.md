![Issue Tracker: A project's issues by status. Each card shows the issue's key, assignee, priority and labels.](.github/issue-tracker.png)

# Issue Tracker

An open source issue tracker for a software team, with a drag-and-drop board, a filtered list, comment threads and a history of every change. Use the issue tracker as it is, or ask an AI agent such as Claude Code for each change your team needs.

**[Run the issue tracker on your machine](https://elements.dev/apps/issue-tracker)**

The app's code is open source and MIT licensed. You pay for the Elements tooling, and a free trial gets you started. Need help? Write to hello@elements.dev.

## Features

- **Board.** Drag an issue from one status to the next: Backlog, Todo, In progress, In review and Done. Everyone on the team sees the issue move.
- **Issue list.** Filter a project's issues by status, priority, assignee and label.
- **Comments and history.** Each issue keeps its comments and every change to its fields in the order they happened. Comments are written in markdown.
- **Email notifications.** An email goes out when an issue is assigned and when someone comments on an issue.
- **CSV import.** Upload a CSV file of issues. The import page shows the rows before the issue tracker adds them to the project.
- **Team accounts.** An admin invites teammates by email, each as a member or an admin.

## Elements

You continue building the issue tracker with your own AI agent and the Elements tooling.

Elements is a build server, full stack framework, Postgres database and deployment, engineered as one system. This issue tracker is built with these parts of Elements:

- **Live tables.** Issues, comments and the issue history update on every open board and list when one person changes them.
- **Sign-in and sessions.** Admin and member accounts, and the invite link that lets a new teammate set a password.
- **Jobs.** A background job sends each assignment, comment and invite email.
- **Email.** The assignment email, the comment email and the invite email.
- **RPC functions.** The browser calls server functions directly, such as the function that previews a CSV file before the import.
- **Migrations.** SQL files define the tables and the sample data, and the build applies each file.

The build server checks the agent's work as the agent builds: it type checks the server and browser code, applies migrations and reports each error to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
