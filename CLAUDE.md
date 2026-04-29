# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup        # First-time setup: install deps, generate Prisma client, migrate DB
npm run dev          # Start dev server (Turbopack)
npm run build        # Production build
npm run lint         # ESLint
npm run test         # Vitest (all tests)
npm run db:reset     # Reset database (destructive)
```

Run a single test file:
```bash
npx vitest run src/lib/__tests__/file-system.test.ts
```

Dev server requires `NODE_OPTIONS='--require ./node-compat.cjs'` (set automatically via the npm script) to polyfill browser APIs in Node.

## Environment

Copy `.env` and set `ANTHROPIC_API_KEY`. Without it, the app runs in fallback mode using a `MockLanguageModel` that generates static placeholder components — useful for development without API costs.

## Architecture

This is a Next.js 15 (App Router) AI-powered React component generator with live preview.

### Request Flow

1. User sends a message in the chat panel
2. `POST /api/chat` streams a response from Claude (claude-haiku-4-5 by default, via Vercel AI SDK)
3. Claude calls two structured tools: `str_replace_editor` (edit files) and `file_manager` (create/delete files)
4. Tool calls update the in-memory virtual file system via `FileSystemContext`
5. The preview panel JSX-transpiles the updated files via Babel Standalone and renders them in an iframe

### Virtual File System

`src/lib/file-system.ts` — an in-memory tree of files. Never touches disk. Serialized to JSON for:
- Storing in SQLite (Prisma) when the user has a project
- Sending as context in the system prompt so Claude knows current file state

`src/lib/contexts/file-system-context.tsx` — React context wrapping the file system, driving real-time updates across the editor, preview, and file tree.

### State Management

Two React contexts carry all session state:
- `FileSystemContext` (`src/lib/contexts/file-system-context.tsx`) — virtual files
- `ChatContext` (`src/lib/contexts/chat-context.tsx`) — message history, streaming state

### AI Integration

- Provider abstraction in `src/lib/provider.ts` — returns real Anthropic client or `MockLanguageModel`
- System prompt built in `src/lib/prompts/generation.tsx` — includes full file system snapshot
- Prompt caching on the system message (ephemeral) for cost optimization
- Max steps: 40 (real), 4 (mock)
- Tools defined in `src/lib/tools/`: `str-replace.ts`, `file-manager.ts`

### Preview

`src/components/preview/PreviewFrame.tsx` — takes the virtual file system, runs JSX through Babel Standalone at runtime, and renders the result inside an iframe. Supports imports between virtual files.

### Auth

JWT in HTTP-only cookies (Jose + bcrypt). Server actions in `src/actions/`. Middleware at `src/middleware.ts` protects project API routes. Anonymous sessions can use the app without an account; `anon-work-tracker.ts` tracks anonymous usage.

### Database

SQLite via Prisma. Schema: `User` (email/password) and `Project` (serialized file system + chat messages). Migrations in `prisma/migrations/`.

### Tech Stack

- **Framework**: Next.js 15 App Router, React 19, TypeScript
- **Styling**: Tailwind CSS v4, shadcn/ui (New York style), Radix UI
- **Editor**: Monaco Editor
- **AI**: Vercel AI SDK v4, @ai-sdk/anthropic, claude-haiku-4-5
- **Testing**: Vitest, Testing Library, JSDOM
- **DB**: Prisma + SQLite
