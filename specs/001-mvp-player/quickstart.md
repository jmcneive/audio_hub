# AudioHub MVP Player - Developer Quickstart

**Feature**: 001-mvp-player
**Date**: 2026-01-15

## Overview

This guide helps developers get started with AudioHub MVP development. AudioHub is a lightweight, browser-based audio player supporting local files, direct URLs, and Plex server integration.

## Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js**: Version 18.x or higher ([download](https://nodejs.org/))
- **npm** or **yarn**: Package manager (comes with Node.js)
- **Git**: Version control ([download](https://git-scm.com/))
- **Modern browser**: Chrome, Firefox, Safari, or Edge (latest 2 versions)

**Optional** (for Plex integration testing):
- Access to a Plex Media Server with music library
- Plex authentication token ([how to get token](https://support.plex.tv/articles/204059436-finding-an-authentication-token-x-plex-token/))

## Installation

### 1. Clone the repository

```bash
git clone <repository-url>
cd audio_hub
```

### 2. Checkout the feature branch

```bash
git checkout 001-mvp-player
```

### 3. Install dependencies

```bash
npm install
# or
yarn install
```

This installs:
- Next.js 14+
- React 18+
- TypeScript 5.x
- Tailwind CSS 3.x
- Testing libraries (Jest, React Testing Library, Playwright)

## Local Development

### Start the development server

```bash
npm run dev
# or
yarn dev
```

This starts Next.js development server at:
- **Frontend**: http://localhost:3000
- **API routes**: http://localhost:3000/api/*

### Hot reload

Changes to files in `app/` directory will automatically reload in the browser.

### Environment variables (optional)

Create `.env.local` file in repository root if needed:

```bash
# Example: No environment variables required for MVP
# Add here if future features need configuration
```

## Running Tests

### Unit Tests (Jest + React Testing Library)

Test React components, hooks, and source handlers:

```bash
npm test
# or
yarn test
```

**Watch mode** (re-runs tests on file changes):

```bash
npm test -- --watch
```

**Test coverage**:

```bash
npm test -- --coverage
```

### End-to-End Tests (Playwright)

Test full user flows in real browsers:

```bash
npm run test:e2e
# or
yarn test:e2e
```

**Run specific test**:

```bash
npx playwright test tests/e2e/local-playback.spec.ts
```

**Debug mode** (opens browser, shows steps):

```bash
npx playwright test --debug
```

## Architecture Overview

### Project Structure

```
app/
├── api/plex/           # Backend API routes (Plex proxy)
├── components/         # React UI components
├── hooks/              # Custom React hooks
├── lib/                # Business logic (non-React)
│   ├── sources/        # Source handlers (local, URL, Plex)
│   ├── types.ts        # TypeScript interfaces
│   └── utils.ts        # Shared utilities
├── page.tsx            # Main application page
└── layout.tsx          # Root layout

tests/
├── unit/               # Unit tests
└── e2e/                # End-to-end tests

specs/001-mvp-player/   # Feature specification and planning
```

### Key Concepts

#### 1. Source Abstraction

All audio sources (local files, URLs, Plex tracks) are normalized to a unified interface:

```typescript
interface AudioSource {
  id: string;
  type: 'local' | 'url' | 'plex';
  url: string;  // Playback URL (blob:, https:, or Plex stream URL)
  metadata: { title: string; artist?: string; duration?: number };
}
```

**Source Handlers** transform source-specific inputs into AudioSource instances:
- `LocalFileHandler(file: File)` → creates Blob URL
- `URLHandler(url: string)` → validates and passes through
- `PlexHandler(track, connection)` → fetches Plex stream URL

#### 2. React Hooks

Custom hooks manage state and logic:

- **`useAudioSource(type, input)`**: Loads audio source, returns `{ url, metadata, isLoading, error }`
- **`usePlaybackState()`**: Manages playback state (isPlaying, currentTime, volume, etc.)
- **`useSessionStorage<T>(key, initialValue)`**: Type-safe sessionStorage access

#### 3. Next.js API Routes (Plex Proxy)

Located in `app/api/plex/`:
- `POST /api/plex/verify` - verify Plex connection
- `GET /api/plex/libraries` - list music libraries
- `GET /api/plex/tracks` - list tracks in library

These routes proxy requests to Plex Media Server to handle CORS restrictions.

#### 4. State Management

- **Plex credentials**: sessionStorage (survives refresh, cleared on tab close)
- **Playback state**: in-memory React state (cleared on refresh)
- **No external state library**: React hooks + Context sufficient for MVP

## Common Development Tasks

### Add a new React component

1. Create file in `app/components/`
2. Export component as default
3. Import and use in parent component

```typescript
// app/components/MyComponent.tsx
export default function MyComponent() {
  return <div>Hello</div>;
}

// app/page.tsx
import MyComponent from './components/MyComponent';
```

### Add a new source handler

1. Create file in `app/lib/sources/`
2. Implement function returning `Promise<AudioSource>`
3. Add to `useAudioSource` hook

```typescript
// app/lib/sources/MySourceHandler.ts
import { AudioSource } from '../types';

export async function MySourceHandler(input: any): Promise<AudioSource> {
  // Transform input to AudioSource
  return {
    id: 'my-source-123',
    type: 'custom',
    url: 'https://...',
    metadata: { title: 'My Track' }
  };
}
```

### Add a new API route

1. Create directory in `app/api/`
2. Create `route.ts` file with handler functions
3. Export `GET`, `POST`, etc. async functions

```typescript
// app/api/my-endpoint/route.ts
export async function GET(request: Request) {
  return Response.json({ data: 'hello' });
}
```

### Add a new test

**Unit test**:

```typescript
// tests/unit/components/MyComponent.test.tsx
import { render, screen } from '@testing-library/react';
import MyComponent from '@/app/components/MyComponent';

describe('MyComponent', () => {
  it('renders hello text', () => {
    render(<MyComponent />);
    expect(screen.getByText('Hello')).toBeInTheDocument();
  });
});
```

**E2E test**:

```typescript
// tests/e2e/my-feature.spec.ts
import { test, expect } from '@playwright/test';

test('user can do something', async ({ page }) => {
  await page.goto('http://localhost:3000');
  await page.click('button');
  await expect(page.locator('text=Success')).toBeVisible();
});
```

## Troubleshooting

### Port 3000 already in use

Kill the process using port 3000:

```bash
# macOS/Linux
lsof -ti:3000 | xargs kill

# Windows
netstat -ano | findstr :3000
taskkill /PID <PID> /F
```

### Module not found errors

Clear Next.js cache and reinstall:

```bash
rm -rf .next node_modules
npm install
```

### TypeScript errors

Restart TypeScript server in your editor, or run type check:

```bash
npx tsc --noEmit
```

### Plex connection fails in development

1. Ensure Plex server is running and accessible
2. Check server URL format (must be `https://` or `http://`)
3. Verify auth token is correct
4. Check browser console for CORS errors (should be handled by API proxy)

## Next Steps

- **Read the spec**: [spec.md](./spec.md) - Feature requirements and user stories
- **Review the plan**: [plan.md](./plan.md) - Implementation architecture
- **Check data model**: [data-model.md](./data-model.md) - Entity schemas
- **API contracts**: [contracts/plex-api.yaml](./contracts/plex-api.yaml) - Plex proxy API

## Additional Resources

- [Next.js Documentation](https://nextjs.org/docs) - Next.js 14+ App Router
- [React Documentation](https://react.dev/) - React 18+ hooks and patterns
- [Tailwind CSS Documentation](https://tailwindcss.com/docs) - Styling utilities
- [Playwright Documentation](https://playwright.dev/) - E2E testing
- [Plex API Documentation](https://www.plexopenapispec.com/) - Plex Media Server API

## Getting Help

- Check `specs/001-mvp-player/` for detailed documentation
- Review decision log: `audio-player-decision-log.md` in repository root
- Review constitution: `.specify/memory/constitution.md` for architectural principles

---

**Happy coding! 🎵**
