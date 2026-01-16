<!--
Sync Impact Report:
Version change: [CONSTITUTION_VERSION] → 1.0.0
Modified principles: N/A (initial creation)
Added sections:
  - Core Principles (all 5)
  - Technology Constraints
  - Development Workflow
  - Governance
Templates requiring updates:
  ✅ plan-template.md - reviewed, constitution check section aligned
  ✅ spec-template.md - reviewed, compatible with principles
  ✅ tasks-template.md - compatible with stateless and MVP-first principles
Follow-up TODOs: None
-->

# AudioHub Constitution

## Core Principles

### I. Stateless-First Architecture

**Principle**: The application MUST prioritize stateless design and user privacy over convenience features that require persistent storage.

**Rules**:
- SessionStorage is the default for session-scoped data (e.g., Plex credentials)
- localStorage and IndexedDB are ONLY introduced when features explicitly require persistence (e.g., favorites, playlists)
- No user accounts or authentication systems until explicitly required by a feature
- All state management decisions must document the upgrade path to persistence
- Data lifetime must be explicitly documented (session vs. persistent)

**Rationale**: Users value privacy and a lightweight experience. Starting stateless forces architectural clarity about what truly needs persistence, prevents scope creep, and maintains zero-cost MVP deployment.

### II. Source Abstraction with Pragmatic Implementation

**Principle**: Audio sources (local files, direct URLs, Plex, future integrations) MUST be abstracted through a unified interface, but implementation must remain pragmatic and avoid over-engineering.

**Rules**:
- All audio sources normalize to a standard playback interface: `{url, metadata, error}`
- Source handlers are independent modules that can be tested in isolation
- The player component is source-agnostic and only consumes normalized URLs
- New source types require only adding a new handler, not refactoring the player
- Abstraction layers must be justified by actual extensibility needs (no speculative architecture)

**Rationale**: A unified abstraction eliminates code duplication across source types, makes testing straightforward, and enables adding new sources (YouTube, Spotify, etc.) without touching core player logic. Pragmatic implementation prevents premature optimization.

### III. MVP-First Feature Development

**Principle**: Features are delivered in phases with MVP as the forcing function. "Good enough" for MVP is preferred over "perfect but delayed."

**Rules**:
- Every feature must define MVP scope explicitly (in-scope vs. out-of-scope vs. future)
- MVP features prioritize functionality over polish (styling and refinement come in later phases)
- Over-engineering is rejected: no feature flags, no unused abstractions, no "just in case" code
- Upgrade paths must be documented at decision time, not implemented prematurely
- Complexity requires explicit justification tied to current MVP requirements

**Rationale**: MVP-first prevents feature bloat, enables rapid iteration based on real user feedback, and keeps the codebase maintainable. Clear upgrade paths ensure future features don't require rewrites.

### IV. CORS-Aware Network Architecture

**Principle**: Network requests must account for CORS restrictions, with browser-native solutions preferred and backend proxies used only when necessary.

**Rules**:
- HTML5 `<audio>` element is the default for stream playback (more CORS-lenient than XHR/fetch)
- API calls requiring authentication (e.g., Plex library browsing) use Next.js API proxy routes
- Direct URLs are attempted via `<audio>` element first; proxy fallback only on error
- Third-party CORS proxies are prohibited (security and reliability concerns)
- All CORS decisions must document the tradeoff (client-side vs. server-side)

**Rationale**: Home media servers and direct URLs often lack CORS headers. Using the browser's audio element where possible avoids unnecessary backend complexity, while minimal Next.js proxying enables real-world Plex integration without over-engineering.

### V. Simplicity and Extensibility Balance

**Principle**: Code must be simple enough for rapid MVP development, yet structured to enable future features without major refactors.

**Rules**:
- No external state management libraries until state complexity justifies them (start with React hooks + Context)
- No UI component libraries until custom styling becomes unmaintainable (start with HTML5 + Tailwind)
- Data models must be normalized and minimally coupled (easy to add entities without breaking existing ones)
- Upgrade paths are documented but not implemented until the feature requiring them is in active development
- Every dependency must be justified against MVP requirements (zero unnecessary packages)

**Rationale**: Simple code ships faster, has fewer bugs, and is easier to understand. Clear extensibility ensures future features (playlists, favorites, multi-user) can be added incrementally without technical debt.

## Technology Constraints

### Mandatory Stack

**Frontend**:
- Next.js 14+ (App Router) - consistency with existing projects, API routes for proxying
- React 18+ with TypeScript - type safety and modern hooks
- Tailwind CSS - utility-first styling, zero runtime overhead
- HTML5 Audio API - native browser playback (no external audio libraries in MVP)

**Backend** (minimal):
- Next.js API routes - serverless functions for Plex proxy (`/api/plex/*`)
- No separate backend server - all logic colocated in Next.js project

**Data & Storage**:
- SessionStorage - Plex credentials (session-scoped)
- React state (memory) - playback state (current track, position, volume)
- IndexedDB - deferred until like/star feature (not in MVP)

**Deployment**:
- Vercel or equivalent Next.js-native serverless platform
- Zero-config deployment, automatic HTTPS, free tier for MVP

### Prohibited in MVP

- External audio player libraries (React Player, Howler.js, etc.) - use HTML5 `<audio>` element
- State management libraries (Redux, Zustand, MobX) - use React hooks + Context
- Backend databases (PostgreSQL, MongoDB, etc.) - session-scoped state only
- Third-party CORS proxies (cors-anywhere, etc.) - use Next.js API routes
- User authentication systems (NextAuth, Auth0) - stateless MVP excludes user accounts

### Browser Support

- Modern browsers only: Chrome, Firefox, Safari, Edge (latest 2 versions)
- No IE11 or legacy browser support
- Requires: HTML5 Audio API, File API, sessionStorage, ES2020+

## Development Workflow

### Discovery → Spec → Plan → Implement

**Pre-Implementation**:
1. Discovery phase must answer critical research questions (auth strategy, CORS handling, etc.)
2. Decision log must document tradeoffs with "Rejected Alternatives" table
3. `/speckit.constitution` establishes project principles (this document)
4. `/speckit.specify` creates feature specs with user journeys and acceptance criteria
5. `/speckit.plan` defines implementation steps with constitution compliance check

**Implementation**:
- Features are implemented in priority order (P1 → P2 → P3)
- Each feature must validate against constitution principles before merging
- Breaking a principle requires explicit justification and amendment to this document

**Testing**:
- Unit tests for source handlers (local files, URLs, Plex)
- Integration tests for Plex proxy API routes
- Manual testing for audio playback (browser compatibility)
- No TDD requirement for MVP (pragmatic balance)

### Code Review Standards

- All code changes must align with stateless-first principle
- New dependencies require justification against MVP scope
- CORS decisions must document browser vs. proxy tradeoff
- Complexity must be justified (no speculative abstractions)

### Documentation Requirements

- Decision log updated when architectural choices change
- Upgrade paths documented when deferring features (e.g., sessionStorage → IndexedDB)
- API route contracts documented (request/response shapes for Plex proxy)
- User-facing features require acceptance criteria in spec

## Governance

### Constitutional Authority

- This constitution supersedes ad-hoc development practices
- All feature specs and implementation plans must include a "Constitution Check" section
- Violations require explicit justification or spec revision

### Amendment Process

1. Identify conflict between constitution and new requirement
2. Document why principle must change (capture in decision log)
3. Update constitution with new version number (semantic versioning):
   - **MAJOR**: Principle removal or redefinition (e.g., removing stateless-first)
   - **MINOR**: New principle added or expanded (e.g., adding security principle)
   - **PATCH**: Clarification or wording fix (no semantic change)
4. Update dependent templates (plan, spec, tasks) to reflect changes
5. Add amendment to sync impact report (HTML comment at top of file)

### Compliance Review

- Every `/speckit.plan` must validate feature against all principles
- Pull requests must document which principles apply
- Complexity introduced without justification is rejected
- Defer to simplicity when principles conflict

### Living Document Status

This constitution is a **living document**. It evolves as AudioHub grows, but changes require deliberate decision-making and documentation.

**Version**: 1.0.0 | **Ratified**: 2026-01-15 | **Last Amended**: 2026-01-15
