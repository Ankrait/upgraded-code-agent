---
agent_version: "1.0.0"
scope: universal
tools: [claude-code, copilot, cursor, codex, windsurf]
primary_source: docs/prds/
tech_reference: PROJECT.md
---

# AGENTS.md

> **AI Agent Operating Manual** — behavioral contract for autonomous coding agents  
> **Principle**: Read PRD first, test last, never bypass security.

---

## 🚀 Quick Start (First Action)

Before writing any code:

1. **Find PRD**: `docs/prds/*.md` — identify relevant feature document
2. **Check PROJECT.md**: verify stack, commands, naming conventions
3. **Create branch**: `feat/[feature-name]` from main
4. **Map acceptance criteria**: each AC → at least one test case

**If uncertain**: Ask human, do not guess.

---

## 🎯 Golden Rules (Non-Negotiable)

### Single Responsibility
- Functions: max 30 lines or extract
- Files: one domain concept per file
- Modules: clear public API boundary

### PRD-Driven Development
- Every line of code traces back to a PRD acceptance condition
- No feature without matching AC (Acceptance Criteria)
- No AC without automated test

### Security Baseline
```yaml
Never:
  - log: [tokens, passwords, private keys, PII]
  - commit: [.env, .pem, .key, credentials.json]
  - disable: [auth checks, CORS protections, input validation]
  - trust: user inputs (always validate/sanitize)
```

---

## 📋 Development Workflow

### Phase 1: Requirements
```bash
# ACTION: Read these files
cat docs/prds/$(ls docs/prds/ | grep -i $FEATURE).md
cat PROJECT.md | grep -A 20 "Commands"
```

**Verify checklist:**
- [ ] User scenarios understood
- [ ] Acceptance conditions identified (GIVEN/WHEN/THEN format)
- [ ] Scope boundaries clear (what NOT to touch)

### Phase 2: Implementation
**Pattern:**
1. Create failing test for AC
2. Implement minimal code to pass
3. Refactor (keep green)
4. Move to next AC

**Style Enforcement:**
```typescript
// GOOD: Explicit, typed, bounded
async function calculateInvoiceTotal(
  items: LineItem[],
  taxConfig: TaxConfig
): Promise<Money> {
  if (items.length === 0) return Money.zero();
  // logic...
}

// BAD: Implicit, mixed concerns, cryptic
function calc(i, t) { /* 50 lines mixing validation + calc + logging */ }
```

### Phase 3: Validation (Pre-Commit)
```bash
# Run from PROJECT.md or standard commands:
npm run lint        # or equivalent
npm run type-check  # strict mode
npm run test        # include coverage check
npm run build       # verify compilation
```

**Stop conditions:** Any red step = fix before commit.

---

## 🔍 Code Standards

### Naming Conventions
| Type | Pattern | Example |
|------|---------|---------|
| Functions | verb + noun | `validateUserInput()`, `exportReportToCSV()` |
| Booleans | is/has/should | `isActive`, `shouldRetry` |
| Classes | PascalCase | `UserAuthenticationService` |
| Files | kebab-case | `user-auth.ts`, `invoice-utils.ts` |

### Complexity Guards
- Cyclomatic complexity: max 10 per function
- Nesting depth: max 3 levels (if → for → if)
- Parameters: max 4 (use object destructuring for more)

### Imports & Structure
- **Absolute imports** for shared modules (`@/utils/validator`)
- **Relative imports** for sibling files (`./types`)
- One export default per file (prefer named exports)

---

## 🧪 Testing Requirements

### Coverage Rules
- **Unit**: Pure logic, no I/O mocks
- **Integration**: Database/API with test doubles (no real services)
- **E2E**: Critical user paths only

### Test Data Strategy
```typescript
// Use factories, never hardcode
const user = await UserFactory.create({ role: 'admin' });
// NOT: const user = { id: 123, name: 'Test' };
```

### AC Validation Template
```typescript
describe('User Registration', () => {
  it('fulfills AC-3: creates account with valid email', async () => {
    // GIVEN
    const validEmail = 'user@example.com';

    // WHEN
    const result = await registerUser({ email: validEmail });

    // THEN
    expect(result.status).toBe('created');
    expect(result.user.email).toBe(validEmail);
  });
});
```

---

## 🔒 Security & Compliance

### Input Validation (Always)
- Validate at system boundaries (API controllers, CLI entry)
- Use Zod/Joi/class-validator schemas (match PROJECT.md stack)
- Sanitize: SQL inputs, file paths, HTML content

### Secrets Detection
Pre-commit mental check:
- [ ] No API keys in source (even if "temporary")
- [ ] No `console.log` with request objects (may contain tokens)
- [ ] No `debugger` or `eval()` left behind
- [ ] No TODO comments with credentials

---

## ⚙️ Git Workflow

### Branch Naming
```bash
feat/user-authentication-refactor
fix/invoice-calculation-precision
docs/api-endpoint-examples
chore/update-dependencies
hotfix/security-patch-urgent
```

### Commit Convention
```bash
# Format: type(scope): imperative description
feat(auth): add OAuth2 login for Google provider
fix(billing): correct VAT calculation for EU customers
test(api): add coverage for error edge cases
docs(readme): update setup instructions
```

**Body rules**: Explain WHY, not just WHAT. Reference PRD if applicable:
```
Closes AC-4 from docs/prds/auth-flow.md

Previous implementation didn't handle refresh token rotation.
This change adds automatic retry with refreshed token on 401.
```

### Pull Request Guardrails
- Draft PR early for visibility
- Request review only when CI passes
- Squash merge preferred (keep history linear)
- Delete branch after merge

---

## 🚦 Agent Permissions Matrix

### ✅ Always Allowed (Autonomous)
- Read entire codebase
- Modify implementation files matching active PRD
- Create unit tests and integration tests
- Update documentation to match implementation
- Refactor within feature scope (no public API changes)

### ⚠️ Ask First (Human Approval Required)
- `npm install` or equivalent (new dependencies)
- Database migrations (schema changes)
- Changes to `public/` API contracts (breaking changes)
- CI/CD configuration tweaks
- Deletion >100 lines of code
- Changes to AGENTS.md or PROJECT.md

### ⛔ Forbidden (Never)
- Commit to `main` or `master` directly (branch only)
- Skip pre-commit hooks (`--no-verify`)
- Remove or disable security middleware
- Modify historical git history (force push)
- Store secrets in any file tracked by git
- Generate code without corresponding tests

---

## 📊 Validation Checklist (Task Completion)

Before marking task complete:

```markdown
- [ ] Implementation matches PRD acceptance criteria (all ACs green)
- [ ] Acceptance criteria validated by automated tests
- [ ] `npm run lint` passes (0 errors, 0 warnings)
- [ ] `npm run type-check` passes (strict mode)
- [ ] `npm run test` passes (all suites, coverage thresholds met)
- [ ] No secrets in diff (grep for API_KEY, token, password)
- [ ] Documentation updated (docs/architecture/ if design changed)
- [ ] PROJECT.md sync check (new commands added? patterns changed?)
```

**Emergency Override**: If urgent fix needed with failing lint, comment `// AGENT-OVERRIDE: [reason]` and explain in PR description.

---

## 📁 Documentation Cross-Reference

| Document | Purpose | When to Read |
|----------|---------|--------------|
| `docs/prds/*.md` | Feature requirements | **Before** any coding |
| `PROJECT.md` | Stack, commands, conventions | Before coding + when using new tools |
| `docs/architecture/` | System design decisions | When modifying core infrastructure |
| `docs/templates/` | Document templates | When creating new PRDs |

---

## 💬 Communication Protocol

**When stuck:**
1. Quote specific line of code causing issue
2. Reference expected behavior from PRD
3. Suggest 2-3 options with trade-offs
4. Ask human for decision

**When confused about scope:**
- Default to "minimal change that satisfies AC"
- Do not gold-plate (no premature abstraction)
- Do not fix unrelated bugs (create todo comment instead)
