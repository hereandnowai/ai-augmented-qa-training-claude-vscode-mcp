# Module 1: Manual Testing with Claude Code

## Trainer Guide - Day 1, Module 1 (4 Hours)

**Session Duration:** 4 hours (240 minutes)  
**Learning Objectives:**
- Set up and navigate Claude Code in VS Code Insiders
- Generate test cases using AI (EP, BVA, Decision Tables, Gherkin)
- Perform AI-assisted bug analysis and triaging
- Execute AI-guided exploratory testing

---

## ⏱️ Session Timeline

| Time | Topic | Duration | Type |
|------|-------|----------|------|
| 0:00-0:30 | 1.1 Claude Code + VS Code Setup | 30 min | Demo + Hands-on |
| 0:30-1:30 | 1.2 AI-Assisted Test Case Generation | 60 min | Theory + Lab |
| 1:30-2:30 | 1.3 Bug Analysis with AI | 60 min | Demo + Practice |
| 2:30-3:30 | 1.4 Exploratory Testing with AI | 60 min | Hands-on |
| 3:30-4:00 | Q&A + Exercise Review | 30 min | Discussion |

---

## 📖 Section 1.1: Claude Code + VS Code Insiders Setup (30 min)

### **Trainer Introduction (5 minutes)**

**Say to participants:**

> "Welcome to Day 1! Today we're going to transform how you do QA testing using AI. But this isn't about replacing you—it's about augmenting your expertise. Think of Claude Code as your AI pair programmer who specializes in QA.
>
> **Quick analogy:** Remember when testers moved from manual testing to automation? Some resisted, thinking it would replace them. But what happened? The best testers became automation experts. Today, the same shift is happening with AI—those who embrace it will become AI-augmented QA engineers.
>
> By the end of today, you'll be generating test cases in seconds, analyzing bugs faster than ever, and building automation scripts with AI assistance. Let's start!"

---

### **Topic: Understanding Claude Code vs Other AI Tools (10 minutes)**

**Key Points to Cover:**

1. **What makes Claude Code different:**
   - Works inside your IDE (not a separate web interface)
   - Has context of your entire codebase
   - Can execute commands and run tests
   - Supports long conversations with memory

2. **Sonnet vs Opus:**
   - **Claude Sonnet:** Faster, cost-effective, ideal for quick tasks
     - Use for: Test case generation, simple bug analysis, smoke tests
   - **Claude Opus:** More powerful, complex reasoning, detailed analysis
     - Use for: Deep code analysis, regression testing, architectural reviews

**Trainer Demonstration:**

```markdown
SHOW ON SCREEN:

1. Open VS Code Insiders
2. Point to Claude panel on left sidebar
3. Toggle Claude settings (Cmd/Ctrl + Shift + P → "Claude: Settings")
4. Show model selection: Sonnet vs Opus
5. Demonstrate a simple query
```

**Interactive Activity:**

Ask participants: *"In your current testing workflow, what takes the most time?"*

Common answers: Writing test cases, debugging failures, analyzing logs

Say: *"Great! We'll tackle all of these with Claude today."*

---

### **Topic: First Claude Interaction (15 minutes)**

**Guided Hands-On Exercise:**

**Step 1:** Ask participants to open Claude panel

**Step 2:** Type their first prompt together (trainer types on screen, participants follow):

```
Hello! I'm a QA engineer starting with Claude Code. 
Can you help me understand how to use you effectively for testing?
```

**Expected Response Elements:**
- Claude introduces itself
- Offers to help with test case generation, automation, debugging
- May ask about the application being tested

**Step 3:** Follow-up prompt (still typing together):

```
I'm testing an e-commerce checkout flow. 
What testing artifacts can you help me create?
```

**Expected Response:**
- Test cases and scenarios
- Test data
- Automation scripts
- Bug report templates
- API test cases
- Performance test ideas

**Trainer Commentary:**

> "Notice how Claude understands context? You mentioned 'e-commerce checkout' and it immediately knows the domain—payment processing, cart calculations, inventory checks, etc. This contextual understanding is what makes AI-assisted testing powerful."

**Quick Check:**

Ask: *"Everyone got a response? Thumbs up if yes!"*

Troubleshoot anyone with API key issues immediately.

---

## 📖 Section 1.2: AI-Assisted Test Case Generation (60 min)

### **Trainer Introduction (5 minutes)**

**Say to participants:**

> "Let's address the elephant in the room: Won't AI-generated test cases be shallow or miss edge cases?
>
> Here's the truth: AI can generate test cases faster than any human. BUT—and this is crucial—you need to know HOW to prompt it. A bad prompt gives you generic test cases. A good prompt, combined with your QA expertise, gives you production-ready test suites.
>
> We'll learn three techniques: Equivalence Partitioning, Boundary Value Analysis, and Decision Tables—all powered by AI."

---

### **Topic 1: Equivalence Partitioning with Claude (15 minutes)**

**Theory (3 minutes):**

**Ask participants:** *"Who can explain Equivalence Partitioning in one sentence?"*

Wait for answers, then say:

> "Exactly! We divide inputs into groups where all values in a group should behave the same way. Instead of testing every possible age, we test one value from each group: < 0, 0-17, 18-60, > 60."

**Demonstration (7 minutes):**

**Scenario:** Age validation for account registration (min 18, max 100)

**Show this prompt on screen:**

```
I'm testing an age input field for account registration.

Requirements:
- Minimum age: 18
- Maximum age: 100
- Input type: Integer
- Error message should display for invalid ages

Using Equivalence Partitioning technique, generate:
1. Valid and invalid equivalence classes
2. Test cases for each class
3. Expected results

Format as a table.
```

**Expected Claude Output:**

```markdown
| Class | Type | Range | Test Input | Expected Result |
|-------|------|-------|------------|-----------------|
| 1 | Invalid | < 18 | 17 | Error: "Must be 18 or older" |
| 2 | Valid | 18-100 | 25 | Success: Account created |
| 3 | Invalid | > 100 | 101 | Error: "Age exceeds maximum" |
| 4 | Invalid | Negative | -5 | Error: "Invalid age" |
| 5 | Invalid | Non-numeric | "abc" | Error: "Enter numeric value" |
| 6 | Boundary | Exactly 18 | 18 | Success: Account created |
| 7 | Boundary | Exactly 100 | 100 | Success: Account created |
```

**Trainer Commentary:**

> "See how Claude not only identified the classes but also added boundary values and data type testing? This is AI augmenting your expertise—you provided the requirements, AI structured the comprehensive test suite."

**Hands-On (5 minutes):**

Participants practice with:

```
Create equivalence partitions for a discount code field:
- Valid codes: 5-10 characters, alphanumeric
- Invalid codes show "Invalid code" error
- Expired codes show "Code expired" error
```

---

### **Topic 2: Boundary Value Analysis (15 minutes)**

**Quick Theory (2 minutes):**

> "Boundary values are where bugs love to hide. Off-by-one errors, edge cases, the famous '<' vs '<=' mistakes—all caught by testing boundaries."

**Demonstration (8 minutes):**

**Scenario:** Password strength validator

**Prompt on screen:**

```
Requirement: Password must be 8-20 characters long.

Using Boundary Value Analysis:
1. Identify all boundary values
2. Create test cases for each boundary
3. Include just-before, exact, and just-after values
4. Present as test cases with test IDs
```

**Expected Output:**

```markdown
## Boundary Value Analysis: Password Length

| Test ID | Description | Input Length | Example | Expected Result |
|---------|-------------|--------------|---------|-----------------|
| BVA_001 | Below minimum (just before) | 7 chars | "Pass123" | Error: "Minimum 8 characters" |
| BVA_002 | Minimum boundary | 8 chars | "Pass1234" | Success |
| BVA_003 | Above minimum (nominal) | 9 chars | "Pass12345" | Success |
| BVA_004 | Below maximum (nominal) | 19 chars | "Pass123456789012345" | Success |
| BVA_005 | Maximum boundary | 20 chars | "Pass1234567890123456" | Success |
| BVA_006 | Above maximum (just after) | 21 chars | "Pass12345678901234567" | Error: "Maximum 20 characters" |
| BVA_007 | Empty string | 0 chars | "" | Error: "Password required" |
```

**Advanced Prompt (show this next):**

```
Now include two-dimensional BVA for both length (8-20) and 
numeric characters (must contain at least 2 numbers).
```

**Trainer Commentary:**

> "This is where AI shines—multi-dimensional boundary testing becomes complex quickly. Claude handles this systematically."

**Hands-On Activity (5 minutes):**

Participants create BVA for:
```
Shopping cart: 1-50 items allowed
Free shipping: Orders above $50
```

---

### **Topic 3: Decision Table Testing (15 minutes)**

**Introduction (3 minutes):**

**Ask:** *"Who has used decision tables for complex business rules?"*

**Say:**

> "Decision tables are perfect for scenarios with multiple conditions. Loan approval, insurance premiums, discount calculations—anywhere you have if-this-and-that-then-something logic."

**Demonstration (7 minutes):**

**Scenario:** E-commerce discount logic

**Prompt:**

```
Create a decision table for the following discount rules:

Conditions:
1. Customer type: Regular / Premium
2. Order amount: < $100 / >= $100
3. Has promo code: Yes / No

Actions:
- Regular customer, < $100, no code: No discount
- Regular customer, >= $100, no code: 5% discount
- Premium customer, any amount, no code: 10% discount
- Any customer, any amount, with code: 15% discount

Generate:
1. Complete decision table with all combinations
2. Test cases for each rule
3. Expected discount amounts (assume $120 order value for >= $100)
```

**Expected Output:**

```markdown
## Decision Table: Discount Calculation

| Rule | Customer Type | Order Amount | Promo Code | Discount % | Test Case Description |
|------|---------------|--------------|------------|------------|----------------------|
| R1 | Regular | < $100 | No | 0% | No discount for regular low orders |
| R2 | Regular | >= $100 | No | 5% | Basic discount for regular high orders |
| R3 | Regular | < $100 | Yes | 15% | Promo code overrides all |
| R4 | Regular | >= $100 | Yes | 15% | Promo code overrides all |
| R5 | Premium | < $100 | No | 10% | Premium baseline discount |
| R6 | Premium | >= $100 | No | 10% | Premium baseline discount |
| R7 | Premium | < $100 | Yes | 15% | Promo code overrides all |
| R8 | Premium | >= $100 | Yes | 15% | Promo code overrides all |

## Test Cases

**TC_DEC_001:** Regular customer, cart $80, no promo
- Expected: $80 (no discount)

**TC_DEC_002:** Regular customer, cart $120, no promo
- Expected: $114 (5% off = $6 discount)

**TC_DEC_003:** Premium customer, cart $80, no promo
- Expected: $72 (10% off = $8 discount)

**TC_DEC_004:** Any customer, cart $120, promo code "SAVE15"
- Expected: $102 (15% off = $18 discount)
```

**Hands-On (5 minutes):**

Participants practice with:
```
Insurance premium calculation:
- Age: < 25 / 25-60 / > 60
- Smoker: Yes / No
- Pre-existing conditions: Yes / No

Create decision table for risk categories (Low / Medium / High)
```

---

### **Topic 4: Gherkin Scenario Generation (10 minutes)**

**Quick Introduction (2 minutes):**

> "Gherkin scenarios bridge the gap between business requirements and test automation. Claude can convert requirements into BDD scenarios instantly."

**Demonstration (4 minutes):**

**Prompt:**

```
Convert this requirement into Gherkin scenarios:

"Users should be able to add items to cart, apply discount codes, 
and proceed to checkout. If cart is empty, checkout button should be disabled."

Generate:
1. Multiple scenarios covering happy path and edge cases
2. Use proper Given-When-Then format
3. Include Examples table for scenario outlines
```

**Expected Output:**

```gherkin
Feature: Shopping Cart and Checkout

  Scenario: Add item to cart successfully
    Given I am on the product page
    And the product "Laptop" is in stock
    When I click "Add to Cart"
    Then the cart count should increase by 1
    And the product should appear in my cart

  Scenario: Apply valid discount code
    Given I have items in my cart
    And I am on the cart page
    When I enter discount code "SAVE10"
    And I click "Apply"
    Then I should see "Discount applied successfully"
    And the total should reflect 10% discount

  Scenario Outline: Checkout button state
    Given my cart has <item_count> items
    When I view the cart page
    Then the checkout button should be <button_state>

    Examples:
      | item_count | button_state |
      | 0          | disabled     |
      | 1          | enabled      |
      | 5          | enabled      |

  Scenario: Prevent checkout with empty cart
    Given my cart is empty
    When I try to access checkout URL directly
    Then I should be redirected to the cart page
    And I should see "Your cart is empty"
```

**Hands-On (4 minutes):**

Participants generate Gherkin for:
```
User login with username/password
- Successful login
- Wrong password
- Account locked after 3 failed attempts
```

---

## 📖 Section 1.3: Bug Analysis with AI (60 min)

### **Trainer Introduction (5 minutes)**

**Say:**

> "Imagine you receive a bug report: 'App crashes sometimes.' As a QA engineer, what's your first reaction?"
>
> [Wait for responses: Need more info, can't reproduce, frustrating]
>
> "Exactly! Most bugs are poorly reported. They lack steps to reproduce, environment details, or logs. Today, you'll learn how Claude can:
> 1. Help you write better bug reports
> 2. Analyze logs and stack traces instantly
> 3. Suggest root causes
> 4. Identify affected test scopes"

---

### **Topic 1: Creating Structured Bug Reports (15 minutes)**

**Demonstration (8 minutes):**

**Scenario:** You receive a vague bug report

**Show this prompt:**

```
I received this bug report:

"The submit button doesn't work on the payment page. Very urgent!"

Help me convert this into a professional, detailed bug report with:
1. Title
2. Description
3. Steps to reproduce
4. Expected vs Actual results
5. Severity and Priority recommendation
6. Suggested additional information needed
```

**Expected Output:**

```markdown
# Bug Report Template

## Title
[NEEDS INFO] Submit button non-responsive on payment page

## Description
User reports that the submit button on the payment page is not functioning. 
Details are insufficient for reproduction. This report requires enhancement 
with specific information before investigation can begin.

## Severity
**Potential:** Critical (blocks payment submission)
**Current:** Undefined (insufficient information)

## Priority
**Recommended:** High (payment functionality)
**Cannot confirm** without reproduction steps

## Information Required from Reporter

### Essential:
1. When does this occur?
   - Every time or intermittently?
   - Specific payment method?
   - Specific browser?

2. What happens exactly?
   - Nothing (no response)?
   - Error message displayed?
   - Button grayed out?
   - Page refresh/redirect?

3. Environment details:
   - Browser and version
   - Operating system
   - Mobile or desktop?
   - Logged in user or guest checkout?

### Steps to Reproduce (Template for reporter)
```
1. Navigate to [which page?]
2. Add [which items?] to cart
3. Proceed to checkout
4. [Fill what information?]
5. Click submit button
```

### Expected Result
Submit button processes payment and advances to confirmation page

### Actual Result
[Needs description from reporter]

## Suggested Questions for Reporter

1. "Can you share a screenshot or screen recording?"
2. "Does this happen on every order or specific cart amounts?"
3. "Did you complete all required fields before clicking submit?"
4. "Any error messages in browser console?" (provide F12 instructions)
5. "Can you try in incognito/private mode and report back?"

## Testing Notes
Once above information is gathered, test scope should include:
- Cross-browser testing
- Various payment methods
- Different cart values
- Form validation checks
```

**Trainer Commentary:**

> "See the transformation? From 'button doesn't work' to a systematic investigation template. This is valuable even beyond AI—it's teaching the reporter how to file better bugs."

**Hands-On (7 minutes):**

Give participants this vague bug:
```
"Search not showing correct results"
```

Ask Claude to create a proper bug report template.

---

### **Topic 2: Log Analysis and Stack Trace Interpretation (20 minutes)**

**Introduction (3 minutes):**

> "Debugging often means staring at hundreds of lines of logs. Claude can scan these in seconds and point you to the problem."

**Demonstration (10 minutes):**

**Prompt:**

```
Analyze this error log and provide:
1. Root cause hypothesis
2. Affected component
3. Severity assessment
4. Recommended fix
5. Test cases to prevent regression

LOG:
```
2026-04-01 14:23:45 ERROR [PaymentService] - Payment processing failed
java.sql.SQLException: Connection timeout after 30000ms
    at com.db.ConnectionPool.getConnection(ConnectionPool.java:145)
    at com.payment.PaymentService.processPayment(PaymentService.java:78)
    at com.payment.PaymentController.submitPayment(PaymentController.java:34)
    at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
Caused by: com.mysql.jdbc.exceptions.TooManyConnectionsException
    at com.mysql.jdbc.Connection.createNew(Connection.java:234)
    ... 15 more
2026-04-01 14:23:45 WARN [TransactionManager] - Rolling back transaction tx_4563
2026-04-01 14:23:46 ERROR [OrderService] - Order #12345 payment failed, order status: PENDING
```
```

**Expected Claude Response:**

```markdown
## Error Analysis: Database Connection Pool Exhaustion

### Root Cause Hypothesis
**Primary Issue:** Database connection pool exhaustion
**Triggering Condition:** TooManyConnectionsException leading to timeout

### Technical Details

1. **What happened:**
   - Payment service attempted to get database connection
   - Connection pool had no available connections
   - Request waited 30 seconds (timeout threshold)
   - Transaction rolled back to prevent data inconsistency
   - Order left in PENDING state

2. **Affected Components:**
   - `PaymentService.processPayment()` (direct failure)
   - `OrderService` (cascading failure)
   - Database connection pool
   - Transaction management system

### Severity Assessment
**Critical** - This blocks all payment processing

**Impact:**
- Revenue loss (customers cannot complete purchases)
- Poor user experience (30-second wait then failure)
- Data inconsistency risk (pending orders)
- Potential connection leak

### Root Cause (Most Likely)

One or more of:
1. **Connection leak:** Connections not properly closed after use
2. **Pool too small:** Max connections < concurrent requests
3. **Slow queries:** Connections held longer than expected
4. **Traffic spike:** Sudden load exceeded capacity

### Recommended Investigation Steps

1. Check connection pool configuration:
   ```
   max_connections = ?
   connection_timeout = ?
   ```

2. Audit code for connection leaks:
   - Search for `.getConnection()` without matching `.close()`
   - Check if connections are in try-with-resources blocks

3. Monitor current metrics:
   - Active connections count
   - Connection wait time
   - Query execution time

### Immediate Fix Recommendations

**Short-term (Emergency):**
```
- Increase max_connections in pool config
- Reduce connection_timeout if too high
- Restart application to clear existing connections
```

**Long-term (Proper Fix):**
```
- Audit PaymentService.java for connection handling
- Implement connection pooling monitoring
- Add retry mechanism with exponential backoff
- Implement circuit breaker pattern for DB calls
```

### Regression Prevention Test Cases

**TC_DB_001:** Connection Pool Stress Test
```
Given 100 concurrent payment requests
When all requests attempt database operations
Then all connections should be acquired and released properly
And no TooManyConnectionsException should occur
```

**TC_DB_002:** Connection Leak Detection
```
Given payment service processes 1000 transactions
When monitoring connection pool metrics
Then active connections should return to 0 after all transactions
And no connections should be stuck in "in use" state
```

**TC_DB_003:** Payment Failure Recovery
```
Given a database connection timeout occurs
When payment processing fails
Then order status should update to FAILED (not stuck in PENDING)
And customer should receive clear error message
And retry mechanism should be available
```

**TC_DB_004:** Connection Timeout Handling
```
Given database response time exceeds timeout
When payment request is made
Then graceful error handling should occur
And connection should be released back to pool
And user should see "Please try again" message
```

### Monitoring Alerts to Add

1. Alert when connection pool utilization > 80%
2. Alert when connection wait time > 5 seconds
3. Alert when payment failure rate > 1%
4. Dashboard showing real-time connection metrics
```

**Trainer Commentary:**

> "In 5 seconds, Claude identified:
> - The root cause (connection pool exhaustion)
> - The cascading failures
> - Both quick fixes and proper solutions
> - Test cases to prevent this
>
> How long would this take you manually? 30 minutes? An hour? This is the power of AI augmentation."

**Hands-On (7 minutes):**

Give participants a Python stack trace:

```python
Traceback (most recent call last):
  File "app.py", line 45, in checkout
    order = create_order(cart_items)
  File "orders.py", line 23, in create_order
    total = calculate_total(items)
  File "pricing.py", line 67, in calculate_total
    price = item['price'] * item['quantity']
KeyError: 'price'
```

Ask them to get Claude to analyze it.

---

### **Topic 3: Bug Triage and Prioritization (15 minutes)**

**Demonstration (8 minutes):**

**Prompt:**

```
I have 5 bugs reported. Help me triage them by providing:
1. Severity classification
2. Priority ranking
3. Rationale for each decision
4. Recommended assignment (Frontend/Backend/Database/DevOps)

Bug 1: "Login page shows error 500 for all users"
Bug 2: "Footer copyright year shows 2025 instead of 2026"
Bug 3: "Product images don't load on mobile (works on desktop)"
Bug 4: "Discount code 'SAVE20' applies 50% off instead of 20%"
Bug 5: "Search suggestions dropdown slightly overlaps with header"
```

**Expected Output:**

```markdown
## Bug Triage Analysis

### Critical Priority (Fix Immediately)

**Bug 1: Login page 500 error**
- **Severity:** Critical
- **Priority:** P0 (Highest)
- **Impact:** Complete functionality block for all users
- **Assignment:** Backend team
- **Rationale:** No user can authenticate. This blocks all logged-in features. Revenue impact if e-commerce site.
- **SLA:** Fix within 1 hour

**Bug 4: Discount miscalculation (50% vs 20%)**
- **Severity:** Critical
- **Priority:** P0 (Highest)
- **Impact:** Revenue loss, potential abuse
- **Assignment:** Backend team (pricing logic)
- **Rationale:** Financial impact. Users getting 50% off means 30% revenue loss. Could be exploited if discovered. Immediate financial risk.
- **SLA:** Fix within 2 hours, disable code temporarily if needed

### High Priority (Fix Today)

**Bug 3: Mobile image loading failure**
- **Severity:** Major
- **Priority:** P1 (High)
- **Impact:** Affects all mobile users (typically 60-70% of traffic)
- **Assignment:** Frontend team
- **Rationale:** Significant user experience issue. Mobile users can't see products. High abandonment risk. Desktop working suggests responsive design or API issue.
- **SLA:** Fix within 1 business day

### Low Priority (Fix This Week)

**Bug 5: Search dropdown overlap**
- **Severity:** Minor
- **Priority:** P3 (Low)
- **Impact:** Cosmetic issue, functionality intact
- **Assignment:** Frontend team
- **Rationale:** UI polish issue. Search still works, just aesthetic problem. Fix when bandwidth available.
- **SLA:** Include in next sprint

**Bug 2: Copyright year incorrect**
- **Severity:** Trivial
- **Priority:** P4 (Lowest)
- **Impact:** Minor credibility issue
- **Assignment:** Frontend team (1-line fix)
- **Rationale:** Easy fix but minimal impact. Update when deploying other frontend changes.
- **SLA:** Next deployment cycle

## Recommended Action Plan

**Immediate (Next 2 hours):**
1. Pull in backend team for Bug 1 investigation
2. Disable discount code "SAVE20" temporarily while fixing Bug 4
3. Deploy hotfix for Bug 1 ASAP

**Today:**
4. Debug and fix Bug 3 (mobile images)
5. Complete Bug 4 fix with proper 20% calculation
6. Re-enable discount code after testing

**This Week:**
7. Fix Bug 5 (dropdown overlap) during regular sprint
8. Update copyright year (Bug 2)

## Risk Assessment

**Highest Risk:** Bug 4 (financial loss, potential fraud)
**Biggest Impact:** Bug 1 (blocks all users)
**User Experience:** Bug 3 (major mobile UX issue)

**Recommendation:** All hands on deck for Bug 1 and 4 immediately. These are showstoppers.
```

**Hands-On (7 minutes):**

Participants triage these bugs:
```
Bug A: "Settings page loads slowly (5 seconds)"
Bug B: "Password reset email never arrives"
Bug C: "Username allows special characters (should be alphanumeric)"
Bug D: "Dark mode toggle doesn't persist after refresh"
Bug E: "SQL injection vulnerability in search field"
```

---

### **Topic 4: Regression Scope Identification (10 minutes)**

**Demonstration:**

**Prompt:**

```
A bug was found and fixed: "Email validation was accepting invalid formats like 'user@domain' without .com/.org etc."

The fix was applied to the UserRegistration module.

Identify:
1. What else might be affected (regression scope)
2. Which test suites should be re-run
3. Additional verification needed
```

**Expected Output:**

```markdown
## Regression Impact Analysis

### Primary Impact: Email Validation Fix

**Direct Change:** UserRegistration module email validation logic

### Affected Areas (Regression Scope)

#### High Probability (Must Test):

1. **User Registration Flow**
   - New user signup
   - Email verification process
   - Validation error message display

2. **Other Forms Using Email Input**
   - Password reset request
   - Profile update (change email)
   - Newsletter subscription
   - Contact us form
   - Invite user feature (if exists)

3. **API Endpoints**
   - POST /api/users/register
   - PUT /api/users/{id}/email
   - POST /api/auth/reset-password
   - Any other endpoints accepting email parameter

4. **Database**
   - Email field constraints
   - Existing invalid emails in database (data cleanup needed?)

5. **Email Service Integration**
   - Emails may now fail to send if validation is stricter
   - Verify email service handles newly valid formats

#### Medium Probability (Should Test):

6. **Third-party Integrations**
   - Marketing automation (if syncing user emails)
   - CRM systems
   - Analytics platforms

7. **Mobile Apps**
   - If separate mobile app uses same API
   - Validation consistency between web and mobile

### Test Suites to Re-run

**Mandatory:**
- User registration test suite (full)
- Email validation test suite
- Authentication test suite (password reset flow)
- Profile management tests

**Recommended:**
- End-to-end smoke tests
- API integration tests
- Cross-browser tests (validation runs client-side?)

### Additional Verification

1. **Backward Compatibility Check**
   ```
   - Are there existing users with "invalid" email formats?
   - Will they now be locked out?
   - Data migration script needed?
   ```

2. **Error Message Clarity**
   ```
   Test: Enter "user@domain"
   Expected: "Email must include domain extension (.com, .org, etc.)"
   (Not just "Invalid email")
   ```

3. **International Domains**
   ```
   Test: user@domain.co.uk
   Test: user@domain.com.au
   Test: user@domain.coffee (new TLDs)
   Should all be VALID
   ```

4. **Edge Cases**
   ```
   - user+tag@domain.com (Gmail plus addressing)
   - user.name@sub.domain.com
   - very.long.email.address@domain.com
   ```

### Risk Areas

**High Risk:**
- Users with existing "invalid" emails unable to log in
- Password reset broken for certain email formats
- Email service rejecting newly valid formats

**Medium Risk:**
- Mobile app out of sync with web validation
- Third-party systems rejecting emails that pass our validation
```

**Hands-On:**

Participants identify regression scope for:
```
"Fixed: Session timeout was not working, users stayed logged in forever"
```

---

## 📖 Section 1.4: Exploratory Testing with AI (60 min)

### **Trainer Introduction (5 minutes)**

**Ask participants:**

> "What's the difference between scripted testing and exploratory testing?"

**After responses, say:**

> "Exactly! Scripted testing follows a plan. Exploratory testing is detective work—you're investigating the application, following hunches, trying creative scenarios.
>
> Here's the cool part: AI can be your brainstorming partner for exploratory testing. It suggests areas to probe, edge cases to try, and creative attack vectors you might not think of."

---

### **Topic 1: Session-Based Test Management (15 minutes)**

**Demonstration (8 minutes):**

**Prompt:**

```
I'm about to do a 60-minute exploratory testing session for a food delivery app's "Order Tracking" feature.

Help me structure this session:
1. Create a testing charter
2. Suggest areas to explore
3. Provide creative test ideas
4. List potential risks to investigate
5. Format as a session plan
```

**Expected Output:**

```markdown
## Exploratory Testing Session Plan

### Session Details
- **Feature:** Order Tracking
- **Duration:** 60 minutes
- **Tester:** [Your Name]
- **Build Version:** [Version Number]
- **Date:** [Date]

### Charter
```
Explore the Order Tracking feature to discover how the system handles 
edge cases, real-time updates, and error conditions. Focus on customer 
experience and data accuracy.
```

### Time Allocation (60 minutes)

| Phase | Duration | Focus |
|-------|----------|-------|
| Setup & Familiarization | 10 min | Understand happy path |
| Core Exploration | 30 min | Dig into interesting areas |
| Edge Case Investigation | 15 min | Break things creatively |
| Documentation | 5 min | Log findings |

### Areas to Explore

#### 1. Real-Time Update Mechanism (10 minutes)
- How quickly do status updates appear?
- What happens if internet disconnects during tracking?
- Do updates work in background/minimized app?
- Multiple orders tracked simultaneously?

**Creative Tests:**
```
- Place order, immediately kill app, reopen
- Switch between WiFi and mobile data while tracking
- Open tracking page on 2 devices simultaneously
- Leave tracking page open for hours
```

#### 2. Order Status Transitions (10 minutes)
- Can status go backwards? (Delivered → Out for delivery)
- What happens if restaurant cancels after "Preparing"?
- Edge case: Order delivered but status stuck on "In transit"?

**Creative Tests:**
```
- Rapid-fire refresh clicks
- Bookmark tracking URL, access after delivery
- Access tracking link from different account
- Modify order ID in URL
```

#### 3. Map and Location Tracking (10 minutes)
- Map accuracy
- Driver icon movement smoothness
- ETA calculation and updates
- Does it work in no-GPS areas?

**Creative Tests:**
```
- Set delivery to remote location
- Zoom in/out rapidly on map
- Rotate phone (portrait/landscape)
- Use in elevator/basement (poor signal)
```

#### 4. Notifications Integration (10 minutes)
- Push notification timeliness
- Notification content accuracy
- Behavior with notifications disabled
- Multiple order notifications

**Creative Tests:**
```
- Disable notifications mid-order
- Phone in Do Not Disturb mode
- Battery saver mode enabled
- Background data restricted
```

#### 5. Error Scenarios (10 minutes)
- Invalid order ID
- Canceled order tracking
- Server errors
- Timeout handling

**Creative Tests:**
```
- Enter order ID from different account
- Very old order (months ago)
- Order ID with special characters
- API failure simulation (if testable)
```

#### 6. Cross-Platform Consistency (10 minutes)
- Mobile app vs website
- iOS vs Android
- Different screen sizes

### Potential Risks to Investigate

1. **Privacy Risk:**
   - Can I track someone else's order with just order ID?
   - Does sharing tracking link expose personal info?

2. **Performance Risk:**
   - Memory leaks with long tracking sessions?
   - Battery drain from continuous location updates?

3. **Data Accuracy Risk:**
   - Map shows wrong address?
   - ETA way off (claims 5 min, takes 30)?
   - Delivered notification but order not arrived?

4. **UX Risk:**
   - Confusing status messages?
   - No manual refresh option (only auto-refresh)?
   - Can't contact driver directly?

### Questions to Answer

- What happens when...
  - Driver is stuck in traffic?
  - Restaurant runs out of items mid-preparation?
  - Wrong address entered?
  - Customer not available at delivery?

### Notes Template

```
TIME: [HH:MM]
ACTION: [What I did]
OBSERVATION: [What happened]
EXPECTED: [What should happen]
SEVERITY: [Critical/Major/Minor]
SCREENSHOT: [Yes/No]
```

### Success Criteria

Session is successful if we:
- Cover all 6 exploration areas
- Document at least 10 observations
- Find at least 2 UX improvement opportunities
- Validate real-time update accuracy
- Test at least 3 edge cases not in formal test cases
```

**Trainer Commentary:**

> "This is like having a QA mentor sitting next to you. Claude structured your exploration, suggested creative tests, and even gave you a documentation template."

**Hands-On (7 minutes):**

Participants create an exploratory testing session plan for:
```
"Shopping cart functionality in an e-commerce app - 45 minute session"
```

---

### **Topic 2: Creative Test Idea Generation (20 minutes)**

**Introduction (3 minutes):**

> "Sometimes we get stuck in routine testing. We test the same flows the same way. AI can inject creativity—suggesting scenarios you'd never think of."

**Demonstration (10 minutes):**

**Prompt:**

```
I'm testing a "Share on Social Media" button in a blog application.

Suggest 20 creative test scenarios that go beyond just "click and verify share." 
Think about edge cases, security, UX, performance, and bizarre user behaviors.

Make them progressively more creative (start normal, end with wild ideas).
```

**Expected Output:**

```markdown
## Creative Test Scenarios: Social Media Share Button

### Standard Tests (Expected Behaviors)

1. Click share, verify post appears on Facebook
2. Share to Twitter, check character limit handling for long titles
3. Share to LinkedIn, verify proper formatting
4. Cancel share dialog midway
5. Share without being logged into social platform

### Edge Cases (Less Obvious)

6. Click share button 10 times rapidly (race condition?)
7. Share URL with special characters in blog title
8. Share while offline (queue? error?)
9. Share from mobile browser with social app installed vs not installed
10. Share the same article twice (duplicate post handling?)

### Security & Privacy

11. Inspect shared link - does it contain session tokens?
12. Share button XSS vulnerability (inject script via blog title)
13. CSRF attack via auto-share link
14. Share button tracking - what analytics data leaked?
15. Share private/draft blog post (access control)

### UX & Accessibility

16. Share button keyboard navigation (Tab + Enter)
17. Screen reader announcement for share action
18. Share dialog with 300% browser zoom
19. Right-to-left language article sharing
20. Share with browser auto-translate enabled

### Performance & Technical

21. Click share during page load (button not fully initialized)
22. Share with browser extensions blocking scripts
23. Share in incognito/private mode
24. Share with VPN/different country (geo-restrictions?)
25. Memory leak from share modal not properly cleaning up

### Bizarre User Behaviors (Wild Ideas)

26. Share while simultaneously closing the tab
27. Middle-click share button (new tab behavior?)
28. Open share URL directly by inspecting network request
29. Share button mashed 1000 times in 10 seconds
30. Modify share dialog HTML via browser devtools before sharing

### Integration Failures

31. Social platform API rate limit exceeded
32. Facebook/Twitter API returns error 500
33. Share during social platform maintenance window
34. Social platform credentials expired mid-share
35. Image preview fails to generate for share

### Multi-variable Testing

36. Share while Bluetooth speaker connected (if audio in blog)
37. Share during battery saver mode (throttled requests?)
38. Share with Do Not Disturb scheduled post timing
39. Share from Progressive Web App vs browser
40. Share while screen recording/streaming

### Destructive Testing

41. Delete blog post immediately after sharing (broken link on social?)
42. Change blog post content right after sharing (preview mismatch?)
43. Ban user account mid-share
44. Server restart during share API call
45. Database failure when logging share analytics

### Time-Based Scenarios

46. Share exactly at midnight (timezone handling)
47. Schedule share and test at scheduled time
48. Share old blog post (years old, URL structure changed?)
49. Share future-dated post (if scheduled publishing exists)

### Compliance & Legal

50. Share in GDPR region (consent required?)
51. Share content with copyright images
52. Share age-restricted content
53. COPPA compliance if blog allows child users
```

**Trainer Commentary:**

> "Look at test #29: 'Mash button 1000 times.' Sounds silly, right? But this is exactly how bugs are found—someone mashing a button out of frustration finds a race condition. AI helps you think like creative chaos monkeys."

**Hands-On (7 minutes):**

Participants ask Claude for creative tests for:
```
"File upload feature - think of 25 creative test scenarios"
```

---

### **Topic 3: Risk-Based Testing Guidance (15 minutes)**

**Demonstration (8 minutes):**

**Prompt:**

```
I have limited time to test a new "Payment Gateway Integration" feature before release tomorrow.

Analyze the risks and provide:
1. Risk ranking (High/Medium/Low)
2. Must-test scenarios (if time for only 2 hours of testing)
3. Nice-to-test scenarios (if we get extra time)
4. Defer to production monitoring (acceptable risk)

Consider:
- Financial transactions involved
- PCI compliance requirements
- User trust implications
- Rollback difficulty
```

**Expected Output:**

```markdown
## Risk-Based Test Strategy: Payment Gateway Integration

### Critical Risks (MUST TEST - 2 Hours Available)

#### Risk 1: Payment Processing Failures [HIGH]
**Impact:** Revenue loss, customer frustration, legal issues
**Probability:** Medium (new integration)
**Time Budget:** 45 minutes

**Must-Test Scenarios:**
1. **Happy Path:** Successful payment with visa/mastercard
2. **Declined Card:** Proper error handling and user messaging
3. **Timeout:** Gateway timeout handling (don't double-charge!)
4. **Partial Failures:** Payment succeeded but order creation failed
5. **Retry Logic:** User clicks "Pay" multiple times rapidly
6. **Amount Accuracy:** Verify exact amount charged matches cart total

**Critical Test:**
```
SCENARIO: Gateway accepts payment but our system fails before confirming order
EXPECTED: Payment is refunded OR order is recovered
WHY: Double-charging or lost payment is unacceptable
```

---

#### Risk 2: Security Vulnerabilities [CRITICAL]
**Impact:** Data breach, PCI non-compliance, lawsuits, reputation damage
**Probability:** Medium-High (new code, external integration)
**Time Budget:** 30 minutes

**Must-Test Scenarios:**
1. **Card Data Handling:** Verify NO card numbers stored locally
2. **HTTPS Everywhere:** All payment requests use HTTPS
3. **SQL Injection:** Try injection in amount/card fields
4. **XSS:** Test reflected XSS via error messages
5. **Session Hijacking:** Payment requires fresh authentication
6. **CSRF Protection:** Verify anti-CSRF tokens on payment submission

**Critical Test:**
```
SCENARIO: Inspect network traffic during payment
EXPECTED: Card details only sent to gateway, never to our server
WHY: PCI DSS violation otherwise, massive fines
```

---

#### Risk 3: Transaction Integrity [HIGH]
**Impact:** Financial discrepancies, accounting nightmares
**Probability:** Medium
**Time Budget:** 30 minutes

**Must-Test Scenarios:**
1. **Idempotency:** Same request twice = one charge
2. **Currency Handling:** Correct currency symbol and amount
3. **Decimal Places:** $10.50 not charged as $1050 or $10.5
4. **Refund Flow:** Verify refunds work before go-live
5. **Transaction Logs:** All payments logged for audit

---

#### Risk 4: User Experience Catastrophes [MEDIUM-HIGH]
**Impact:** Cart abandonment, negative reviews
**Probability:** High (users encounter edge cases)
**Time Budget:** 15 minutes

**Must-Test Scenarios:**
1. **Loading States:** Don't allow double-click during processing
2. **Error Messages:** Clear, actionable (not "Error 500")
3. **Back Button:** Hit back during payment (safe?)
4. **Mobile Responsiveness:** Payment form works on small screens

---

### Medium Risks (TEST IF TIME PERMITS)

#### Risk 5: Third-Party Dependency [MEDIUM]
**Scenarios:**
- Gateway downtime simulation
- Slow gateway response (10+ seconds)
- Malformed gateway responses
- Gateway version mismatch

**Time: 15-20 minutes if available**

---

#### Risk 6: Edge Case Scenarios [MEDIUM]
**Scenarios:**
- $0.01 payment (minimum amount)
- $9,999.99 payment (maximum amount)
- International cards
- Prepaid cards
- Virtual cards (Privacy.com, etc.)

**Time: 20 minutes if available**

---

### Low Risks (DEFER or Production Monitoring)

#### Risk 7: Performance Under Load [LOW-MEDIUM]
**Why Low:** Payments are typically low-volume initially
**Strategy:** Monitor in production, have rollback plan
**Defer to:** Load testing in staging environment post-launch

#### Risk 8: Browser Compatibility [LOW]
**Why Low:** Modern payment gateways handle most browsers
**Strategy:** Test on Chrome, Safari; defer IE11 (if supported at all)
**Defer to:** User reports, analytics data

#### Risk 9: Analytics Tracking [LOW]
**Why Low:** Doesn't affect functionality
**Strategy:** Verify basic tracking works
**Defer to:** Marketing team validation post-launch

---

## Recommended 2-Hour Test Plan

| Time | Focus | Why |
|------|-------|-----|
| 0:00-0:45 | Payment processing flows | Core functionality |
| 0:45-1:15 | Security testing | PCI compliance, legal risk |
| 1:15-1:45 | Transaction integrity | Financial accuracy |
| 1:45-2:00 | UX critical paths | Prevent cart abandonment |

---

## Pre-Deployment Checklist

- [ ] At least 5 successful test payments processed
- [ ] Declined payment handled gracefully
- [ ] NO card data stored locally (verified)
- [ ] HTTPS enforced for all payment requests
- [ ] Idempotency tested (no double-charging)
- [ ] Refund tested at least once successfully
- [ ] Error messages are user-friendly
- [ ] Rollback procedure documented and ready

---

## Production Monitoring (First 24 Hours)

**Watch for:**
- Payment success rate (should be > 95%)
- Average payment processing time
- Gateway timeout frequency
- Error rate and types
- Refund request volume

**Alerts to Set:**
- Payment failure rate > 10% (immediate escalation)
- Gateway timeout > 5 seconds
- Any security-related errors (SQL injection attempts, etc.)

---

## Risk Acceptance

**Deferring to production:**
- Exotic card types (Discover, Diners Club) - monitor usage
- Performance under 1000+ concurrent payments - unlikely initially
- Comprehensive browser testing - cover top 3 browsers only

**Rationale:**
- Limited time forces prioritization
- Payment integrity and security are non-negotiable
- Other risks can be monitored and addressed post-launch
- Rollback plan exists if major issues surface
```

**Trainer Commentary:**

> "This is strategic testing. With unlimited time, we test everything. In reality, you never have enough time. AI helps you think like a risk-assessment professional—prioritize what matters."

**Hands-On (7 minutes):**

Participants create a risk-based test plan for:
```
Feature: Real-time chat support
Time available: 3 hours
Risks: Customer service quality, data privacy, performance
```

---

## 🎯 Module 1 Wrap-Up (10 minutes)

### **Recap & Key Takeaways**

**Ask participants:**

> "What surprised you most about AI-assisted manual testing?"

**Summarize key learnings:**

1. **Test Case Generation:** AI accelerates creation but YOU provide QA expertise
2. **Bug Analysis:** AI identifies patterns in logs/stacktraces you'd manually decode
3. **Exploratory Testing:** AI suggests creative scenarios you might miss
4. **Risk Assessment:** AI helps prioritize when time is limited

---

### **Practice Exercise (Take Home)**

**Assign this for later:**

```
Task: Use Claude to generate a complete test plan for a "Shopping Wishlist" feature

Feature Description:
- Users can add products to wishlist
- Wishlist persists across sessions
- Share wishlist via email/social media
- Move items from wishlist to cart
- Set price alert for wishlist items

Deliverable:
1. Equivalence Partitioning test cases
2. Boundary Value Analysis for wishlist limits
3. Decision Table for notifications
4. 3 exploratory testing scenarios
5. Risk-based test strategy

Use prompts learned today!
```

---

### **Q&A and Troubleshooting (10 minutes)**

Common questions to address:

**Q: "Won't AI make us lazy testers?"**

**A:** 
> "AI makes you *faster*, not lazy. You're still applying QA thinking, domain knowledge, and edge case creativity. AI is a tool, like automation frameworks—it amplifies your skills."

**Q: "How do I know if Claude's test cases are good enough?"**

**A:**
> "Review them critically! You're the QA expert. Claude generates, you validate. Over time, you'll refine your prompts to get better outputs. Think of it as code review—for test cases."

**Q: "What if Claude suggests something wrong?"**

**A:**
> "It happens! AI is probabilistic, not deterministic. Always validate suggestions. This is why we emphasize: AI augments, doesn't replace, your expertise."

---

## 📚 Trainer Resources

### **Backup Prompts (If Participants Struggle)**

If participants aren't getting good results, offer these refined prompts:

**Better Test Case Generation:**
```
Act as an experienced QA engineer with expertise in [domain].

Requirements:
[paste requirements]

Generate test cases using [technique]:
- Include test ID, description, steps, expected result
- Cover positive, negative, and edge cases
- Format as markdown table
- Add notes about assumptions
```

**Better Bug Analysis:**
```
You are a senior QA analyst. Analyze this bug report/log:

[paste bug/log]

Provide:
1. Summary (2-3 sentences)
2. Root cause hypothesis with confidence level
3. Affected components
4. Reproduction steps (if missing)
5. Recommended fix approach
6. Regression test ideas
```

---

### **Time Management Tips**

 If running behind:
- Skip some hands-on exercises, assign as homework
- Combine demos (show 2 concepts in one example)
- Use pre-prepared Claude responses (don't wait for live generation)

If ahead of schedule:
- Deep dive into one area based on participant interest
- Extra exploratory testing practice
- Preview Module 2 automation concepts

---

### **Participant Engagement Strategies**

1. **Poll frequently:** "How many of you have experienced this issue?"
2. **Share screens:** Let participants demo their Claude results
3. **Pair programming:** Have participants work in pairs on exercises
4. **Challenge mode:** "Can you create a prompt that stumps Claude?"

---

## ✅ Module 1 Complete!

**Next:** Module 2 - Automation Testing with Claude Code

Participants should now be able to:
- ✓ Use Claude Code for manual testing workflows
- ✓ Generate structured test cases with AI
- ✓ Analyze bugs and logs efficiently
- ✓ Plan exploratory testing sessions
- ✓ Apply risk-based testing strategies

**Break Time:** 15 minutes before Module 2

---

**Trainer Notes:**
- Ensure all participants have successfully used Claude at least 3 times
- Check that API keys are working for everyone
- Collect any questions for follow-up
- Gauge energy levels - adjust pace for Module 2 accordingly
