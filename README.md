# OneList

A small to-do list. Use it without an account, or sign in to sync tasks across devices.

**[Try OneList](https://one-list-delta.vercel.app/)**

<a href="https://one-list-delta.vercel.app/"><img src="https://raw.githubusercontent.com/mhchaudh/Portfolio-2/main/public/OneList.png" alt="OneList application preview" width="100%"></a>

## Features

- Add, complete and delete tasks.
- Keep tasks locally when signed out.
- Move guest tasks into an account on sign-in.
- Sync account tasks through Convex in real time.

Built with Next.js, React, TypeScript, Tailwind CSS, Clerk and Convex.

## Development

Set up a Clerk application and Convex deployment. Configure the Clerk keys in your local environment and set `CLERK_JWT_ISSUER_DOMAIN` in Convex to your Clerk issuer. Create a Clerk JWT template named `convex`.

```bash
npm install
npx convex dev
```

In another terminal:

```bash
npm run dev
```

Open [localhost:3000](http://localhost:3000). Task queries and mutations are in [convex/todos.ts](convex/todos.ts).
