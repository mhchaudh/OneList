# OneList

[Open OneList](https://one-list-delta.vercel.app/todos), type a task and press **Enter**. Click a task to toggle its completion status or hover over it to reveal **delete**. You can start without an account.

[![A signed-out OneList session with four tasks and a fifth ready to add](readme-assets/guest.png)](https://one-list-delta.vercel.app/todos)

## What happens when you sign in?

While you're signed out, [TodoProvider](app/hooks/TodoProvider.tsx) saves the list in your browser. Reload the page and it's still there.

When you sign in from the same browser, [MigrationHandler](app/components/MigrationHandler.tsx) sends the tasks and their completion states to [Convex](convex/todos.ts). From then on, you can open the same list on another device. Clearing browser storage before signing in will erase your guest list.

## Run locally

The Next.js app needs Node.js 20.9 or newer, npm, a Clerk app and a Convex project.

1. Run `npm ci` and then `npx convex dev`. Follow the prompts to connect a development deployment. The CLI writes `NEXT_PUBLIC_CONVEX_URL` to `.env.local`.
2. Enable the Convex integration in Clerk. Set `CLERK_JWT_ISSUER_DOMAIN` in your **Convex deployment** to the Clerk issuer URL used by [the auth config](convex/auth.config.ts).
3. Add `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` and `CLERK_SECRET_KEY` to **`.env.local`**.
4. Leave Convex running and start Next.js with `npm run dev` in a second terminal.

Open [localhost:3000/todos](http://localhost:3000/todos).
