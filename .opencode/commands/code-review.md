---
description: Technical code review for quality and bugs that runs pre-commit
---

Perform a comprehensive technical code review focused on catching bugs, security issues, and quality problems before commit.

## Review Scope
Focus on files in the current diff or $ARGUMENTS (if provided).

## Review Checklist

### 1. Critical Bugs & Logic Errors
- [ ] Off-by-one errors, boundary conditions
- [ ] Null/undefined dereferences
- [ ] Race conditions in async code
- [ ] Resource leaks (files, connections, memory)
- [ ] Incorrect error handling paths
- [ ] State mutations causing side effects

### 2. Security Issues
- [ ] Injection vulnerabilities (SQL, NoSQL, Command, LDAP)
- [ ] XSS vulnerabilities in output
- [ ] Hardcoded secrets, tokens, or passwords
- [ ] Insecure authentication/authorization checks
- [ ] Path traversal vulnerabilities
- [ ] Insecure deserialization
- [ ] Missing security headers (for web apps)

### 3. Performance Issues
- [ ] N+1 query problems
- [ ] Unnecessary database queries
- [ ] Inefficient algorithms (O(n²) when O(n) possible)
- [ ] Memory-heavy operations on large datasets
- [ ] Missing pagination on list endpoints
- [ ] Unnecessary re-renders (for frontend)

### 4. Code Quality & Maintainability
- [ ] Duplicate code that should be refactored
- [ ] Functions that are too long (>50 lines) or complex
- [ ] Magic numbers without constants
- [ ] Poor naming (unclear variable/function names)
- [ ] Missing type definitions or improper types
- [ ] Dead code or unused imports
- [ ] Inconsistent error handling patterns

### 5. Testing & Documentation
- [ ] Missing test coverage for new logic
- [ ] Tests that don't actually assert behavior
- [ ] Missing documentation for public APIs
- [ ] Complex logic without comments explaining "why"

## Output Format

Provide findings in this structure:

### 🚫 Blockers (Must Fix)
Issues that will cause production incidents or security breaches.

### ⚠️ Warnings (Should Fix)
Issues that impact maintainability, performance, or reliability.

### 💡 Suggestions (Nice to Have)
Code quality improvements, refactoring opportunities.

### Code Rating
Rate the code: **Approve** / **Approve with Changes** / **Request Changes**

Include specific line references and suggested fixes where possible.