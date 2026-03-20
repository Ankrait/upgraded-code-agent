---
description: Explain complex code, algorithms, or legacy systems for onboarding and knowledge sharing
---

Provide a detailed explanation of the code, system, or concept specified in $ARGUMENTS. Target audience: developers who need to understand this code for maintenance or feature work.

## Analysis Approach

### 1. High-Level Overview
- What does this code/component do in plain English?
- Where does it fit in the overall architecture?
- What problem does it solve?

### 2. Detailed Walkthrough

#### Data Flow
- Trace inputs → transformations → outputs
- Identify external dependencies (DB, APIs, other services)
- Map state changes (what mutates and when)

#### Key Logic Explained
- Break down complex algorithms step-by-step
- Explain business rules encoded in the logic
- Clarify any "magic" numbers or hardcoded values
- Decode cryptic variable names (if not self-documenting)

#### Edge Cases & Gotchas
- What are the failure modes?
- What assumptions does the code make?
- Race conditions or concurrency issues?
- Performance bottlenecks hidden in the logic

### 3. Context & History (if inferable)
- Why was it implemented this way? (technical constraints, legacy reasons)
- What patterns is it following (or anti-patterns)?
- Relation to other parts of the codebase

### 4. Usage Examples
- Show typical calling code
- Show edge case usage
- Common pitfalls when using/modifying this code

## Output Format

Structure the explanation:

### TL;DR
One paragraph summary for busy developers

### Visual Flow (if complex)
[Input] → [Process A] → [Process B] → [Output]
↓ ↓ ↓
[Validation] [Transform] [Side Effect]



### Detailed Breakdown
Section-by-section code walkthrough with commentary

### Key Takeaways
- 3-5 bullet points developers must remember about this code
- "If you change X, remember to check Y"

### Related Code
Links/paths to related files that interact with this code