# Implementation Plan: AudioHub MVP Player

**Branch**: `001-mvp-player` | **Date**: 2026-01-15 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-mvp-player/spec.md`

## Summary

Build a lightweight, browser-based audio player supporting three source types: local file uploads, direct URL streaming, and Plex server integration. The MVP prioritizes stateless architecture with session-scoped Plex credentials, unified source abstraction for extensibility, and CORS-aware network handling using HTML5 audio element and Next.js API proxies.

**Technical Approach**: Next.js 14+ with App Router provides both the frontend framework and minimal backend (API routes for Plex proxy). React hooks manage in-memory state, sessionStorage handles Plex credentials, and HTML5 `<audio>` element provides native playback. Source abstraction via custom hooks normalizes all three source types to a unified playback interface.

## Technical Context

**Language/Version**: TypeScript 5.x / JavaScript ES2020+, Node.js 18+
**Primary Dependencies**: Next.js 14+, React 18+, Tailwind CSS 3.x
**Storage**: sessionStorage (Plex credentials), in-memory React state (playback state), no database
**Testing**: Jest + React Testing Library (unit), Playwright (E2E), manual browser testing
**Target Platform**: Modern web browsers (Chrome, Firefox, Safari, Edge - latest 2 versions)
**Project Type**: Web application (Next.js full-stack with App Router)
**Performance Goals**: UI load <2s, control response <100ms, file playback start <5s, URL playback start <3s
**Constraints**: No persistent storage (stateless MVP), no external audio libraries, sessionStorage-only for credentials, CORS-aware network architecture
**Scale/Scope**: Single-user browser application, no multi-tenancy, no backend database, serverless deployment (Vercel)

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

### Principle I: Stateless-First Architecture
- ✅ **PASS**: Plex credentials use sessionStorage (session-scoped, cleared on tab close)
- ✅ **PASS**: No localStorage or IndexedDB in MVP
- ✅ **PASS**: Playback state is memory-only (React state)
- ✅ **PASS**: No user accounts or authentication system
- ✅ **PASS**: Data lifetime documented: sessionStorage (Plex) vs. memory (playback)

### Principle II: Source Abstraction with Pragmatic Implementation
- ✅ **PASS**: All sources normalize to `{url, metadata, error}` interface
- ✅ **PASS**: Source handlers (local, URL, Plex) are independent modules
- ✅ **PASS**: Player component is source-agnostic (receives normalized URL)
- ✅ **PASS**: New sources added via new handler only, no player refactor needed
- ✅ **PASS**: Abstraction justified by three distinct source types in MVP

### Principle III: MVP-First Feature Development
- ✅ **PASS**: MVP scope explicitly defined (3 user stories with priorities)
- ✅ **PASS**: Out of Scope section documents excluded features (playlists, favorites, etc.)
- ✅ **PASS**: No feature flags, no unused abstractions planned
- ✅ **PASS**: Upgrade paths documented (sessionStorage → IndexedDB for future features)
- ✅ **PASS**: Complexity limited to essential MVP requirements

### Principle IV: CORS-Aware Network Architecture
- ✅ **PASS**: HTML5 `<audio>` element for stream playback (CORS-lenient)
- ✅ **PASS**: Next.js API routes for Plex API calls (authentication, library browsing)
- ✅ **PASS**: Direct URLs use `<audio>` element first, no proxy unless needed
- ✅ **PASS**: Third-party CORS proxies explicitly rejected
- ✅ **PASS**: CORS tradeoffs documented in decision log

### Principle V: Simplicity and Extensibility Balance
- ✅ **PASS**: No external state management libraries (React hooks + Context)
- ✅ **PASS**: No UI component libraries in MVP (HTML5 + Tailwind only)
- ✅ **PASS**: Data models normalized and minimally coupled (3 entities: AudioSource, PlexConnection, PlaybackState)
- ✅ **PASS**: No premature dependency additions (zero unnecessary packages)

**Constitution Check Result**: ✅ **ALL GATES PASSED** - Proceeding to Phase 0 research.

## Project Structure

### Documentation (this feature)

```text
specs/001-mvp-player/
├── plan.md              # This file (/speckit.plan command output)
├── spec.md              # Feature specification (already exists)
├── research.md          # Phase 0 output (technical research and decisions)
├── data-model.md        # Phase 1 output (entity schemas and relationships)
├── quickstart.md        # Phase 1 output (developer onboarding guide)
├── contracts/           # Phase 1 output (API contracts for Plex proxy)
│   └── plex-api.yaml    # OpenAPI spec for /api/plex/* endpoints
├── checklists/
│   └── requirements.md  # Quality checklist (already exists)
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)

```text
app/                     # Next.js App Router
├── api/                 # Backend API routes
│   └── plex/           # Plex proxy endpoints
│       ├── verify/     # POST /api/plex/verify - verify connection
│       ├── libraries/  # GET /api/plex/libraries - list music libraries
│       └── tracks/     # GET /api/plex/tracks?libraryId=X - list tracks
├── components/          # React components
│   ├── AudioPlayer.tsx  # Core player component (source-agnostic)
│   ├── SourceSelector.tsx # UI for choosing source type
│   ├── LocalFileInput.tsx # Local file upload interface
│   ├── URLInput.tsx     # Direct URL input interface
│   └── PlexConnect.tsx  # Plex connection and browsing UI
├── hooks/               # Custom React hooks
│   ├── useAudioSource.ts    # Source abstraction hook
│   ├── usePlaybackState.ts  # Playback state management
│   └── useSessionStorage.ts # sessionStorage utility hook
├── lib/                 # Business logic (non-React)
│   ├── sources/         # Source handlers
│   │   ├── LocalFileHandler.ts  # File → Blob URL
│   │   ├── URLHandler.ts        # Pass-through + validation
│   │   └── PlexHandler.ts       # Plex API → stream URL
│   ├── types.ts         # TypeScript interfaces (AudioSource, etc.)
│   └── utils.ts         # Shared utilities
├── page.tsx             # Main application page (/)
└── layout.tsx           # Root layout

public/                  # Static assets (if needed)

tests/                   # Test files
├── unit/                # Unit tests (Jest + RTL)
│   ├── hooks/           # Hook tests
│   ├── lib/sources/     # Source handler tests
│   └── components/      # Component tests
└── e2e/                 # End-to-end tests (Playwright)
    ├── local-playback.spec.ts
    ├── url-playback.spec.ts
    └── plex-integration.spec.ts

.specify/                # Spec-kit configuration (already exists)
specs/                   # Feature specifications (already exists)
```

**Structure Decision**: Web application structure using Next.js 14+ App Router. All code colocated in single repository. API routes serve as minimal backend for Plex proxy only. No separate frontend/backend split since Next.js handles both. Tests organized by type (unit vs. e2e).

## Complexity Tracking

> No constitutional violations to justify. All complexity aligns with MVP requirements and constitution principles.

## Phase 0: Research & Technical Decisions

### Research Topics

1. **Plex API Integration Pattern**
   - Endpoint structure for authentication, library listing, track streaming
   - Auth header format (X-Plex-Token)
   - CORS behavior and proxy requirements
   - Error response handling

2. **HTML5 Audio API Usage**
   - Supported formats across target browsers
   - Blob URL creation from File API
   - Event handling (onloadedmetadata, onplay, onpause, ontimeupdate, onerror)
   - Seeking and volume control implementation

3. **SessionStorage Best Practices**
   - Storage limits (5-10MB per origin)
   - JSON serialization for complex objects
   - Security considerations for auth tokens
   - React hook pattern for sessionStorage access

4. **Source Abstraction Architecture**
   - Hook vs. Context for state sharing
   - Error boundary patterns for source failures
   - Loading state management across sources
   - Retry logic for network failures

5. **Next.js API Route CORS Handling**
   - Setting CORS headers in route handlers
   - Proxying Plex API requests server-to-server
   - Error propagation from Plex to frontend
   - Request validation and sanitization

### Output Artifact

`research.md` will document findings and final technical decisions for each research topic.

## Phase 1: Design & Contracts

### 1. Data Model Design

**Output**: `data-model.md`

**Entities to Define**:

- **AudioSource**: ID, type (local|url|plex), playback URL, metadata (title, artist, duration)
- **PlexConnection**: serverUrl, authToken, friendlyName
- **PlaybackState**: currentSource, isPlaying, currentTime, volume

**Validation Rules**:
- AudioSource: URL must be valid format, metadata fields optional
- PlexConnection: serverUrl must be HTTPS, authToken non-empty
- PlaybackState: currentTime >= 0 and <= duration, volume 0-1 range

**State Transitions**:
- PlaybackState: idle → loading → playing → paused → stopped

### 2. API Contracts

**Output**: `contracts/plex-api.yaml` (OpenAPI 3.0 spec)

**Endpoints to Define**:

```
POST /api/plex/verify
- Request: { serverUrl, authToken }
- Response: { success, friendlyName } | { error }

GET /api/plex/libraries?serverUrl=X&authToken=Y
- Response: { libraries: [{ id, title }] } | { error }

GET /api/plex/tracks?serverUrl=X&authToken=Y&libraryId=Z
- Response: { tracks: [{ id, title, artist, duration, streamUrl }] } | { error }
```

### 3. Developer Quickstart

**Output**: `quickstart.md`

**Content**:
- Prerequisites (Node.js 18+, npm/yarn)
- Installation steps (`npm install`)
- Local development (`npm run dev`)
- Running tests (`npm test`, `npm run test:e2e`)
- Environment variables (if any for Plex proxy)
- Architecture overview (source abstraction, API routes)

### 4. Agent Context Update

Run `.specify/scripts/bash/update-agent-context.sh claude` to update `.claude/context.md` with:
- Next.js 14+ App Router structure
- TypeScript interfaces location (lib/types.ts)
- Source handler pattern (lib/sources/*)
- React hooks location (app/hooks/*)
- API route structure (app/api/plex/*)

## Phase 2: Implementation Readiness

After Phase 1 completes, run `/speckit.tasks` to generate `tasks.md` with prioritized implementation tasks based on:
- Three user stories (P1: Local, P2: URL, P3: Plex)
- Architecture decisions from research.md
- Data model and contracts from Phase 1

**Not generated by this command** - `/speckit.tasks` is separate.

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Plex API CORS blocks even with proxy | Medium | High | Documented in decision log; Next.js API routes handle server-side requests |
| sessionStorage cleared unexpectedly | Low | Medium | Document user expectation; clear messaging in UI |
| Unsupported audio format in browser | Medium | Low | Graceful error handling; document supported formats |
| File too large crashes browser | Low | Medium | No size limit in MVP; document behavior |
| HTML5 audio element inconsistent across browsers | Low | High | Target modern browsers only; manual testing on all targets |

## Notes

- No [NEEDS CLARIFICATION] markers - all technical context resolved from decision log and constitution
- Constitution check passes all gates - no violations to justify
- Phase 0 research will validate Plex API patterns via documentation review (no live testing required for planning)
- Phase 1 contracts focus on Plex proxy only (local and URL sources have no backend contracts)
- Agent context update runs after Phase 1 to capture final architecture decisions
