---
description: Bug fix workflow -- investigate, fix, test, review
---

Execute a systematic bug fix workflow for the issue described in $ARGUMENTS. Follow the full investigation, fix, test, and review cycle.

## Phase 1: Investigation & Reproduction

### 1.1 Understand the Bug
Based on the description: $ARGUMENTS

- **Symptoms**: What is happening vs what should happen
- **Context**: When does it occur (specific inputs, timing, environment)
- **Impact**: Severity and scope (affects all users? specific edge case?)

### 1.2 Locate the Code
Search for:
- Error messages, stack traces, or log entries mentioned
- Related functions, classes, or modules
- Recent changes (git log) that might have introduced the bug
- Configuration files that might be relevant

### 1.3 Root Cause Analysis
Determine:
- **Direct cause**: The specific line or logic error
- **Underlying cause**: Why was this error introduced? (missing validation, race condition, misunderstood requirement)
- **Contributing factors**: Technical debt, lack of tests, documentation gaps

### 1.4 Reproduction
Create a minimal reproduction case:
- The simplest scenario that triggers the bug
- Test data or script needed
- Verification that the bug is reproducible

## Phase 2: Solution Design

### 2.1 Identify Fix Options
Consider multiple approaches:
- **Option A**: Quick fix (minimal change)
- **Option B**: Proper fix (addresses root cause)
- **Option C**: Refactoring (if technical debt is the cause)

### 2.2 Select Best Approach
Choose based on:
- Risk of regression
- Time to implement
- Long-term maintainability
- Alignment with existing patterns

### 2.3 Impact Assessment
Check for:
- Side effects on other parts of the system
- API contract changes (breaking vs non-breaking)
- Database migrations needed
- Configuration changes required

## Phase 3: Implementation

### 3.1 Write the Fix
- Implement the chosen solution
- Follow existing code style and patterns
- Add comments explaining the "why" if the fix is non-obvious
- Keep changes minimal and focused

### 3.2 Update Tests
- Add regression test for the specific bug
- Update existing tests if behavior changed
- Ensure edge cases are covered
- Verify test fails without the fix, passes with it

### 3.3 Documentation
- Update relevant documentation (README, API docs, comments)
- Document any behavior changes
- Add to changelog if applicable

## Phase 4: Verification & Review

### 4.1 Local Verification
- Run the reproduction case - confirm bug is fixed
- Run full test suite - no regressions
- Run linting/type checking - clean
- Manual testing if applicable

### 4.2 Code Review Checklist
Review the fix for:
- [ ] Correctness: Does it actually fix the bug?
- [ ] Completeness: Does it handle all edge cases?
- [ ] Safety: Are there any race conditions or security issues?
- [ ] Performance: Is the fix efficient?
- [ ] Maintainability: Is the code readable and well-documented?
- [ ] Testing: Are tests adequate?

### 4.3 Post-Fix Analysis
- Could this bug have been prevented?
- Should we improve tests, CI, or documentation?
- Are there similar bugs elsewhere in the codebase?

## Output

Provide a summary of:
1. **Root Cause**: What caused the bug
2. **Fix Applied**: Technical details of the solution
3. **Verification**: How we confirmed it works
4. **Prevention**: Recommendations to avoid similar bugs

Execute this workflow for: $ARGUMENTS