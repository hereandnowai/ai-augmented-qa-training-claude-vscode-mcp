# Module 1 Prompts Library

## Production-Ready Claude Code Prompts for Manual Testing

**Purpose:** Copy-paste ready prompts optimized for QA workflows.  
**Organization:** Categorized by testing activity with beginner → advanced progression.

---

## 📚 How to Use This Library

### Prompt Structure Best Practices

✅ **Good Prompt Anatomy:**
```
[ROLE CONTEXT] + [SPECIFIC TASK] + [REQUIREMENTS/CONSTRAINTS] + [DESIRED FORMAT]
```

**Example:**
```
Act as a senior QA engineer specialized in e-commerce.

Generate boundary value test cases for a shopping cart quantity field.

Constraints:
- Minimum: 1 item
- Maximum: 99 items
- Integer values only

Format as a markdown table with columns: Test ID, Input, Expected Result, Notes
```

### Customization Tips

- Replace `[YOUR_FEATURE]` with your actual feature name
- Replace `[YOUR_REQUIREMENTS]` with specific requirements
- Adjust model based on complexity:
  - **Sonnet:** Fast, majority of tasks
  - **Opus:** Complex analysis, deep reasoning

---

## 🧪 Category 1: Test Case Generation

### Prompt 1.1: Basic Test Case Generation

```
I need test cases for [YOUR_FEATURE].

Requirements:
[LIST YOUR REQUIREMENTS]

Generate comprehensive test cases including:
1. Positive test scenarios
2. Negative test scenarios
3. Edge cases

Format as a table with: Test ID | Description | Pre-conditions | Steps | Expected Result
```

**Use When:** Starting test case creation from scratch  
**Model:** Sonnet  
**Output:** Structured test case table

---

### Prompt 1.2: Equivalence Partitioning

```
Apply Equivalence Partitioning technique to test [YOUR_FEATURE].

Requirements:
[LIST REQUIREMENTS WITH VALID/INVALID CONDITIONS]

Generate:
1. List of all equivalence classes (valid and invalid)
2. Representative values for each class
3. Test cases for each class
4. Rationale for class boundaries

Present as:
- Section 1: Equivalence Classes (table)
- Section 2: Test Cases (detailed table with Test ID, Class, Input, Expected Output)
```

**Use When:** Dealing with input fields, dropdowns, categories  
**Model:** Sonnet  
**Example Use Case:** Age validation, dropdown selections, file types

---

### Prompt 1.3: Boundary Value Analysis

```
Perform Boundary Value Analysis for [YOUR_FEATURE].

Boundaries:
- [Boundary 1]: min = X, max = Y
- [Boundary 2]: min = A, max = B
- [Add more as needed]

For each boundary, generate test cases for:
- Just below minimum (invalid)
- Minimum boundary (valid)
- Just above minimum (valid)
- Just below maximum (valid)
- Maximum boundary (valid)
- Just above maximum (invalid)

Include edge cases: empty, null, zero, negative values.

Format as markdown table: Test ID | Boundary | Test Type | Input | Expected Result | Priority
```

**Use When:** Numeric inputs, date ranges, length constraints  
**Model:** Sonnet  
**Example Use Case:** Password length, quantity fields, dates

---

### Prompt 1.4: Multi-Dimensional BVA

```
Perform two-dimensional Boundary Value Analysis:

Dimension 1: [FIELD 1] - range [MIN to MAX]
Dimension 2: [FIELD 2] - range [MIN to MAX]

Generate test cases covering:
1. Corners (both at boundaries simultaneously)
2. Edges (one at boundary, one nominal)
3. Center point (both nominal)

Calculate expected results for each combination.

Format with clear labeling of which dimension is being tested.
```

**Use When:** Multiple related numeric inputs  
**Model:** Sonnet or Opus (if complex calculations)  
**Example Use Case:** Width x Height, Price range x Quantity, Start date x End date

---

### Prompt 1.5: Decision Table Testing

```
Create a decision table for [YOUR_FEATURE] business logic.

Conditions:
1. [Condition 1]: [Possible values]
2. [Condition 2]: [Possible values]
3. [Condition 3]: [Possible values]
[Add more conditions]

Actions/Outcomes:
- [Action 1]
- [Action 2]
- [Action 3]

Generate:
1. Complete decision table with all rule combinations
2. Identify any redundant or conflicting rules
3. Test cases for each unique rule
4. Suggest rules to prioritize if exhaustive testing isn't feasible

Use Y/N for conditions, X for actions.
```

**Use When:** Complex conditional logic, multiple if/else statements  
**Model:** Opus (handles complexity better)  
**Example Use Case:** Discount calculations, access permissions, loan approvals

---

### Prompt 1.6: State Transition Testing

```
Design state transition test cases for [YOUR_FEATURE].

States:
- [State 1]
- [State 2]
- [State 3]
[List all states]

Valid Transitions:
- [State A] → [State B] via [Action X]
- [State B] → [State C] via [Action Y]
[List all valid transitions]

Generate:
1. State transition diagram (in Mermaid syntax)
2. Test cases for all valid transitions
3. Test cases for invalid transitions (should be rejected)
4. Test cases for edge scenarios (e.g., rapid state changes)

Format with clear indication of Start State, Action, Expected End State.
```

**Use When:** Features with distinct states (order status, user roles, workflows)  
**Model:** Opus  
**Example Use Case:** Order lifecycle, user registration flow, document approval

---

### Prompt 1.7: Pairwise Testing

```
Apply pairwise (all-pairs) testing to reduce test combinations for [YOUR_FEATURE].

Parameters:
- [Parameter 1]: [Value1, Value2, Value3]
- [Parameter 2]: [ValueA, ValueB]
- [Parameter 3]: [ValueX, ValueY, ValueZ]
[Add more parameters]

Full combinatorial testing would require [X] combinations.

Generate:
1. Optimal pairwise test set (minimized combinations)
2. Coverage analysis (which pairs are tested)
3. Justification for the reduction
4. Test cases in table format

Goal: Achieve 100% pairwise coverage with minimal test cases.
```

**Use When:** Many parameters with multiple values each  
**Model:** Opus  
**Example Use Case:** Cross-browser testing, configuration testing, multi-variable forms

---

## 🐛 Category 2: Bug Report Creation & Analysis

### Prompt 2.1: Bug Report Template Generation

```
Create a comprehensive bug report template for:

Bug summary: [BRIEF DESCRIPTION]

Context:
- Application: [YOUR APP]
- Feature: [FEATURE NAME]
- Environment: [ENV DETAILS IF KNOWN]

Generate professional bug report with:
1. Title (clear, searchable, severity-indicating)
2. Description (detailed but concise)
3. Steps to Reproduce (numbered, specific)
4. Expected vs Actual Result
5. Environment Details (OS, browser, version, etc.)
6. Severity: [Critical/Major/Minor/Trivial] with justification
7. Priority: [P0/P1/P2/P3] with justification
8. Affected Components (hypothesis)
9. Suggested Assignee (team/person)
10. Related Issues (if any patterns noticed)
11. Screenshots/Logs placeholder
12. Workaround (if any)

Format for JIRA/Azure DevOps/GitHub Issues.
```

**Use When:** Creating detailed bug reports from vague descriptions  
**Model:** Sonnet  
**Output:** Professional, structured bug report

---

### Prompt 2.2: Vague Bug Enhancement

```
I received this vague bug report:

"[PASTE VAGUE BUG REPORT HERE]"

This lacks critical information for debugging. Help me:

1. Identify missing information (specific questions to ask reporter)
2. List assumptions I'd need to make (and why they're risky)
3. Create hypotheses for root cause (3-5 possible causes ranked by likelihood)
4. Draft email/message to send back to reporter requesting details
5. Create enhanced bug report template with placeholders for missing info
6. Suggest temporary workarounds to test

Context: [YOUR APPLICATION CONTEXT]
```

**Use When:** Dealing with incomplete bug reports  
**Model:** Sonnet  
**Output:** Questions, hypotheses, enhanced template

---

### Prompt 2.3: Log/Stack Trace Analysis

```
Analyze this error log/stack trace:

```
[PASTE LOG HERE]
```

Provide detailed analysis:

1. **Timeline of Events:** Step-by-step what happened
2. **Root Cause:** Most likely reason for failure (with confidence level)
3. **Cascading Effects:** What failed because something else failed
4. **Affected Components:** List components involved
5. **Severity Assessment:** Impact on users and system
6. **Immediate Fix:** Quick mitigation steps
7. **Long-term Fix:** Proper solution to prevent recurrence
8. **Regression Test Cases:** Tests to ensure this doesn't happen again
9. **Monitoring:** What metrics/alerts should be added
10. **Questions for Developers:** Specific questions to ask dev team

Context: [YOUR APPLICATION]
```

**Use When:** Debugging from logs, understanding failures  
**Model:** Opus (complex analysis)  
**Output:** Comprehensive root cause analysis

---

### Prompt 2.4: Bug Triage and Prioritization

```
Triage these bugs and provide prioritization:

Bug 1: [DESCRIPTION]
Bug 2: [DESCRIPTION]
Bug 3: [DESCRIPTION]
[Add more bugs]

For each bug, assess:
1. Severity (Critical/Major/Minor/Trivial)
2. Priority (P0-P3)
3. User Impact (how many users affected, how severely)
4. Business Impact (revenue, reputation, legal)
5. Complexity to Fix (estimation: hours/days/weeks)
6. Risk if Not Fixed
7. Recommended Assignment (Frontend/Backend/DevOps/etc.)

Then provide:
- Ranked priority list (which to fix first)
- Rationale for ranking
- Suggested sprint planning (which sprint should address each)
- Dependencies between bugs (if any)

Context:
- Application: [YOUR APP]
- Current sprint capacity: [X hours/story points]
- Upcoming release: [DATE]
```

**Use When:** Managing multiple bugs, sprint planning  
**Model:** Opus  
**Output:** Prioritized bug list with justifications

---

### Prompt 2.5: Regression Scope Identification

```
A bug was fixed in:
Component: [COMPONENT NAME]
Change Description: [WHAT WAS FIXED]

Identify regression testing scope:

1. **Direct Impact:** What specifically changed
2. **Ripple Effects:** Other features that might be affected
3. **Integration Points:** APIs, databases, services that interact with this component
4. **Test Suites to Re-run:** Specific test categories
5. **Edge Cases:** Scenarios that might break due to this fix
6. **Data Concerns:** Any data migration or cleanup needed
7. **Cross-Platform:** Web/mobile/API consistency checks
8. **Performance Impact:** Could this change affect performance
9. **Backward Compatibility:** Will old clients break
10. **Monitoring Post-Deployment:** What to watch for

Provide:
- Must-test scenarios (critical path)
- Should-test scenarios (recommended)
- Nice-to-test scenarios (if time permits)
- Defer to production monitoring (acceptable risk)

Application context: [YOUR APP ARCHITECTURE]
```

**Use When:** Planning regression testing after a bug fix  
**Model:** Opus  
**Output:** Comprehensive regression test plan

---

## 🔍 Category 3: Exploratory Testing

### Prompt 3.1: Exploratory Session Charter

```
Create a structured exploratory testing session plan:

Feature: [YOUR FEATURE]
Duration: [X minutes]
Testing Goal: [What are you trying to discover/validate]

Known Requirements:
[LIST REQUIREMENTS]

Provide:
1. **Charter:** Clear 2-3 sentence goal for this session
2. **Time Allocation:** Break [X] minutes into focused exploration blocks
3. **Areas to Explore:** 5-7 specific areas with time estimates
4. **Test Ideas:** 15-20 specific scenarios (mix obvious and creative)
5. **Edge Cases:** Unusual scenarios to try
6. **Things to Observe:** What to look for during testing
7. **Note-Taking Template:** Structure for documenting findings
8. **Success Criteria:** What makes this session successful

Focus: [Choose: Security / Performance / UX / Integration / All-around]
```

**Use When:** Planning exploratory testing sessions  
**Model:** Sonnet  
**Output:** Structured session plan

---

### Prompt 3.2: Creative Test Scenario Generation

```
Generate creative, non-obvious test scenarios for [YOUR FEATURE].

Standard functionality: [DESCRIBE NORMAL USE]

Provide 25 test scenarios organized by creativity level:

**Tier 1- Standard (5 scenarios):** Expected test cases
**Tier 2 - Edge Cases (5 scenarios):** Boundary and unusual values
**Tier 3 - Integration (5 scenarios):** How it interacts with other features
**Tier 4 - Adversarial (5 scenarios):** User trying to break/abuse feature
**Tier 5 - Bizarre (5 scenarios):** Wildly creative, unlikely but possible scenarios

For each scenario:
- Description
- Expected behavior (or flag if undefined)
- Why this is worth testing
- Likelihood of occurrence

Think like:
- A power user
- A confused beginner
- A malicious actor
- An impatient user
- An accessibility-dependent user
```

**Use When:** Need inspiration for test scenarios  
**Model:** Opus (creativity benefits from larger model)  
**Output:** 25 diverse test ideas

---

### Prompt 3.3: Session-Based Test Notes Template

```
Create a note-taking template for exploratory testing of [YOUR FEATURE].

The template should capture:
1. Session metadata (tester, date, duration, build version)
2. Charter (goal)
3. Time-stamped observations (easy to fill during testing)
4. Issue log (bugs found)
5. Questions raised
6. Coverage areas (what was tested)
7. Areas not covered (parking lot)
8. Risks identified
9. Follow-up actions needed
10. Session summary

Make it:
- Quick to fill out during active testing
- Structured for easy review later
- Compatible with convertingto JIRA issues

Provide in markdown format with clear sections.
```

**Use When:** Before starting exploratory testing  
**Model:** Sonnet  
**Output:** Copy-paste note template

---

### Prompt 3.4: Risk-Based Exploration Strategy

```
I have limited time to explore [YOUR FEATURE] before release.

Time available: [X hours]
Feature complexity: [Simple/Medium/Complex]
Risk level: [Low/Medium/High/Critical]

Known concerns:
[LIST ANY KNOWN ISSUES OR CONCERNS]

Create a risk-based exploration strategy:

1. **Risk Assessment:** Identify top 5 risks with likelihood and impact
2. **Must-Explore Areas:** Critical paths that MUST be tested
3. **Time Allocation:** How to split [X] hours based on risk
4. **Test Heuristics:** Which testing heuristics apply (SFDPOT, FEW HICCUPS, etc.)
5. **Quick Smoke Tests:** 5-minute sanity checks
6. **Deep Dive Areas:** Where to spend most time
7. **Defer Decisions:** What's acceptable to skip given time constraint
8. **Fallback Plan:** If critical issues found, what's the mitigation

Prioritize based on:
- User impact
- Business value
- Technical risk
- Time to test vs time to fix
```

**Use When:** Limited time, need strategic focus  
**Model:** Opus  
**Output:** Risk-prioritized test strategy

---

## 📊 Category 4: Test Strategy & Planning

### Prompt 4.1: Risk-Based Test Plan

```
Create a risk-based test plan for [YOUR FEATURE/RELEASE].

Context:
- Release date: [DATE]
- Time available for testing: [X days/hours]
- Team size: [X testers]
- Known constraints: [LIST CONSTRAINTS]

Feature details:
[DESCRIBE FEATURE]

Risk factors:
- [Factor 1: e.g., "Payment processing involved"]
- [Factor 2: e.g., "New third-party integration"]
- [Factor 3]

Generate:
1. **Risk Matrix:** List risks with Probability (High/Med/Low) and Impact (High/Med/Low)
2. **Test Prioritization:** What to test first, second, etc.
3. **Time Allocation:** How to distribute [X] hours across risk areas
4. **Must-Test Scenarios:** Non-negotiable tests
5. **Should-Test Scenarios:** Important but not critical
6. **Nice-to-Test Scenarios:** If time permits
7. **Defer to Production Monitoring:** Acceptable risks to monitor post-launch
8. **Entry Criteria:** When testing can start
9. **Exit Criteria:** When testing is "done enough"
10. **Rollback Triggers:** What findings would delay release

Deliverable: Actionable test plan for [X] hour time box.
```

**Use When:** Planning testing for releases, features, sprints  
**Model:** Opus  
**Output:** Comprehensive risk-based test plan

---

### Prompt 4.2: Test Coverage Analysis

```
Analyze test coverage for [YOUR FEATURE].

Existing test cases: [NUMBER] covering:
[LIST TEST AREAS/SCENARIOS]

Feature requirements:
[LIST ALL REQUIREMENTS]

Identify:
1. **Coverage Gaps:** Requirements not covered by tests
2. **Over-Tested Areas:** Redundant test cases
3. **Missing Edge Cases:** Scenarios not considered
4. **Negative Testing:** What negative tests are missing
5. **Non-Functional Testing:** Performance, security, usability gaps
6. **Integration Testing:** Points where this feature interacts with others
7. **Data Testing:** Various data scenarios to consider
8. **Error Handling:** Error scenarios not tested

Provide:
- Coverage percentage estimate (with methodology)
- Prioritized list of tests to add
- Tests that can be removed/consolidated
- Risk assessment of current coverage level
```

**Use When:** Reviewing existing test suite, finding gaps  
**Model:** Opus  
**Output:** Coverage analysis with recommendations

---

### Prompt 4.3: Test Data Strategy

```
Design test data strategy for [YOUR FEATURE].

Data requirements:
- [Data type 1]: [Requirements/constraints]
- [Data type 2]: [Requirements/constraints]
[Add more]

Generate:
1. **Data Categories:** Types of test data needed (valid, invalid, edge cases, etc.)
2. **Volume Requirements:** How much data per category
3. **Data Generation Approach:** Manual, automated script, synthetic data tools
4. **Sample Data Sets:** Provide 10-15 realistic examples for each category
5. **Data Setup Script:** SQL/code to create test data
6. **Data Reset Strategy:** How to reset between test runs
7. **Data Privacy:** Considerations for production-like data (PII, GDPR, etc.)
8. **Special Scenarios:** Data covering edge cases, error conditions, etc.

Format:
- Category tables with fields and sample values
- Scripts in appropriate language (SQL, JSON, CSV, etc.)
```

**Use When:** Setting up test data, test environment  
**Model:** Sonnet  
**Output:** Complete test data strategy with samples

---

## 🔐 Category 5: Security & Compliance Testing

### Prompt 5.1: Security Test Cases

```
Generate security-focused test cases for [YOUR FEATURE].

Feature description: [BRIEF DESCRIPTION]
User inputs: [LIST INPUT FIELDS]
Data handling: [HOW DATA IS PROCESSED/STORED]

Generate test cases for:
1. **Input Validation:**
   - SQL Injection attempts
   - XSS (Cross-Site Scripting)
   - Command Injection
   - LDAP Injection
   - XML Injection

2. **Authentication & Authorization:**
   - Access control bypasses
   - Session management
   - Password security
   - Token handling

3. **Data Protection:**
   - Sensitive data exposure
   - Insecure data transmission
   - Inadequate encryption

4. **Business Logic:**
   - Parameter tampering
   - Forced browsing
   - Race conditions

5. **Configuration:**
   - Security headers
   - CORS policy
   - Error handling (info leakage)

For each test:
- Test ID
- Attack type
- Test payload/steps
- Expected secure behavior
- Risk if vulnerability present

Reference: OWASP Top 10
```

**Use When:** Security testing, penetration test prep  
**Model:** Opus  
**Output:** Security test suite

---

### Prompt 5.2: GDPR/Privacy Compliance Checklist

```
Create a GDPR/privacy compliance testing checklist for [YOUR FEATURE].

Data collected:
- [Data field 1]
- [Data field 2]
[List all personal data collected/processed]

Generate checklist covering:
1. **Consent:** Is explicit consent obtained for data collection?
2. **Purpose Limitation:** Is data used only for stated purpose?
3. **Data Minimization:** Collecting only necessary data?
4. **Accuracy:** Can users update their data?
5. **Storage Limitation:** Is there data retention policy?
6. **Security:** Adequate protection measures?
7. **Right to Access:** Can users export their data?
8. **Right to Deletion:** Can users delete their account/data?
9. **Right to Portability:** Data in machine-readable format?
10. **Breach Notification:** Is there incident response plan?
11. **Third-Party Sharing:** Are data processors compliant?
12. **Cookie Consent:** Proper cookie banner and settings?

For each point:
- [ ] Checkbox for test status
- How to test (specific steps)
- Expected compliant behavior
- Risk level if non-compliant
- Regulatory reference

Applicable regulation: [GDPR / CCPA / HIPAA / etc.]
```

**Use When:** Compliance audits, privacy features  
**Model:** Opus  
**Output:** Compliance testing checklist

---

## 🎨 Category 6: UX & Accessibility Testing

### Prompt 6.1: Usability Test Scenarios

```
Design usability test scenarios for [YOUR FEATURE].

Target users:
- [User persona 1]: [Brief description]
- [User persona 2]: [Brief description]

Generate 10 task-based scenarios:
1. **Task Description:** What user needs to accomplish
2. **Starting Point:** Where user begins
3. **Success Criteria:** How to measure completion
4. **Expected Time:** How long it should take
5. **Pain Points to Watch:** Common areas of confusion
6. **UX Metrics:** What to measure (task completion rate, time on task, errors, satisfaction)

Focus on:
- First-time user experience
- Common tasks (80% use cases)
- Recovery from errors
- Mobile vs desktop differences

Include:
- Happy path scenarios
- Scenarios with obstacles (errors, edge cases)
- Accessibility scenarios (keyboard-only, screen reader)
```

**Use When:** UX testing, user research  
**Model:** Sonnet  
**Output:** Task-based test scenarios

---

### Prompt 6.2: WCAG 2.1 Accessibility Checklist

```
Create WCAG 2.1 Level AA accessibility checklist for [YOUR FEATURE/PAGE].

Elements present:
- [Forms / Buttons / Images / Videos / etc.]

Generate comprehensive checklist organized by WCAG principles:

**1. Perceivable:**
- [ ] Alt text for images
- [ ] Captions for videos
- [ ] Color contrast ratio ≥ 4.5:1
- [ ] Text resizable to 200%
- [ ] Content reordering at 320px width
- [Add more based on elements]

**2. Operable:**
- [ ] Keyboard accessible (all functions)
- [ ] No keyboard traps
- [ ] Skip navigation link
- [ ] Page titled descriptively
- [ ] Focus order logical
- [ ] Focus indicator visible
- [ ] No timing issues
- [Add more]

**3. Understandable:**
- [ ] Language of page set
- [ ] Consistent navigation
- [ ] Form labels present
- [ ] Error identification clear
- [ ] Error suggestions provided
- [Add more]

**4. Robust:**
- [ ] Valid HTML
- [ ] ARIA attributes correct
- [ ] Name, role, value for custom components
- [Add more]

For each item:
- How to test (manual or tool)
- Pass/fail criteria
- Severity if fails (Critical/Major/Minor)
- Reference: [WCAG criterion number]
```

**Use When:** Accessibility audits, compliance testing  
**Model:** Opus  
**Output:** Complete WCAG checklist

---

## 🧩 Category 7: Integration & API Testing

### Prompt 7.1: API Test Case Generation

```
Generate API test cases for:

Endpoint: [METHOD] /api/v1/[endpoint]

Request:
- Headers: [LIST]
- Body parameters: [LIST WITH TYPES]
- Query parameters: [LIST]

Response:
- Success: [STATUS CODE] with [RESPONSE STRUCTURE]
- Error cases: [LIST ERROR CODES]

Authentication: [TYPE]

Generate test cases for:
1. **Happy Path:** Valid request with expected response
2. **Field Validation:** Each field (missing, wrong type, invalid format, boundary values)
3. **Authentication:** Missing token, expired token, invalid token, wrong permissions
4. **HTTP Methods:** Verify only correct method works (e.g., POST works, GET returns 405)
5. **Status Codes:** All possible response codes
6. **Response Validation:** Schema, data types, required fields
7. **Performance:** Response time thresholds
8. **Idempotency:** Same request multiple times (for PUT/DELETE)
9. **Rate Limiting:** Exceed rate limits
10. **Error Messages:** Validate error response structure

Format:
Table with columns: Test ID | Scenario | Request | Expected Status | Expected Response | Notes

Also provide:
- Sample cURL commands for manual testing
- Postman/REST Client examples
```

**Use When:** API testing, integration testing  
**Model:** Sonnet  
**Output:** Comprehensive API test cases with examples

---

### Prompt 7.2: Integration Points Analysis

```
Analyze integration testing requirements for [YOUR FEATURE].

Integrations:
- [System 1]: [How they integrate]
- [System 2]: [How they integrate]
[List all integration points]

For each integration, identify:
1. **Data Flow:** What data goes where
2. **Failure Scenarios:** What if integrated system is down/slow/returns error
3. **Data Contract:** Expected request/response structure
4. **Timeout Handling:** What happens on timeout
5. **Retry Logic:** Is there retry? Exponential backoff?
6. **Logging:** What's logged for debugging
7. **Fallback Behavior:** Graceful degradation if integration fails

Generate test cases:
- Happy path integration tests
- Each failure scenario
- Performance tests (slow responses)
- Data validation (malformed responses)
- Versioning (backward compatibility)

Format as integration test suite with setup requirements and expected behaviors.
```

**Use When:** Testing features with external dependencies  
**Model:** Opus  
**Output:** Integration test strategy

---

## ⚡ Category 8: Performance & Load Testing

### Prompt 8.1: Performance Test Scenarios

```
Design performance test scenarios for [YOUR FEATURE].

Expected usage:
- Concurrent users: [PEAK NUMBER]
- Requests per second: [ESTIMATE]
- Data volume: [SIZE]

Performance requirements:
- Response time: [X seconds]
- Throughput: [Y requests/second]
- Error rate: [< Z%]

Generate:
1. **Load Test Scenarios:**
   - Normal load (average usage)
   - Peak load (maximum expected)
   
2. **Stress Test Scenarios:**
   - Beyond peak (find breaking point)
   
3. **Spike Test Scenarios:**
   - Sudden traffic surge
   
4. **Endurance Test Scenarios:**
   - Sustained load over time (memory leaks?)

5. **Scalability Test Scenarios:**
   - Gradual increase to find capacity

For each scenario:
- User load profile
- Test duration
- Ramp-up pattern
- Key metrics to capture
- Pass/fail criteria
- Tools recommendation (JMeter, k6, Gatling, etc.)

Also include:
- Bottleneck hypothesis (where will it likely break?)
- Monitoring requirements (what to watch during test)
```

**Use When:** Performance testing planning  
**Model:** Opus  
**Output:** Performance test strategy

---

## 🎓 Category 9: BDD & Gherkin Scenarios

### Prompt 9.1: Requirement to Gherkin Conversion

```
Convert this requirement into Gherkin scenarios:

Requirement:
[PASTE REQUIREMENT TEXT]

Generate:
1. **Feature description:** One-paragraph feature summary
2. **Background:** Common setup steps (if applicable)
3. **Scenarios:** Multiple scenarios covering:
   - Happy path
   - Alternative paths
   - Error conditions
   - Edge cases

4. **Scenario Outlines:** Where multiple similar tests needed (with Examples table)
5. **Tags:** For categorization (@smoke, @regression, @critical, etc.)

Format:
- Use Given-When-Then structure
- Be specific and testable (avoid vague steps)
- Each scenario should be independent
- Use declarative style (what, not how)

Also provide:
- Suggested step definition signatures (for automation reference)
- Data needed for test execution
```

**Use When:** Creating BDD scenarios, aligning with business requirements  
**Model:** Sonnet  
**Output:** Production-ready Gherkin feature file

---

### Prompt 9.2: Gherkin Scenario Review

```
Review these Gherkin scenarios for quality and best practices:

```gherkin
[PASTE YOUR GHERKIN SCENARIOS]
```

Analyze for:
1. **Structure:** Proper Given-When-Then format
2. **Independence:** Do scenarios depend on each other?
3. **Clarity:** Are steps clear and unambiguous?
4. **Declarative vs Imperative:** Are scenarios at right abstraction level?
5. **Duplication:** Repetitive steps that could use Background or Scenario Outline?
6. **Tags:** Appropriate categorization
7. **Data:** Hardcoded data that should be parameterized?
8. **Edge Cases:** Missing scenarios?
9. **Negativescenarios:** Error conditions covered?
10. **Testability:** Can these be automated easily?

Provide:
- Issues found with severity (Critical/Major/Minor)
- Refactored version with improvements
- Explanation of changes
- Suggestions for additional scenarios
```

**Use When:** Code review for BDD scenarios, improving existing tests  
**Model:** Opus  
**Output:** Review findings and improved scenarios

---

## 🎯 Category 10: Specialized Prompts

### Prompt 10.1: Mobile App Testing Checklist

```
Create mobile-specific testing checklist for [YOUR APP FEATURE].

Platforms:
- iOS: [VERSION]
- Android: [VERSION]

Generate checklist for:
1. **Device Variability:**
   - Different screen sizes/resolutions
   - Different OS versions
   - Different manufacturers (Android fragmentation)

2. **Mobile-Specific:**
   - Touch gestures (tap, long-press, swipe, pinch)
   - Orientation changes (portrait/landscape)
   - Interruptions (calls, SMS, notifications)
   - Background/foreground transitions
   - App lifecycle events

3. **Connectivity:**
   - Airplane mode
   - WiFi to cellular switching
   - Poor network conditions (slow 3G)
   - Offline mode

4. **Resource Constraints:**
   - Low battery mode
   - Low storage
   - Memory pressure

5. **Permissions:**
   - Camera, location, notifications, etc.
   - Permission denied scenarios
   - Permission revoked mid-use

6. **Platform Features:**
   - Deep links
   - Share sheets
   - Biometric auth
   - Dark mode

For each item: Pass/Fail checkbox, test steps, expected behavior.
```

**Use When:** Mobile application testing  
**Model:** Sonnet  
**Output:** Mobile testing checklist

---

### Prompt 10.2: Cross-Browser Compatibility Matrix

```
Create cross-browser testing matrix for [YOUR WEB APPLICATION].

Browsers to support:
- Chrome [VERSION]
- Firefox [VERSION]
- Safari [VERSION]
- Edge [VERSION]
- [Others]

Operating Systems:
- Windows [VERSION]
- macOS [VERSION]
- Linux

Generate:
1. **Priority Matrix:** Which browser/OS combinations to test
   - Priority 1 (Must test): [List based on analytics]
   - Priority 2 (Should test): [List]
   - Priority 3 (Nice to test): [List]

2. **Feature Compatibility Concerns:**
   - CSS features that may vary
   - JavaScript APIs with browser differences
   - Known issues/polyfills needed

3. **Test Checklist:**
   - Layout rendering
   - Interactive elements (forms, buttons)
   - Media (images, video)
   - Animations/transitions
   - File uploads/downloads
   - Local storage
   - Responsive breakpoints

4. **Testing Tools:** Recommended tools (BrowserStack, Selenium Grid, Playwright, etc.)

Format as matrix:
Rows = Test scenarios
Columns = Browser/OS combinations
Cells = Test status (Pass/Fail/Not tested)

Include: Known bugs specific to browsers, workarounds.
```

**Use When:** Web application compatibility testing  
**Model:** Sonnet  
**Output:** Browser compatibility test matrix

---

### Prompt 10.3: Database Testing Checklist

```
Create database testing checklist for [YOUR FEATURE].

Database operations:
- [INSERT / UPDATE / DELETE / SELECT operations]

Tables involved:
- [Table 1]
- [Table 2]

Generate tests for:
1. **CRUD Operations:**
   - Create: Data inserted correctly
   - Read: Queries return expected results
   - Update: Changes persisted
   - Delete: Hard delete vs soft delete

2. **Data Integrity:**
   - Primary key constraints
   - Foreign key relationships
   - Unique constraints
   - Not null constraints
   - Check constraints
   - Default values

3. **Transactions:**
   - ACID properties
   - Commit/rollback behavior
   - Isolation levels
   - Deadlock scenarios

4. **Performance:**
   - Query execution time
   - Index usage
   - Query plan analysis
   - Large dataset handling

5. **Edge Cases:**
   - Empty tables
   - Very large tables
   - Special characters in data
   - Unicode/emoji
   - Null vs empty string
   - Max length fields

6. **Concurrency:**
   - Simultaneous updates
   - Read while write
   - Locking behavior

Provide:
- SQL queries to set up test data
- SQL queries to validate results
- Expected vs actual result comparisons
```

**Use When:** Testing database interactions, data layer validation  
**Model:** Opus  
**Output:** Database testing checklist with SQL queries

---

## 🛠️ Usage Tips

### When to Use Sonnet vs Opus

**Choose Sonnet when:**
- Generating structured test cases
- Quick analysis
- Straightforward scenarios
- Cost-sensitive
- Need fast responses

**Choose Opus when:**
- Complex business logic
- Deep root cause analysis
- Multi-dimensional scenarios
- Creative test idea generation
- Security/architecture analysis

---

### Prompt Refinement Techniques

**If Claude's response is too generic:**
```
That's helpful but too general. Provide 10 specific, actionable test cases 
formatted as a table with these exact columns: [list columns].
Include realistic examples relevant to [your domain].
```

**If Claude's response is too long:**
```
Summarize the key points in 5 bullet points.
```

**If Claude missed something:**
```
You covered [X] well, but I also need [Y]. Please add [Y] to your previous response.
```

**If you need format changes:**
```
Convert the above to:
- markdown table
- JSON format
- CSV
- Gherkin syntax
- SQL statements
```

---

## 📋 Quick Reference: Top 10 Most-Used Prompts

1. **Generic Test Case Generation** → Prompt 1.1
2. **Bug Report Enhancement** → Prompt 2.2
3. **BVA Test Cases** → Prompt 1.3
4. **Log Analysis** → Prompt 2.3
5. **Exploratory Session Plan** → Prompt 3.1
6. **Risk-Based Test Plan** → Prompt 4.1
7. **API Test Cases** → Prompt 7.1
8. **Gherkin Conversion** → Prompt 9.1
9. **Security Test Cases** → Prompt 5.1
10. **Creative Test Ideas** → Prompt 3.2

---

## 🔄 Continuous Improvement

Keep track of:
- Which prompts work best for your domain
- Modifications you makerepeatedly
- Domain-specific context you add
- Prompts that need refinement

**Build your own library:**
- Copy these prompts
- Customize with your application context
- Add your company-specific requirements
- version control your prompt library

---

**Prompts Library Version:** 1.0  
**Total Prompts:** 30+ production-ready prompts  
**Last Updated:** April 2026

**Next:** Use these prompts in Module 2 for automation test generation!
