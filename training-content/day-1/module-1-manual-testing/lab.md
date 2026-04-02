# Module 1 Lab: Manual Testing with Claude Code

## Hands-On Exercises - Day 1, Module 1

**⏱️ Total Lab Time:** 90 minutes (distributed throughout module)  
**🎯 Objective:** Practice AI-assisted manual testing techniques

---

## 🔧 Lab Setup

### Prerequisites
- ✅ VS Code Insiders installed
- ✅ Claude Code extension active
- ✅ API key configured
- ✅ Lab workspace folder open

### Verification

Test your setup:
```
1. Open Claude Code panel (left sidebar)
2. Type: "I'm ready to start lab exercises"
3. Confirm you receive a response
```

---

## 📝 Lab Exercise 1: Test Case Generation with EP and BVA

### 🎯 Objective
Generate comprehensive test cases using AI for a real-world scenario.

### 📋 Scenario

You're testing a **Travel Booking Platform** promo code feature:

**Requirements:**
- Promo code field accepts alphanumeric codes
- Valid code length: 6-12 characters
- Discount percentage: 5%, 10%, 15%, or 20%
- Each code has an expiration date
- One promo code per booking
- Minimum order value for promo: $50
- Maximum discount cap: $100

### ✏️ Task 1.1: Equivalence Partitioning (15 minutes)

**Instructions:**

1. Open Claude Code
2. Use this prompt:

```
I'm testing a promo code feature for a travel booking platform.

Requirements:
- Code length: 6-12 characters, alphanumeric
- Discount: 5%, 10%, 15%, or 20%
- Has expiration date
- Minimum order: $50
- Maximum discount: $100
- One code per booking

Using Equivalence Partitioning:
1. Identify all equivalence classes (valid and invalid)
2. Generate test cases for each class
3. Include test ID, input, expected result
4. Format as markdown table

Consider: length, characters, discount values, order amount, expiry status, usage count
```

3. Review Claude's response
4. Validate: Does it cover all classes?
5. Add any missing classes manually

### ✅ Expected Outcome

You should have test cases covering:
- Valid code classes (various lengths, discounts)
- Invalid length (< 6, > 12)
- Invalid characters (special chars, spaces)
- Order amount (< $50, >= $50)
- Expiration (active, expired)
- Usage (first use, already used)

### 💡 Success Criteria

- [ ] At least 10 equivalence classes identified
- [ ] Both valid and invalid classes covered
- [ ] Test cases include expected error messages
- [ ] Boundary values considered

---

### ✏️ Task 1.2: Boundary Value Analysis (15 minutes)

**Instructions:**

1. Continue the conversation with Claude:

```
Now apply Boundary Value Analysis focusing on:
1. Code length (6-12 characters)
2. Minimum order value ($50)
3. Maximum discount ($100)

Generate boundary test cases with:
- Just below boundary
- Exact boundary
- Just above boundary

Include calculation examples for discount scenarios.
```

2. Verify BVA coverage
3. Add test cases for two-dimensional boundaries:
   - Code length + Order value
   - Discount percentage + Order value

### ✅ Expected Outcome

| Test ID | Variable | Boundary Type | Input | Expected |
|---------|----------|---------------|-------|----------|
| BVA_001 | Length | Min - 1 | 5 chars | Error |
| BVA_002 | Length | Min | 6 chars | Valid |
| BVA_003 | Length | Min + 1 | 7 chars | Valid |
| ... | ... | ... | ... | ... |

### 💡 Success Criteria

- [ ] All three boundaries covered (length, order value, max discount)
- [ ] Just-before, exact, just-after values tested
- [ ] Calculations shown for discount scenarios
- [ ] Multi-dimensional boundaries considered

---

### ✏️ Task 1.3: Decision Table (15 minutes)

**Instructions:**

Create a decision table for promo code validation logic.

**Prompt:**

```
Create a decision table for promo code validation with these conditions:

Conditions:
1. Code format valid (yes/no)
2. Code not expired (yes/no)
3. Code not already used (yes/no)
4. Order value >= $50 (yes/no)

Actions:
- Apply discount
- Show error: "Invalid code format"
- Show error: "Code expired"
- Show error: "Code already used"
- Show error: "Minimum order $50 required"

Generate:
1. Complete decision table with all rule combinations
2. Test cases for each rule
3. Highlight redundant rules if any
```

### ✅ Expected Outcome

Decision table covering all 16 possible combinations (2^4).

### 💡 Bonus Challenge

Ask Claude: "Are there any redundant rules in this decision table? Can we simplify?"

---

## 📝 Lab Exercise 2: Bug Report Enhancement

### 🎯 Objective
Transform vague bug reports into professional, actionable reports.

### 📋 Scenario

You received these bug reports from customer support:

**Bug #1:**
```
Subject: App not working
Description: The app crashes all the time. Very frustrating!
```

**Bug #2:**
```
Subject: Payment problem
Description: Can't pay. Button is there but nothing happens.
```

**Bug #3:**
```
Subject: Weird search thing
Description: When I search for hotels, sometimes it shows old prices. Sometimes it works fine.
```

### ✏️ Task 2.1: Enhance Bug Reports (20 minutes)

**Instructions:**

For each bug, ask Claude:

```
I received this bug report:

[paste bug]

This is insufficient for debugging. Help me create a professional bug report template with:

1. Improved title
2. Detailed description
3. Questions to ask the reporter (to get missing info)
4. Hypotheses for root cause (3 possible causes)
5. Steps to reproduce (template for reporter to fill)
6. Expected vs Actual result
7. Severity and Priority recommendation
8. Affected components (hypothesis)
9. Similar known issues check
10. Immediate workarounds (if any)

Make it production-ready for JIRA.
```

**Do this for all 3 bugs.**

### ✅ Expected Outcome

Each bug should transform from vague to specific with:
- Clear, searchable title
- Structured description
- Actionable next steps
- Testable reproduction steps

### 💡 Success Criteria

- [ ] All 3 bugs enhanced
- [ ] Each has clear reproduction steps
- [ ] Severity/Priority justified
- [ ] Root cause hypotheses make sense
- [ ] Questions for reporter are specific

---

### ✏️ Task 2.2: Log Analysis (15 minutes)

**Scenario:**

A user reported "checkout failed" and provided this log:

```
2026-04-02 10:15:23 INFO [CartService] User 12345 attempting checkout
2026-04-02 10:15:23 INFO [CartService] Cart total: $127.50
2026-04-02 10:15:24 ERROR [PaymentGateway] Connection refused: connect
2026-04-02 10:15:24 ERROR [PaymentGateway] Unable to reach gateway at https://payment-api.example.com
2026-04-02 10:15:24 WARN [CheckoutController] Payment attempt failed for order_temp_98765
2026-04-02 10:15:24 ERROR [TransactionLog] Failed to log transaction: NullPointerException
    at com.app.logging.TransactionLogger.log(TransactionLogger.java:45)
    at com.app.checkout.CheckoutService.processPayment(CheckoutService.java:123)
2026-04-02 10:15:25 INFO [NotificationService] Sending failure email to user@example.com
2026-04-02 10:15:26 ERROR [NotificationService] SMTP connection timeout
2026-04-02 10:15:26 ERROR [CheckoutController] Checkout failed with multiple errors
```

**Instructions:**

Ask Claude to analyze:

```
Analyze this error log from a failed checkout:

[paste log]

Provide:
1. Timeline of events (what happened in order)
2. Root cause identification
3. Cascading failures (what failed because something else failed)
4. Severity assessment
5. User impact description
6. Immediate fix recommendations
7. Long-term fix recommendations
8. Test cases to prevent regression
9. Related components to check
10. Questions for the development team
```

### ✅ Expected Outcome

Comprehensive analysis identifying:
- Primary failure: Payment gateway unreachable
- Secondary failures: Logging, notifications
- Cascading impact

### 💡 Bonus Challenge

Ask: "What questions should I ask the DevOps team about this incident?"

---

## 📝 Lab Exercise 3: Exploratory Testing Session

### 🎯 Objective
Plan and execute an AI-guided exploratory testing session.

### 📋 Scenario

You have **30 minutes** to explore the **Forgot Password** feature of a banking application.

**Known Requirements:**
- User enters email
- System sends reset link
- Link expires in 1 hour
- Link is one-time use
- Successful reset redirects to login

### ✏️ Task 3.1: Create Session Charter (10 minutes)

**Instructions:**

```
Create a 30-minute exploratory testing session plan for a "Forgot Password" feature in a banking app.

Requirements: [paste above requirements]

Generate:
1. Session charter (2-3 sentences)
2. Time-boxed areas to explore (in 5-10 minute blocks)
3. 15 creative test ideas (mix of normal and edge cases)
4. Risk areas to investigate (security, UX, data)
5. Questions to answer during exploration
6. Note-taking template

Consider:
- This is a banking app (high security)
- Password reset is a common attack vector
- UX mistakes here cause support tickets
```

### ✅ Expected Outcome

Structured session plan with:
- Clear testing charter
- Time allocation
- Prioritized test ideas
- Security-focused scenarios

### 💡 Success Criteria

- [ ] Session charter is focused and measurable
- [ ] Time allocation adds up to 30 minutes
- [ ] At least 15 test ideas generated
- [ ] Security considerations included
- [ ] Note template provided

---

### ✏️ Task 3.2: Execute Mini-Session (15 minutes)

**Instructions:**

Actually conduct a 15-minute exploratory testing session on a demo application (trainer will provide URL or use a public site).

**During exploration:**

1. Take notes in the provided template
2. Every 5 minutes, ask Claude:
   ```
   I've been exploring [feature] for 5 minutes. 
   
   So far I tested:
   - [list what you did]
   
   What should I explore next to maximize coverage in my remaining time?
   ```

3. Follow Claude's suggestions
4. Document findings

### ✅ Expected Outcome

- 5-8 test scenarios executed
- At least 2 observations documented
- Notes structured and readable

---

## 📝 Lab Exercise 4: Risk-Based Test Strategy

### 🎯 Objective
Create a risk-prioritized test plan for limited time.

### 📋 Scenario

Your team is releasing a **Dark Mode** feature tomorrow. You have **only 2 hours** to test before deployment.

**Feature Details:**
- Toggle between light and dark mode
- Preference saved in user account
- All 50 screens should support dark mode
- Custom color palette for dark mode
- Persistence across devices (if logged in)
- Analytics track usage

**Known Constraints:**
- Large codebase (50+ screens modified)
- No automated visual testing yet
- Mobile and web platforms
- Launch announcement already sent to users

### ✏️ Task 4.1: Risk Assessment (15 minutes)

**Instructions:**

```
Analyze the risks for this Dark Mode feature launch:

[paste feature details and constraints]

Provide:
1. List all potential risks (technical, UX, business)
2. Rank risks: Critical / High / Medium / Low
3. For each risk, specify:
   - Impact (what breaks if this fails)
   - Probability (how likely is this)
   - Detection difficulty (will we catch this easily in prod?)
4. Create a risk matrix
```

### ✅ Expected Outcome

Risk categorization with prioritization.

---

### ✏️ Task 4.2: Create Test Plan (15 minutes)

**Instructions:**

```
Given only 2 hours to test Dark Mode feature before launch:

[paste risks from previous step]

Create a test plan:
1. Time allocation (2 hours = 120 minutes)
2. Must-test scenarios (highest risk items)
3. Should-test scenarios (if time permits)
4. Defer to production monitoring (acceptable risk)
5. Specific test cases for each time block
6. Rollback trigger criteria (when to abort launch)
7. Production monitoring plan (what to watch first 24 hours)

Be realistic about what's achievable in 2 hours.
```

### ✅ Expected Outcome

Realistic test plan:
- 60-90 minutes: High-risk scenarios
- 20-40 minutes: Medium-risk scenarios
- 10-20 minutes: Buffer/documentation
- Clear defer decisions

### 💡 Success Criteria

- [ ] Time allocation realistic
- [ ] Highest risks covered first
- [ ] Explicit defer decisions
- [ ] Rollback criteria defined
- [ ] Monitoring plan included

---

## 📝 Lab Exercise 5: Gherkin Scenario Creation

### 🎯 Objective
Generate BDD scenarios for automation.

### 📋 Scenario

**Feature:** Two-Factor Authentication (2FA)

**Requirements:**
- Users can enable 2FA in settings
- Supports SMS and Authenticator App
- Backup codes provided (10 codes)
- Required for sensitive operations (password change, add payment method)
- Can disable 2FA (requires current 2FA verification)
- Account lockout after 5 failed 2FA attempts

### ✏️ Task 5.1: Generate Gherkin Scenarios (15 minutes)

**Instructions:**

```
Create comprehensive Gherkin scenarios for a Two-Factor Authentication feature.

Requirements: [paste above]

Generate:
1. Feature description
2. Background (common setup)
3. Multiple scenarios covering:
   - Enabling 2FA (SMS and App)
   - Using 2FA during login
   - Using backup codes
   - Failed attempts and lockout
   - Disabling 2FA
   - Edge cases

4. Use Scenario Outlines where appropriate with Examples tables
5. Include both positive and negative test cases
6. Add @tags for categorization (e.g., @security, @smoke, @regression)
```

### ✅ Expected Outcome

Production-ready Gherkin file with 8-12 scenarios.

### 💡 Success Criteria

- [ ] Background section included
- [ ] At least 8 distinct scenarios
- [ ] Scenario Outlines used appropriately
- [ ] Examples tables provided
- [ ] Tags for test categorization
- [ ] Negative test cases included

---

## 🎯 Lab Completion Checklist

Review your progress:

| Exercise | Status | Time Spent | Notes |
|----------|--------|----------|-------|
| Ex 1: Test Case Generation | ⬜ Complete | ____ min | |
| Ex 2: Bug Reports | ⬜ Complete | ____ min | |
| Ex 3: Exploratory Testing | ⬜ Complete | ____ min | |
| Ex 4: Risk-Based Strategy | ⬜ Complete | ____ min | |
| Ex 5: Gherkin Scenarios | ⬜ Complete | ____ min | |

---

## 💡 Self-Assessment

Answer these reflection questions:

1. **Which exercise was most valuable for your daily work?**

2. **What surprised you about using AI for manual testing?**

3. **What prompt gave you the best results? Why?**

4. **Where did Claude struggle or give wrong answers?**

5. **How will you apply this tomorrow at work?**

---

## 🚀 Bonus Challenges (If You Finish Early)

### Challenge 1: Prompt Engineering Competition

Try to create a prompt that generates the "perfect" test case document for a feature of your choice. Share with the group!

### Challenge 2: Find Claude's Limits

Try to find a testing scenario where Claude gives incomplete or incorrect answers. Document it and discuss solutions.

### Challenge 3: Real-World Application

Take a real bug from your workplace (anonymize if needed) and apply the techniques learned:
- Enhance the bug report
- Create regression test cases
- Identify related risks

---

## 📞 Lab Support

**Stuck on an exercise?**
1. Check the expected outcome section
2. Ask the trainer
3. Pair with another participant
4. Refer to the trainer guide for sample prompts

**Claude not giving good results?**
1. Be more specific in your prompt
2. Add examples of expected output
3. Specify format (table, list, etc.)
4. Ask Claude to "act as a senior QA engineer"

---

## 📚 Lab Resources

**Sample Applications for Testing:**
- Demo app provided by trainer
- https://www.saucedemo.com (e-commerce demo)
- https://the-internet.herokuapp.com (test scenarios)
- https://demo.opencart.com (full e-commerce)

**Reference Documentation:**
- [Equivalence Partitioning](https://en.wikipedia.org/wiki/Equivalence_partitioning)
- [Boundary Value Analysis](https://en.wikipedia.org/wiki/Boundary-value_analysis)
- [Decision Table Testing](https://www.guru99.com/decision-table-testing.html)
- [Gherkin Reference](https://cucumber.io/docs/gherkin/reference/)

---

## ✅ Lab Complete!

Congratulations! You've completed Module 1 hands-on labs.

**Key Skills Acquired:**
- ✓ AI-assisted test case generation
- ✓ Professional bug report creation
- ✓ Exploratory testing with AI guidance
- ✓ Risk-based test strategy
- ✓ BDD scenario creation

**Next:** Module 2 - Automation Testing with Claude Code

---

**Lab Version:** 1.0  
**Estimated Completion Time:** 90-120 minutes  
**Difficulty:** Beginner to Intermediate
