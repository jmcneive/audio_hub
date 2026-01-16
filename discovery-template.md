# Discovery Document Template

> This document is used during the research phase **before** initializing spec-kit. It captures requirements, research questions, and decision-making rationale. Once completed, findings inform `/speckit.specify` and `/speckit.plan` commands.

---

## 1. Project Overview

**Project Name:** 
[Name of the application]

**One-Liner Description:** 
[Single sentence describing what it does and for whom]

**Problem Statement:**
[What problem does this solve? Who experiences it?]

**Target Users:**
[Who will use this? What are their technical skill levels?]

---

## 2. MVP Scope Definition

### Core Features (MVP - In Scope)

- [ ] Feature 1
  - **Description:** 
  - **Why it's core:** 
  - **Acceptance criteria:** 

- [ ] Feature 2
  - **Description:** 
  - **Why it's core:** 
  - **Acceptance criteria:** 

- [ ] Feature 3
  - **Description:** 
  - **Why it's core:** 
  - **Acceptance criteria:** 

### Future Features (Post-MVP - Out of Scope Now)

- [ ] Feature 1
  - **Why it's future:** [dependency, complexity, lower priority]
  - **Estimated impact:** [when you add this, what changes?]

- [ ] Feature 2
  - **Why it's future:** 
  - **Estimated impact:** 

### Explicitly Not Supported (Scope Boundaries)

- [ ] Constraint/Limitation 1
  - **Why we're excluding it:** 
  - **User impact:** 

- [ ] Constraint/Limitation 2
  - **Why we're excluding it:** 
  - **User impact:** 

---

## 3. Critical Research Questions

> For each question: document the options, your research findings, and final decision with rationale.

### Question 1: [Specific question about core functionality]

**Why it matters:** 
[How does this decision impact architecture, UX, or future features?]

**Options Considered:**
- **Option A:** [approach + tradeoffs]
- **Option B:** [approach + tradeoffs]
- **Option C:** [approach + tradeoffs]

**Research Findings:**
[What did you learn? Links to resources, API docs, examples?]

**Decision:** 
[Which option? Why?]

**Impact on Design:**
[What does this decision require from the tech stack or architecture?]

---

### Question 2: [Specific question about data/integration]

**Why it matters:** 
[How does this decision impact architecture, UX, or future features?]

**Options Considered:**
- **Option A:** [approach + tradeoffs]
- **Option B:** [approach + tradeoffs]
- **Option C:** [approach + tradeoffs]

**Research Findings:**
[What did you learn? Links to resources, API docs, examples?]

**Decision:** 
[Which option? Why?]

**Impact on Design:**
[What does this decision require from the tech stack or architecture?]

---

### Question 3: [Specific question about persistence/state]

**Why it matters:** 
[How does this decision impact architecture, UX, or future features?]

**Options Considered:**
- **Option A:** [approach + tradeoffs]
- **Option B:** [approach + tradeoffs]
- **Option C:** [approach + tradeoffs]

**Research Findings:**
[What did you learn? Links to resources, API docs, examples?]

**Decision:** 
[Which option? Why?]

**Impact on Design:**
[What does this decision require from the tech stack or architecture?]

---

### Question 4: [Additional critical question if needed]

**Why it matters:** 
[How does this decision impact architecture, UX, or future features?]

**Options Considered:**
- **Option A:** [approach + tradeoffs]
- **Option B:** [approach + tradeoffs]

**Research Findings:**
[What did you learn? Links to resources, API docs, examples?]

**Decision:** 
[Which option? Why?]

**Impact on Design:**
[What does this decision require from the tech stack or architecture?]

---

## 4. Data Model Overview

> Rough outline of entities and relationships. This will be formalized in `/speckit.specify`.

### Core Entities

**Entity 1: [Name]**
- Attributes: [attr1, attr2, attr3]
- Relationships: [related to Entity X via Y]
- Storage: [where does this live?]
- Lifespan: [temporary session? persisted? how long?]

**Entity 2: [Name]**
- Attributes: [attr1, attr2, attr3]
- Relationships: [related to Entity X via Y]
- Storage: [where does this live?]
- Lifespan: [temporary session? persisted? how long?]

**Entity 3: [Name]**
- Attributes: [attr1, attr2, attr3]
- Relationships: [related to Entity X via Y]
- Storage: [where does this live?]
- Lifespan: [temporary session? persisted? how long?]

### Relationships Diagram (Optional)
```
[Entity A] --[relationship]--> [Entity B]
     |
     +--[relationship]--> [Entity C]
```

---

## 5. Integration Points & External Systems

### Integration 1: [System Name]

**Purpose:** 
[Why integrate with this system?]

**Integration Type:** 
[API, file upload, webhook, OAuth, polling, etc.]

**Authentication:** 
[How does the user authenticate? Does your app store credentials?]

**Data Flow:** 
[What data moves where?]

**Error Handling:** 
[What if the external system is unavailable?]

**Options Evaluated:**
- Option A: [approach]
- Option B: [approach]

**Decision:** 
[chosen approach + rationale]

---

### Integration 2: [System Name]

**Purpose:** 
[Why integrate with this system?]

**Integration Type:** 
[API, file upload, webhook, OAuth, polling, etc.]

**Authentication:** 
[How does the user authenticate? Does your app store credentials?]

**Data Flow:** 
[What data moves where?]

**Error Handling:** 
[What if the external system is unavailable?]

**Options Evaluated:**
- Option A: [approach]
- Option B: [approach]

**Decision:** 
[chosen approach + rationale]

---

## 6. User Journey Mapping

> Map out 2-3 key user stories to validate the feature set makes sense end-to-end.

### User Story 1: [User Type / Scenario]

**As a** [user type],  
**I want to** [action],  
**So that** [benefit]

**Happy Path:**
1. User does [step 1]
2. System [responds with step 2]
3. User does [step 3]
4. System [responds with step 4]
5. User achieves [goal]

**Edge Cases:**
- What if [error scenario 1]?
- What if [error scenario 2]?

**Feature Dependencies:**
- Requires: [Feature A]
- Enables: [Feature B]

---

### User Story 2: [User Type / Scenario]

**As a** [user type],  
**I want to** [action],  
**So that** [benefit]

**Happy Path:**
1. User does [step 1]
2. System [responds with step 2]
3. User does [step 3]
4. System [responds with step 4]
5. User achieves [goal]

**Edge Cases:**
- What if [error scenario 1]?
- What if [error scenario 2]?

**Feature Dependencies:**
- Requires: [Feature A]
- Enables: [Feature B]

---

## 7. Tech Stack Preferences & Constraints

### Frontend
- **Framework Choice:** [Next.js, Vite, Remix, SvelteKit, etc.]
- **Rationale:** [Why this choice?]
- **UI Library:** [shadcn/ui, custom Tailwind, etc.]
- **State Management:** [React hooks, Zustand, Context, etc.]

### Backend (if needed)
- **Approach:** [Serverless, Node.js, .NET, Python, none]
- **Rationale:** [Why this choice?]
- **Key services:** [API endpoints, webhooks, etc.]

### Data & Storage
- **Persistence Strategy:** [Browser localStorage, IndexedDB, database, none]
- **Rationale:** [Why this choice?]
- **Data Lifetime:** [Session only, persistent, hybrid]

### Other Constraints
- **Browser Support:** [Modern browsers only, IE11, mobile-first, etc.]
- **Performance Targets:** [Load time, interaction latency]
- **Accessibility:** [WCAG standard, screen reader support, etc.]
- **Security Considerations:** [Auth model, data sensitivity, etc.]

---

## 8. Assumptions to Validate

Before entering spec-kit, list assumptions you're making that should be confirmed or tested:

- [ ] Assumption 1
  - **Validation method:** [user research, technical spike, etc.]
  - **Risk if wrong:** [what breaks?]
  - **Status:** [pending, validated, rejected]

- [ ] Assumption 2
  - **Validation method:** 
  - **Risk if wrong:** 
  - **Status:** 

- [ ] Assumption 3
  - **Validation method:** 
  - **Risk if wrong:** 
  - **Status:** 

---

## 9. MVP Scope Validation Checklist

Before moving to `/speckit.specify`, confirm:

- [ ] **Core features are clear:** Can you explain each MVP feature in one sentence?
- [ ] **Future features are separated:** Are all post-MVP items clearly marked as future?
- [ ] **Integration points are decided:** Have you made decisions on external systems?
- [ ] **Data model is outlined:** Can you sketch the main entities?
- [ ] **User journeys make sense:** Can users complete key tasks end-to-end?
- [ ] **Tech stack is chosen:** Have you picked frontend, backend (if needed), and storage?
- [ ] **Critical questions are answered:** Are all major decisions documented with rationale?
- [ ] **Assumptions are documented:** Have you listed what you're assuming?

---

## 10. Ready for Spec-Kit?

### Go/No-Go Decision

**Ready to proceed with `/speckit.specify`?** 
[ ] YES - All sections completed, decisions documented, no major unknowns  
[ ] NO - Need more research on: [list items]

**If YES, what's your next step?**
```
1. Create project directory: mkdir <project-name>
2. Initialize spec-kit: specify init . --ai claude
3. Run /speckit.constitution
4. Run /speckit.specify (using MVP features from Section 2)
5. Run /speckit.plan (using tech stack from Section 7)
6. Run /speckit.tasks
7. Run /speckit.implement
```

**If NO, what's blocking you?**
- [ ] Need to research [topic]
- [ ] Need to decide [question]
- [ ] Need feedback from [stakeholder]

---

## 11. Discovery Notes & Resources

### Research Log

**Date: [YYYY-MM-DD]**
- Researched: [topic]
- Key finding: [what you learned]
- Source: [link or reference]
- Impact: [how this affects decisions]

---

### Useful Resources

- [Resource Title](link) - Why it's relevant
- [Resource Title](link) - Why it's relevant
- [Resource Title](link) - Why it's relevant

---

### Open Questions (for future research)

- [ ] Question 1 - [priority: high/medium/low]
- [ ] Question 2 - [priority: high/medium/low]
- [ ] Question 3 - [priority: high/medium/low]

---

## Document Status

- **Created:** [YYYY-MM-DD]
- **Last Updated:** [YYYY-MM-DD]
- **Author:** [your name]
- **Status:** [ ] In Progress  [ ] Ready for Review  [ ] Complete - Ready for Spec-Kit
