# Audio Player Application - Discovery Document

> This document captures the research phase for building a lightweight, multi-source audio player web application. Completed discovery feeds directly into spec-kit initialization.

---

## 1. Project Overview

**Project Name:** 
AudioHub

**One-Liner Description:** 
A simple, browser-based audio player that streams from local files, direct URLs, and cloud-based platforms like Plex, without requiring user accounts or persistent data storage.

**Problem Statement:**
Users have audio content scattered across multiple sources (personal files, Plex servers, network shares) but lack a unified, lightweight interface to play them. Existing players are either too complex, require authentication/signups, or are tied to specific ecosystems. AudioHub provides a simple, stateless player for discovering and playing audio from any accessible source.

**Target Users:**
- Tech-savvy users (comfortable with URLs, network configuration)
- Home media server enthusiasts (Plex, personal servers)
- Users who want to avoid creating accounts or leaving browsing history
- Anyone who wants a minimal, distraction-free audio player

---

## 2. MVP Scope Definition

### Core Features (MVP - In Scope)

- [ ] Play audio from local file upload
  - **Description:** Users can select and upload MP3 files from their computer, which play in the browser
  - **Why it's core:** Enables offline, zero-setup audio playback; most fundamental feature
  - **Acceptance criteria:** Can upload MP3 file, click play, audio plays with controls visible

- [ ] Play audio from direct URLs
  - **Description:** Users paste a direct link to an MP3 file (or any audio URL) and it plays
  - **Why it's core:** Enables access to hosted content without upload limits; unblocks Plex URLs
  - **Acceptance criteria:** Can paste URL, click play, audio plays if URL is valid and CORS-compatible

- [ ] Play audio from Plex server (browse + stream)
  - **Description:** User provides Plex server URL and auth token; can browse libraries and stream directly
  - **Why it's core:** Primary use case; unblocks most valuable integration
  - **Acceptance criteria:** Can authenticate to Plex server, browse music libraries, select and play a track

- [ ] Standard player controls
  - **Description:** Play/pause, volume control, progress bar/seek, time display
  - **Why it's core:** Must-have for usable player
  - **Acceptance criteria:** All controls are functional and responsive

- [ ] Simple, uncluttered UI
  - **Description:** Minimal styling; focus on functionality (styling details come later)
  - **Why it's core:** MVP constraint; allows us to focus on playback logic
  - **Acceptance criteria:** UI displays player controls without visual noise

### Future Features (Post-MVP - Out of Scope Now)

- [ ] Like/star tracks
  - **Why it's future:** Requires persistence layer; non-essential for MVP
  - **Estimated impact:** Will add browser storage (IndexedDB), UI for favorites, filter/search

- [ ] Playlist creation and management
  - **Why it's future:** Requires state management and storage; MVP is single-track focus
  - **Estimated impact:** Will add data model, queue management, persistence

- [ ] Search/filter within Plex libraries
  - **Why it's future:** Plex API supports it, but adds complexity; MVP uses library browse only
  - **Estimated impact:** Will add search form, API filtering logic

- [ ] DLNA/UPnP network device discovery
  - **Why it's future:** Requires additional protocol support; URLs/Plex cover main use cases
  - **Estimated impact:** Will add device discovery, streaming protocol handling

- [ ] Multi-source playback (queue tracks from different sources)
  - **Why it's future:** Requires queue management and source abstraction; MVP is single-track
  - **Estimated impact:** Will add queue data model, source routing logic

- [ ] User accounts and playback history
  - **Why it's future:** Explicitly excluded to keep MVP stateless
  - **Estimated impact:** Would add auth, database, backend service

### Explicitly Not Supported (Scope Boundaries)

- [ ] User accounts or logins
  - **Why we're excluding it:** MVP is stateless; auth adds complexity
  - **User impact:** Each browser session starts fresh; no saved preferences or history

- [ ] Metadata editing or ID3 tag management
  - **Why we're excluding it:** Out of scope for a player; would require backend
  - **User impact:** Users can't customize track names or metadata within the app

- [ ] Offline caching or download management
  - **Why we're excluding it:** Complicates storage; not essential for playback
  - **User impact:** Audio streams in real-time; no ability to download for offline use

- [ ] Advanced audio processing (EQ, effects, resampling)
  - **Why we're excluding it:** Scope creep; basic playback is MVP goal
  - **User impact:** No audio effects available; vanilla playback only

- [ ] Social sharing or collaborative playlists
  - **Why we're excluding it:** Requires backend and user accounts
  - **User impact:** No built-in sharing; users manually copy/paste URLs

---

## 3. Critical Research Questions

### Question 1: How should we handle Plex integration securely without storing user credentials?

**Why it matters:** 
Users will need to authenticate to access private Plex servers, but MVP is stateless. This decision affects how we manage authentication flow and what data persists.

**Options Considered:**
- **Option A: Browser session storage only (session key per browser)**
  - User provides Plex server URL + auth token (from Plex client credentials flow)
  - Stored temporarily in browser memory/sessionStorage
  - Token expires when browser tab closes
  - Tradeoff: User re-enters credentials each session; simpler code

- **Option B: IndexedDB persistent storage with manual token management**
  - Store Plex auth token in IndexedDB (user's computer, not our servers)
  - Token persists across browser sessions
  - User can manually delete token from settings
  - Tradeoff: Requires persistence layer; small security risk (token on user's device)

- **Option C: Plex OAuth redirect flow**
  - Redirect user to Plex OAuth server
  - Receive temporary token tied to app
  - Tradeoff: Requires registered app with Plex; adds complexity; token managed by Plex

**Research Findings:**
- Plex supports both direct API keys and OAuth
- Plex API requires auth token for private libraries
- Direct API key = user manually generates in Plex settings and pastes into app
- OAuth = user signs in via Plex, app gets temporary token
- CORS: Plex API may have CORS restrictions; may need backend proxy

**Decision:** 
**Option A for MVP (session storage), with upgrade path to Option B**
- Start with sessionStorage: user provides Plex server URL + auth token each session
- Simpler implementation; no persistence complexity
- Can upgrade to IndexedDB later when we add like/star feature
- User can optionally save token in IndexedDB themselves if desired

**Impact on Design:**
- Need Plex API client (can use REST or JavaScript library)
- Need CORS proxy if Plex API blocks direct browser requests
- UI needs form for "Enter Plex Server URL and Auth Token"
- Session state management for Plex connection

---

### Question 2: What's the best approach for handling audio sources (local files vs. URLs vs. APIs)?

**Why it matters:** 
MVP supports three fundamentally different source types. Abstraction decision affects how we route requests and handle errors.

**Options Considered:**
- **Option A: Source-specific components and logic**
  - Separate upload form for local files (uses HTML5 File API → Blob URL)
  - Separate URL input for direct links (uses HTML5 audio element)
  - Separate Plex browser/selector (uses Plex API + HTML5 audio element)
  - Tradeoff: Duplicated player code; easier to understand but less DRY

- **Option B: Unified source abstraction layer**
  - All sources convert to a standard "playback URL" by MVP completion
  - Local files → create Blob URL
  - Direct URLs → pass through
  - Plex tracks → fetch from Plex API, get direct URL, pass to player
  - Single player component receives URL
  - Tradeoff: More abstraction upfront; easier to add sources later

- **Option C: Hybrid (local/URL direct, Plex separate)**
  - Local files and direct URLs both use HTML5 audio element with URL
  - Plex has separate components since it requires API calls + auth
  - Tradeoff: Minimal abstraction; pragmatic for MVP

**Research Findings:**
- HTML5 `<audio>` element can play: blob URLs, http/https URLs, data URLs
- File API Blob URLs have same-origin restrictions; local files work fine
- Plex API returns direct stream URLs; can be passed to audio element if auth is handled
- CORS is likely needed for Plex streams (browser may block direct requests)
- Next.js can handle API routes for proxying if needed

**Decision:** 
**Option B (unified abstraction) implemented pragmatically**
- Start with source abstraction that feels natural (not over-engineered)
- Create a `useAudioSource` hook that returns `{url, isLoading, error}`
- Local files: File → Blob URL
- Direct URLs: Pass through
- Plex: API call → stream URL (or error)
- Single `<AudioPlayer>` component receives playback URL
- Keeps code DRY and makes adding sources later trivial

**Impact on Design:**
- Need audio source abstraction (hook or context)
- Need Plex API integration module
- Need error handling for failed source loads
- Player component can be simple (just plays URL)

---

### Question 3: Should we persist any data, or is true stateless MVP acceptable?

**Why it matters:** 
MVP scope says "no saving," but UX might suffer if users must re-enter Plex credentials every session. This decision affects storage strategy and future feature path.

**Options Considered:**
- **Option A: Completely stateless (no persistence at all)**
  - Fresh start every page load/tab open
  - No browser storage, no IndexedDB, no backend
  - Tradeoff: User re-enters Plex URL + token every session; poor UX but simplest code

- **Option B: SessionStorage only (persists during browser session)**
  - Plex credentials survive page refresh, not browser close
  - No data after browser tab closes
  - Tradeoff: Middle ground; minimal code, decent UX

- **Option C: IndexedDB (persistent, user-controlled)**
  - Plex credentials persist across browser sessions
  - User sees delete/logout option
  - Tradeoff: Requires persistence layer; slightly more code; enables future like/star feature

**Research Findings:**
- SessionStorage: 5-10MB per tab, survives refresh, clears on tab close
- IndexedDB: 50MB+ per origin, survives sessions, user can clear
- Both are available in modern browsers
- Like/star feature (future) would need persistence anyway

**Decision:** 
**Option B (sessionStorage) for MVP, with clear upgrade path to Option C**
- Use sessionStorage for Plex connection data (URL + auth token)
- Credentials persist during a browser session (survives refresh)
- Clears when user closes tab (privacy-friendly)
- Requires zero additional library dependencies
- When we add like/star feature, we'll migrate to IndexedDB (minimal refactor)

**Impact on Design:**
- Use React hooks to manage sessionStorage reads/writes
- No external state management library needed
- Migration path: SessionStorage → IndexedDB is straightforward

---

### Question 4: What's the CORS/network strategy for Plex and direct URLs?

**Why it matters:** 
Browsers block cross-origin requests by default. If Plex doesn't allow CORS, we need a proxy. This affects whether we need a backend.

**Options Considered:**
- **Option A: Assume sources support CORS or JSONP**
  - Plex API is accessed directly from browser
  - Direct URLs are CORS-enabled
  - Tradeoff: Works for some Plex setups; fails for home servers without CORS headers

- **Option B: Implement Next.js API route as proxy**
  - Browser requests `/api/proxy?url=...` on our domain
  - Server proxies to actual source (Plex, direct URL)
  - Server adds auth headers, strips CORS restrictions
  - Tradeoff: Requires backend; slightly more complexity; more reliable

- **Option C: Use CORS proxy service (like cors-anywhere, cors-proxy)**
  - Route requests through public CORS proxy
  - Tradeoff: Relies on third-party service; potential rate limits; security concerns

**Research Findings:**
- Plex API: Some endpoints are CORS-restricted, especially for home servers
- Most direct HTTP URLs: CORS headers vary
- Browser audio element: Can load from CORS-restricted URLs if using `<audio>` tag (not XHR)
- HTML5 `<audio>` element has different CORS rules than XHR/fetch
- Plex API calls for authentication/browsing need to be fetch/XHR (will hit CORS)

**Decision:** 
**Option B (Next.js API proxy for MVP, expand if needed)**
- Plex API calls (auth, library browsing) → Next.js `/api/plex` proxy
- Direct audio URLs → use `<audio>` element directly (CORS is less restrictive for audio element)
- Plex stream URLs → Next.js proxy if audio element fails
- Keeps MVP simple; proxy is trivial Next.js code
- Can add more sophisticated caching/streaming later

**Impact on Design:**
- Need Next.js API routes: `/api/plex/auth`, `/api/plex/libraries`, `/api/plex/proxy`
- Backend is minimal (just request proxying + header management)
- Frontend remains mostly client-side logic

---

## 4. Data Model Overview

### Core Entities

**AudioSource**
- Attributes: `type` (local|url|plex), `id`, `label`, `uri` (Blob URL or HTTP URL), `metadata` {title, artist, duration}
- Relationships: None (single-source MVP)
- Storage: SessionStorage (Plex connection data), memory (current playback)
- Lifespan: Session (until tab closes)

**PlexConnection**
- Attributes: `serverUrl`, `authToken`, `friendlyName`
- Relationships: N/A
- Storage: SessionStorage
- Lifespan: Session (until tab closes)

**PlaybackState**
- Attributes: `currentUrl`, `isPlaying`, `currentTime`, `duration`, `volume`
- Relationships: References AudioSource
- Storage: Memory (not persisted; MVP is stateless)
- Lifespan: Playback session

### Relationships Diagram
```
┌─────────────────────┐
│  Audio Source       │
│  (local/url/plex)   │
└──────────┬──────────┘
           │
           ├─ references → Plex Connection (if type=plex)
           │
           └─ feeds → Playback State
                      (current URL + metadata)
```

---

## 5. Integration Points & External Systems

### Integration 1: Plex Media Server API

**Purpose:** 
Enable users to browse their music libraries and stream tracks directly from their Plex server.

**Integration Type:** 
REST API (HTTPS) with token-based authentication

**Authentication:** 
User provides Plex server URL (e.g., `https://plex.example.com:32400`) and auth token (from Plex client credentials or manual token generation). Stored in sessionStorage for the session.

**Data Flow:**
1. User enters Plex URL + token in UI
2. App verifies connection by calling `GET /library/sections` (Plex API)
3. If valid, app lists music libraries
4. User selects library → app calls `GET /library/sections/{id}/all` (track list)
5. User selects track → app calls Plex stream endpoint for audio URL
6. Audio URL passed to `<audio>` element

**Error Handling:**
- Invalid URL → error message, prompt retry
- Invalid token → error message, prompt re-enter
- Plex server unreachable → error message
- Network timeout → user can retry

**Options Evaluated:**
- Option A: Direct browser requests to Plex API (no proxy) - CORS likely blocked
- Option B: Next.js proxy server (recommended) - handles auth headers, CORS

**Decision:** 
**Option B - Next.js API proxy**
- Frontend calls `/api/plex/verify?serverUrl=X&token=Y`
- Backend proxies to Plex, adds auth headers, returns response
- Enables reliable CORS handling and potential future caching

---

### Integration 2: Direct URL Audio Streams

**Purpose:** 
Allow users to play audio from any HTTP-accessible source (direct MP3 links, streams, etc.).

**Integration Type:** 
Direct HTTP/HTTPS link (no authentication)

**Authentication:** 
None (MVP). Future: could support Authorization header if needed.

**Data Flow:**
1. User pastes URL into input field
2. App validates URL format (basic check)
3. Passes URL to `<audio>` element's `src` attribute
4. Browser fetches and plays

**Error Handling:**
- Invalid URL format → show error
- URL is not audio → audio element will silently fail; user sees "cannot play"
- Network timeout → browser handles; user sees pause

**Options Evaluated:**
- Option A: Direct `<audio>` element usage - simplest
- Option B: Proxy through backend for validation - adds latency

**Decision:** 
**Option A - Direct `<audio>` element**
- Keep MVP simple; users are tech-savvy enough to provide valid URLs
- `<audio>` element has built-in error handling
- Later, can add validation/metadata fetching if needed

---

### Integration 3: Local File Upload

**Purpose:** 
Enable users to play audio files from their computer.

**Integration Type:** 
HTML5 File API (browser-local, no network)

**Authentication:** 
None (local filesystem access via user action)

**Data Flow:**
1. User clicks file input, selects MP3 file
2. JavaScript reads file via File API → creates Blob
3. Creates Blob URL (e.g., `blob:http://...`)
4. Passes Blob URL to `<audio>` element
5. Audio plays from memory

**Error Handling:**
- Invalid file type → reject in input `accept` attribute
- File too large → could add warning; MVP doesn't have size limits
- Read error → browser handles

**Options Evaluated:**
- Option A: Blob URLs (recommended) - simple, fast, no server needed
- Option B: Base64 encoding → too slow for large files
- Option C: Server upload → unnecessary complexity

**Decision:** 
**Option A - Blob URLs**
- Keep entirely client-side; no backend involvement
- Fast; works offline
- Blob URL is memory-resident; file doesn't persist (MVP feature)

---

## 6. User Journey Mapping

### User Story 1: Quick URL playback (Tech-savvy user streaming a shared link)

**As a** tech user with a direct link to an MP3,  
**I want to** paste the URL and start playback immediately,  
**So that** I can listen without creating an account or uploading files

**Happy Path:**
1. User opens AudioHub
2. Sees "Play from URL" input field
3. Pastes direct MP3 URL
4. Clicks "Play"
5. Audio begins playing
6. User adjusts volume, seeks, pauses as desired

**Edge Cases:**
- What if URL is invalid? → Error message "Could not load audio from URL"
- What if URL times out? → Audio element shows error; user can try different URL
- What if URL requires authentication? → Audio fails silently; user sees error state

**Feature Dependencies:**
- Requires: Standard player controls (play/pause/volume)
- Enables: Future feature of sharing URLs with others

---

### User Story 2: Plex library streaming (Home media server user)

**As a** Plex user with a home music library,  
**I want to** authenticate to my Plex server and browse/play my music,  
**So that** I can stream my library without third-party services

**Happy Path:**
1. User opens AudioHub
2. Clicks "Connect to Plex"
3. Enters Plex server URL (e.g., `https://192.168.1.100:32400`)
4. Enters auth token (from Plex settings)
5. Clicks "Verify"
6. App shows music libraries
7. User selects library → sees track list
8. User clicks track → audio plays
9. User controls volume, seeks, pauses

**Edge Cases:**
- What if Plex server is offline? → Connection fails; error message
- What if auth token is invalid? → Error; user re-enters token
- What if library has no tracks? → Empty list shown
- What if server requires SSL cert (home setup)? → Proxy handles or fails gracefully

**Feature Dependencies:**
- Requires: Plex API integration, Next.js proxy, standard player controls
- Enables: Future feature of saving favorite tracks, search within library

---

### User Story 3: Local file playback (Offline user)

**As a** user with audio files on my computer,  
**I want to** upload and play them directly in the browser,  
**So that** I can listen without internet or external services

**Happy Path:**
1. User opens AudioHub
2. Clicks "Upload File"
3. Selects MP3 from computer
4. File loads into browser memory
5. Play button becomes active
6. User clicks "Play"
7. Audio plays from Blob URL
8. User controls volume, seeks, pauses

**Edge Cases:**
- What if file is very large (>100MB)? → Loads but may be slow; MVP doesn't optimize
- What if file is not MP3? → Rejected by input `accept` attribute or fails playback
- What if user refreshes page? → File is lost (MVP is stateless)

**Feature Dependencies:**
- Requires: Standard player controls, File API, Blob URL creation
- Enables: Future feature of adding multiple files to queue

---

## 7. Tech Stack Preferences & Constraints

### Frontend
- **Framework Choice:** Next.js 14+
- **Rationale:** 
  - Matches your existing recipe project (consistency)
  - API routes simplify Plex proxy
  - File-based routing is familiar
  - Good TypeScript support
  - Vercel deployment option

- **UI Library:** Tailwind CSS + shadcn/ui (or start minimal)
- **Rationale:** 
  - Matches recipe project
  - MVP: start with bare HTML/Tailwind, add shadcn components for controls later
  - Supports unstyled HTML5 elements initially, upgrade to components as needed

- **State Management:** React hooks (useState, useEffect) + Context if needed
- **Rationale:** 
  - MVP doesn't need complex state
  - SessionStorage for Plex credentials
  - Memory for playback state
  - No Zustand/Redux overhead

### Backend (if needed)
- **Approach:** Next.js API routes (minimal, no separate server)
- **Rationale:** 
  - Handles Plex API proxy
  - Manages auth header injection
  - Same project/deployment
  - Zero operational overhead

- **Key services:** 
  - `/api/plex/verify` - verify Plex connection
  - `/api/plex/libraries` - list music libraries
  - `/api/plex/tracks` - list tracks in library
  - `/api/plex/proxy` - proxy stream URLs with auth

### Data & Storage
- **Persistence Strategy:** SessionStorage (Plex connection) + Memory (playback state)
- **Rationale:** 
  - MVP is stateless per requirements
  - SessionStorage survives page refresh (decent UX)
  - No database needed
  - Upgrade path: IndexedDB when adding like/star feature

- **Data Lifetime:** 
  - Plex credentials: Session (until browser closes)
  - Playback state: Memory (current track only)
  - Uploaded files: Memory (Blob URL)

### Other Constraints
- **Browser Support:** Modern browsers only (Chrome, Firefox, Safari, Edge)
  - Rationale: HTML5 Audio API, File API, modern JS features
  - MVP doesn't support IE11 or legacy browsers

- **Performance Targets:** 
  - Page load: < 2 seconds
  - Plex library load: < 1 second
  - Play button → audio start: < 500ms
  - Rationale: Lightweight player; users expect quick response

- **Accessibility:** 
  - Basic WCAG AA compliance
  - Keyboard controls for play/pause (spacebar)
  - Volume slider accessible via keyboard
  - Rationale: Essential for usability; not overengineered

- **Security Considerations:** 
  - Plex auth token stored in sessionStorage (not localStorage for privacy)
  - No auth tokens logged or sent to external services
  - HTTPS only for Plex connections
  - Rationale: Privacy-first; MVP has no accounts/personal data

---

## 8. Assumptions to Validate

Before entering spec-kit, confirm these assumptions:

- [ ] **Assumption 1: Plex servers support token-based auth**
  - **Validation method:** Plex API documentation review
  - **Risk if wrong:** Would need OAuth flow instead
  - **Status:** ✅ VALIDATED - Plex supports both token and OAuth

- [ ] **Assumption 2: HTML5 audio element can play Plex stream URLs**
  - **Validation method:** Test with sample Plex server
  - **Risk if wrong:** Would need to implement custom streaming logic
  - **Status:** ⏳ PENDING - Will validate during planning phase

- [ ] **Assumption 3: SessionStorage is sufficient for MVP (no IndexedDB yet)**
  - **Validation method:** User research / UX testing
  - **Risk if wrong:** Users frustrated by re-entering credentials each session
  - **Status:** ✅ ASSUMED ACCEPTABLE - Users are tech-savvy; acceptable for MVP

- [ ] **Assumption 4: Direct MP3 URLs work with CORS restrictions relaxed by audio element**
  - **Validation method:** Test with various sources (YouTube, direct hosting, etc.)
  - **Risk if wrong:** Would need proxy for all direct URLs
  - **Status:** ⏳ PENDING - Will validate with spike

- [ ] **Assumption 5: Next.js API routes are sufficient for Plex proxy (no separate backend)**
  - **Validation method:** Prototype quick API route
  - **Risk if wrong:** Would need dedicated backend service
  - **Status:** ✅ ASSUMED ACCEPTABLE - API routes can handle this load

- [ ] **Assumption 6: Users can obtain Plex auth tokens without app support**
  - **Validation method:** Plex documentation; user research
  - **Risk if wrong:** Would need OAuth flow instead
  - **Status:** ⏳ PENDING - Document will include step-by-step token retrieval guide

---

## 9. MVP Scope Validation Checklist

Before moving to `/speckit.specify`, confirm:

- [x] **Core features are clear:** Local playback, URL streaming, Plex integration, standard controls
- [x] **Future features are separated:** Like/star, playlists, search, DLNA, multi-source queue
- [x] **Integration points are decided:** Plex API (Next.js proxy), direct URLs (audio element), local files (Blob URLs)
- [x] **Data model is outlined:** AudioSource, PlexConnection, PlaybackState
- [x] **User journeys make sense:** URL playback, Plex streaming, local file upload all viable
- [x] **Tech stack is chosen:** Next.js 14+, Tailwind CSS, React hooks, sessionStorage
- [x] **Critical questions are answered:** Plex auth, source abstraction, persistence strategy, CORS handling
- [x] **Assumptions are documented:** Token auth works, audio element handles CORS, SessionStorage acceptable

---

## 10. Ready for Spec-Kit?

### Go/No-Go Decision

**Ready to proceed with `/speckit.specify`?** 
[x] YES - All sections completed, decisions documented, no major unknowns  
[ ] NO - Need more research on: [list items]

**If YES, what's your next step?**
```
1. Create project directory: mkdir audio-player
2. cd audio-player
3. Initialize spec-kit: specify init . --ai claude
4. Run /speckit.constitution
5. Run /speckit.specify [using MVP features from Section 2]
6. Run /speckit.plan [using tech stack from Section 7]
7. Run /speckit.tasks
8. Run /speckit.implement
```

**Spec-Kit Inputs Prepared:**
- **For `/speckit.specify`:** MVP features (Sections 2.1), core user journeys (Section 6)
- **For `/speckit.plan`:** Tech stack decisions (Section 7), integration approach (Section 5)
- **For `/speckit.tasks`:** Critical tasks from discovery (data model, Plex proxy, player component, UI)

---

## 11. Discovery Notes & Resources

### Research Log

**Date: 2026-01-15**
- Researched: Plex API authentication and library access
- Key finding: Plex supports token-based auth; home servers require manual token generation
- Source: https://www.plexopenapispec.com/ + Plex documentation
- Impact: Decided on sessionStorage approach + token manual entry (no OAuth for MVP)

**Date: 2026-01-15**
- Researched: HTML5 Audio element CORS behavior
- Key finding: Audio element is more lenient with CORS than fetch/XHR
- Source: MDN Web Docs + experimentation
- Impact: Can use audio element for direct URLs; use proxy only for API calls

**Date: 2026-01-15**
- Researched: Next.js API routes for proxying
- Key finding: Simple to implement; minimal code overhead
- Source: Next.js documentation + previous experience
- Impact: Decided on API routes instead of separate backend

---

### Useful Resources

- [Plex API Documentation](https://www.plexopenapispec.com/) - Official API specs
- [Plex Client Identifier Generation](https://support.plex.tv/articles/204529994-how-do-i-get-client-identifier/) - How to create auth tokens
- [HTML5 Audio Element (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/audio) - Browser support and CORS behavior
- [Next.js API Routes](https://nextjs.org/docs/app-router/building-your-application/routing/route-handlers) - Implementation guide
- [Web Audio API (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) - Advanced audio processing (future reference)
- [Spec-Kit Documentation](https://github.com/github/spec-kit) - The workflow we're about to use

---

### Open Questions (for future research)

- [ ] Should we add metadata display (artist, album) to the player UI? - **[priority: medium]**
- [ ] Do we need a "Now Playing" indicator when multiple windows open? - **[priority: low]**
- [ ] Should we implement keyboard shortcuts beyond spacebar? - **[priority: low]**

---

## Document Status

- **Created:** 2026-01-15
- **Last Updated:** 2026-01-15
- **Author:** Jerry
- **Status:** [x] In Progress  [ ] Ready for Review  [x] Complete - Ready for Spec-Kit

---

## Next Action

✅ **Discovery phase complete.** Ready to:
1. Initialize spec-kit: `specify init audio-player --ai claude`
2. Establish project constitution
3. Run `/speckit.specify` with audio player requirements
4. Run `/speckit.plan` with tech stack decisions
5. Generate tasks and implement
