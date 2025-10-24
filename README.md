# SysSU QA Toolkit

A comprehensive suite of QA automation tools for Claude Code, designed to streamline testing workflows, bug reporting, and test automation framework creation.

## 🚀 Quick Start

### Prerequisites
- [Claude Code](https://github.com/anthropics/claude-code) installed
- For the Tester agent: Playwright MCP server (required for web testing)

## 📦 Installation

### Step 1: Install Playwright MCP Server (Required for QA Tester Agent)

The QA Tester agent requires the Playwright MCP server for web application testing.

**Follow the official installation instructions here:**
➡️ **[https://github.com/microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)**

**Quick summary:**
- Requires Node.js 18 or newer
- Add Playwright MCP to your Claude Desktop configuration
- Restart Claude Desktop after configuration

Once installed, the QA Tester agent will have access to browser automation tools.

#### Configure Playwright Permissions (Recommended)

To avoid manually approving each Playwright command, add all Playwright MCP tools to your permissions:

1. **Create or edit** `.claude/settings.local.json` in your project root or global config (`~/.claude/settings.local.json`)

2. **Add permissions** for all Playwright MCP commands:

```json
{
  "permissions": {
    "allow": [
      "mcp__playwright__browser_click",
      "mcp__playwright__browser_close",
      "mcp__playwright__browser_console_messages",
      "mcp__playwright__browser_drag",
      "mcp__playwright__browser_evaluate",
      "mcp__playwright__browser_file_upload",
      "mcp__playwright__browser_fill_form",
      "mcp__playwright__browser_handle_dialog",
      "mcp__playwright__browser_hover",
      "mcp__playwright__browser_navigate",
      "mcp__playwright__browser_navigate_back",
      "mcp__playwright__browser_navigate_forward",
      "mcp__playwright__browser_network_requests",
      "mcp__playwright__browser_press_key",
      "mcp__playwright__browser_resize",
      "mcp__playwright__browser_select_option",
      "mcp__playwright__browser_snapshot",
      "mcp__playwright__browser_take_screenshot",
      "mcp__playwright__browser_tabs",
      "mcp__playwright__browser_type",
      "mcp__playwright__browser_wait_for",
      "mcp__playwright__browser_install"
    ],
    "deny": [],
    "ask": []
  }
}
```

**What this includes:**
- All core browser automation commands (click, type, navigate, etc.)
- Screenshot and console message capture
- Tab management
- Form interactions and file uploads
- Browser installation helper

**Optional capabilities** (add if you enable them via `--caps` flag):
- Vision tools: `mcp__playwright__browser_mouse_click_xy`, `mcp__playwright__browser_mouse_drag_xy`, `mcp__playwright__browser_mouse_move_xy`
- PDF tools: `mcp__playwright__browser_pdf_save`
- Testing tools: `mcp__playwright__browser_generate_locator`, `mcp__playwright__browser_verify_*`
- Tracing tools: `mcp__playwright__browser_start_tracing`, `mcp__playwright__browser_stop_tracing`

**Note:** You can also add other tools to auto-approve, like `"WebSearch"`. Restart Claude Code after making changes to settings.

### Step 2: Install QA Agents and Commands

### Option 1: Global Setup (Recommended)
Use these agents and commands across all your projects:

```bash
# Clone the repository to your Claude config directory
cd ~/.claude
git clone https://github.com/yourusername/syssu-qa-agents.git

# The agents will be automatically available in all projects
```

### Option 2: Per-Project Setup
Add to a specific project only:

```bash
# Navigate to your project
cd /path/to/your/project

# Clone into .claude directory
git clone https://github.com/yourusername/syssu-qa-agents.git .claude/

# Or copy specific files you need
mkdir -p .claude/agents .claude/commands
cp /path/to/syssu-qa-agents/agents/* .claude/agents/
cp /path/to/syssu-qa-agents/commands/* .claude/commands/
```

### Option 3: Symbolic Links (Best of Both)
Install once and link to multiple projects:

```bash
# Clone to a central location
git clone https://github.com/yourusername/syssu-qa-agents.git ~/Documents/syssu-qa-agents

# Link to global Claude config
ln -s ~/Documents/syssu-qa-agents/agents ~/.claude/agents
ln -s ~/Documents/syssu-qa-agents/commands ~/.claude/commands

# Or link to specific projects
ln -s ~/Documents/syssu-qa-agents/agents /project/.claude/agents
ln -s ~/Documents/syssu-qa-agents/commands /project/.claude/commands
```

## 🤖 Agents (Complex Automation)

Agents are autonomous tools that handle multi-step processes. Invoke them using the `@` mention in Claude Code.

### 1. SysSU-QA-AutomationFramework
**Purpose**: Creates complete, production-ready testing frameworks tailored to your tech stack and requirements.

**When to use**:
- Starting a new project that needs testing infrastructure
- Modernizing legacy test suites
- Setting up CI/CD test automation

**Usage**:
```bash
# In Claude Code
@syssu-qa-automation-framework

# The agent will ask for your requirements:
# - Application type (Web, API, Mobile)
# - Tech stack (JavaScript, Python, Java, Go)
# - Testing needs (API, UI/E2E, Performance, Security)
# - Tools preference (Playwright, Cypress, k6, Jest)
# - CI/CD setup (GitHub Actions, Jenkins, GitLab)
```

**Example interaction**:
```
You: @syssu-qa-automation-framework
Agent: What type of application are you testing?
You: A React web app with Node.js backend
Agent: What's your preferred tech stack?
You: TypeScript with Jest and Playwright
Agent: [Creates complete framework with folder structure, configs, example tests, CI/CD pipelines]
```

**What it delivers**:
- Complete project structure with organized test directories
- Configuration files for all testing tools
- Template test suites with examples
- CI/CD pipeline configurations
- Docker setup for test environments
- Comprehensive documentation
- Best practices guide

### 2. SysSU-QA-Tester
**Purpose**: Performs comprehensive QA testing on applications, including bug reproduction, regression testing, and validation.

**When to use**:
- Testing new features before release
- Reproducing and validating bug reports
- Regression testing after code changes
- End-to-end workflow validation

**Requirements**:
- **Playwright MCP server installed and configured** (see Installation section)
- Application should be running and accessible
- For local testing: `localhost:PORT` should be accessible
- For remote testing: Staging/production URLs

**Usage**:
```bash
# Basic testing
@syssu-qa-tester test the login flow for our application at localhost:3000

# Bug reproduction
@syssu-qa-tester reproduce the bug where users can't upload files larger than 5MB

# Regression testing
@syssu-qa-tester perform regression testing on the checkout flow after the payment update
```

**Testing phases**:
1. **Smoke Testing** - Basic functionality verification
2. **Functional Testing** - Feature validation
3. **Edge Case Testing** - Boundary conditions
4. **Cross-Platform Testing** - Desktop/tablet/mobile
5. **Performance Testing** - Load and stress testing
6. **Security Testing** - Vulnerability checks
7. **Integration Testing** - API and service validation
8. **Regression Testing** - Existing functionality
9. **User Acceptance Testing** - Real-world scenarios

**Delivers**:
- Detailed test report with pass/fail status
- Screenshots of issues found
- Console error logs
- Network request analysis
- Severity-ranked issue list
- Reproduction steps for failures
- Recommendations for fixes

## 📝 Commands (Focused Tools)

Commands are simple, focused tools for specific tasks. Invoke them using `/` in Claude Code.

### 1. SysSU-QA-BugReport
**Purpose**: Creates professional bug reports with all necessary details for tracking and resolution.

**Usage**:
```bash
# Quick bug report
/SysSU-QA-BugReport "Login button not responding on mobile Safari"

# Detailed bug report with severity
/SysSU-QA-BugReport "Payment fails with 500 error" critical "Chrome 120, Windows 11"

# Interactive mode for complex bugs
/SysSU-QA-BugReport interactive
```

**Output includes**:
- Bug summary with severity/priority
- Environment details
- Steps to reproduce
- Expected vs actual behavior
- Impact assessment
- Testing notes
- Developer hints for debugging

### 2. SysSU-QA-TestPlan
**Purpose**: Generates comprehensive test plans from tickets or user stories.

**Usage**:
```bash
# From ticket file
/SysSU-QA-TestPlan path/to/jira-ticket.json

# From pasted content
/SysSU-QA-TestPlan "As a user, I want to reset my password via email"

# Generate blank template
/SysSU-QA-TestPlan template
```

**Supports**:
- JIRA (XML, JSON, CSV)
- GitHub Issues (JSON, CSV)
- Azure DevOps (CSV, JSON)
- Linear, ServiceNow, Asana exports

**Test plan includes**:
- Test scope analysis
- Risk assessment (High/Medium/Low)
- Test coverage checklist
- Test data requirements
- Execution priorities
- Environment requirements
- Browser/device matrix

### 3. SysSU-QA-TestReport
**Purpose**: Formats test results into professional QA reports.

**Usage**:
```bash
# With ticket and results
/SysSU-QA-TestReport ticket.json "All tests passed on Chrome and Firefox"

# Step by step
/SysSU-QA-TestReport ticket.xml
# Agent asks: "What were your test results?"

# Generate template
/SysSU-QA-TestReport template
```

**Report format**:
- Test summary with environment
- What was tested
- Pass/fail results
- Issues found
- Release recommendation

## 🔄 Typical Workflows

### Workflow 1: New Feature Testing
```bash
1. /SysSU-QA-TestPlan feature-ticket.json          # Generate test plan
2. @syssu-qa-tester test the new upload feature    # Execute tests
3. /SysSU-QA-TestReport ticket.json "test results" # Create report
```

### Workflow 2: Bug Investigation
```bash
1. /SysSU-QA-BugReport interactive                 # Document the bug
2. @syssu-qa-tester reproduce the reported bug     # Validate and investigate
3. Developer fixes the issue
4. @syssu-qa-tester verify the bug fix            # Confirm resolution
```

### Workflow 3: Project Setup
```bash
1. @syssu-qa-automation-framework                  # Create framework
   - Specify: "React app with TypeScript"
   - Choose: "Playwright for E2E, Jest for unit tests"
   - Select: "GitHub Actions for CI/CD"
2. Framework created with examples
3. Customize for your specific needs
```

## 🎯 Best Practices

### For Agents
- **Be specific**: Provide clear context about what needs testing
- **Include URLs**: Always provide application URLs or file paths
- **Specify environment**: Mention staging/production/localhost
- **Set expectations**: Indicate if it's smoke testing vs comprehensive

### For Commands
- **Provide complete info**: Include all relevant ticket details
- **Use appropriate severity**: Follow the severity guidelines
- **Be descriptive**: Clear descriptions help generate better reports
- **Use templates**: Start with templates for consistency

### Project Organization
```
your-project/
├── .claude/
│   ├── agents/
│   │   ├── SysSU-QA-AutomationFramework.md
│   │   └── SysSU-QA-Tester.md
│   └── commands/
│       ├── SysSU-QA-BugReport.md
│       ├── SysSU-QA-TestPlan.md
│       └── SysSU-QA-TestReport.md
├── src/
├── tests/           # Generated by AutomationFramework
│   ├── e2e/
│   ├── api/
│   └── unit/
└── test-reports/    # Reports from TestReport command
```

## 💡 Tips & Tricks

### Combining Tools
```bash
# Full test cycle
1. Use TestPlan to understand requirements
2. Use Tester agent to execute tests
3. Use BugReport for any issues found
4. Use TestReport to summarize results
```

### Quick Commands
```bash
# Get a bug template quickly
/SysSU-QA-BugReport template

# Generate comprehensive test checklist
/SysSU-QA-TestPlan template

# Format test results
/SysSU-QA-TestReport template
```

### Integration with CI/CD
The AutomationFramework agent creates CI/CD-ready configurations:
- GitHub Actions workflows
- Jenkins pipelines
- GitLab CI configurations
- Docker compositions for test environments

## 🔧 Troubleshooting

### Agents not appearing
1. Check `.claude/agents/` directory exists
2. Verify `.md` files have proper frontmatter
3. Restart Claude Code

### Commands not working
1. Check `.claude/commands/` directory
2. Verify command name matches file name
3. Use exact command name: `/SysSU-QA-BugReport`

### Playwright MCP issues (for Tester agent)

If the QA Tester agent can't access browser automation tools:

1. **Verify Playwright MCP is installed**
   - Check the official setup guide: [https://github.com/microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)
   - Ensure Node.js 18+ is installed: `node --version`
   - Restart Claude Desktop after configuration changes

2. **Test the setup**
   - Try: `@syssu-qa-tester test google.com`
   - If successful, the agent should navigate to Google and report back

3. **Still having issues?**
   - Refer to the Playwright MCP troubleshooting section: [https://github.com/microsoft/playwright-mcp#troubleshooting](https://github.com/microsoft/playwright-mcp#troubleshooting)
   - Check Claude Desktop logs for MCP server errors

### Common Issues & Solutions

**Issue**: Tester agent can't access localhost
- **Solution**: Ensure your dev server is running on the specified port
- **Check**: `curl http://localhost:3000` should respond

**Issue**: Screenshots not being captured
- **Solution**: Playwright needs write permissions to current directory
- **Check**: Ensure Claude Code has file system access

**Issue**: Tests timing out
- **Solution**: Increase timeout in test commands or check network connectivity
- **Fix**: Application might be slow to load, agent will retry automatically

## 📚 Examples

### Creating a Bug Report
```
You: /SysSU-QA-BugReport "User profile image upload fails silently" high "Safari 17, macOS Sonoma"

Command generates:
## Bug Summary
**Title:** User profile image upload fails silently
**Severity:** High
**Priority:** P2
...
[Complete formatted bug report]
```

### Running Comprehensive Tests
```
You: @syssu-qa-tester test the e-commerce checkout flow at staging.example.com

Agent:
1. Sets up Playwright
2. Tests happy path checkout
3. Tests with invalid credit cards
4. Tests address validation
5. Checks for console errors
6. Takes screenshots
7. Generates detailed report with issues found
```

## 🤝 Contributing

Contributions welcome! Feel free to:
- Add new agents for specific testing needs
- Enhance existing commands
- Share your testing workflows
- Report issues or suggestions

## 📄 License

MIT License - See LICENSE file for details

## 🙋 Support

For issues, questions, or suggestions:
- Open an issue on GitHub
- Contact the maintainers
- Check the documentation

---

**Made with ❤️ for QA Engineers and Developers**

*Streamline your testing workflow with SysSU QA Agents*