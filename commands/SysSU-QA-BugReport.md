---
name: SysSU-QA-BugReport
description: Create detailed bug reports with severity, steps to reproduce, and impact assessment
---

# Bug Report Creator

I'll help you create a comprehensive bug report. Please provide:

1. **Bug description** (required)
2. **Severity** (optional: Critical/High/Medium/Low)
3. **Environment details** (optional: browser, OS, version)

## Usage Examples

```bash
/bug-report "Login fails with 500 error"
/bug-report "Login fails" critical "Chrome 120, Windows 11"
/bug-report interactive  # For step-by-step creation
```

## What I'll Generate

I'll create a structured bug report with:

- **Bug Summary** (title, severity, priority, status)
- **Environment Details** (browser, platform, version)
- **Bug Description** (expected vs actual behavior)
- **Steps to Reproduce** (numbered list)
- **Impact Assessment** (user and business impact)
- **Additional Information** (errors, logs, screenshots)
- **Testing Notes** (reproducibility, affected areas)
- **Developer Notes** (potential root cause, suggested fix)

## Severity Guidelines

- **Critical (P1)**: System crashes, data loss, security vulnerabilities
- **High (P2)**: Major functionality broken, authentication issues
- **Medium (P3)**: Minor functionality issues, UI inconsistencies
- **Low (P4)**: Cosmetic issues, edge cases

After analyzing your input, I'll generate a complete bug report formatted for your issue tracking system (JIRA, GitHub Issues, etc.).

Would you like to create a bug report now? Provide the bug description or use "interactive" for guided creation.