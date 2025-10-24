---
name: SysSU-QA-TestReport
description: Generate QA test reports from ticket details and test results in markdown format
---

# Test Report Generator

I'll create a formatted QA test report from your ticket and test results.

## Usage

```bash
/test-report path/to/ticket.xml "Test results here"
/test-report path/to/ticket.json  # I'll ask for results
/test-report template  # Generate blank template
```

## Report Format

I'll generate this exact structure:

```markdown
## Test Summary
**Environment:** [from ticket]
**Test Status:** [Pass/Fail/Partial]

## What I Tested
* [features/functionality tested]
* [browsers/devices used]

## Results
✅ **What Passed:**
* [list of successful tests]

❌ **What Failed:**
* [list of failures or "None"]

## Issues Found
* [list of issues or "None"]

## Recommendation
**Ready for Release:** [Yes/No]
[notes if not ready]
```

## Supported Ticket Formats
- JIRA (XML, JSON, CSV)
- GitHub (CSV, JSON)
- Azure DevOps (CSV, JSON)
- Linear (CSV)
- ServiceNow (CSV, JSON, XML)
- Asana (CSV, JSON)
- Monday.com (CSV)
- Trello (JSON)

## Process
1. Read ticket file or use pasted content
2. Collect test results if not provided
3. Generate formatted report
4. Optionally save as Markdown file

Provide your ticket and test results to generate a professional QA report!