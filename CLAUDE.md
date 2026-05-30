# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Code Style

Use comments sparingly. Only comment important code.

## Project Overview

UIGen is an AI-powered React component generator with live preview. Users describe components in natural language, and Claude AI generates the code using tool calls to manipulate a virtual filesystem. The result is displayed in a Monaco editor with a live preview.

## Commands

```bash
# Initial setup (install deps, generate Prisma client, run migrations)
npm run setup

# Development server (uses Turbopack + Node.js compat layer)
npm run dev

# Development server in background (logs to logs.txt)
npm run dev:daemon

# Build for production
npm run build

# Lint
npm run lint

# Run all tests
npm test

# Run a single test file
npx vitest run src/path/to/file.test.ts

# Reset database
npm run db:reset
```

The `NODE_OPTIONS='--require ./node-compat.cjs'` wrapper patches Node 25+ which exposes `localStorage`/`sessionStorage` globals that break SSR. It's already baked into the npm scripts.

## Environment

Copy `.env.example` to `.env` and set `ANTHROPIC_API_KEY`. Without it, the app falls back to `MockLanguageModel` (generates static example components — useful for UI development without API costs).

## Architecture

### AI Code Generation Flow

1. User sends a message in the chat UI (`src/components/chat/ChatInterface.tsx`)
2. Request streams to `/api/chat/route.ts` via Vercel AI SDK
3. Claude uses two tools to generate code:
   - `str_replace_editor` — create/edit/insert in files via string replacement (`undo_edit` is intentionally unsupported)
   - `file_manager` — delete/rename/list files
4. Tool results update the `VirtualFileSystem` in `src/lib/file-system.ts`
5. `FileSystemContext` propagates changes to the editor and preview panel

### Virtual Filesystem

`VirtualFileSystem` (`src/lib/file-system.ts`) is an in-memory store — no disk writes. It serializes to JSON for persistence in the Prisma `Project.data` field.

### State Management

- `FileSystemContext` — file contents, active file selection
- `ChatContext` — message history, streaming state
- Server Actions in `src/actions/` handle all database operations
- No Redux/Zustand; plain React Context + `useReducer`

### LLM Provider

`src/lib/provider.ts` exports `getLanguageModel()` which returns either:
- Real `@ai-sdk/anthropic` model (`claude-haiku-4-5`) when `ANTHROPIC_API_KEY` is set
- `MockLanguageModel` that streams static example component code

System prompts live in `src/lib/prompts/`.

### Preview Rendering

The preview iframe does not use a server — generated JSX/TSX is compiled **in-browser** via `@babel/standalone`. `src/lib/transform/jsx-transformer.ts` handles:
1. Detecting missing local imports and substituting placeholder modules
2. Transpiling each file from JSX/TSX to plain JS
3. Building an ES module import map so the iframe can resolve `@/...` paths and shared modules like React/Tailwind from a CDN

`PreviewFrame.tsx` detects the entry point (looks for `/App.jsx`, `/App.tsx`, `/index.jsx`, `/index.tsx`, `/src/App.jsx`) and injects the compiled bundle into the iframe on every filesystem change.

### Anonymous Work Tracking

`src/lib/anon-work-tracker.ts` stores in-progress messages and filesystem state in `sessionStorage` (`uigen_anon_data`). When an anonymous user later signs up or logs in, this data is used to migrate their work into a persisted project.

### Authentication

JWT sessions via `jose`, stored in HTTP-only cookies (7-day expiry). Middleware in `src/middleware.ts` protects routes. Anonymous usage is supported — projects can be created without a user account, with `userId` nullable in the schema.

### Data Model

Always reference `prisma/schema.prisma` for the authoritative data structure.

```
User (email/password auth)
  └── Project (name, messages: JSON[], data: JSON virtual filesystem)
```

SQLite via Prisma (`./prisma/dev.db`). The Prisma client is generated to `src/generated/prisma` (non-standard — set in `prisma/schema.prisma`).

### UI Layout

Three-panel resizable layout (`react-resizable-panels`):
- Left: Chat (`src/components/chat/`)
- Middle: File tree + Monaco editor (`src/components/editor/`)
- Right: Preview iframe (`src/components/preview/PreviewFrame.tsx`)

UI primitives are Radix UI wrapped as shadcn/ui components in `src/components/ui/`.

### Testing

Tests run in a `jsdom` environment (see `vitest.config.mts`). Test files live in `__tests__/` subdirectories next to the code they test. Client-side auth state is accessed via `src/hooks/use-auth.ts`.
