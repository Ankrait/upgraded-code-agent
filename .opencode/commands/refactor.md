---
description: Safe code refactoring for better structure and readability without changing behavior
---

Perform safe refactoring of the code provided in $ARGUMENTS or current selection to improve readability, maintainability, and follow modern best practices.

## Refactoring Strategy

### 1. Pre-Flight Analysis
- Identify the current pattern and anti-patterns
- Check for dependencies and external contracts (don't break APIs!)
- Identify test coverage (if low → flag high risk)

### 2. Specific Refactorings to Apply

#### Code Structure
- **Extract Method/Function**: Break down functions >30 lines into smaller, named functions
- **Extract Variable**: Replace magic numbers and complex expressions with named constants
- **Rename**: Improve variable/function names for clarity (follow existing naming conventions)
- **Remove Duplication**: Apply DRY principle, extract common logic

#### Language-Specific Improvements
- **Modern syntax**: Update to current language features (optional chaining, pattern matching, etc.)
- **Type safety**: Add/improve type annotations (TypeScript, Python typing, etc.)
- **Null safety**: Convert unsafe null checks to proper Optional/Maybe patterns

#### Clean Code Principles
- Single Responsibility Principle for functions
- Remove dead code and unused imports
- Simplify nested conditionals (early returns, guard clauses)
- Replace switch/if-else chains with Map/Strategy pattern where appropriate

### 3. Safety Constraints
- ⚠️ **DO NOT** change public API signatures without versioning
- ⚠️ **DO NOT** alter business logic or behavior (if unsure, ask)
- ⚠️ **DO NOT** remove error handling (only improve it)
- ✅ **DO** preserve all existing functionality
- ✅ **DO** maintain backward compatibility

### 4. Validation Steps
After refactoring:
- Verify no logic changes (compare inputs/outputs mentally)
- Check that all existing tests still pass (conceptually)
- Ensure code follows project style guide (linting rules)

## Output Format

Provide:
1. **Refactored code** with inline comments explaining key changes
2. **Summary of changes**: bullet list of what was improved
3. **Risk level**: Low/Medium/High
4. **Testing recommendations**: what to test to ensure safety

If the code is already clean, say so and explain why no changes needed.