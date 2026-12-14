<h1 align="center"><img src="readme-assets/title.svg" alt="OneList" width="100%"></h1>

<p align="center">
  <a href="https://one-list-delta.vercel.app/todos">Live site</a> &nbsp;·&nbsp;
  <a href="#features">Features</a> &nbsp;·&nbsp;
  <a href="#setup">Setup</a> &nbsp;·&nbsp;
  <a href="#checks">Checks</a>
</p>

**OneList** is a task manager built with Next.js, React and TypeScript. It keeps a single list in the browser for guests and syncs that list across devices for signed-in users.

## Features

- **Task entry.** Submit a task with <kbd>Enter</kbd>. New tasks appear at the top of the list.
- **Completion and removal.** Clicking a task toggles its completion value. Hovering over a task reveals the delete control.
- **Guest mode.** Tasks survive a page refresh in the same browser. Clearing site data removes the guest list.
- **Account sync.** On sign-in, OneList imports guest tasks into the account and subscribes to updates from Convex.

<details>
<summary><strong>Screenshot</strong> · Guest list in dark mode</summary>

[![OneList showing four saved tasks and a fifth in the input field](readme-assets/guest.png)](https://one-list-delta.vercel.app/todos)

</details>

## Task storage

| State | Implementation |
| --- | --- |
| Signed out | [TodoProvider](app/hooks/TodoProvider.tsx) reads and writes the `todos` key in `localStorage`. Each task has a local ID, title and completion flag. |
| Signing in | [MigrationHandler](app/components/MigrationHandler.tsx) removes local IDs and sends titles and completion flags to Convex. It clears the local key when the request resolves. |
| Signed in | [Convex queries and mutations](convex/todos.ts) use the identity from Clerk to read and update the user's tasks. |

The same [list component](app/components/TodoList.tsx) renders both data sources. One current limitation is that [completed tasks](app/components/TodoItem.tsx) look the same as active ones.

## Setup

Use Node.js 20.9 or newer, npm, a Clerk app and a Convex development deployment.

1. Enable the Convex integration in Clerk. Set `CLERK_JWT_ISSUER_DOMAIN` in the **Convex deployment** to the issuer URL from Clerk. The [auth configuration](convex/auth.config.ts) reads it there.
2. From the repository root, install dependencies and connect the Convex CLI.

```sh
npm ci
npx convex dev
```

Keep the generated `NEXT_PUBLIC_CONVEX_URL` in `.env.local` and add the two Clerk keys.

```dotenv
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
```

Leave Convex running. Start Next.js in another terminal with `npm run dev`, then open [localhost:3000/todos](http://localhost:3000/todos).

## Checks

Run `npm run lint` for ESLint. To check both storage modes, add a guest task, refresh the page and sign in from that browser. Open the account in a second browser and verify that deleting the task updates both lists.
