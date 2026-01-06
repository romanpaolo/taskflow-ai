# TaskFlow AI

A smart project management dashboard that uses AI to categorize tasks, summarize threads, and predict deadlines.

## Overview

TaskFlow AI is built using the modern stack: **Next.js 15**, **Prisma**, and **PostgreSQL**. This setup provides tight TypeScript integration and fast development cycles.

## Tech Stack

| Category | Technology |
|----------|------------|
| Framework | Next.js 15 |
| Database | PostgreSQL (Supabase) |
| ORM | Prisma / Drizzle |
| UI | Shadcn/UI |
| Auth | Clerk |
| AI | Vercel AI SDK |
| Validation | Zod |

## Features

- AI-powered task categorization and prioritization
- Thread summarization
- Deadline prediction
- Real-time updates with optimistic UI
- Type-safe CRUD operations via Server Actions

---

## Build Roadmap

### Phase 1: The Skeleton

**Goal:** Establish the UI and navigation using Server Components.

- **Setup** — Initialize a Next.js 15 project with `npx create-next-app@latest --typescript`
- **UI Foundation** — Install Shadcn/UI, build the sidebar, dashboard layout, and "New Task" modals
- **State Management** — Use URL state (search params) for filtering tasks

---

### Phase 2: The Data Engine

**Goal:** Connect to a database and implement type-safe CRUD.

- **Database** — Spin up a PostgreSQL instance via Supabase
- **ORM** — Set up Prisma or Drizzle; define `User`, `Project`, and `Task` schemas
- **Server Actions** — Create actions to handle tasks directly from components (no `/api` routes needed)

---

### Phase 3: The Brain & Real-time

**Goal:** Add AI features and live updates.

- **AI Integration** — Use Vercel AI SDK to auto-prioritize tasks based on descriptions
- **Optimistic UI** — Use the `useOptimistic` hook for instant feedback before database confirms
- **Auth** — Integrate Clerk to lock the dashboard to authenticated users

---

### Phase 4: Polish & Deployment

**Goal:** Production-grade hardening.

- **Validation** — Use Zod to validate every form input
- **Performance** — Check React Compiler output to eliminate unnecessary re-renders
- **Deployment** — Deploy to Vercel with preview branches for every push
