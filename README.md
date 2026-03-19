# Counterpoint

Counterpoint is a mobile-first debate matching MVP built with Next.js.

This version includes:
- welcome page with live debate count
- simple signup/profile shell
- topic selection with inline `support` / `oppose` popup
- dark match queue with `Skip` and `Debate`
- direct transition into a live debate screen
- local persistence for profile/topics
- basic report endpoint
- block/report controls in the app

## Run locally

```powershell
npm install
npm run dev
```

Open `http://localhost:3000`.

## Verify before launch

```powershell
npm run lint
npm run build
```

## Project structure

- `src/app/page.tsx`
  Main product flow and UI
- `src/app/api/live/route.ts`
  Live count endpoint used by the welcome page
- `src/app/api/report/route.ts`
  Basic report endpoint for MVP moderation hooks

## Current MVP notes

This app is launch-ready as a product shell, but not yet a full production marketplace.

What is real now:
- responsive app shell
- product flow
- local persistence
- API routes
- moderation hooks
- camera preview in debate room

What should be added before a public launch:
- real authentication
- PostgreSQL persistence
- Redis-backed match queue
- real user accounts and topic records
- actual signaling and WebRTC session management
- stronger moderation admin tools
- analytics and error monitoring

## Recommended production stack

- Next.js
- TypeScript
- PostgreSQL
- Redis
- Auth.js or Clerk
- Socket.IO
- WebRTC
- Coturn or a managed TURN provider
- Vercel for frontend hosting

## Deployment

The current app can be deployed to Vercel as a standard Next.js app.

Suggested command flow:

```powershell
npm run build
```

Then connect the repo to Vercel and add the environment variables from `.env.example` once the real backend services are introduced.
