# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup        # Install deps, generate Prisma client, run migrations (first-time setup)
npm run dev          # Start dev server with Turbopack
npm run build        # Production build
npm run lint         # Run ESLint
npm run test         # Run Vitest unit tests
npm run db:reset     # Force reset database to initial state
```

All commands require `NODE_OPTIONS='--require ./node-compat.cjs'` — this is baked into the npm scripts via `package.json`.

The app runs without an Anthropic API key by falling back to `MockLanguageModel`. To use real Claude generation, add `ANTHROPIC_API_KEY` to `.env`.

## Architecture

UIGen is a Next.js 15 (App Router) AI-powered React component generator. Users describe components in natural language; Claude generates and edits the code via tool calls, with a live preview.

### Key Concepts

**Virtual File System** (`src/lib/file-system.ts`): All generated files live in memory — no disk I/O. The `VirtualFileSystem` class holds a `Map<string, FileNode>` and exposes CRUD operations. It serializes to JSON for API calls and database persistence. This is the core data structure passed between the chat API, AI tools, and the preview renderer.

**AI Tool Loop** (`src/app/api/chat/route.ts`): The chat endpoint calls `streamText()` with up to 40 steps. The AI has two tools — `str_replace_editor` (view/create/modify files) and `file_manager` (rename/delete). The system prompt instructs the AI to produce `/App.jsx` as the primary output. Tool results mutate the `VirtualFileSystem` and stream back to the client.

**Live Preview** (`src/components/preview/PreviewFrame`): Subscribes to `FileSystemContext`. When `/App.jsx` changes, it transpiles with Babel in the browser and dynamically re-renders the component — no build step required.

**Two Contexts** (`src/lib/contexts/`):
- `FileSystemContext` — owns VirtualFileSystem state; processes incoming tool call results from the AI stream
- `ChatContext` — wraps Vercel AI SDK's `useChat`; sends messages with the serialized file system to `/api/chat`

### Data Flow

```
User message
  → ChatContext (useChat) → POST /api/chat
  → streamText() with str_replace_editor / file_manager tools
  → Tool results → FileSystemContext.handleToolCall()
  → VirtualFileSystem updates → PreviewFrame re-renders
  → onFinish: if authenticated + projectId → save messages + FS to DB (Prisma/SQLite)
```

### Authentication

JWT sessions via `jose` + `bcrypt`. `src/lib/auth.ts` issues tokens stored as `httpOnly` cookies. `src/actions/index.ts` has `signUp`/`signIn`/`signOut`/`getUser` server actions. Middleware (`src/middleware.ts`) guards `/api/projects` and `/api/filesystem`. Anonymous users get localStorage tracking via `src/lib/anon-work-tracker.ts`.

### Path Alias

`@/*` maps to `src/*` (configured in `tsconfig.json`).

### Database

Prisma with SQLite (`prisma/dev.db`). Two models: `User` and `Project` (stores messages + serialized VirtualFileSystem as JSON strings). Run `npx prisma studio` to inspect data.
