---
description: Create AI-readable Product Requirements Document with structured acceptance criteria
argument-hint: [output-filename]
model: anthropic/claude-3-5-sonnet-20241022
---

# Create PRD: Generate Product Requirements Document

Generate a comprehensive, AI-readable Product Requirements Document (PRD) that serves as the single source of truth for implementation. This document must enable AI coding agents to implement features autonomously without clarifying questions.

## Output File

Write the PRD to: `$ARGUMENTS` (default: `PRD.md`)

---

## Pre-Flight Requirements

Before generating the PRD, ensure the following are defined in the conversation context. If any are missing, ask clarifying questions:

- [ ] **Problem Statement**: What pain point does this solve? Is there evidence?
- [ ] **Target Users**: Who is the primary user? Who is explicitly out of scope?
- [ ] **Success Metrics**: How do we measure MVP success (quantifiable)?
- [ ] **Non-Goals**: What features are explicitly deferred to future phases?
- [ ] **Technical Constraints**: Any stack limitations or integration requirements?

---

## PRD Structure

### Metadata Header (YAML Frontmatter)
Every PRD must begin with machine-readable metadata:
```yaml
---
prd_version: "1.0.0"
status: Draft | In Review | Approved | Implemented
created_date: YYYY-MM-DD
last_updated: YYYY-MM-DD
author: [Name/Agent]
feature_id: [ABC-123]
related_prds: [links to parent/related PRDs]
---
```

### 1. Problem Statement
**Mandatory.** Answer "Why?" before "What?".

- **Current Pain**: What is wrong now? (2-3 sentences with evidence)
- **Evidence**: Data points, support tickets, competitive analysis
- **Impact**: Who suffers and how often?

### 2. Executive Summary
- **Product**: One-sentence description of the product/feature
- **Value Proposition**: Why this matters for business and users
- **MVP Goal**: What specifically are we validating/delivering?

### 3. Mission & Principles
- **Mission Statement**: One sentence
- **Core Principles** (3-5):
  - Example: "Security by default", "Offline-first", "Progressive enhancement"

### 4. Target Users & Personas

| Persona | Role | Tech Comfort | Primary Need | Key Pain Point |
|---------|------|--------------|--------------|----------------|
| Primary | [Who] | Low/Med/High | [Need] | [Pain] |
| Secondary | [Who] | Low/Med/High | [Need] | [Pain] |
| **Out of Scope** | [Who is NOT using this] | - | - | [Why excluded] |

### 5. Solution Overview
- **Description**: What are we building? (3-5 sentences, focus on user capabilities)
- **Key Capabilities**: 3-5 bullet points of core functionality
- **User Flow**: Link to wireframe or text description of user journey

### 6. Scope Definition (Critical)

#### ✅ In Scope (MVP)
Group by category:
```markdown
**Core Functionality**
- [ ] Feature 1: [Specific description]
- [ ] Feature 2: [Specific description]

**Technical**
- [ ] Database schema for X
- [ ] API endpoints for Y

**Integration**
- [ ] OAuth with Provider Z
```

#### ❌ Out of Scope (Non-Goals)
Critical for preventing scope creep:
```markdown
- [ ] Mobile native apps (web-only for MVP)
- [ ] Real-time collaboration (async only)
- [ ] Advanced analytics (basic metrics only)
- [ ] Multi-language support (English only)
- [ ] Automated billing (manual invoicing for now)
```

### 7. User Stories & Acceptance Criteria
**Format for AI traceability:**

#### Story ID: US-001
**User Story**: "As a [persona], I want to [action], so that [benefit]"

**Acceptance Criteria** (GIVEN/WHEN/THEN format):
```
GIVEN [context/precondition]
WHEN [action is performed]
THEN [expected outcome]
AND [additional outcome if applicable]
```

**Example**:
```
GIVEN user submits valid email and password
WHEN registration endpoint is called
THEN account is created with status 'pending_verification'
AND verification email is queued for sending
AND response returns 201 with user ID (but not password hash)
```

**Technical Notes**:
- Validation rules
- Edge cases to handle
- Error states (4xx/5xx responses)

### 8. Success Metrics (KPIs)
| Metric | Target | Measurement Method | Owner |
|--------|--------|-------------------|-------|
| User adoption | 100 signups/week | Analytics dashboard | PM |
| Error rate | < 0.5% | Error tracking (Sentry) | Dev |
| Page load time | < 2s | Lighthouse CI | DevOps |

### 9. Technical Architecture

#### High-Level Design
- Architectural approach (Microservices, Modular Monolith, Serverless)
- Text diagram or Mermaid link

#### Directory Structure
```markdown
src/
  domain/          # Business logic (pure functions)
  infrastructure/  # DB, external APIs
  interfaces/      # Controllers, CLI commands
  utils/           # Shared helpers
```

#### Key Patterns
- **Error Handling**: Result type vs Exceptions
- **State Management**: CQRS, Redux, Context?
- **Validation**: Schema-first (Zod, Joi, Pydantic)

### 10. Technology Stack
| Layer | Technology | Version | Justification |
|-------|-----------|---------|---------------|
| Backend | Node.js | 20.x | LTS, team expertise |
| Database | PostgreSQL | 15 | ACID compliance |
| Cache | Redis | 7 | Session management |
| Auth | Auth0 | - | SSO requirements |

### 11. Security & Configuration
- **Authentication**: JWT/OAuth2 flow description
- **Authorization**: RBAC/ABAC model
- **Secrets Management**: Environment variables naming convention
- **Data Protection**: Encryption at rest/transit, PII handling
- **Out of Scope**: What security features are NOT in MVP (e.g., "Audit logs deferred to Phase 2")

### 12. API Specification (if applicable)
**OpenAPI-compatible structure:**

#### Endpoint: `POST /api/v1/resource`
**Request**:
```json
{
  "field": "type",  // validation rules
  "count": 5        // min: 1, max: 100
}
```

**Response 200**:
```json
{
  "id": "uuid",
  "status": "created",
  "created_at": "ISO8601"
}
```

**Response 400/401/500**: Error schema details

### 13. Implementation Phases
**Used by AI agents for planning.**

#### Phase 1: Foundation (Week 1)
**Goal**: Core infrastructure ready
- [ ] Database schema migration (REQ-001)
- [ ] Auth middleware (REQ-002)
- [ ] CI pipeline setup

**Validation**: `npm run test:unit` passes, migrations run successfully

#### Phase 2: Core Features (Week 2-3)
**Goal**: MVP functionality complete
- [ ] User registration flow (US-001)
- [ ] Dashboard UI (US-002)

**Validation**: Acceptance criteria for US-001, US-002 pass in staging

#### Phase 3: Polish & Security (Week 4)
**Goal**: Production readiness
- [ ] Security audit (AC check)
- [ ] Performance optimization (<2s load)
- [ ] Documentation update

**Definition of Done for Phase**: All checkboxes ✅ + metrics from Section 8 achieved

### 14. Risks & Mitigations
| Risk | Probability | Impact | Mitigation |
|------|------------|--------|------------|
| Integration with Legacy API fails | Medium | High | Mock API for development, contract testing |
| Performance issues at scale | Low | High | Load testing in Phase 3, caching strategy |

### 15. Future Considerations
- **Post-MVP**: What do we plan to add later?
- **Integration Opportunities**: Future system integrations
- **Scalability**: Architectural decisions that enable scaling

### 16. Definition of Done (Global)
AI agents must verify these criteria before completing work:

- [ ] All acceptance criteria (Section 7) have automated tests
- [ ] Code follows project style guide (linting passes)
- [ ] No secrets in codebase (scanned by git-secrets/gitleaks)
- [ ] Documentation updated (API docs, README)
- [ ] PRD status updated to "Implemented"
- [ ] Feature flagged for gradual rollout (if applicable)

### 17. Appendix
- **Related Docs**: Links to architecture ADRs, design mockups
- **Dependencies**: External services SLA, library licenses
- **Change Log**: Dates and reasons for PRD changes

---

## AI-Agent Instructions

### Step 1: Extract & Validate
1. Scan conversation history for Problem Statement
2. If Problem is absent or vague, **stop and request clarification**
3. Identify 3-5 critical User Stories for MVP

### Step 2: Generate Structure
1. Create YAML frontmatter with feature_id (generated from feature name)
2. Fill **Non-Goals first** to prevent scope creep
3. For each User Story, create **minimum 2 Acceptance Criteria** (happy path + edge case)

### Step 3: Technical Specification
1. Determine stack from PROJECT.md if available, otherwise ask
2. Describe architecture in enough detail for a junior dev to implement
3. Specify exact dependency versions

### Step 4: Quality Gates
Ensure:
- All requirements have IDs (REQ-XXX, US-XXX) for traceability
- Acceptance Criteria can be converted to automated tests (GIVEN/WHEN/THEN)
- Explicit "Out of Scope" section with at least 3 items
- Specific success metric (number, not "improve UX")

### Step 5: Output
1. Save file to `$ARGUMENTS` (default: `docs/prds/PRD-[kebab-case-feature-name].md`)
2. Confirm path and give brief summary (2-3 bullets)
3. Explicitly state assumptions made

---

## Example Output Format

```markdown
---
prd_version: "1.0"
status: Draft
feature_id: AUTH-001
created_date: 2024-03-20
---

# Authentication Service PRD

## 1. Problem Statement
Users cannot access protected resources without secure authentication. Current basic auth is insecure and doesn't support SSO.

## 6. Scope
**In Scope**: JWT-based auth, Refresh tokens, OAuth2 Google
**Out of Scope**: SAML, MFA, Passwordless (Phase 2)

## 7. User Stories
**US-001**: As a user, I want to login with Google, so that I don't remember passwords.
- AC1: GIVEN valid Google token WHEN callback received THEN JWT issued (15min expiry)
- AC2: GIVEN invalid token WHEN callback received THEN 401 with error "invalid_credentials"
```

## Output Confirmation

After creating the PRD:
1. Confirm the file path: `Written to: [exact filepath]`
2. Provide summary: `[X] User Stories, [Y] Technical requirements, [Z] Risks identified`
3. Highlight assumptions: `[List key assumptions made]`
4. Suggest next steps: `Review with stakeholders → Update status to "In Review" → Proceed to Implementation Planning`