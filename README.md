# DigiBoard

Real-time collaborative whiteboard for teams, built with Next.js, Liveblocks, Convex, and Clerk.

## Overview

DigiBoard is a multi-user canvas app where teams can:

- create and manage boards inside organizations
- draw and edit shapes, notes, text, and freehand paths
- collaborate live with cursors/presence and shared board state
- favorite, search, rename, and organize boards from a dashboard

## Tech Stack

- `Next.js` (App Router, React 19, TypeScript)
- `Tailwind CSS` + Radix UI primitives
- `Clerk` for authentication and organization context
- `Convex` for backend data and mutations/queries
- `Liveblocks` for realtime collaboration and presence
- `Zustand` for lightweight local UI state

## Project Structure

Key directories:

- `app/` - routes and route-level UI
  - `app/dashboard/` - board dashboard, search, favorites, sidebar
  - `app/board/[boardId]/` - collaborative canvas board experience
  - `app/api/liveblocks-auth/route.ts` - Liveblocks session auth endpoint
- `convex/` - backend schema, queries, mutations
- `components/` - shared UI and app components
- `hooks/` - reusable client hooks
- `providers/` - root providers (Clerk + Convex)
- `lib/` - utility helpers
- `types/` - canvas and shared TypeScript types

## Features

### Dashboard

- organization-scoped board listing
- board creation/deletion/rename
- board favorites
- text search and filtering
- responsive sidebar/navigation

### Board Canvas

- shape tools: rectangle, ellipse, text, sticky note, freehand path
- layer selection, multi-select, drag, and resize
- undo/redo support via Liveblocks history
- participant avatars and live cursors
- board actions menu (rename, delete, copy link)

## Prerequisites

Install:

- Node.js 18+ (recommended LTS)
- npm (or pnpm/yarn if you prefer)

Accounts/services needed:

- Clerk project
- Convex project/deployment
- Liveblocks project

## Environment Variables

Create a `.env.local` in project root.

Required variables:

```bash
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up

NEXT_PUBLIC_CONVEX_URL=

LIVEBLOCKS_SECRET_KEY=
```

Optional but commonly needed for Clerk:

```bash
CLERK_JWT_ISSUER_DOMAIN=
```

Notes:

- `NEXT_PUBLIC_*` values are exposed to the browser.
- Keep secret keys server-side only.
- Do not commit `.env.local`.

## Local Development

1) Install dependencies:

```bash
npm install
```

2) Run Convex dev (if needed for local backend sync):

```bash
npx convex dev
```

3) Start the Next.js app:

```bash
npm run dev
```

4) Open `http://localhost:3000` (or `http://localhost:3000/dashboard` based on current routing flow).

## Available Scripts

- `npm run dev` - start development server
- `npm run build` - create production build
- `npm run start` - run production server
- `npm run lint` - run Next.js/ESLint checks

## Realtime and Auth Flow

1. User signs in with Clerk.
2. App loads board data from Convex.
3. Client requests `POST /api/liveblocks-auth` with room id (`boardId`).
4. Server validates user + board access and issues Liveblocks session token.
5. Liveblocks room syncs presence, history, and shared storage across users.

## Data Model (Convex)

Main tables:

- `boards`
  - board metadata (title, org, author, image, etc.)
- `userFavourites`
  - user-to-board favorite relationships

Core backend logic:

- `convex/board.ts` - board-level create/update/delete/favorite/get
- `convex/boards.ts` - board listing, searching, and favorite filtering
- `convex/schema.ts` - table definitions and indexes

## Deployment

### App (Next.js)

Deploy on Vercel or any Node-compatible platform:

1. set all required environment variables
2. connect the repository
3. run build command: `npm run build`
4. start command: `npm run start`

### Backend (Convex)

Deploy Convex functions/schema using Convex CLI for your target deployment.

### Authentication (Clerk) and Realtime (Liveblocks)

- configure allowed domains for production
- update environment values to production keys

## Security Notes

- enforce strict object-level authorization for board access in Convex mutations/queries
- validate and sanitize user-generated content on editable canvas layers
- keep dependencies updated (`npm audit`, patch updates)
- never expose server secrets in client code

## Contribution Guide

Suggested workflow:

1. create a feature branch
2. make focused changes
3. run `npm run lint`
4. open a PR with:
   - problem statement
   - change summary
   - screenshots/GIF for UI changes
   - test notes

## Roadmap Ideas

- richer keyboard shortcuts
- board sharing permissions (view/comment/edit)
- export board as PNG/SVG/PDF
- templates for common use cases
- improved mobile/touch canvas interactions

## License

No license file is currently defined in this repository. Add a `LICENSE` file if you plan to distribute this project publicly.