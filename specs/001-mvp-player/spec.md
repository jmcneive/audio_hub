# Feature Specification: AudioHub MVP Player

**Feature Branch**: `001-mvp-player`
**Created**: 2026-01-15
**Status**: Draft
**Input**: User description: "Build MVP audio player with local file, direct URL, and Plex integration support"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Local File Playback (Priority: P1)

A user with audio files on their computer wants to upload and play them directly in the browser without requiring internet access or external services.

**Why this priority**: This is the most fundamental audio player capability and requires zero external dependencies. It can be fully implemented and tested without any network integrations, making it the ideal starting point for MVP.

**Independent Test**: Can be fully tested by selecting a local MP3 file from the file system and verifying it plays with functional controls (play, pause, volume, seek). Delivers immediate value as a standalone offline audio player.

**Acceptance Scenarios**:

1. **Given** user opens AudioHub, **When** they click "Upload File" and select an MP3, **Then** the file loads and the play button becomes active
2. **Given** a file is loaded, **When** user clicks play, **Then** audio plays from the beginning with visible progress
3. **Given** audio is playing, **When** user adjusts volume slider, **Then** audio volume changes immediately
4. **Given** audio is playing, **When** user clicks the progress bar, **Then** playback jumps to that time position
5. **Given** audio is playing, **When** user clicks pause, **Then** audio stops and can be resumed from the same position

---

### User Story 2 - Direct URL Streaming (Priority: P2)

A tech-savvy user with a direct link to an MP3 file wants to paste the URL and stream it immediately without creating an account or uploading files.

**Why this priority**: Extends the player to network sources with minimal complexity. No authentication required, relies on standard browser capabilities. Can be tested independently of Plex integration.

**Independent Test**: Can be fully tested by pasting a publicly accessible MP3 URL and verifying it streams with functional controls. Delivers value for users sharing audio links or accessing hosted content.

**Acceptance Scenarios**:

1. **Given** user opens AudioHub, **When** they paste a direct MP3 URL into the input field, **Then** the URL is validated for format
2. **Given** a valid URL is entered, **When** user clicks "Play", **Then** the audio stream begins playing
3. **Given** URL is invalid or unreachable, **When** user clicks "Play", **Then** an error message displays: "Could not load audio from URL"
4. **Given** audio is streaming from URL, **When** network connection is lost, **Then** playback pauses and user sees "Connection lost" message
5. **Given** audio is streaming, **When** user interacts with standard controls (pause, seek, volume), **Then** controls work identically to local file playback

---

### User Story 3 - Plex Server Integration (Priority: P3)

A home media server user with a Plex library wants to authenticate to their server, browse their music collection, and stream tracks directly without third-party services.

**Why this priority**: This is the most valuable integration for the target user base, but it's the most complex due to authentication, API integration, and CORS handling. Should be built last after local and URL playback are proven.

**Independent Test**: Can be fully tested by connecting to a Plex server (using server URL + auth token), browsing music libraries, selecting a track, and verifying it plays. Delivers value as a lightweight Plex music client.

**Acceptance Scenarios**:

1. **Given** user opens AudioHub, **When** they click "Connect to Plex", **Then** a form appears requesting server URL and auth token
2. **Given** user enters valid Plex credentials, **When** they click "Verify", **Then** the app displays their music libraries
3. **Given** Plex credentials are invalid, **When** user clicks "Verify", **Then** error message displays: "Unable to connect to Plex server - check credentials"
4. **Given** user is connected to Plex, **When** they select a music library, **Then** a list of tracks appears
5. **Given** user sees track list, **When** they click a track, **Then** the track begins streaming with standard player controls
6. **Given** user is connected to Plex, **When** they close the browser tab, **Then** their credentials are cleared (session-scoped storage)
7. **Given** user is connected to Plex, **When** they refresh the page, **Then** their connection persists (credentials survive refresh)

---

### Edge Cases

- What happens when a local file is too large (>100MB)? → File loads but may be slow; no size limit enforcement in MVP
- What happens when a direct URL redirects or requires authentication? → Audio element fails; user sees error message
- What happens when Plex server is on a local network but app is accessed remotely? → Connection fails; user sees network unreachable error
- What happens when user tries to play an unsupported audio format (e.g., FLAC, WAV)? → Browser's audio element handles gracefully; unsupported formats show error
- What happens when user pauses audio and refreshes the page? → Playback state is lost (memory-only); expected behavior for MVP
- What happens when Plex API returns malformed data? → Error is caught and user sees "Unable to load tracks from Plex"
- What happens when multiple audio sources are attempted simultaneously? → Only one source can play at a time; selecting a new source stops the current one

## Requirements *(mandatory)*

### Functional Requirements

**Local File Playback**:
- **FR-001**: System MUST allow users to select and upload audio files from their local file system
- **FR-002**: System MUST support MP3 file format at minimum (browser's audio element determines full format support)
- **FR-003**: System MUST create a playable audio source from uploaded files without server upload
- **FR-004**: System MUST display file name as track metadata

**Direct URL Streaming**:
- **FR-005**: System MUST accept direct HTTP/HTTPS URLs as audio source input
- **FR-006**: System MUST validate URL format before attempting playback
- **FR-007**: System MUST handle CORS-restricted URLs gracefully with appropriate error messages
- **FR-008**: System MUST display URL as track identifier when metadata is unavailable

**Plex Integration**:
- **FR-009**: System MUST allow users to enter Plex server URL and authentication token
- **FR-010**: System MUST verify Plex connection before displaying libraries
- **FR-011**: System MUST list music libraries available on the authenticated Plex server
- **FR-012**: System MUST display tracks within a selected Plex library
- **FR-013**: System MUST retrieve streaming URL for selected Plex tracks
- **FR-014**: System MUST store Plex credentials in session-scoped storage (cleared on tab close, survives page refresh)
- **FR-015**: System MUST proxy Plex API calls through backend to handle CORS restrictions

**Standard Player Controls**:
- **FR-016**: System MUST provide play/pause toggle button
- **FR-017**: System MUST provide volume control (mute and slider)
- **FR-018**: System MUST display current playback time and total duration
- **FR-019**: System MUST provide seekable progress bar
- **FR-020**: System MUST show visual indication of loading state
- **FR-021**: System MUST show visual indication of playing vs. paused state

**Error Handling**:
- **FR-022**: System MUST display user-friendly error messages for failed audio loads
- **FR-023**: System MUST display error messages for network failures
- **FR-024**: System MUST display error messages for invalid Plex credentials
- **FR-025**: System MUST allow users to retry failed operations

**Data Persistence**:
- **FR-026**: System MUST NOT persist user data across browser sessions (stateless MVP)
- **FR-027**: System MUST persist Plex credentials during browser session (sessionStorage)
- **FR-028**: System MUST clear all stored data when browser tab is closed

### Key Entities

- **AudioSource**: Represents a playable audio item from any source (local file, URL, or Plex track). Contains: unique ID, source type (local/url/plex), playback URL, metadata (title, artist, duration where available).

- **PlexConnection**: Represents an authenticated connection to a user's Plex server. Contains: server URL, authentication token, friendly server name. Stored in sessionStorage; cleared on tab close.

- **PlaybackState**: Represents the current playback status. Contains: current audio source, playing status (boolean), current time position, volume level. Stored in memory only; lost on page refresh.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Users can upload a local MP3 file and begin playback within 5 seconds
- **SC-002**: Users can paste a direct URL and begin playback within 3 seconds (assuming network latency is normal)
- **SC-003**: Users can authenticate to Plex, browse libraries, and play a track within 30 seconds
- **SC-004**: All player controls (play, pause, seek, volume) respond to user input within 100ms
- **SC-005**: Users can complete each of the three user journeys (local, URL, Plex) independently without errors in a manual test
- **SC-006**: 90% of valid audio sources successfully load and play on first attempt
- **SC-007**: Error messages provide clear guidance for common failures (invalid URL, Plex connection failed, unsupported format)
- **SC-008**: Plex credentials persist across page refresh but are cleared when browser tab is closed
- **SC-009**: Application loads and displays initial UI within 2 seconds on modern browsers

### User Experience

- **SC-010**: UI is uncluttered and focuses on playback functionality (minimal visual noise)
- **SC-011**: Users can identify which source type they are using (local/URL/Plex) at a glance
- **SC-012**: Playback controls match standard audio player conventions (spacebar for play/pause, visual progress indication)

## Assumptions

- Users are tech-savvy enough to obtain Plex authentication tokens from their server settings
- Modern browsers (Chrome, Firefox, Safari, Edge - latest 2 versions) are the only supported targets
- Direct URLs point to CORS-compatible sources or will fail gracefully
- Plex servers are accessible via HTTP/HTTPS (no custom protocols)
- Users understand that MVP is stateless (data does not persist across sessions except Plex credentials during session)
- Standard web performance expectations apply (no custom performance targets beyond SC-004 and SC-009)

## Out of Scope (Explicit Boundaries)

The following are explicitly excluded from this MVP feature:

- Like/star/favorite functionality (requires persistent storage - future feature)
- Playlist creation or queue management (future feature)
- Search or filter within Plex libraries (future feature)
- User accounts or authentication system (future feature)
- Metadata editing or ID3 tag management
- Offline caching or download management
- Audio effects (EQ, normalization, etc.)
- Social sharing or collaborative features
- DLNA/UPnP network device discovery
- Support for legacy browsers (IE11 or older)

## Dependencies

- Next.js 14+ framework with App Router
- Browser HTML5 Audio API support
- sessionStorage API availability
- Plex server accessible via network
- User-provided Plex authentication token
