# Technical Research: AudioHub MVP Player

**Feature**: 001-mvp-player
**Date**: 2026-01-15
**Status**: Complete

## Overview

This document captures technical research findings and decisions for implementing the AudioHub MVP audio player. Research focuses on five key areas: Plex API integration, HTML5 Audio API usage, sessionStorage patterns, source abstraction architecture, and Next.js CORS handling.

## 1. Plex API Integration Pattern

### Decision

Use Plex REST API with X-Plex-Token header authentication, proxied through Next.js API routes to handle CORS restrictions.

### Research Findings

**Plex API Structure**:
- Base URL: `{serverUrl}/` (e.g., `https://192.168.1.100:32400/`)
- Authentication: X-Plex-Token header with user-generated token
- Key endpoints:
  - `GET /library/sections` - list all libraries
  - `GET /library/sections/{id}/all` - list items in library
  - `GET /photo/:/transcode?url={key}` - get stream URL (with token param)

**Auth Header Format**:
```
X-Plex-Token: abc123xyz789
```

**CORS Behavior**:
- Home Plex servers (local network) typically lack CORS headers
- Public Plex servers may have CORS restrictions
- Direct browser requests will fail due to missing Access-Control-Allow-Origin
- Solution: Next.js API routes make server-to-server requests (no CORS enforcement)

**Error Response Handling**:
- 401 Unauthorized: Invalid token
- 404 Not Found: Server unreachable or invalid endpoint
- 500 Internal Server Error: Plex server error
- Network errors: ECONNREFUSED, ETIMEDOUT

### Rationale

- **Why proxied**: Direct browser → Plex fails due to CORS on home servers
- **Why REST over SDK**: No official JavaScript SDK maintained; REST API is stable and documented
- **Why X-Plex-Token**: Simpler than OAuth for MVP; user generates token manually

### Alternatives Considered

| Alternative | Why Rejected |
|------------|-------------|
| Direct browser requests | CORS blocks home servers |
| Third-party CORS proxy | Security risk, rate limits, unreliable |
| Plex OAuth flow | Requires app registration, adds complexity for MVP |
| Custom Plex SDK | Over-engineering; REST API sufficient |

### Implementation Implications

- Create Next.js API routes at `/api/plex/verify`, `/api/plex/libraries`, `/api/plex/tracks`
- API routes receive Plex credentials from frontend (via request body/query)
- API routes inject X-Plex-Token header and forward to Plex server
- API routes add CORS headers to allow frontend access
- Error handling: map Plex error codes to user-friendly messages

## 2. HTML5 Audio API Usage

### Decision

Use native HTML5 `<audio>` element with React refs for playback control. Handle events for state updates (play, pause, timeupdate, error).

### Research Findings

**Supported Formats**:
- MP3: Supported in all modern browsers (Chrome, Firefox, Safari, Edge)
- AAC: Supported in most browsers
- OGG Vorbis: Chrome, Firefox (not Safari)
- FLAC: Chrome, Edge (not Firefox, Safari without codec)
- WAV: Supported in all browsers

**Browser Compatibility** (target: latest 2 versions):
- Chrome 120+: All formats
- Firefox 121+: MP3, AAC, OGG, WAV
- Safari 17+: MP3, AAC, WAV
- Edge 120+: All formats

**Blob URL Creation from File API**:
```typescript
const file: File = event.target.files[0];
const blobUrl = URL.createObjectURL(file);
// Use blobUrl as <audio src="...">
// Clean up: URL.revokeObjectURL(blobUrl) when done
```

**Event Handling**:
- `loadedmetadata`: Fired when duration and metadata available
- `play`: Fired when playback starts
- `pause`: Fired when playback pauses
- `timeupdate`: Fired periodically during playback (current time updates)
- `ended`: Fired when track finishes
- `error`: Fired on load or playback errors

**Seeking and Volume Control**:
```typescript
audioRef.current.currentTime = newTime; // Seek
audioRef.current.volume = 0.5; // 0.0 to 1.0
audioRef.current.muted = true; // Mute
```

**CORS Behavior for Audio**:
- `<audio>` element is more lenient than XHR/fetch
- Can load cross-origin audio without explicit CORS headers in many cases
- `crossorigin="anonymous"` attribute enforces CORS (not needed for MVP)

### Rationale

- **Why HTML5 `<audio>`**: Native browser support, no external library needed, handles format detection automatically
- **Why no audio library**: Libraries like Howler.js add unnecessary complexity for MVP; HTML5 sufficient
- **Why React refs**: Direct DOM access needed for imperative playback control

### Alternatives Considered

| Alternative | Why Rejected |
|------------|-------------|
| Howler.js | Over-engineering for MVP; HTML5 sufficient |
| Web Audio API | Too low-level; unnecessary complexity |
| React Player | External dependency; MVP uses native |
| Audio.js polyfill | Target modern browsers only; no polyfill needed |

### Implementation Implications

- Create `<audio ref={audioRef} src={url} />` in AudioPlayer component
- Use `useEffect` to attach event listeners to audio element
- Track playback state (isPlaying, currentTime, duration) in React state
- Clean up Blob URLs with `URL.revokeObjectURL()` on unmount
- Handle errors with `onerror` event and display user-friendly messages

## 3. SessionStorage Best Practices

### Decision

Use sessionStorage for Plex credentials with custom React hook (`useSessionStorage`) for type-safe access. Store JSON-serialized PlexConnection object.

### Research Findings

**Storage Limits**:
- sessionStorage: 5-10MB per origin (varies by browser)
- Plex credentials: ~500 bytes (serverUrl + token + friendlyName)
- More than sufficient for MVP

**JSON Serialization**:
```typescript
sessionStorage.setItem('plex', JSON.stringify({ serverUrl, authToken, friendlyName }));
const plex = JSON.parse(sessionStorage.getItem('plex') || 'null');
```

**Security Considerations**:
- sessionStorage is NOT encrypted; tokens stored in plain text
- sessionStorage accessible via JavaScript (XSS vulnerability if present)
- sessionStorage cleared on tab close (better than localStorage for privacy)
- Acceptable risk for home media server scenario (not financial data)

**React Hook Pattern**:
```typescript
function useSessionStorage<T>(key: string, initialValue: T) {
  const [value, setValue] = useState<T>(() => {
    const item = sessionStorage.getItem(key);
    return item ? JSON.parse(item) : initialValue;
  });

  useEffect(() => {
    sessionStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue] as const;
}
```

**Storage Events**:
- sessionStorage does NOT fire `storage` event (unlike localStorage)
- Multi-tab sync not needed for session-scoped data

### Rationale

- **Why sessionStorage over localStorage**: Privacy-friendly; data auto-clears on tab close
- **Why sessionStorage over IndexedDB**: Simpler API for small data; no async complexity
- **Why custom hook**: Type safety, reusability, React-idiomatic pattern
- **Why JSON serialization**: sessionStorage only stores strings; JSON handles object serialization

### Alternatives Considered

| Alternative | Why Rejected |
|------------|-------------|
| localStorage | Persists to disk; privacy concern |
| IndexedDB | Over-engineering for small data; async complexity |
| In-memory only (no storage) | User must re-enter credentials on every refresh; poor UX |
| Cookies | Sent with every request; unnecessary overhead |

### Implementation Implications

- Create `useSessionStorage<PlexConnection>('plex-connection', null)` hook
- Store entire PlexConnection object (serverUrl, authToken, friendlyName)
- Display clear UI message: "Plex connection is temporary and will be cleared when you close this tab"
- No encryption needed (acceptable risk for home media use case)
- Document upgrade path: sessionStorage → IndexedDB when favorites feature added

## 4. Source Abstraction Architecture

### Decision

Use custom React hook (`useAudioSource`) that accepts source type and input, returns `{ url, metadata, isLoading, error }`. Source handlers (LocalFileHandler, URLHandler, PlexHandler) are pure functions that transform inputs to playback URLs.

### Research Findings

**Hook vs. Context for State Sharing**:
- Hook: Simpler, no provider boilerplate, sufficient for MVP
- Context: Better for deeply nested components (not needed in MVP)
- Decision: Use hooks for MVP; migrate to Context if component tree grows

**Error Boundary Patterns**:
- React Error Boundaries catch render errors, not async errors
- Source handlers return errors in return value: `{ url: null, error: 'message' }`
- UI displays error message from returned error field

**Loading State Management**:
```typescript
{ url: null, isLoading: true, error: null } // Loading
{ url: 'blob:...', isLoading: false, error: null } // Success
{ url: null, isLoading: false, error: 'Failed to load' } // Error
```

**Retry Logic**:
- MVP: User manually retries (click "Try Again" button)
- Future: Automatic retry with exponential backoff (deferred)

**Source Handler Contract**:
```typescript
interface AudioSource {
  url: string;
  metadata: {
    title: string;
    artist?: string;
    duration?: number;
  };
}

type SourceHandler = (input: any) => Promise<AudioSource>;
```

### Rationale

- **Why hook over Context**: Simpler for MVP; no provider boilerplate needed
- **Why async handlers**: File API and Plex API are async; handlers must return Promise
- **Why error in return value**: Easier to handle than thrown exceptions; aligns with React patterns
- **Why manual retry**: Automatic retry adds complexity; deferred to post-MVP

### Alternatives Considered

| Alternative | Why Rejected |
|------------|-------------|
| React Context for sources | Over-engineering for MVP; hook sufficient |
| Class-based handlers | Functional paradigm simpler; no state needed in handlers |
| Redux/Zustand for state | External dependency; React hooks sufficient |
| Automatic retry logic | Adds complexity; manual retry acceptable for MVP |

### Implementation Implications

- Create `useAudioSource(type, input)` hook in `app/hooks/`
- Create handler functions in `app/lib/sources/`:
  - `LocalFileHandler(file: File): Promise<AudioSource>`
  - `URLHandler(url: string): Promise<AudioSource>`
  - `PlexHandler(track: PlexTrack, connection: PlexConnection): Promise<AudioSource>`
- AudioPlayer component receives `{ url, metadata, isLoading, error }` from hook
- Display loading spinner when `isLoading === true`
- Display error message when `error !== null`
- User clicks "Try Again" to re-invoke handler

## 5. Next.js API Route CORS Handling

### Decision

Next.js API routes handle Plex proxy with explicit CORS headers, server-to-server requests to Plex API, and error propagation to frontend.

### Research Findings

**Setting CORS Headers in Route Handlers**:
```typescript
// app/api/plex/verify/route.ts
export async function POST(request: Request) {
  const headers = {
    'Access-Control-Allow-Origin': '*', // Or specific origin
    'Access-Control-Allow-Methods': 'POST, OPTIONS',
    'Access-Control-Allow-Headers': 'Content-Type',
  };

  // Handle preflight
  if (request.method === 'OPTIONS') {
    return new Response(null, { status: 200, headers });
  }

  // Handle request
  const { serverUrl, authToken } = await request.json();
  // ... proxy to Plex
  return Response.json({ success: true }, { headers });
}
```

**Proxying Plex API Requests Server-to-Server**:
- Next.js API route uses `fetch()` to call Plex API
- Injects `X-Plex-Token` header
- No CORS enforcement (server-to-server)
- Returns Plex response to frontend (with CORS headers added)

**Error Propagation from Plex to Frontend**:
```typescript
const response = await fetch(`${serverUrl}/library/sections`, {
  headers: { 'X-Plex-Token': authToken }
});

if (!response.ok) {
  return Response.json({ error: 'Plex server error' }, { status: response.status, headers });
}
```

**Request Validation and Sanitization**:
- Validate `serverUrl` format (must be HTTPS)
- Validate `authToken` non-empty
- Sanitize inputs to prevent injection attacks
- Reject invalid requests with 400 Bad Request

### Rationale

- **Why explicit CORS headers**: Frontend and backend on same domain, but explicit headers prevent issues
- **Why server-to-server**: Avoids CORS restrictions; API route acts as proxy
- **Why error propagation**: Frontend needs user-friendly error messages; map Plex errors to UI messages
- **Why validation**: Prevent injection attacks; ensure valid Plex API calls

### Alternatives Considered

| Alternative | Why Rejected |
|------------|-------------|
| No CORS headers (same-origin) | Explicit headers prevent deployment issues |
| Direct browser → Plex | CORS blocks home servers |
| Middleware for CORS | Route handlers sufficient for MVP |
| No input validation | Security risk; malformed requests could crash server |

### Implementation Implications

- Create API routes with explicit CORS headers
- Validate all inputs (serverUrl, authToken) before proxying
- Use `try/catch` for network errors (ECONNREFUSED, ETIMEDOUT)
- Map Plex error codes to user-friendly messages:
  - 401 → "Invalid Plex credentials"
  - 404 → "Plex server not found"
  - 500 → "Plex server error"
  - Network error → "Unable to connect to Plex server"
- Return consistent error response format: `{ error: string }`

## Summary of Decisions

| Research Area | Decision | Key Rationale |
|--------------|---------|---------------|
| Plex API | Proxied through Next.js API routes with X-Plex-Token | CORS restrictions on home servers |
| HTML5 Audio | Native `<audio>` element with React refs | No external library needed; sufficient for MVP |
| SessionStorage | Custom hook with JSON serialization | Privacy-friendly; type-safe React pattern |
| Source Abstraction | React hook returning `{ url, metadata, isLoading, error }` | Simple, extensible, aligns with React patterns |
| CORS Handling | Explicit headers in API routes, server-to-server proxy | Avoids CORS issues; handles home Plex servers |

## Implementation Readiness

All research complete. No [NEEDS CLARIFICATION] markers remaining. Ready to proceed to Phase 1 (Data Model & Contracts).

**Next Steps**: Generate `data-model.md`, `contracts/plex-api.yaml`, `quickstart.md`, and update Claude agent context.
