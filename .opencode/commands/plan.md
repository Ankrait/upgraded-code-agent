---
description: Create a detailed implementation plan with codebase analysis
---

Create a comprehensive implementation plan based on the current codebase analysis and the task/requirement provided in $ARGUMENTS.

## Phase 1: Codebase Discovery & Analysis

### 1.1 Project Structure Analysis
- Identify project type (monorepo, microservices, single app)
- Map directory structure and naming conventions
- Identify tech stack (languages, frameworks, libraries)
- Locate configuration files (package.json, tsconfig, etc.)

### 1.2 Existing Patterns & Conventions
- Review existing code patterns (architecture, design patterns)
- Identify coding standards (linting, formatting rules)
- Check existing test patterns and coverage requirements
- Review documentation standards

### 1.3 Dependencies & Integrations
- Map external dependencies and their usage
- Identify internal services/modules dependencies
- Check API contracts and schemas
- Review database schemas if applicable

## Phase 2: Requirements Analysis

Based on $ARGUMENTS, analyze:

- **What** needs to be built/changed
- **Why** (business justification)
- **Constraints** (time, performance, compatibility)
- **Acceptance Criteria** (definition of done)

## Phase 3: Implementation Strategy

### 3.1 Approach Selection
- [ ] **Greenfield**: New feature/module
- [ ] **Refactoring**: Improving existing code
- [ ] **Integration**: Connecting with external systems
- [ ] **Bug Fix**: Fixing specific issues

### 3.2 Architecture Decisions
- Design patterns to use
- Data flow and state management
- API design (if applicable)
- Error handling strategy

## Phase 4: Detailed Task Breakdown

Create a structured task list:

### Epic: [Feature Name]

#### Story 1: [Specific Component]
- [ ] Task 1.1: [Description] - Estimated: X hours
- [ ] Task 1.2: [Description] - Estimated: X hours
- **Dependencies**: [List]
- **Acceptance Criteria**: [Specific]

#### Story 2: [Another Component]
...

## Phase 5: Risk Assessment & Mitigation

| Risk | Probability | Impact | Mitigation |
|------|------------|--------|------------|
| [Specific risk] | High/Med/Low | High/Med/Low | [Strategy] |

## Phase 6: Deliverables

The plan should include:
1. **PLAN.md**: Detailed implementation plan (this document)
2. **ARCHITECTURE.md**: Technical design decisions
3. **TASKS.md**: Checklist of actionable tasks
4. **TIMELINE.md**: Estimated schedule

## Output

Generate the implementation plan in `docs/plans/plan-YYYY-MM-DD.md` with:
- Executive summary
- Technical approach
- Detailed task breakdown with estimates
- Risk analysis
- Success criteria

Use the discovered codebase patterns to ensure the plan is realistic and follows existing conventions.