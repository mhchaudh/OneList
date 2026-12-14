<h1 align="center"><img src="readme-assets/title.svg" alt="OneList" width="100%"></h1>

<p align="center">
  <a href="https://one-list-delta.vercel.app/todos">Live</a> ·
  <a href="#features">Features</a> ·
  <a href="#task-storage">Data</a> ·
  <a href="#setup">Setup</a> ·
  <a href="#checks">Checks</a>
</p>

<p align="center">
  <code>Next.js</code> <code>React</code> <code>TypeScript</code> <code>Convex</code> <code>Clerk</code> <code>Tailwind&nbsp;CSS</code>
</p>

**OneList** is a single to-do list that works with or without an account. A guest can start a list in one browser, sign in and continue working on the same tasks from another device.

## <img src="readme-assets/section-01.svg" width="42" alt="" align="absmiddle">Features

| Action | What happens |
| --- | --- |
| **Add** | Press <kbd>Enter</kbd> to put a new task at the top of the list. |
| **Complete** | Click a task to toggle its completion flag. |
| **Delete** | Hover over a task to reveal the delete button. |
| **Save locally** | Guest tasks survive a refresh. Clearing site data removes the guest list. |
| **Sync** | Sign in to import guest tasks and receive updates from Convex. |

## <img src="readme-assets/section-02.svg" width="42" alt="" align="absmiddle">Task storage

| State | Implementation |
| --- | --- |
| **Signed out** | [TodoProvider](app/hooks/TodoProvider.tsx) reads and writes the `todos` key in `localStorage`. Each task has a local ID, title and completion flag. |
| **Signing in** | [MigrationHandler](app/components/MigrationHandler.tsx) removes local IDs and sends titles and completion flags to Convex. It clears the local key when the request resolves. |
| **Signed in** | [Convex queries and mutations](convex/todos.ts) use the identity from Clerk to read and update the user's tasks. |

> **Completion state** &nbsp; The same [list component](app/components/TodoList.tsx) renders both data sources. The app saves completion changes, but [completed tasks](app/components/TodoItem.tsx) still look the same as active ones.

## <img src="readme-assets/section-03.svg" width="42" alt="" align="absmiddle">Setup

Use **Node.js 20.9 or newer**, **npm**, a Clerk app and a Convex development deployment.

### Connect Clerk and Convex

1. Enable the Convex integration in Clerk. Set `CLERK_JWT_ISSUER_DOMAIN` in the **Convex deployment** to the issuer URL from Clerk. The [auth configuration](convex/auth.config.ts) reads it there.
2. From the repository root, install dependencies and connect the Convex CLI.

```sh
npm ci
npx convex dev
```

### Run Next.js

Keep the generated `NEXT_PUBLIC_CONVEX_URL` in `.env.local` and add the two Clerk keys.

```dotenv
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
```

Leave Convex running. Start Next.js in another terminal with `npm run dev`, then open [localhost:3000/todos](http://localhost:3000/todos).

## <img src="readme-assets/section-04.svg" width="42" alt="" align="absmiddle">Checks

Run `npm run lint` for ESLint. To check both storage modes, add a guest task, refresh the page and sign in from that browser. Open the account in a second browser and verify that deleting the task updates both lists.
