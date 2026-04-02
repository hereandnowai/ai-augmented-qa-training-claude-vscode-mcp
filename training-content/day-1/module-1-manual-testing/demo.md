# Module 1 Demo Scripts

## Live Demonstration Walkthroughs - Manual Testing with Claude Code

**Purpose:** Step-by-step scripts for trainer to demonstrate key concepts live.

---

## 🎬 Demo 1: First Claude Interaction (10 minutes)

### Setup
- Screen sharing enabled
- VS Code Insiders open
- Claude panel visible
- Sample e-commerce app codebase open

### Script

**[TRAINER SPEAKS]**

> "Let me show you how to start working with Claude Code. Watch my screen."

---

**Step 1: Open Claude Panel**

**[ACTION]**
- Click Claude icon in left sidebar
- Or: Cmd/Ctrl + Shift + P → "Claude: Open Chat"

**[TRAINER SPEAKS]**

> "The Claude panel appears. This is your AI QA assistant. Think of it as pair programming, but for testing."

---

**Step 2: First Prompt - Context Setting**

**[TYPE OUT LOUD]**

```
Hello Claude! I'm working on an e-commerce application. 
I'm a QA engineer responsible for testing the checkout flow.

Can you help me understand what types of testing activities you can assist with?
```

**[TRAINER SPEAKS WHILE TYPING]**

> "Notice I'm giving Claude context: 'e-commerce', 'checkout flow'. Context is crucial. The more specific you are, the better the response."

---

**[WAIT FOR RESPONSE]**

**[TRAINER SPEAKS]**

> "See Claude's response? It understood:
> - The domain (e-commerce)
> - My role (QA engineer)
> - The feature (checkout)
> 
> And it's offering relevant help: test cases, automation, edge cases. This contextual understanding is powerful."

---

**Step 3: Follow-Up Prompt - Specific Task**

**[TYPE OUT LOUD]**

```
Great! Let's start with test case generation.

I need to test the "Apply Coupon Code" functionality in the checkout.

Requirements:
- User can apply one coupon per order
- Coupon codes are 8 characters, alphanumeric
- Valid coupons show discount immediately
- Invalid coupons show error message
- Expired coupons show "Expired" error

Generate test cases using Equivalence Partitioning technique.
```

**[TRAINER SPEAKS]**

> "Now I'm being very specific:
> - Exact feature: 'Apply Coupon Code'
> - Clear requirements (bulleted list)
> - Requested technique: Equivalence Partitioning
> 
> Let's see what Claude generates..."

---

**[CLAUDE RESPONDS WITH TEST CASES]**

**[TRAINER SPEAKS]**

> "Look at this output! Claude:
> 1. Identified equivalence classes (valid/invalid)
> 2. Created test cases for each class
> 3. Formatted as a clean table
> 4. Even considered edge cases I didn't mention (empty input, special characters)
> 
> How long would this take you manually? 20 minutes? 30? Claude did it in 5 seconds."

---

**Step 4: Refinement**

**[TYPE OUT LOUD]**

```
Good! Now add boundary value analysis for the coupon code length (8 characters exactly).
```

**[TRAINER SPEAKS]**

> "See how I'm building on the previous response? Claude remembers our conversation context. No need to repeat everything."

---

**[CLAUDE ADDS BOUNDARY TEST CASES]**

**[TRAINER SPEAKS]**

> "Perfect! Now I have comprehensive test cases combining two techniques. 
> 
> **Key Takeaway:** Start broad, then refine. Claude is conversational—treat it like a discussion with a colleague."

---

### Demo Tips
- Type slowly so participants can follow
- Pause after each Claude response to highlight key points
- If Claude gives a suboptimal response, show how to refine the prompt
- Encourage questions during the demo

---

## 🎬 Demo 2: Bug Report Enhancement (15 minutes)

### Setup
- Have a real (anonymized) vague bug report ready
- Or use the scripted one below
- Split screen: bug report on left, Claude on right

### Script

**[TRAINER SPEAKS]**

> "Here's a real scenario many of you face: vague bug reports from customer support or end users."

---

**[SHOW VAGUE BUG REPORT]**

```
From: customer.support@company.com
Subject: App issue

The app isn't working right. Customer called and said 
something about not being able to complete their order. 
They sounded frustrated. Can you look into this?
```

**[TRAINER SPEAKS]**

> "Show of hands: Who has received bug reports like this?"
> 
> [Wait for hands]
> 
> "Exactly. This is useless for testing. Let's use Claude to create a proper bug report template."

---

**[TYPE IN CLAUDE]**

```
I received this bug report from customer support:

"The app isn't working right. Customer called and said something about 
not being able to complete their order. They sounded frustrated."

This lacks critical information. Help me create:

1. A list of questions to ask customer support/the customer
2. A proper bug report template
3. Hypotheses for what might be wrong (3 possible root causes)
4. Severity/Priority assessment once we have more info
5. Similar known issues to check

Context: E-commerce checkout application
```

**[TRAINER SPEAKS]**

> "I'm asking Claude to help me gather the RIGHT information before I even start debugging."

---

**[CLAUDE RESPONDS WITH STRUCTURED QUESTIONS]**

**[TRAINER SPEAKS]** *(Read some of Claude's questions out loud)*

> "Look at these questions Claude generated:
> - 'At what step in checkout did it fail?' (Specific!)
> - 'What error message appeared, if any?' (Actionable!)
> - 'Which payment method were they using?' (Technical context!)
> 
> These are the EXACT questions an experienced QA engineer would ask. Claude systematized this knowledge."

---

**[SCROLL TO BUG REPORT TEMPLATE]**

**[TRAINER SPEAKS]**

> "And here's the template Claude created. This ensures consistency across the team. New QA engineers can use this template to file bugs just like senior engineers."

---

**[CONTINUE IN CLAUDE]**

**[TYPE]**

```
Let's say we got these answers:

- Step: Payment submission (after clicking "Pay Now")
- Error: Page just spins, never completes
- Payment method: Credit card (Visa)
- Browser: Chrome 130 on Windows 11
- Reproducible: Yes, every time with this specific card

Now create the full bug report in JIRA format, including:
- Summary (one-line title)
- Description
- Steps to reproduce
- Expected vs Actual
- Severity and Priority with justification
- Suggested components to investigate
```

**[TRAINER SPEAKS]**

> "Now we have actual information. Let's see the professional bug report Claude creates..."

---

**[CLAUDE GENERATES COMPLETE BUG REPORT]**

**[TRAINER SPEAKS]** *(Highlight sections)*

> "Beautiful! This is JIRA-ready. Notice:
> 
> **Title:** '[CRITICAL] Payment submission fails with infinite loader on Visa transactions'
> - Clear, searchable, indicates severity
> 
> **Steps to Reproduce:** Numbered, specific, reproducible
> 
> **Severity: Critical** - Justified because it blocks revenue
> 
> **Priority: High** - Affects a major payment method
> 
> From vague complaint to actionable bug report in 2 minutes. How long does this usually take?"

---

**[BONUS: Show log analysis]**

**[TYPE]**

```
The developer checked logs and found this:

ERROR: PaymentGateway timeout after 30000ms
at paymentService.processVisa(line 234)
Caused by: java.net.SocketTimeoutException

What does this tell us and what should we test for regression?
```

**[CLAUDE ANALYZES LOG]**

**[TRAINER SPEAKS]**

> "Even log analysis! Claude identified:
> - Root cause: Gateway timeout
> - Affected component: Visa processing specifically
> - Regression tests needed
> 
> This is like having a senior engineer reviewing logs with you."

---

### Demo Tips
- Use a real bug your company had (anonymized) for authenticity
- Show the before/after dramatically (vague → professional)
- Emphasize time savings
- Let participants suggest information to add, then ask Claude live

---

## 🎬 Demo 3: Exploratory Testing Session Planning (15 minutes)

### Setup
- Choose a well-known application (e.g., Amazon, Netflix)
- Or use training demo app
- Focus on one feature

### Script

**[TRAINER SPEAKS]**

> "Exploratory testing is creative, unscripted. But even creativity benefits from structure. Let me show you how Claude helps plan exploratory sessions."

---

**[TYPE IN CLAUDE]**

```
I need to do a 45-minute exploratory testing session for the "Product Search" feature of an e-commerce platform.

What I know:
- Users can search by keyword
- Filters: category, price range, brand, rating
- Search suggests products as you type
- Results can be sorted (relevance, price, rating)

Help me create:
1. A testing charter (goal of this session)
2. Time breakdown (45 minutes split into focused areas)
3. 20 test ideas (mix of obvious and creative)
4. Specific edge cases to try
5. Things to observe and document
6. Success criteria for the session
```

**[TRAINER SPEAKS]**

> "I'm giving Claude:
> - Time constraint (45 minutes)
> - Feature scope (Product Search)
> - Some requirements (to guide suggestions)
> 
> Let's see the session plan..."

---

**[CLAUDE GENERATES SESSION PLAN]**

**[TRAINER SPEAKS - WALK THROUGH]**

> "Look at this structure:
> 
> **Charter:** 'Explore search functionality focusing on edge cases, performance, and UX inconsistencies.'
> - Clear objective for the session
> 
> **Time Breakdown:**
> - 0-10 min: Understand happy path
> - 10-25 min: Filter combinations and edge cases
> - 25-40 min: Performance and creative scenarios
> - 40-45 min: Document findings
> 
> This prevents aimless wandering. You stay focused."

---

**[SCROLL TO TEST IDEAS]**

**[TRAINER SPEAKS]**

> "Check out these creative test ideas Claude suggested:
> 
> **Obvious ones:**
> - Search for product that doesn't exist
> - Apply multiple filters simultaneously
> 
> **Creative ones:**
> - Search using emoji 🍕 (does it crash?)
> - Search with 500 characters (what's the limit?)
> - Apply contradictory filters (Price: $0-$10 AND Price: $100-$500)
> - Rapidly toggle filters on/off (race conditions?)
> 
> These last ones—these are the tests that find bugs. Would you have thought to try emoji? Maybe. But Claude reminds you systematically."

---

**[CONTINUE CONVERSATION]**

**[TYPE]**

```
During my session, I discovered:

1. Searching for "< script >" shows raw results (possible XSS?)
2. Selecting "Price: $0-$10" then "Price: $100+" shows no results instead of both ranges
3. Search suggestions stop appearing after 5 very fast searches (rate limiting?)

Help me:
- Assess severity of each finding
- Suggest next steps for investigation
- Create bug report titles
```

**[TRAINER SPEAKS]**

> "Now Claude helps me DURING exploration. It's like having a senior tester reviewing your findings in real-time."

---

**[CLAUDE RESPONDS WITH SEVERITY ASSESSMENT]**

**[TRAINER SPEAKS]**

> "Finding 1: Possible XSS → Critical, security team ASAP
> Finding 2: Filter logic bug → High, UX issue
> Finding 3: Rate limiting → Low, working as designed
> 
> Instant triage. You know where to focus energy."

---

### Demo Tips
- Choose a familiar application so participants relate
- Actually do 2-3 minutes of "live exploration" on screen
- Show how Claude adapts to your discoveries mid-session
- Emphasize that Claude doesn't replace exploration creativity, it enhances it

---

## 🎬 Demo 4: Decision Table Generation (10 minutes)

### Setup
- Have complex business rules ready
- Whiteboard or screen drawing tool available

### Script

**[TRAINER SPEAKS]**

> "Decision tables are perfect for complex business logic. But they're tedious to create manually. Let's automate this."

---

**[PRESENT SCENARIO]**

> "Scenario: Insurance premium calculation based on multiple factors:
> 
> - Driver age: Under 25 / 25-60 / Over 60
> - Accident history: 0 accidents / 1-2 / 3+ in last 5 years
> - Vehicle type: Sedan / SUV / Sports car
> 
> Premium adjustments:
> - Base premium: $1000/year
> - Under 25: +50%
> - Over 60: +25%
> - 1-2 accidents: +30%
> - 3+ accidents: +100%
> - SUV: +10%
> - Sports car: +75%
> 
> As a tester, you need to verify all combinations work correctly. That's 3 x 3 x 3 = 27 combinations!"

---

**[TYPE IN CLAUDE]**

```
Generate a decision table for insurance premium calculation:

Conditions:
1. Driver age: Under 25 / 25-60 / Over 60
2. Accident history: 0 / 1-2 / 3+ accidents (last 5 years)
3. Vehicle type: Sedan / SUV / Sports car

Actions (calculate premium):
- Base: $1000
- Under 25: +50%
- Over 60: +25%
- 1-2 accidents: +30%
- 3+ accidents: +100%
- SUV: +10%
- Sports car: +75%

Provide:
1. Complete decision table with all 27 rules
2. Calculated premium for each combination
3. Test cases for boundary combinations
4. Identify highest and lowest premium scenarios
```

**[TRAINER SPEAKS]**

> "I'm asking Claude to not just create the table, but also do the math. Let's see..."

---

**[CLAUDE GENERATES DECISION TABLE]**

**[TRAINER SPEAKS - SCROLL THROUGH]**

> "Incredible! Claude:
> 1. Created all 27 combinations
> 2. Calculated the exact premium for each
> 3. Identified edge cases:
>    - Highest risk: Under 25, 3+ accidents, Sports car = $3,750/year
>    - Lowest risk: 25-60, 0 accidents, Sedan = $1,000/year
> 
> Manually creating this table would take an hour. Claude did it in seconds, with calculations verified."

---

**[FOLLOW UP]**

**[TYPE]**

```
Now identify which combinations should be prioritized for testing if we only have time to test 10 scenarios instead of all 27.
```

**[CLAUDE PRIORITIZES]**

**[TRAINER SPEAKS]**

> "And now Claude is doing risk-based test selection! It suggests:
> - Test all 'extreme' combinations (highestlowest)
> - Test boundary scenarios (e.g., exactly 2 accidents vs 3)
> - Test most common real-world scenarios
> 
> This is strategic testing thinking, automated."

---

### Demo Tips
- Use drawing tool to visualize the decision tree first
- Show the "manual" approach (messy spreadsheet) vs Claude
- Emphasize calculation accuracy (Claude shows its work)
- Connect to real testing scenarios participants face

---

## 🎬 Demo 5: Quick Wins Collection (10 minutes)

### Purpose
Show rapid-fire examples of Claude helping with various QA tasks.

### Script

**[TRAINER SPEAKS]**

> "Let me show you 5 quick wins—things you can do TODAY with Claude:"

---

**Quick Win 1: Test Data Generation**

**[TYPE QUICKLY]**

```
Generate 10 realistic test users for an e-commerce platform:
- First name, last name, email, phone
- Mix of valid and edge case data
- Format as SQL INSERT statements
```

**[SHOW RESULT]**

> "Instant test data! Copy-paste into your database."

---

**Quick Win 2: Regex for Validation Testing**

**[TYPE]**

```
Create a regex that validates:
- Email with .com, .org, .net only
- Allows dots and plus signs in local part
- Domain must be 2+ characters

Then give me 5 valid and 5 invalid examples to test with.
```

**[SHOW RESULT]**

> "Regex AND test cases. No more guessing if your validation logic is correct."

---

**Quick Win 3: API Test Case Generation**

**[TYPE]**

```
API endpoint: POST /api/v1/orders

Required fields: user_id (integer), items (array), total (decimal)

Generate test cases covering:
- Valid requests
- Missing fields
- Wrong data types
- Boundary values
- SQL injection attempts

Format as JSON examples.
```

**[SHOW RESULT]**

> "Ready-to-use JSON payloads for your API tests."

---

**Quick Win 4: Error Message Review**

**[TYPE]**

```
Review these error messages for UX quality:

1. "Error 401: Unauthorized"
2. "Invalid input in field_23a"
3. "Database connection failed"
4. "Order processing failed"

Suggest user-friendly alternatives that are helpful but don't expose security details.
```

**[SHOW RESULT]**

> "Claude caught the problems:
> - 'field_23a' means nothing to users
> - 'Database connection failed' exposes architecture
> 
> And provided better alternatives. This improves user experience directly."

---

**Quick Win 5: Accessibility Checklist**

**[TYPE]**

```
Create an accessibility testing checklist for a login page covering WCAG 2.1 AA standards.

Include:
- Keyboard navigation
- Screen reader compatibility
- Color contrast
- Form labels
- Error handling

Format as a checklist with pass/fail criteria.
```

**[SHOW RESULT]**

> "Production-ready accessibility checklist in 10 seconds."

---

**[TRAINER SPEAKS]**

> "These are just 5 examples. Anything repetitive, structural, or requiring domain knowledge—Claude can help.
> 
> The question isn't 'Can Claude do this?' It's 'How can I prompt Claude to do this WELL?'"

---

### Demo Tips
- Move quickly to show variety
- Don't wait for full Claude responses, show first few lines then move on
- Encourage participants to try these immediately after demo
- Keep a "demo failures" backup—if Claude gives unexpected response, show how to refine

---

## 📋 Demo Best Practices for Trainers

### Before Demo
- [ ] Test all prompts in advance (Claude responses vary slightly)
- [ ] Have backup examples ready
- [ ] Check screen sharing clarity (fonts large enough?)
- [ ] Close unnecessary applications
- [ ] Ensure Claude API key has sufficient credits

### During Demo
- [ ] Type prompts out loud (narrative style)
- [ ] Pause after each Claude response to highlight key points
- [ ] Encourage interruptions for questions
- [ ] If Claude gives suboptimal response, use it as teaching moment: "Let's refine this prompt..."
- [ ] Show how to iterate on prompts

### After Demo
- [ ] Ask: "What surprised you most?"
- [ ] Share the exact prompts with participants (file or Slack)
- [ ] Give 5 minutes for participants to try it themselves
- [ ] Address any confusions immediately

---

## 🚨 Troubleshooting Demo Issues

### Issue: Claude Gives Generic Response

**Example:** You asked for test cases, got generic advice instead

**Fix Live:**
```
That's too general. I need specific, actionable test cases formatted as a table with columns: Test ID, Description, Steps, Expected Result. Generate 10 test cases for the requirement I mentioned.
```

**Teaching moment:** "See how I clarified? Be specific about format and quantity."

---

### Issue: Claude Response Too Long

**Fix Live:**
```
That's very detailed—thank you! Summarize the key points in 5 bullets.
```

**Teaching moment:** "You can always ask Claude to condense. Control the output length."

---

### Issue: Claude Misunderstands Context

**Fix Live:**
```
I think there's confusion. Let me clarify: [rephrase requirement more clearly]
```

**Teaching moment:** "If Claude misunderstands, the prompt likely lacked clarity. This happens—just rephrase."

---

### Issue: Technical Error (API timeout, etc.)

**Have Prepared:**
- Screenshots of expected responses
- Pre-written responses to paste

**Say:**
```
"Looks like we hit an API issue. This happens occasionally. Let me show you what the response typically looks like..."
```

**Then show backup screenshot**

---

## 🎯 Demo Success Metrics

After demos, participants should be able to:
- [ ] Open Claude and start a conversation
- [ ] Write effective QA prompts
- [ ] Recognize when Claude gives good vs. suboptimal responses
- [ ] Refine prompts when needed
- [ ] Apply techniques to their actual work

---

**Demo Scripts Version:** 1.0  
**Recommended Demo Time:** 60 minutes total across Module 1  
**Difficulty:** Beginner-friendly with advanced tips
