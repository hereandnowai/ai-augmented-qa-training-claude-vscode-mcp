# Capstone Project: AI-Powered QA Pipeline

## Complete End-to-End Implementation Project

**Duration:** 4 hours (Day 2 afternoon + take-home)  
**Presentation:** 10 minutes per team/individual  
**Weight:** 40% of training assessment

---

## 🎯 Project Overview

Build a complete, production-ready AI-powered QA system demonstrating all skills learned during the training.

---

## 📋 Project Requirements

### **Option A: E-Commerce Testing (Recommended)**

**Application:** Use https://demo.opencart.com or similar public demo

**Deliverables:**

1. **Manual Testing Components** (Module 1)
   - Test plan document
   - 20+ test cases using EP, BVA, Decision Tables
   - Bug report examples (create hypothetical bugs)
   - Exploratory testing session notes

2. **Automation Testing** (Module 2)
   - Playwright/Selenium test suite (minimum 10 automated tests)
   - Page Object Model implementation
   - At least 3 page classes
   - Both smoke (5 tests) and regression (10+ tests) suites

3. **MCP Integration** (Module 3)
   - Connect to GitHub (store tests in repo)
   - Custom MCP server for test metrics OR
   - JIRA integration for bug tracking

4. **Agentic AI Workflow** (Module 4)
   - Design one autonomous QA workflow
   - Example: "When PR is created → Analyze changes → Run relevant tests → Report results"
   - Document the workflow with Claude prompts

5. **CI/CD Integration**
   - GitHub Actions OR Jenkins pipeline configuration
   - Automated test execution on commit/PR
   - Test report generation

6. **Documentation**
   - README with setup instructions
   - Architecture diagram
   - Claude prompts library used
   - Lessons learned document

---

### **Option B: API Testing Focus**

**Application:** Choose a public API (e.g., JSONPlaceholder, ReqRes, GitHub API)

**Deliverables:**

1. Manual test cases for API endpoints (authentication, CRUD operations, error handling)
2. Automated API test suite (10+ tests)
3. MCP server exposing test results
4. CI/CD pipeline for API tests
5. Documentation

---

### **Option C: Mobile App Testing**

**Application:** Use a mobile app from your organization or public demo app

**Deliverables:**

1. Manual test cases for mobile-specific scenarios
2. Automated tests using Appium or similar
3. Device farm integration
4. MCP integration
5. Documentation

---

## 🏗️ Project Structure (Required)

```
capstone-qa-pipeline/
│
├── README.md                          # Setup & overview
├── docs/
│   ├── test-plan.md                  # Manual testing documentation
│   ├── architecture.md               # System architecture
│   ├── claude-prompts.md             # Prompts library used
│   └── lessons-learned.md            # Reflections
│
├── tests/
│   ├── manual/
│   │   ├── test-cases.md             # Structured test cases
│   │   ├── exploratory-notes.md      # Session notes
│   │   └── bug-reports.md            # Sample bugs
│   │
│   ├── automation/
│   │   ├── smoke/                    # Smoke test suite
│   │   │   └── *.spec.ts
│   │   ├── regression/               # Regression suite
│   │   │   └── *.spec.ts
│   │   └── api/                      # API tests (if applicable)
│   │       └── *.spec.ts
│   │
│   └── config/
│       └── playwright.config.ts       # Test configuration
│
├── pages/                             # Page Object Model
│   ├── BasePage.ts
│   ├── HomePage.ts
│   ├── ProductPage.ts
│   └── CheckoutPage.ts
│
├── mcp-servers/                       # MCP integration
│   ├── test-metrics-server.js         # Custom MCP server
│   └── github-integration.js          # GitHub MCP setup
│
├── .github/
│   └── workflows/
│       └── test-automation.yml        # CI/CD pipeline
│
├── agentic-workflows/
│   └── pr-validation-agent.md         # Agentic AI documentation
│
├── test-results/                      # Test execution artifacts
│   └── .gitkeep
│
├── package.json                       # Dependencies
└── .gitignore
```

---

## 📊 Evaluation Criteria (100 Points Total)

### **1. Completeness (25 points)**
- [ ] All required deliverables present (15 pts)
- [ ] Project structure follows template (5 pts)
- [ ] Documentation complete and clear (5 pts)

### **2. Technical Quality (30 points)**
- [ ] Code quality (clean, readable, maintainable) (10 pts)
- [ ] POM implementation correct (5 pts)
- [ ] Tests are stable and repeatable (10 pts)
- [ ] Configuration and setup proper (5 pts)

### **3. AI Utilization (25 points)**
- [ ] Effective use of Claude for test generation (10 pts)
- [ ] Claude prompts documented and reusable (5 pts)
- [ ] MCP integration functional (5 pts)
- [ ] Agentic workflow demonstrates autonomy (5 pts)

### **4. Innovation & Creativity (10 points)**
- [ ] Creative test scenarios (3 pts)
- [ ] Unique AI workflow implementation (4 pts)
- [ ] Goes beyond requirements (3 pts)

### **5. Presentation (10 points)**
- [ ] Clear demo of working system (5 pts)
- [ ] Explains challenges and solutions (3 pts)
- [ ] Time management (within 10 min) (2 pts)

---

## 🚀 Getting Started Guide

### **Step 1: Project Setup (30 minutes)**

**Use Claude:**
```
I'm starting the capstone project for AI-Augmented QA training.

Project: E-commerce test automation for demo.opencart.com

Help me:
1. Create initial project structure (folders and files)
2. Generate package.json with required dependencies
3. Create basic playwright.config.ts
4. Write initial README.md with setup instructions

Provide complete file contents I can copy-paste.
```

---

### **Step 2: Manual Testing (45 minutes)**

**Use Claude:**
```
Create comprehensive manual test documentation for e-commerce checkout flow.

Features to test:
- Product search
- Add to cart
- Checkout process
- Order confirmation

Generate:
1. Test plan (scope, approach, schedule, resources)
2. 20 test cases using:
   - Equivalence Partitioning (5 cases)
   - Boundary Value Analysis (5 cases)
   - Decision Tables (5 cases)
   - Exploratory scenarios (5 cases)
3. 3 sample bug reports (hypothetical issues)
4. Exploratory testing session template

Format all in markdown with tables.
```

---

### **Step 3: Automation - POM Setup (30 minutes)**

**Use Claude:**
```
Design Page Object Model for demo.opencart.com with these pages:

1. Home Page (search, navigation, cart)
2. Product List Page (filters, sorting, products)
3. Product Detail Page (add to cart, quantity)
4. Cart Page (update, remove, checkout)
5. Checkout Page (billing, payment, confirm)

Generate:
- BasePage class with common methods
- Each page class with locators and methods
- TypeScript with Playwright
- Include JSDoc comments

Provide complete code for all classes.
```

---

### **Step 4: Write Automated Tests (60 minutes)**

**Smoke Tests (20 min):**
```
Generate 5 Playwright smoke tests for e-commerce:

1. Home page loads successfully
2. Search functionality works
3. Product can be added to cart
4. Cart page accessible
5. Checkout page loads

Use the POM classes I created. Each test should:
- Be independent
- Take < 30 seconds
- Cover critical path only
- Include proper assertions

Tag with @smoke
```

**Regression Tests (40 min):**
```
Generate 10 comprehensive Playwright regression tests:

1. Complete purchase flow (guest checkout)
2. Product filtering by category
3. Product sorting (price, name)
4. Cart quantity update
5. Remove item from cart
6. Apply coupon code (if available)
7. Create account checkout flow
8. Invalid payment handling
9. Out of stock product
10. Back button navigation during checkout

Use POM, include element waits, tag with @regression
```

---

### **Step 5: MCP Integration (45 minutes)**

**Option 1: GitHub Integration**
```
Help me set up GitHub MCP integration:

1. Configure MCP server for GitHub in VS Code
2. Create automated workflow:
   - When commit pushed → trigger test suite
   - Analyze changed files → determine which tests to run
   - Post test results as commit comment

Provide:
- VS Code configuration
- GitHub Actions workflow YAML
- Claude prompts to use MCP

Repository: [YOUR_REPO_URL]
```

**Option 2: Custom Test Metrics Server**
```
Create a simple MCP server that tracks test metrics:

Features:
- Store test results (pass/fail, duration, timestamp)
- Retrieve metrics by suite name and date
- Calculate pass rate trends
- Identify flaky tests

Provide:
- Node.js server code
- API endpoints documentation
- Claude integration prompts
- Sample test data JSON

Port: 3001
```

---

### **Step 6: Agentic Workflow (30 minutes)**

**Design Document:**
```
Design an autonomous QA agent workflow:

Scenario: Pull Request created in GitHub

Agent should:
1. Detect PR creation (GitHub webhook or polling)
2. Analyze changed files
3. Determine test scope (which suites to run)
4. Execute tests automatically
5. Analyze results
6. Post comment on PR with:
   - Test summary (X passed, Y failed)
   - Links to detailed reports
   - Recommendation (Approve/Request Changes)

Provide:
- Workflow diagram (Mermaid syntax)
- Step-by-step agent logic
- Claude prompts for each step
- Implementation approach (tools/services needed)

I want this as documentation (not full code - just design).
```

---

### **Step 7: CI/CD Setup (30 minutes)**

**GitHub Actions:**
```
Create GitHub Actions workflow for my test suite:

Requirements:
- Trigger: on push to main, PRs, and nightly schedule
- Jobs:
  - Smoke tests (run on every commit, < 10 min)
  - Regression tests (run nightly, < 60 min)
- Generate HTML report
- Upload test results as artifacts
- Send Slack notification on failure (optional)

Use:
- Ubuntu runner
- Node 18
- Playwright
- Parallel execution where possible

Provide complete .github/workflows/test-automation.yml
```

---

### **Step 8: Documentation (30 minutes)**

**README.md:**
```
Generate a professional README for my QA automation project:

Project: AI-Powered E-Commerce Test Suite

Include:
- Project overview
- Features
- Prerequisites (with versions)
- Installation steps
- Running tests (commands for smoke, regression, specific tests)
- Project structure explanation
- CI/CD setup
- MCP integration guide
- Contributing guidelines
- License

Make it visually appealing with:
- Badges (test status, coverage)
- Code blocks
- Tables where appropriate
- Emojis for sections
```

**Architecture Diagram:**
```
Create architecture diagram in Mermaid syntax showing:

Components:
- VS Code with Claude Code
- GitHub repository
- MCP Servers (GitHub, Test Metrics)
- CI/CD pipeline (GitHub Actions)
- Test execution environment
- Reporting system

Show data flow:
1. Developer commits code
2. CI/CD triggered
3. Tests executed
4. MCP servers collect metrics
5. Results posted to GitHub
6. Claude analyzes results

Make it professional and clear.
```

---

## 🎤 Presentation Guidelines (10 minutes)

### **Structure:**

**1. Introduction (1 minute)**
- Your name and team
- Project choice (e-commerce/API/mobile)
- High-level overview

**2. Demo (5 minutes)**
- **Live**: Run smoke test suite (show execution)
- **Show**: Test report/results
- **Demonstrate**: One MCP integration feature
- **Explain**: Agentic workflow design

**3. Technical Deep Dive (2 minutes)**
- Show POM structure (code walkthrough)
- Highlight one interesting test case
- Explain CI/CD setup

**4. AI Utilization (1 minute)**
- How Claude was used
- Most effective prompts
- Time saved (estimate)

**5. Challenges & Learnings (1 minute)**
- Biggest challenge faced
- How you solved it
- Key learning

---

### **Demo Tips:**

✅ **DO:**
- Test your demo beforehand
- Have backup screenshots/videos
- Explain while showing
- Highlight Claude's role
- Show working features

❌ **DON'T:**
- Wing it (practice!)
- Show broken features
- Spend time debugging live
- Read documentation verbatim
- Go over time limit

---

## 🏆 Bonus Points Opportunities

**+5 points** for each:
- [ ] Implement parallel test execution
- [ ] Add visual regression testing
- [ ] Create custom test reporter
- [ ] Implement retry logic for flaky tests
- [ ] Add test data generation script
- [ ] Create Docker containerization
- [ ] Build dashboard for test metrics
- [ ] Implement AI-powered bug triaging

**(Max +15 bonus points)**

---

## 📅 Project Timeline

### **During Training (Day 2 PM):**
- **14:00-15:00:** Project setup & manual testing
- **15:00-16:00:** Automation tests (POM + smoke tests)
- **16:00-17:00:** Regression tests + MCP integration
- **17:00-18:00:** CI/CD + documentation

### **Take-Home (Optional):**
- Refine and polish
- Add bonus features
- Prepare presentation
- Practice demo

### **Day 3 (if applicable) or Follow-up:**
- **09:00-12:00:** Presentations (10 min each + 2 min Q&A)
- **12:00-13:00:** Feedback & certification

---

## 📝 Submission Requirements

**Submit via:**
- GitHub repository (public or provide access)
- Include all files in proper structure
- Ensure README has clear setup instructions
- Tag trainer in repository

**Submission Checklist:**
- [ ] All code committed to GitHub
- [ ] README complete with setup steps
- [ ] At least one CI/CD workflow run successful
- [ ] Documentation complete (all markdown files)
- [ ] Presentation slides/notes prepared
- [ ] Demo tested and working

---

## 🆘 Getting Help

**During Project Work:**
- Use Claude extensively (that's the point!)
- Ask trainer for clarification (not solutions)
- Collaborate with peers (but submit individual work)
- Refer to training materials

**Stuck? Use this Claude prompt:**
```
I'm working on the AI-Augmented QA capstone project. I'm stuck on [SPECIFIC ISSUE].

Current situation: [DESCRIBE WHERE YOU ARE]
What I tried: [WHAT YOU ATTEMPTED]
Error (if any): [PASTE ERROR]

Help me:
1. Understand the problem
2. Provide solution approach (not complete code)
3. Suggest next steps
4. Alternative approaches if this is blocked

Context: [E-COMMERCE/API/MOBILE] testing project
```

---

## 🌟 Success Stories Examples

**Example 1: E-Commerce Suite**
- 25 manual test cases
- 15 automated tests (8 smoke, 7 regression)
- GitHub Actions CI/CD
- Custom test metrics MCP server
- Agentic PR validation workflow
- **Result:** 95/100 + 10 bonus points

**Example 2: API Testing Focus**
- Comprehensive API test suite (20 tests)
- Python + Requests library
- JIRA integration via MCP
- Automated bug filing workflow
- Performance testing included
- **Result:** 92/100 + 5 bonus points

---

## 🎓 Learning Objectives Met

By completing this project, you will have demonstrated:

✓ **Module 1 Skills:** Manual test case design, bug reporting, exploratory testing
✓ **Module 2 Skills:** Test automation, POM, framework design
✓ **Module 3 Skills:** MCP integration, tool connectivity
✓ **Module 4 Skills:** Agentic AI workflows, autonomous testing
✓ **Bonus Skills:** CI/CD, version control, documentation, presentation

---

## 💡 Pro Tips

1. **Start Simple:** Get basic tests working first, then enhance
2. **Commit Often:** Small, frequent commits with clear messages
3. **Document As You Go:** Don't leave docs for last
4. **Test Your Tests:** Ensure tests actually catch bugs
5. **Use Claude Wisely:** Review all generated code critically
6. **Time Management:** Don't spend 3 hours on one test
7. **Ask for Help Early:** Don't struggle alone for hours
8. **Make It Your Own:** Add personal touches, creativity

---

**Capstone Project Guide Complete!**

This is your opportunity to showcase everything you learned. 

**Remember:** The journey matters more than perfection. We want to see your problem-solving process, how you use AI, and your growth as an AI-augmented QA engineer.

**Good luck! 🚀**

---

**Questions?** Ask your trainer or use Claude\!
