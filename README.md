# OneList

A task list that works before you sign in.

[Open OneList](https://one-list-delta.vercel.app/) · `Next.js` `TypeScript` `Convex` `Clerk`

## How it works

- Add, complete and delete tasks in guest mode without an account.
- Sign in to synchronize your list across devices.
- Migrate existing guest tasks into your account.
- Convex queries and mutations scope tasks to the authenticated user.

| Layer | Implementation |
| --- | --- |
| Interface | Next.js, React, Tailwind CSS |
| Authentication | Clerk |
| Data | Convex real-time queries and mutations |

## Local development

Install dependencies and configure a Clerk application with a Convex JWT template. Set the Clerk publishable and secret keys in your local environment, and configure `CLERK_JWT_ISSUER_DOMAIN` in Convex to match your Clerk issuer.

```bash
npm install
npx convex dev
```

In another terminal:

```bash
npm run dev
```

Open [localhost:3000](http://localhost:3000). The Convex CLI will guide you through creating or linking a development deployment.

## Source

- [app/](app/) — Next.js interface and task state
- [convex/todos.ts](convex/todos.ts) — task queries, mutations and migration
- [convex/schema.ts](convex/schema.ts) — task data model
