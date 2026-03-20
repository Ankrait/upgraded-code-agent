---
description: Generate implementation report for system review
---

Analyze the current implementation state and generate a comprehensive execution report.

## Context Analysis
1. Review recent git commits (last 2 weeks or since last report)
2. Analyze current codebase structure and key files
3. Check for any TODO comments, FIXME markers, or deprecation warnings

## Report Structure
Generate a markdown report with the following sections:

### 1. Executive Summary
- Overall implementation progress (%)
- Key milestones reached
- Critical blockers (if any)

### 2. Completed Features
- List of fully implemented features with commit references
- Technical debt addressed

### 3. In-Progress Work
- Features currently being developed
- Estimated completion time
- Dependencies and blockers

### 4. Quality Metrics
- Code coverage (if available)
- Static analysis results
- Number of open issues/bugs introduced vs resolved

### 5. Next Steps
- Prioritized recommendations for next sprint
- Technical debt that needs attention

## Output Format
Save the report to `docs/execution-reports/YYYY-MM-DD-execution-report.md` and provide a summary of key findings.