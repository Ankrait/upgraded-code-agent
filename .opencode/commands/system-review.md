---
description: Analyze implementation against plan for process improvements
---

Perform a systematic review comparing current implementation against the original plan or architecture documents.

## Review Process

### 1. Documentation Gathering
- Look for original planning documents (PLAN.md, ARCHITECTURE.md, RFCs, or tickets)
- Review the initial requirements and acceptance criteria
- Identify the success metrics defined at project start

### 2. Gap Analysis
Compare current state vs planned state:

| Aspect | Planned | Actual | Variance | Impact |
|--------|---------|--------|----------|--------|
| Architecture | | | | |
| Features | | | | |
| Tech Stack | | | | |
| Performance | | | | |
| Security | | | | |

### 3. Root Cause Analysis
For each significant variance, investigate:
- Why did the deviation occur? (technical constraints, time pressure, misunderstood requirements)
- Was it a conscious decision or drift?
- What were the trade-offs made?

### 4. Process Improvement Recommendations
Generate specific, actionable recommendations:

**Immediate Actions** (next 2 weeks)
- Specific fixes or corrections needed

**Process Changes** (next month)
- How to prevent similar drift in future
- Documentation updates needed
- Review process improvements

**Strategic Adjustments** (next quarter)
- If the plan itself was wrong, how to improve planning
- Architectural decisions to revisit

## Deliverable
Create a review document at `docs/reviews/system-review-YYYY-MM-DD.md` with:
- Executive summary of findings
- Detailed gap analysis
- Prioritized recommendations with owners
- Action items with deadlines