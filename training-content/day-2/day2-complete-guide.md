# Day 2 Training Content - Quick Reference Guide

## Module 3: MCP Server Setup for QA (4 Hours)

### Overview
Model Context Protocol (MCP) allows Claude to interact with external tools and services.

### 3.1 MCP Fundamentals (60 min)

**Key Concepts:**
- MCP = Model Context Protocol
- Enables Claude to use tools (GitHub, JIRA, databases, CI/CD)
- client-server architecture: Claude (client) ←→ MCP Server ←→ Tool (GitHub/JIRA)

**Claude Prompt for Learning:**
```
Explain Model Context Protocol (MCP) for QA engineers.

Cover:
1. What problem does MCP solve
2. Architecture (client-server-tool)
3. How it differs from API calls
4. Benefits for QA workflows
5. Simple example: Claude querying JIRA tickets

Keep it practical with QA use cases.
```

---

### 3.2 GitHub Integration via MCP (60 min)

**Setup:**
1. Install MCP GitHub server:
```bash
npm install -g @modelcontextprotocol/server-github
```

2. Configure VS Code settings:
```json
{
  "claude.mcpServers": {
    "github": {
      "command": "mcp-server-github",
      "args": [],
      "env": {
        "GITHUB_TOKEN": "your-token-here"
      }
    }
  }
}
```

**Claude Prompts:**
```
Using GitHub MCP server:

1. List all open pull requests in repository [YOUR_REPO]
2. Find PRs with label "bug"
3. Get PR #123 details including:
   - Changed files
   - Review comments
   - CI/CD status
4. Analyze if any test files were modified
5. Suggest affected test areas
```

**Use Cases:**
- Automated PR analysis: Which tests to run based on changed files
- Bug ticket analysis: Extract requirements from GitHub issues
- Release notes generation: List all bugs fixed in sprint

---

### 3.3 JIRA Integration via MCP (60 min)

**Setup:**
```bash
npm install -g @modelcontextprotocol/server-jira
```

**Configuration:**
```json
{
  "claude.mcpServers": {
    "jira": {
      "command": "mcp-server-jira",
      "args": [],
      "env": {
        "JIRA_URL": "https://your-company.atlassian.net",
        "JIRA_EMAIL": "your-email@company.com",
        "JIRA_API_TOKEN": "your-token"
      }
    }
  }
}
```

**Claude Prompts:**
```
Using JIRA MCP server:

1. Get all bugs assigned to me with status "Open"
2. For each bug:
   - Extract requirements
   - Generate test cases
   - Estimate test effort (in hours)
3. Create summary report

Then:
4. Find all bugs fixed in current sprint
5. Generate regression test plan for those bugs
6. Identify common failure patterns
```

**Automation Workflow:**
```
Task: Create JIRA-integrated test report

Using MCP:
1. Query JIRA: Get bug details for BUG-123
2. Analyze: What was fixed?
3. Generate: Test cases for validation
4. Execute: Run tests
5. Report back: Update JIRA with test results
```

---

### 3.4 CI/CD Log Analysis via MCP (60 min)

**Use Case:** Jenkins build failed, analyze logs automatically

**Setup Custom MCP Server** (Node.js example):

```javascript
// mcp-server-cicd.js
const express = require('express');
const fs = require('fs');

const app = express();

// MCP endpoint: Get CI/CD logs
app.get('/tools/cicd/logs/:buildId', (req, res) => {
  const buildId = req.params.buildId;
  const logs = fs.readFileSync(`./builds/${buildId}/console.log`, 'utf8');
  
  res.json({
    buildId,
    logs,
    status: logs.includes('BUILD FAILED') ? 'failed' : 'success'
  });
});

app.listen(3000, () => console.log('MCP CI/CD server running'));
```

**Claude Integration:**
```
Using CI/CD MCP server:

Analyze build #4523 that failed:
1. Fetch logs
2. Identify failure point (line number, error message)
3. Extract failed test names
4. Suggest root cause (compilation error vs test failure vs infrastructure)
5. Recommend which team should investigate (dev vs QA vs DevOps)
6. Generate Slack notification message

Format as incident report.
```

---

### Hands-On Lab: Build Custom MCP Server

**Task:**
Create an MCP server that provides test metrics:
- Total tests
- Pass/fail counts
- Flaky test identification
- Execution time trends

**Starter Code:**
```javascript
// mcp-server-test-metrics.js
const { MCPServer } = require('@modelcontextprotocol/sdk');

const server = new MCPServer({
  name: 'test-metrics',
  version: '1.0.0'
});

server.addTool({
  name: 'get_test_results',
  description: 'Fetch test execution results',
  parameters: {
    suite: { type: 'string', description: 'Test suite name' },
    date: { type: 'string', description: 'Date (YYYY-MM-DD)' }
  },
  handler: async ({ suite, date }) => {
    // Fetch from test results database/file
    const results = fetchTestResults(suite, date);
    return {
      totalTests: results.length,
      passed: results.filter(t => t.status === 'pass').length,
      failed: results.filter(t => t.status === 'fail').length,
      flaky: identifyFlakyTests(results),
      avgExecutionTime: calculateAverage(results, 'duration')
    };
  }
});

server.start();
```

**Claude Usage:**
```
Using test-metrics MCP server:

Get test results for suite="regression" date="2026-04-02"

Then:
1. Calculate pass rate
2. Identify which tests failed
3. Check if any flaky tests exist
4. Compare with yesterday's results
5. Generate executive summary: "Regression suite health: [Good/Bad] because [reasons]"
```

---

## Module 4: Agentic AI & Advanced QA Workflows (4 Hours)

### 4.1 Introduction to Agentic AI (45 min)

**What is Agentic AI?**
- AI that can execute multi-step tasks autonomously
- Makes decisions and uses tools without human intervention for each step
- Example: "Test the checkout flow" → AI decides: generate test, code it, run it, analyze results, report

**Traditional AI vs Agentic AI:**

**Traditional (Single Prompt):**
```
User: Generate test cases for login
AI: [Provides test cases]
User: Now code those in Playwright
AI: [Provides code]
User: Run the tests
[User manually runs]
```

**Agentic (Multi-Step Autonomous):**
```
User: Test the login feature comprehensively

AI Agent:
Step 1: Analyzes requirements
Step 2: Generates test cases
Step 3: Codes test in Playwright
Step 4: Executes tests
Step 5: Analyzes failures
Step 6: Fixes issues
Step 7: Re-runs tests
Step 8: Generates test report
Step 9: Updates JIRA tickets

All automatically, asking for human input only when uncertain.
```

---

### 4.2 Building Agentic QA Workflows (90 min)

**Agentic Workflow Pattern:**

```
DEFINE → PLAN → EXECUTE → VERIFY → REPORT → ITERATE
```

**Example: Automated Bug Validation Agent**

**Goal:** When a bug is marked "Fixed", automatically validate and update status.

**Agent Workflow:**

```
Trigger: Bug status changed to "Fixed" in JIRA

Agent Steps:
1. [Fetch] Get bug details via JIRA MCP
2. [Analyze] Understand what was broken
3. [Generate] Create validation test cases
4. [Code] Write Playwright test
5. [Execute] Run test against staging environment
6. [Verify] Check if test passes
7. [Report] 
   - If PASS: Update JIRA → "Verified", add comment with test results
   - If FAIL: Update JIRA → "Reopen", tag developer, attach failure logs
8. [Learn] Add test to regression suite for future
```

**Claude Prompt for Agent:**

```
Act as an autonomous QA agent. 

Bug Report: [PASTE BUG DETAILS]
Environment: Staging (https://staging.example.com)

Execute this workflow:
1. Understand the bug (what was broken)
2. Design validation test cases
3. Write Playwright test code
4. Provide command to run the test
5. Based on theoretical execution (assume test runs), generate:
   - Success report (if test passes)
   - Failure analysis (if test fails)
6. Draft JIRA update comment

Execute all steps autonomously. Ask me for confirmation only before updating JIRA.
```

---

### 4.3 End-to-End Automated QA Pipelines (90 min)

**Complete Pipeline: Requirement → Code → Test → Deploy**

**Step-by-Step Agent:**

```
INPUT: New Feature Request

AGENT ACTIONS:

1. REQUIREMENT ANALYSIS
   - Read feature description
   - Extract testable requirements
   - Identify affected components

2. TEST PLANNING
   - Generate test strategy
   - Decide: unit, integration, E2E tests needed
   - Estimate effort

3. TEST CASE GENERATION
   - Create detailed test cases
   - Include positive, negative, edge cases
   - Generate test data

4. TEST AUTOMATION
   - Write Playwright scripts
   - Create page objects
   - Set up test data

5. EXECUTION
   - Run tests in test environment
   - Capture results, screenshots, videos

6. ANALYSIS
   - Parse test results
   - Identify failures
   - Suggest fixes if tests fail due to test code issues

7. REPORTING
   - Generate HTML test report
   - Update JIRA with test coverage
   - Post summary to Slack

8. CI/CD INTEGRATION
   - Commit tests to repository
   - Add to CI pipeline
   - Configure run triggers

9. MONITORING
   - Track test execution trends
   - Identify flaky tests
   - Suggest improvements
```

**Hands-On Exercise:**

Build a mini agentic pipeline:

```
Feature: Password reset via email

Your Task: Create an agent that:
1. Reads the requirement
2. Generates 5 test cases
3. Codes 2 of them in Playwright
4. Simulates execution results
5. Generates test report
6. Suggests next steps

Use Claude with this prompt:
"Act as an autonomous QA agent. Execute full test lifecycle for password reset feature. [Paste feature details]. Execute all steps, showing your thinking for each phase."
```

---

### 4.4 AI-Driven Testing Intelligence (45 min)

**Test Prioritization Agent:**

Given limited time, prioritize which tests to run:

```
Input:
- 500 regression tests (6 hours to run all)
- 2 hours available
- Recent code changes: [List of changed files]

Agent Output:
- Top 50 tests to run (covers 80% risk)
- Justification for each selection
- Risk score for skipped tests
```

**Claude Prompt:**
```
You are a test prioritization agent.

Context:
- Total tests: 500 (in tests/ folder)
- Time available: 2 hours
- Recent changes: [PASTE GIT DIFF or changed files list]

Analyze:
1. Which tests are likely affected by changes
2. Historical failure rate of tests (assume you have data)
3. Business criticality of features
4. Test execution time

Output:
- Prioritized test list (top 50)
- Expected coverage percentage
- Risk assessment of NOT running certain tests

Make data-driven decisions.
```

---

**Synthetic Test Data Generation:**

```
Generate realistic test data for e-commerce:

Requirements:
- 100 user profiles (varied demographics)
- 50 products (different categories, prices)
- 200 orders (realistic order patterns)

Output:
- SQL INSERT statements
- JSON files
- CSV files

Ensure:
- Realistic names (use faker library patterns)
- Valid email formats
- Logical order patterns (Friday evenings have more orders)
- Price distributions follow normal distribution
- Some edge cases (very long names, special characters, international addresses)
```

---

## Key Training Deliverables for Day 2

### MCP Integration Checklist

✅ Participants can:
- [ ] Explain MCP architecture
- [ ] Connect Claude to GitHub via MCP
- [ ] Query JIRA tickets via MCP
- [ ] Analyze CI/CD logs via MCP
- [ ] Build basic custom MCP server

### Agentic AI Checklist

✅ Participants can:
- [ ] Define agentic AI workflows
- [ ] Create multi-step autonomous prompts
- [ ] Build end-to-end QA pipeline with AI
- [ ] Implement test prioritization logic
- [ ] Use AI for synthetic data generation

---

## Hands-On Capstone Preview

At end of Day 2, introduce the capstone project:

**"Build an AI-Powered QA Pipeline"**

Requirements:
1. Choose a public web app or your company's app
2. Implement:
   - Manual test cases (using Module 1 techniques)
   - Automated tests (Module 2 - Playwright/Selenium)
   - MCP integration (Module 3 - GitHub or JIRA)
   - Agentic workflow (Module 4 - autonomous test execution)
3. Deliverables:
   - Test plan document
   - Automated test suite (POM-based)
   - CI/CD configuration
   - Test execution report
   - Presentation (10 minutes)

**Evaluation Criteria:**
- Completeness (all components present)
- Code quality (clean, maintainable)
- AI utilization (effective use of Claude)
- Documentation (clear setup instructions)
- Innovation (creative use of agentic AI)

---

## Trainer Tips for Day 2

### For MCP Module:
- Have pre-configured MCP servers ready (in case of setup issues)
- Use demo GitHub repo and JIRA project
- Show live MCP interactions (not just slides)
- Emphasize security (tokens, permissions)

### For Agentic AI Module:
- Start with simple examples, build complexity
- Use whiteboards to diagram agent workflows
- Show failure scenarios (agents can get stuck)
- Discuss ethical considerations (autonomy limits)
- Have participants design agents, not just use them

### Common Challenges:
- MCP setup issues → Have troubleshooting guide ready
- Participants overwhelmed by complexity → Break into smaller steps
- Confusion between MCP and direct API calls → Visual comparison
- Agents giving unexpected results → Teach debugging agent logic

---

**Day 2 Content Complete!**

Participants now understand:
✓ Manual testing with AI (Day 1 AM)
✓ Automation testing with AI (Day 1 PM)
✓ MCP integration for QA tools (Day 2 AM)
✓ Agentic AI workflows (Day 2 PM)

**Next:** Capstone Project & Certification
