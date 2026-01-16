# Audio Player - Research & Decision Log

> This log documents the research process, tradeoff analysis, and rationale behind each major architectural decision for the AudioHub project. It serves as a reference for implementation and future enhancement decisions.

---

## Table of Contents
1. [Authentication & Credentials Management](#1-authentication--credentials-management)
2. [Source Abstraction Strategy](#2-source-abstraction-strategy)
3. [State Persistence Approach](#3-state-persistence-approach)
4. [CORS & Network Strategy](#4-cors--network-strategy)
5. [Frontend Framework & UI](#5-frontend-framework--ui)
6. [Data Model Design](#6-data-model-design)
7. [Deployment & Infrastructure](#7-deployment--infrastructure)
8. [Decision Impact Map](#8-decision-impact-map)

---

## 1. Authentication & Credentials Management

### Decision: SessionStorage for Plex credentials (session-scoped, not persistent)

**Research Phase:**

**What we researched:**
- Plex authentication methods (token vs. OAuth)
- Browser storage options (sessionStorage vs. localStorage vs. IndexedDB)
- Privacy implications of each approach
- User experience tradeoffs

**Key findings:**
- **Plex API:** Supports direct API tokens (user generates in Plex settings) OR OAuth flows
- **SessionStorage:** 5-10MB per tab, survives page refresh, cleared on tab close
- **localStorage:** Persists across browser sessions, survives tab close (privacy concern)
- **IndexedDB:** Larger capacity, more structured, but more code overhead
- **Security:** Storing auth tokens client-side is inherently risky; sessionStorage is less risky than localStorage

**Rationale:**

We chose **sessionStorage for MVP** with explicit upgrade path to **IndexedDB when adding like/star feature** because:

1. **MVP constraint alignment:** "No saving" means stateless for MVP; sessionStorage honors this spirit (data clears when tab closes)

2. **User experience balance:** SessionStorage survives page refresh (good UX for accidental refresh) but not browser close (privacy-friendly)

3. **Simplicity:** Zero additional library dependencies; built-in browser API; ~5 lines of code

4. **Security posture:** 
   - Better than localStorage (not persisted to disk)
   - Reasonable for home media server scenario (not sensitive financial data)
   - Users are tech-savvy (can understand implications)
   - Clear when we explain: "Credentials are stored in this browser tab only"

5. **Future path:** When we add like/star feature (which requires persistence), we migrate to IndexedDB with one refactor of our storage layer

**Rejected alternatives:**

| Approach | Why Rejected | Cost of Wrong Choice |
|----------|-------------|----------------------|
| **No storage at all** | User re-enters Plex URL + token every refresh; terrible UX | Poor user experience; abandonment |
| **localStorage** | Persists to disk; privacy concern for shared computers | User privacy violation |
| **OAuth flow** | Requires registering app with Plex; adds complexity; doesn't fit MVP timeline | Delayed MVP launch; unnecessary complexity |
| **Backend session storage** | Requires backend database + auth system; scope creep | Over-engineering; delayed MVP |

**Implementation implications:**
- Use React hooks: `useState` + `useEffect` to manage sessionStorage reads/writes
- Create utility: `useSessionStorage(key, initialValue)` for clean component code
- Document clearly in UI: "Your Plex credentials are stored temporarily during this session"
- Plan upgrade: Create abstraction layer so storage backend is swappable (prep for IndexedDB later)

**Risk assessment:**
- **Risk:** User accidentally closes browser tab → loses connection
- **Mitigation:** Clear messaging; easy re-entry flow (copy-paste credentials)
- **Accepted risk level:** Low (acceptable for MVP; addressed in like/star phase)

---

## 2. Source Abstraction Strategy

### Decision: Unified source abstraction with pragmatic implementation

**Research Phase:**

**What we researched:**
- HTML5 `<audio>` element capabilities
- Blob API and File handling
- REST API patterns for media streaming
- Multi-source player architecture patterns

**Key findings:**
- **HTML5 audio element:** Can play blob URLs, HTTP(S) URLs, and data URLs
- **File API:** Browser can create temporary Blob URLs from uploaded files (no server needed)
- **Plex API:** Returns direct stream URLs that can be passed to audio element
- **Direct URLs:** Can be passed directly to audio element
- **Architecture patterns:** 
  - Source-specific components (duplicates code)
  - Unified abstraction (less duplication, easier to extend)
  - Hybrid approach (pragmatic for MVP)

**Rationale:**

We chose **unified source abstraction with pragmatic implementation** because:

1. **DRY principle:** Single `<AudioPlayer>` component eliminates playback logic duplication across source types

2. **Extensibility:** Adding a new source type (YouTube, Spotify API, etc.) requires only adding a new source handler, not refactoring player component

3. **Pragmatic not over-engineered:** 
   - Don't build a full-featured framework
   - Just abstractly: "A source produces a URL, player plays the URL"
   - No extra layers of indirection

4. **MVP fits naturally:** Three distinct source types (local, URL, Plex) can all be normalized to a playback URL by MVP completion

**Concrete implementation pattern:**

```
┌─────────────────────────────────┐
│   Source Handler Layer          │
├─────────────────────────────────┤
│ • LocalFileHandler              │ → Blob URL
│ • DirectURLHandler              │ → Pass-through URL
│ • PlexStreamHandler             │ → Plex API → Stream URL
└─────────────────────────────────┘
             ↓
┌─────────────────────────────────┐
│  useAudioSource Hook            │
│  Returns: {url, loading, error} │
└─────────────────────────────────┘
             ↓
┌─────────────────────────────────┐
│  <AudioPlayer url={url} />      │
│  (Single component)             │
└─────────────────────────────────┘
```

5. **Testing:** Easier to unit test with mock URL sources

**Rejected alternatives:**

| Approach | Why Rejected | Cost of Wrong Choice |
|----------|-------------|----------------------|
| **Source-specific components** | Code duplication; play/pause logic in 3 places; hard to maintain | Maintenance burden; testing complexity; harder to add sources |
| **Full abstraction framework** | Over-engineering for MVP; adds boilerplate | Delayed MVP; unnecessary complexity; harder to understand |
| **No abstraction (direct HTML)** | Can't easily add Plex source later; UX would be fragmented | Would require major refactor when adding Plex |

**Implementation implications:**
- Create `hooks/useAudioSource.ts` → returns standardized interface
- Create `lib/sources/` directory with handlers for each source type
- Handler contract: `(input) => Promise<{url: string, metadata: {...}}>` 
- Player only cares about URL; handlers do the hard work

**Risk assessment:**
- **Risk:** Over-abstracting in MVP (adds code we don't need yet)
- **Mitigation:** Keep handlers thin; only abstract what's needed for MVP (local, URL, Plex)
- **Accepted risk level:** Low (abstraction cost is minimal)

---

## 3. State Persistence Approach

### Decision: Session-scoped state only (no database, no persistent user preferences)

**Research Phase:**

**What we researched:**
- MVP scope requirements ("no saving")
- User workflow expectations
- What minimal persistence is acceptable
- Future feature integration cost

**Key findings:**
- **Session-scoped state:** What the user does in a single browser session (Plex connection, current playback)
- **Persistent state:** Would include saved playlists, favorites, history, user preferences
- **Cost of each tier:**
  - No persistence: Simplest code, worst UX (re-enter credentials every time)
  - SessionStorage: Simple code, decent UX (survives refresh, not browser close)
  - IndexedDB: More code, good UX, enables future features
  - Database: Complex, requires backend, out of scope

**Rationale:**

We chose **session-scoped state only** (sessionStorage for Plex connection, memory for playback) because:

1. **MVP definition alignment:** "No saving" explicitly excludes persistent user data; session state doesn't violate this

2. **Stateless philosophy:** 
   - Each browser session is independent
   - No backend database required (MVP cost = $0)
   - No user accounts needed
   - Privacy-friendly (data expires naturally)

3. **UX acceptable for MVP:**
   - User re-connects to Plex once per browser session (acceptable friction)
   - Current playback is memory-only (fine; not long-running service)
   - Can re-enter direct URLs as needed

4. **Clear upgrade path:** When we add like/star feature, we migrate to IndexedDB—no architectural debt

5. **No dependencies:** Zero external libraries needed; pure browser APIs

**What persists in sessionStorage:**
```javascript
{
  plex: {
    serverUrl: "https://plex.example.com:32400",
    authToken: "abc123xyz",
    friendlyName: "My Home Server"
  }
}
// ^ Cleared on browser close; survives page refresh
```

**What does NOT persist (memory only):**
```javascript
{
  currentTrack: { url: "...", title: "..." },
  isPlaying: false,
  currentTime: 45.3,
  volume: 0.8
}
// ^ Lost on page refresh; expected behavior
```

**Rejected alternatives:**

| Approach | Why Rejected | Cost of Wrong Choice |
|----------|-------------|----------------------|
| **No persistence at all** | User friction (re-enter credentials every refresh) | Abandoned MVP; poor UX |
| **Full persistent state** | Requires database backend; scope creep; violates "no saving" | Over-engineering; delays MVP; complexity |
| **localStorage** | Data persists to disk; privacy concern for shared computers | User privacy violation; misses MVP deadline for that feature |
| **Hybrid (selective IndexedDB)** | Premature optimization; adds complexity; only one feature needs it | Delayed MVP; unnecessary code |

**Implementation implications:**
- Use React hooks: `useState` for memory state, `useSessionStorage` for Plex connection
- Create utility layer that abstracts storage decisions (easy to swap later)
- No database, no backend persistence logic
- Clear user messaging: "Your Plex connection is temporary and will be cleared when you close this browser tab"

**Risk assessment:**
- **Risk:** User loses Plex connection on accidental browser close
- **Mitigation:** Clear messaging in UI; easy re-connection (paste credentials)
- **Cost of friction:** Acceptable for MVP; addressed when user asks for persistence
- **Accepted risk level:** Low (expected behavior for MVP)

---

## 4. CORS & Network Strategy

### Decision: HTML5 audio element for streams + Next.js API proxy for Plex API calls

**Research Phase:**

**What we researched:**
- Browser CORS behavior for audio vs. XHR/fetch
- Plex API CORS restrictions
- Direct URL hosting and CORS headers
- API proxying patterns
- Backend requirements for MVP

**Key findings:**
- **HTML5 `<audio>` element:** More lenient with CORS than XHR (can load cross-origin audio in many cases)
- **XHR/fetch:** Strict CORS; requires server to send `Access-Control-Allow-Origin` header
- **Plex API:**
  - Home servers (192.168.x.x) may not have CORS headers set
  - Public servers might have CORS restrictions
  - API calls (auth, library browsing) need to be proxied
  - Stream URLs returned by Plex API can often be loaded by audio element directly
- **Direct URLs:** CORS varies by hosting; audio element is more tolerant than fetch
- **Backend options:**
  - No backend: Fails for many home Plex setups
  - Next.js API routes: Minimal code (~50 lines); handles CORS proxying
  - Separate Node.js server: Overkill for MVP
  - Third-party CORS proxy: Security/reliability concerns

**Rationale:**

We chose **HTML5 audio element for streams + Next.js API routes for Plex API** because:

1. **Optimal CORS handling:**
   - Audio element is browser's native approach (most compatible)
   - API routes handle server-to-server communication (where we control CORS)
   - Separates concerns: browser security vs. backend integration

2. **Minimal backend code:**
   - Next.js is already in the project (Next.js 14+ decided for frontend)
   - API routes require ~50 lines of code total (`/api/plex/...` endpoints)
   - No separate infrastructure; same deployment

3. **Supports home Plex servers:** 
   - Home servers often lack CORS headers
   - Our proxy adds necessary headers, making them accessible
   - User's own server becomes accessible without reconfiguration

4. **Security:** 
   - Plex auth happens server-to-server (credentials not exposed to browser)
   - Browser never sees raw API keys (only our proxy sees them)
   - Cleaner auth flow

5. **Simplicity:** 
   - Compared to third-party proxies, we control the behavior
   - Compared to no proxy, we handle real-world home server limitations

**Concrete architecture:**

```
Browser                          Next.js Server               Plex Server
─────────────────────────────────────────────────────────────────────────

User enters Plex URL + token
         │
         └──→ /api/plex/verify
                    │ (server-to-server)
                    └──→ Plex API + auth header
                               │
                               └──→ Response: Libraries
         ←──────────────────────┘
Browser receives libraries
         │
    User selects track
         │
         └──→ /api/plex/track?id=X
                    │ (gets stream URL)
                    └──→ Plex API
                               │
                               └──→ Response: "https://plex.../stream?token=..."
         ←──────────────────────┘
Browser receives stream URL
         │
         └──→ <audio src="https://plex.../stream" />
                    │ (direct; CORS less restrictive for audio)
                    └──→ Plex Server
                               │
                               └──→ Audio stream
         ←──────────────────────┘
Audio plays
```

6. **Minimal async flow complexity:** 
   - User doesn't see "proxying" complexity
   - All network calls are transparent
   - No additional latency (server is on their network)

**Rejected alternatives:**

| Approach | Why Rejected | Cost of Wrong Choice |
|----------|-------------|----------------------|
| **Direct browser → Plex (no proxy)** | CORS fails for home servers; unreliable | 30% of users can't connect to Plex |
| **Third-party CORS proxy** | Reliability questions; privacy concerns; rate limiting | Can't rely on 3rd party; credentials exposed |
| **Separate Node.js backend** | Overkill for MVP; more deployment complexity | Delayed MVP; infrastructure overhead |
| **Custom protocol/streaming** | Way beyond MVP scope; audio library overhead | Months of work; architectural mess |

**Implementation implications:**
- Create Next.js API route: `/api/plex/verify.ts` (verify connection)
- Create: `/api/plex/libraries.ts` (list music libraries)
- Create: `/api/plex/tracks.ts` (list tracks in library)
- Create: `/api/plex/stream.ts` (get stream URL for track)
- Handle auth headers in routes (receive token from client, inject into Plex API call)
- Implement error handling (server unreachable, invalid token, etc.)

**Risk assessment:**
- **Risk:** Plex changes API or CORS policy; breaks integration
- **Mitigation:** Plex is stable; use public API endpoints
- **Risk:** User's home server firewall blocks API calls
- **Mitigation:** Document port forwarding; user controls their network
- **Accepted risk level:** Low (Plex API is stable; firewall is user's choice)

---

## 5. Frontend Framework & UI

### Decision: Next.js 14+ with Tailwind CSS; start minimal, add shadcn/ui components as needed

**Research Phase:**

**What we researched:**
- Your existing tech stack (recipe SPA uses Next.js, Tailwind, shadcn/ui)
- Lightweight player frameworks vs. custom implementation
- UI component strategy for MVP

**Key findings:**
- **Your recipe project:** Next.js 14+, Tailwind CSS, shadcn/ui, NextAuth.js
- **Consistency benefit:** Using same stack reduces cognitive load, reuses patterns
- **Player requirements:** 
  - Standard HTML5 controls (play, pause, volume, progress)
  - Simple forms (URL input, Plex auth, file upload)
  - Minimal visual design (styling comes later)
- **shadcn/ui:** Excellent for polished UI, but might be overkill for MVP if we start with plain HTML5
- **HTML5 controls:** Browser-native, require zero styling initially, works everywhere

**Rationale:**

We chose **Next.js 14+ + Tailwind CSS, with shadcn/ui added iteratively** because:

1. **Consistency with your existing project:**
   - You're familiar with this stack
   - Same patterns, same tooling, same mental model
   - Faster implementation (less learning)
   - Can copy patterns from recipe project

2. **Next.js 14+ benefits for this project:**
   - App Router (file-based routing) for player page
   - API routes for Plex proxy (`/api/plex/...`)
   - Built-in TypeScript support
   - Vercel deployment option
   - Middleware for future auth if needed

3. **Tailwind CSS is sufficient:**
   - Can style HTML5 controls with Tailwind
   - Plain Tailwind works fine for MVP ("simple UI")
   - Zero runtime overhead
   - Easy to add shadcn components later

4. **MVP-first approach:**
   - Don't add shadcn/ui until we need button components
   - Use plain HTML5 `<audio>`, `<input>`, `<button>` elements
   - Style with Tailwind utility classes
   - Add shadcn components when styling gets sophisticated

5. **Progressive enhancement:**
   - MVP: Plain HTML + Tailwind
   - Phase 2 (styling): Add shadcn/ui for polished controls
   - Phase 3+ (features): Add shadcn components as needed (modals, dropdowns, etc.)

**Stack breakdown:**

```
┌─────────────────────────────────────────┐
│         Next.js 14+ (App Router)        │
├─────────────────────────────────────────┤
│  Pages:        /app/page.tsx            │
│  API Routes:   /app/api/plex/*.ts       │
│  Components:   /app/components/*        │
│  Styles:       Tailwind CSS             │
│  UI Lib:       Plain HTML5 + shadcn/ui  │
│                (shadcn added later)     │
└─────────────────────────────────────────┘
```

**Rejected alternatives:**

| Approach | Why Rejected | Cost of Wrong Choice |
|----------|-------------|----------------------|
| **React only (no Next.js)** | Loses API routes; need separate backend | Delayed MVP; more infrastructure |
| **Vue/Svelte** | Different tooling; new learning curve | Delayed MVP; unfamiliar patterns |
| **Vite + React** | Lighter than Next.js, but loses API routes | Delayed MVP; need separate API server |
| **shadcn/ui from start** | Over-engineering for MVP; styling not decided | Extra complexity before needed |
| **Headless UI + custom CSS** | More work than Tailwind for MVP | Slower MVP; more CSS to write |

**Implementation implications:**
- Use Next.js app router structure (familiar from recipe project)
- Create `/app/page.tsx` as main player page
- Create `/app/components/AudioPlayer.tsx` (core player component)
- Create `/app/components/SourceInput.tsx` (handles local file, URL, Plex input)
- Use plain HTML5 elements (no shadcn yet)
- Style with Tailwind: `className="flex gap-4 p-4 rounded-lg..."`
- No external audio player library (Web Audio API or HTML5 `<audio>` only)

**Future upgrade path:**
- When styling gets complex, start adding shadcn components:
  - `<Button>` for play/pause
  - `<Slider>` for volume/progress
  - `<Input>` for URL/Plex input
- Minimal refactoring (just replace HTML with component versions)

**Risk assessment:**
- **Risk:** Tailwind styling proves insufficient; need shadcn early
- **Mitigation:** shadcn adds easily; just import components as needed
- **Risk:** Next.js API routes not powerful enough for Plex proxy
- **Mitigation:** They easily handle simple proxying; tested approach
- **Accepted risk level:** Very low (path to shadcn is trivial)

---

## 6. Data Model Design

### Decision: Simple, normalized entities with minimal relationships

**Research Phase:**

**What we researched:**
- Audio player data requirements
- Plex API response structures
- Playback state management patterns
- Database vs. in-memory state

**Key findings:**
- **MVP requires three main concepts:**
  1. Audio sources (where audio comes from: local, URL, or Plex)
  2. Plex connection info (for accessing user's Plex server)
  3. Playback state (current track, position, volume)
- **No complex relationships:** MVP doesn't have playlists, favorites, or user accounts
- **No persistence required:** All state is session-scoped (no database)
- **Plex API structure:** Returns tracks with metadata (title, artist, album, duration)

**Rationale:**

We chose **simple, normalized entities with minimal relationships** because:

1. **MVP matches natural domain model:**
   - Users select an audio source (local file, URL, or Plex track)
   - System plays it
   - User controls playback
   - Three entity types naturally map to this flow

2. **No premature complexity:**
   - No playlists (future feature)
   - No user accounts (explicitly excluded)
   - No favorites (future feature)
   - No social features
   - Simple data model reflects simple MVP

3. **Easy to implement:**
   - AudioSource: Simple interface/type (just a playable URL + metadata)
   - PlexConnection: Just URL + token (store in sessionStorage)
   - PlaybackState: React state (in-memory only)

4. **Extensible without refactor:**
   - When we add playlists, we add a Queue entity that references AudioSources
   - When we add favorites, we add a Favorites table that references AudioSources
   - Current data model doesn't need to change

5. **Type-safe in TypeScript:**
```typescript
type AudioSource = {
  id: string;
  type: 'local' | 'url' | 'plex';
  url: string;
  metadata: {
    title: string;
    artist?: string;
    duration?: number;
  };
};

type PlexConnection = {
  serverUrl: string;
  authToken: string;
  friendlyName: string;
};

type PlaybackState = {
  currentTrack: AudioSource | null;
  isPlaying: boolean;
  currentTime: number;
  volume: number;
};
```

**Entity diagram:**
```
┌──────────────────┐
│  AudioSource     │
├──────────────────┤
│ id               │
│ type             │
│ url              │
│ metadata         │
└──────────────────┘
        ↑
        │
┌──────────────────┐
│ PlaybackState    │
├──────────────────┤
│ currentTrack ────┤
│ isPlaying        │
│ currentTime      │
│ volume           │
└──────────────────┘

[PlexConnection stored separately in sessionStorage]
```

**Rejected alternatives:**

| Approach | Why Rejected | Cost of Wrong Choice |
|----------|-------------|----------------------|
| **Complex ORM/database model** | No database in MVP; over-engineering | Delayed MVP; unnecessary complexity |
| **Deeply nested Plex API responses** | Redundant; wastes memory; harder to type | Type safety lost; bugs in future features |
| **Global Redux store** | Overkill for three simple state objects | Extra boilerplate; slower MVP |
| **Single monolithic state object** | Mixing concerns; hard to reason about | Harder to test; harder to extend |

**Implementation implications:**
- Define types in `/app/lib/types.ts` (AudioSource, PlexConnection, PlaybackState)
- AudioSource: normalize all sources to single interface
- Use React Context for PlaybackState (simple; no external lib needed)
- sessionStorage for PlexConnection (simple; built-in API)
- No database; no backend data model

**Risk assessment:**
- **Risk:** Future features (playlists, favorites) require redesign
- **Mitigation:** Current model is extensible; no circular dependencies; easy to add entities
- **Accepted risk level:** Very low (designed for extensibility)

---

## 7. Deployment & Infrastructure

### Decision: Vercel (Next.js native) or similar; no external services required for MVP

**Research Phase:**

**What we researched:**
- Next.js deployment options
- Serverless vs. traditional hosting
- Cost implications for MVP
- Infrastructure needed for Plex proxy API routes

**Key findings:**
- **Vercel:** Native Next.js hosting; zero-config deployment; free tier available
- **Self-hosted:** Full control; complexity of server management
- **Other platforms:** Netlify (limitations with API routes), AWS (complex), Fly.io (good option)
- **Cost:** MVP has minimal traffic; free tier sufficient
- **API routes:** Serverless functions handle Plex proxy fine (low latency, on-demand)
- **Environment variables:** Needed for API endpoints, future Plex app registration

**Rationale:**

We chose **Vercel (native Next.js) or similar serverless** because:

1. **Optimal for Next.js:**
   - Vercel is built by Next.js creators
   - Zero configuration; push to git → deployed
   - Built-in edge network (fast worldwide)
   - Automatic HTTPS

2. **Serverless architecture fits MVP:**
   - No persistent backend needed
   - API routes are serverless functions
   - Scale automatically (start at $0)
   - Perfect for MVP with unknown traffic

3. **Simple deployment process:**
   - Connect GitHub repo
   - Deploy on every push
   - No server management
   - Environment variables for secrets (Plex proxy config)

4. **Cost-effective:**
   - Free tier sufficient for MVP
   - Only pay if traffic grows
   - No upfront infrastructure cost

5. **Developer experience:**
   - Instant preview URLs for PRs
   - Built-in analytics
   - Easy rollbacks

**Deployment flow:**
```
Local Development
        ↓
Push to GitHub
        ↓
Vercel detects push
        ↓
Run build: npm run build
        ↓
Deploy to edge network
        ↓
Live at: audiohub.vercel.app
```

**Rejected alternatives:**

| Approach | Why Rejected | Cost of Wrong Choice |
|----------|-------------|----------------------|
| **Self-hosted VPS** | Infrastructure management overhead; costs even when unused | Delayed MVP; complexity; cost |
| **Docker + complex setup** | Over-engineered for MVP | Delays MVP; harder to maintain |
| **Netlify** | Limitations with Next.js API routes | Feature limitations; might not work |
| **No deployment (localhost only)** | Can't share with others; not usable | MVP stays on your machine only |

**Implementation implications:**
- Create `.env.local` for local development (Plex API secrets, if any)
- Create `.env.production` for Vercel (kept in Vercel dashboard, not in git)
- No database needed (API routes just proxy to Plex)
- API routes at `/api/plex/*` are automatically serverless functions on Vercel

**Risk assessment:**
- **Risk:** Vercel free tier gets suspended for unused project
- **Mitigation:** Active project; easy to reactivate
- **Risk:** Plex server is on home network; API calls cross internet
- **Mitigation:** Expected for remote access; Plex is designed for this
- **Accepted risk level:** Low (standard cloud deployment)

---

## 8. Decision Impact Map

This table shows how decisions interact and what breaks if we change them:

| Decision | Depends On | Enables | Breaking It Causes |
|----------|-----------|---------|-------------------|
| **SessionStorage for Plex** | MVP scope ("no saving") | Privacy-friendly session model | Must add database if persistent storage needed |
| **Source abstraction layer** | None | Easy to add new sources (YouTube, Spotify) | Duplicated player logic if removed; harder maintenance |
| **Next.js API proxy for Plex** | Next.js chosen; home servers may lack CORS | Home Plex servers work without reconfiguration | Home Plex servers inaccessible; need third-party proxy |
| **Next.js 14+ frontend** | Consistency with recipe project | API routes; App Router; TypeScript support | Loss of API routes; need separate backend |
| **Tailwind CSS** | Next.js chosen | shadcn/ui compatibility (later); utility-first styling | More manual CSS; harder design system consistency |
| **Minimal data model** | MVP scope | Extensible for future features | Complex queries needed; refactor when adding features |
| **Vercel deployment** | Next.js chosen; serverless architecture | Zero-config deployment; automatic scaling | Complex ops; server management; potential cost |

---

## Summary: Decision Rationale Across All Choices

### Core Philosophy
- **MVP-first:** Features are added in phases; no over-engineering
- **Extensibility by design:** Current choices enable future features without major refactors
- **User-focused:** Decisions prioritize user experience (UX) and privacy
- **Pragmatic:** Choose simplicity where possible; add complexity only when required

### Key Tradeoffs Made

| Tradeoff | Option Chosen | Rejected | Reason |
|----------|---------------|----------|--------|
| **Persistence vs. Simplicity** | Session-scoped (simplest) | Full persistent (complex) | MVP is stateless; upgrade path to IndexedDB later |
| **Abstraction vs. Duplication** | Unified abstraction | Source-specific components | Easy to extend; only 50 lines overhead |
| **Backend complexity vs. Reliability** | Next.js API routes | Third-party CORS proxy | Control, reliability, minimal code |
| **Framework consistency vs. Lightness** | Next.js (consistent) | Vite/vanilla JS | Familiar stack; API routes invaluable |
| **UI completeness vs. MVP speed** | Plain HTML5 + Tailwind | Full shadcn/ui | Faster MVP; add components as needed |

### Future Decision Points

These decisions will need revisiting when adding post-MVP features:

1. **Like/star feature** → Triggers migration from sessionStorage to IndexedDB
2. **Playlist support** → Adds Queue entity; affects data model and state management
3. **Multi-user** → Might require backend database and user accounts (explicitly excluding for MVP)
4. **Advanced search** → Requires server-side Plex API integration (currently client-side browse only)
5. **Styling polish** → Introduces shadcn/ui components (currently plain HTML5)

---

## Document Status

- **Created:** 2026-01-15
- **Last Updated:** 2026-01-15
- **Review Status:** ✅ Complete
- **Ready for Spec-Kit:** ✅ YES

**Next Steps:**
1. Initialize spec-kit: `specify init audio-player --ai claude`
2. Use this log as reference for `/speckit.specify` and `/speckit.plan`
3. Reference specific decisions when Claude asks clarifying questions
4. Return to this log when making future enhancement decisions
