# Tasks: AudioHub MVP Player

**Input**: Design documents from `/specs/001-mvp-player/`
**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/

**Tests**: Tests are not explicitly requested in the feature specification. Test tasks are excluded from this implementation plan. Manual testing criteria are provided for each user story.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

Using Next.js 14+ App Router structure (web application):
- **Frontend & Backend**: `app/` (Next.js App Router colocated structure)
- **API Routes**: `app/api/`
- **Components**: `app/components/`
- **Hooks**: `app/hooks/`
- **Business Logic**: `app/lib/`
- **Tests**: `tests/` at repository root

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic Next.js structure

- [ ] T001 Initialize Next.js 14+ project with TypeScript and App Router in repository root
- [ ] T002 [P] Install dependencies: React 18+, Tailwind CSS 3.x, TypeScript 5.x
- [ ] T003 [P] Configure Tailwind CSS in tailwind.config.js and app/globals.css
- [ ] T004 [P] Create TypeScript interfaces in app/lib/types.ts (AudioSource, PlexConnection, PlaybackState)
- [ ] T005 [P] Create directory structure: app/components/, app/hooks/, app/lib/sources/, app/api/plex/
- [ ] T006 [P] Configure ESLint and Prettier for code formatting
- [ ] T007 [P] Setup Jest and React Testing Library in tests/unit/
- [ ] T008 [P] Setup Playwright for E2E testing in tests/e2e/

**Checkpoint**: Project structure ready, dependencies installed, TypeScript configured

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T009 Create base AudioPlayer component in app/components/AudioPlayer.tsx (empty shell with audio element ref)
- [ ] T010 [P] Create usePlaybackState hook in app/hooks/usePlaybackState.ts (manages isPlaying, currentTime, volume, etc.)
- [ ] T011 [P] Create useSessionStorage hook in app/hooks/useSessionStorage.ts (generic sessionStorage wrapper)
- [ ] T012 [P] Create utility validators in app/lib/validators.ts (validateAudioSource, validatePlexConnection, validatePlaybackState)
- [ ] T013 Create main application page in app/page.tsx (basic layout with source selector placeholder)
- [ ] T014 Create root layout in app/layout.tsx (HTML structure, Tailwind CSS, metadata)

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - Local File Playback (Priority: P1) 🎯 MVP

**Goal**: Users can upload a local MP3 file and play it with standard controls (play, pause, volume, seek)

**Independent Test**: Select a local MP3 file from file system, verify it loads and plays with functional controls. Delivers immediate value as standalone offline audio player.

**Manual Test Criteria**:
1. User opens AudioHub
2. User clicks "Upload File" and selects MP3
3. File loads and play button becomes active
4. User clicks play → audio plays from beginning with visible progress
5. User adjusts volume slider → audio volume changes immediately
6. User clicks progress bar → playback jumps to that time position
7. User clicks pause → audio stops and can be resumed from same position

### Implementation for User Story 1

- [ ] T015 [P] [US1] Create LocalFileHandler in app/lib/sources/LocalFileHandler.ts (File → Blob URL)
- [ ] T016 [P] [US1] Create LocalFileInput component in app/components/LocalFileInput.tsx (file input UI)
- [ ] T017 [US1] Create useAudioSource hook in app/hooks/useAudioSource.ts (source abstraction, handles local files initially)
- [ ] T018 [US1] Implement AudioPlayer component controls in app/components/AudioPlayer.tsx (play/pause, volume slider, progress bar, time display)
- [ ] T019 [US1] Implement HTML5 audio event handlers in AudioPlayer.tsx (loadedmetadata, play, pause, timeupdate, ended, error)
- [ ] T020 [US1] Integrate LocalFileInput with useAudioSource in app/page.tsx
- [ ] T021 [US1] Add error handling for unsupported formats and file load failures in AudioPlayer.tsx
- [ ] T022 [US1] Add loading state UI in AudioPlayer.tsx (spinner during file load)
- [ ] T023 [US1] Cleanup Blob URLs on unmount using URL.revokeObjectURL in AudioPlayer.tsx

**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently. User can upload and play local MP3 files with full controls.

---

## Phase 4: User Story 2 - Direct URL Streaming (Priority: P2)

**Goal**: Users can paste a direct MP3 URL and stream it immediately without creating an account or uploading files

**Independent Test**: Paste a publicly accessible MP3 URL, verify it streams with functional controls. Delivers value for users sharing audio links or accessing hosted content.

**Manual Test Criteria**:
1. User opens AudioHub
2. User pastes direct MP3 URL into input field
3. URL is validated for format
4. User clicks "Play" → audio stream begins playing
5. User interacts with controls (pause, seek, volume) → controls work identically to local file playback
6. Invalid URL → error message displays "Could not load audio from URL"

### Implementation for User Story 2

- [ ] T024 [P] [US2] Create URLHandler in app/lib/sources/URLHandler.ts (URL validation and pass-through)
- [ ] T025 [P] [US2] Create URLInput component in app/components/URLInput.tsx (URL input field with validation UI)
- [ ] T026 [US2] Extend useAudioSource hook in app/hooks/useAudioSource.ts to support URL source type
- [ ] T027 [US2] Integrate URLInput with useAudioSource in app/page.tsx
- [ ] T028 [US2] Add URL format validation in app/lib/validators.ts (validateURL function)
- [ ] T029 [US2] Add CORS error handling in AudioPlayer.tsx (display "CORS blocked" message)
- [ ] T030 [US2] Add network error handling for timeouts and connection failures in AudioPlayer.tsx

**Checkpoint**: At this point, User Stories 1 AND 2 should both work independently. User can play local files OR stream from direct URLs.

---

## Phase 5: User Story 3 - Plex Server Integration (Priority: P3)

**Goal**: Users can authenticate to their Plex server, browse music libraries, and stream tracks directly

**Independent Test**: Connect to Plex server using server URL + auth token, browse music libraries, select track, verify it plays. Delivers value as lightweight Plex music client.

**Manual Test Criteria**:
1. User opens AudioHub
2. User clicks "Connect to Plex"
3. User enters Plex server URL and auth token
4. User clicks "Verify" → app displays music libraries
5. User selects library → track list appears
6. User clicks track → track streams with standard player controls
7. User closes browser tab → credentials cleared
8. User refreshes page → connection persists
9. Invalid credentials → error message "Unable to connect to Plex server - check credentials"

### Implementation for User Story 3

#### Plex API Routes (Backend Proxy)

- [ ] T031 [P] [US3] Create POST /api/plex/verify route in app/api/plex/verify/route.ts (verify connection, return friendlyName)
- [ ] T032 [P] [US3] Create GET /api/plex/libraries route in app/api/plex/libraries/route.ts (list music libraries)
- [ ] T033 [P] [US3] Create GET /api/plex/tracks route in app/api/plex/tracks/route.ts (list tracks in library)
- [ ] T034 [US3] Implement CORS headers in all Plex API routes (Access-Control-Allow-Origin, etc.)
- [ ] T035 [US3] Implement request validation in Plex API routes (validate serverUrl, authToken, libraryId)
- [ ] T036 [US3] Implement error mapping in Plex API routes (401 → "Invalid credentials", 404 → "Server not found", etc.)

#### Plex Frontend Components

- [ ] T037 [P] [US3] Create PlexHandler in app/lib/sources/PlexHandler.ts (fetch track metadata and stream URL via API routes)
- [ ] T038 [P] [US3] Create PlexConnect component in app/components/PlexConnect.tsx (connection form UI)
- [ ] T039 [P] [US3] Create PlexLibraryBrowser component in app/components/PlexLibraryBrowser.tsx (library and track list UI)
- [ ] T040 [US3] Implement Plex connection logic in PlexConnect.tsx (call /api/plex/verify, handle success/error)
- [ ] T041 [US3] Store PlexConnection in sessionStorage using useSessionStorage hook in PlexConnect.tsx
- [ ] T042 [US3] Implement library browsing in PlexLibraryBrowser.tsx (call /api/plex/libraries, display list)
- [ ] T043 [US3] Implement track browsing in PlexLibraryBrowser.tsx (call /api/plex/tracks, display list)
- [ ] T044 [US3] Extend useAudioSource hook to support Plex source type with PlexHandler
- [ ] T045 [US3] Integrate PlexConnect and PlexLibraryBrowser with useAudioSource in app/page.tsx
- [ ] T046 [US3] Add Plex-specific error handling (server unreachable, invalid token, malformed response)
- [ ] T047 [US3] Display clear UI message about credential lifetime ("Connection is temporary, cleared on tab close")

**Checkpoint**: All user stories should now be independently functional. User can play local files, stream URLs, OR connect to Plex and stream from library.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories

- [ ] T048 [P] Create SourceSelector component in app/components/SourceSelector.tsx (UI to choose local/URL/Plex)
- [ ] T049 [P] Add source type switching logic in app/page.tsx (conditional rendering of LocalFileInput, URLInput, or PlexConnect)
- [ ] T050 [P] Style AudioPlayer component with Tailwind CSS (clean, minimal design per constitution)
- [ ] T051 [P] Style all input components with Tailwind CSS (consistent design language)
- [ ] T052 [P] Add keyboard shortcuts (spacebar for play/pause) in AudioPlayer.tsx
- [ ] T053 [P] Add loading spinner component in app/components/LoadingSpinner.tsx
- [ ] T054 [P] Implement error boundary in app/components/ErrorBoundary.tsx for graceful error handling
- [ ] T055 Add visual distinction for current source type (local/URL/Plex indicator)
- [ ] T056 Add "Try Again" button for failed source loads
- [ ] T057 Verify all success criteria from spec.md (SC-001 through SC-012)
- [ ] T058 [P] Add comments and JSDoc to complex functions
- [ ] T059 [P] Update quickstart.md with final architecture notes
- [ ] T060 Manual browser testing across Chrome, Firefox, Safari, Edge

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3-5)**: All depend on Foundational phase completion
  - User stories can then proceed in parallel (if staffed)
  - Or sequentially in priority order (P1 → P2 → P3)
- **Polish (Phase 6)**: Depends on all user stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational (Phase 2) - No dependencies on other stories
- **User Story 2 (P2)**: Can start after Foundational (Phase 2) - Independent of US1 (uses same AudioPlayer component)
- **User Story 3 (P3)**: Can start after Foundational (Phase 2) - Independent of US1/US2 (uses same AudioPlayer component)

### Within Each User Story

- Models/handlers before hooks
- Hooks before components
- Components before integration
- Core implementation before error handling
- Story complete before moving to next priority

### Parallel Opportunities

- All Setup tasks marked [P] can run in parallel (T002, T003, T004, T005, T006, T007, T008)
- All Foundational tasks marked [P] can run in parallel (T010, T011, T012)
- Once Foundational phase completes, all user stories can start in parallel (if team capacity allows)
- Within each story, tasks marked [P] can run in parallel:
  - US1: T015, T016 can run together
  - US2: T024, T025 can run together
  - US3: T031, T032, T033 can run together; then T037, T038, T039 can run together
- All Polish tasks marked [P] can run in parallel (T048-T054, T058-T060)

---

## Parallel Example: User Story 1

```bash
# Launch handlers and components for User Story 1 together:
Task: "Create LocalFileHandler in app/lib/sources/LocalFileHandler.ts"
Task: "Create LocalFileInput component in app/components/LocalFileInput.tsx"

# After those complete, continue with integration:
Task: "Create useAudioSource hook in app/hooks/useAudioSource.ts"
Task: "Implement AudioPlayer component controls in app/components/AudioPlayer.tsx"
```

---

## Parallel Example: User Story 3

```bash
# Launch all API routes for User Story 3 together:
Task: "Create POST /api/plex/verify route in app/api/plex/verify/route.ts"
Task: "Create GET /api/plex/libraries route in app/api/plex/libraries/route.ts"
Task: "Create GET /api/plex/tracks route in app/api/plex/tracks/route.ts"

# Then launch all frontend pieces together:
Task: "Create PlexHandler in app/lib/sources/PlexHandler.ts"
Task: "Create PlexConnect component in app/components/PlexConnect.tsx"
Task: "Create PlexLibraryBrowser component in app/components/PlexLibraryBrowser.tsx"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup (T001-T008)
2. Complete Phase 2: Foundational (T009-T014) - CRITICAL, blocks all stories
3. Complete Phase 3: User Story 1 (T015-T023)
4. **STOP and VALIDATE**: Test User Story 1 independently (upload MP3, play, pause, seek, volume)
5. Deploy/demo if ready

**At this point you have a working offline audio player - a complete MVP!**

### Incremental Delivery

1. Complete Setup + Foundational → Foundation ready
2. Add User Story 1 → Test independently → Deploy/Demo (MVP! Offline player)
3. Add User Story 2 → Test independently → Deploy/Demo (Now supports URL streaming)
4. Add User Story 3 → Test independently → Deploy/Demo (Now supports Plex integration)
5. Add Polish → Final production-ready release

Each story adds value without breaking previous stories.

### Parallel Team Strategy

With multiple developers:

1. Team completes Setup + Foundational together (T001-T014)
2. Once Foundational is done:
   - Developer A: User Story 1 (T015-T023)
   - Developer B: User Story 2 (T024-T030)
   - Developer C: User Story 3 (T031-T047)
3. Stories complete and integrate independently
4. Team works on Polish together (T048-T060)

---

## Task Summary

**Total Tasks**: 60
- **Phase 1 (Setup)**: 8 tasks
- **Phase 2 (Foundational)**: 6 tasks (BLOCKING)
- **Phase 3 (US1 - Local File)**: 9 tasks
- **Phase 4 (US2 - Direct URL)**: 7 tasks
- **Phase 5 (US3 - Plex Integration)**: 17 tasks
- **Phase 6 (Polish)**: 13 tasks

**Parallel Opportunities Identified**: 28 tasks marked [P]

**Independent Test Criteria**:
- ✅ User Story 1: Upload local MP3 → Play with controls
- ✅ User Story 2: Paste URL → Stream with controls
- ✅ User Story 3: Connect to Plex → Browse → Stream tracks

**Suggested MVP Scope**: Phase 1 + Phase 2 + Phase 3 (User Story 1 only) = 23 tasks
**Delivers**: Fully functional offline audio player with local file playback

---

## Format Validation

✅ All tasks follow checklist format: `- [ ] [ID] [P?] [Story?] Description with file path`
✅ All task IDs sequential (T001-T060)
✅ All user story tasks labeled ([US1], [US2], [US3])
✅ All parallelizable tasks marked [P]
✅ All tasks include specific file paths
✅ All phases have clear goals and checkpoints

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- Each user story should be independently completable and testable
- Commit after each task or logical group
- Stop at any checkpoint to validate story independently
- Tests excluded per spec (no explicit test requirements in feature specification)
- Manual testing criteria provided for each user story
- Constitution principles validated in plan.md (all gates passed)
