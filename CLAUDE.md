# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Initial setup (install deps + generate Prisma client + run migrations)
npm run setup

# Development server
npm run dev

# Build for production
npm run build

# Lint
npm run lint

# Run all tests
npm test

# Run a single test file
npx vitest run src/components/chat/__tests__/ChatInterface.test.tsx

# Reset database (destructive)
npm run db:reset

# Regenerate Prisma client after schema changes
npx prisma generate

# Create a new migration
npx prisma migrate dev
```

## Environment

Create a `.env` file with:
```
ANTHROPIC_API_KEY=your-api-key-here
JWT_SECRET=your-jwt-secret
```

Without `ANTHROPIC_API_KEY`, the app uses a `MockLanguageModel` (defined in `src/lib/provider.ts`) that returns static component code — useful for development without burning API credits.

## Architecture

UIGen is a Next.js 15 App Router application where users chat with Claude to generate React components that are previewed live in an iframe.

### Data Flow

1. User types a message in `ChatInterface`
2. `ChatContext` (`src/lib/contexts/chat-context.tsx`) sends it via Vercel AI SDK's `useChat` to `POST /api/chat`
3. The API route (`src/app/api/chat/route.ts`) runs `streamText` with two AI tools:
   - `str_replace_editor` — creates/edits files (view, create, str_replace, insert commands)
   - `file_manager` — renames/deletes files
4. Tool calls stream back to the client; `FileSystemContext` (`src/lib/contexts/file-system-context.tsx`) intercepts them via `handleToolCall` and mutates the in-memory `VirtualFileSystem`
5. `PreviewFrame` detects `refreshTrigger` changes, calls `createImportMap` + `createPreviewHTML` from `src/lib/transform/jsx-transformer.ts`, and injects the result as `srcdoc` into a sandboxed iframe

### Virtual File System

`VirtualFileSystem` (`src/lib/file-system.ts`) is an in-memory tree of `FileNode` objects. It lives on the client. When sent to the API, it is serialized to `Record<string, FileNode>` (Maps become plain objects). The API reconstructs it server-side via `deserializeFromNodes`.

For authenticated users with a `projectId`, the API persists the serialized file system and full message history to SQLite via Prisma on every `onFinish` callback.

### Preview Pipeline

`src/lib/transform/jsx-transformer.ts` handles the browser-side preview:
- Transforms JSX/TSX files with `@babel/standalone`
- Resolves imports: local files become blob URLs, third-party packages resolve to `esm.sh`, missing local imports get placeholder stubs
- Builds an ES module import map and injects it into the preview HTML
- The preview HTML includes Tailwind CDN (`cdn.tailwindcss.com`) and a React error boundary
- Entry point is auto-detected: prefers `/App.jsx`, `/App.tsx`, `/index.jsx`, `/index.tsx`, `/src/App.jsx`

### Auth

JWT-based session auth using `jose` (`src/lib/auth.ts`). Sessions are stored in an `httpOnly` cookie (`auth-token`). `src/middleware.ts` handles routing. Prisma models: `User` (email + bcrypt password) and `Project` (messages + file data stored as JSON strings).

The Prisma client is generated to `src/generated/prisma/` (not the default location). The database schema is defined in `prisma/schema.prisma` — refer to it whenever you need to understand the structure of data stored in the database.

### Context Providers

`MainContent` (`src/app/main-content.tsx`) wraps the app in:
```
FileSystemProvider
  └── ChatProvider
        └── UI (ChatInterface | PreviewFrame | FileTree | CodeEditor)
```

`FileSystemProvider` must be an ancestor of `ChatProvider` because `ChatProvider` reads `fileSystem` from `FileSystemContext` to serialize it into each API request body.

### AI Model

The production model is `claude-haiku-4-5` (set in `src/lib/provider.ts`). The system prompt is in `src/lib/prompts/generation.tsx` with Anthropic prompt caching (`ephemeral` cache control).

### Testing

Tests use Vitest + jsdom + React Testing Library. Test files live in `__tests__/` directories alongside the code they test.

## Code Style

Use comments sparingly — only for complex logic that isn't self-evident from the code itself.
