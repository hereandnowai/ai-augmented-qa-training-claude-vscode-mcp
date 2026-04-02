# Module 2: Automation Testing with Claude Code

## Trainer Guide - Day 1, Module 2 (4 Hours)

**Session Duration:** 4 hours (240 minutes)  
**Learning Objectives:**
- Generate automation scripts using Claude (Playwright, Selenium, API tests)
- Build Page Object Model frameworks with AI assistance
- Debug and stabilize flaky tests using Claude
- Execute regression and smoke test suites autonomously

---

## ⏱️ Session Timeline

| Time | Topic | Duration | Type |
|------|-------|----------|------|
| 0:00-1:00 | 2.1 Automation Script Generation | 60 min | Demo + Hands-on |
| 1:00-2:00 | 2.2 Page Object Model & Framework Design | 60 min | Architecture + Lab |
| 2:00-3:00 | 2.3 AI Debugging & Test Stability | 60 min | Debug Session |
| 3:00-4:00 | 2.4 Regression & Smoke Suite Execution | 60 min | Hands-on + Q&A |

---

## 📖 Section 2.1: Automation Script Generation (60 min)

### **Trainer Introduction (5 minutes)**

**Say to participants:**

> "If Module 1 was about using AI to think about testing, Module 2 is about using AI to DO the testing—automatically.
>
> Here's what's revolutionary: You can describe what you want to test in plain English, and Claude generates the automation code. No more staring at blank test files wondering where to start.
>
> But—and this is crucial—you still need to understand the code Claude generates. We're not creating blind copy-pasters. We're creating AI-augmented automation engineers who can read, review, and improve generated code."

---

### **Topic 1: Playwright Script Generation (20 minutes)**

**Why Playwright?**
- Modern, fast, multi-browser
- Great debugging tools
- Excellent for CI/CD
- Claude knows Playwright well

**Demonstration:**

**[TYPE IN CLAUDE]**

```
Generate a Playwright test script for login functionality.

Requirements:
- Navigate to https://example.com/login
- Test successful login:
  - Enter username: "testuser@example.com"
  - Enter password: "SecurePass123"
  - Click login button
  - Verify dashboard page loads
  - Verify welcome message contains username

Include:
- Proper test structure with describe/test blocks
- Assertions using expect()
- Comments explaining each step
- Timeout handling

Use TypeScript syntax.
```

**Expected Claude Output:**

```typescript
import { test, expect } from '@playwright/test';

test.describe('Login Functionality', () => {
  
  test('should login successfully with valid credentials', async ({ page }) => {
    // Navigate to login page
    await page.goto('https://example.com/login');
    
    // Wait for page to load
    await expect(page).toHaveTitle(/Login/);
    
    // Enter credentials
    await page.fill('input[name="email"]', 'testuser@example.com');
    await page.fill('input[name="password"]', 'SecurePass123');
    
    // Click login button
    await page.click('button[type="submit"]');
    
    // Wait for navigation to dashboard
    await page.waitForURL('**/dashboard');
    
    // Verify dashboard loaded
    await expect(page).toHaveURL(/dashboard/);
    await expect(page.locator('.page-title')).toHaveText('Dashboard');
    
    // Verify welcome message
    const welcomeMessage = await page.locator('.welcome-message').textContent();
    expect(welcomeMessage).toContain('testuser');
    
    console.log('✓ Login test passed');
  });

  test('should show error for invalid password', async ({ page }) => {
    await page.goto('https://example.com/login');
    
    // Enter invalid credentials
    await page.fill('input[name="email"]', 'testuser@example.com');
    await page.fill('input[name="password"]', 'WrongPassword');
    await page.click('button[type="submit"]');
    
    // Verify error message
    await expect(page.locator('.error-message')).toBeVisible();
    await expect(page.locator('.error-message')).toHaveText(/Invalid credentials/);
    
    // Verify still on login page
    await expect(page).toHaveURL(/login/);
  });
});
```

**Trainer Commentary:**

> "See what Claude generated:
> - Proper Playwright syntax
> - Multiple test scenarios
> - Assertions that actually make sense
> - Even added a negative test case we didn't explicitly ask for
>
> **Important:** Review this code. Is it good? Yes! Would you change anything? Maybe locator strategies, maybe add more waits. This is the skill—reviewing AI-generated code critically."

---

**Hands-On Task (15 minutes):**

Participants generate their own Playwright test:

```
Create a Playwright test for "Add to Cart" functionality:

URL: https://demo.opencart.com
Steps:
1. Search for "MacBook"
2. Click on first result
3. Click "Add to Cart" button
4. Verify success message appears
5. Verify cart count updates
6. Navigate to cart page
7. Verify MacBook is in cart

Include proper waits and assertions.
```

---

### **Topic 2: Selenium Script Generation (15 minutes)**

**Quick Demo (Selenium for comparison):**

**[TYPE IN CLAUDE]**

```
Convert my Playwright test to Selenium WebDriver using Python.

Original Playwright test: [paste previous test]

Requirements:
- Use Python with Selenium
- Use unittest framework
- Include explicit waits
- Add setup and teardown methods
- Use Chrome driver
```

**Expected Output (Python Selenium):**

```python
import unittest
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.chrome.service import Service
from webdriver_manager.chrome import ChromeDriverManager

class LoginTest(unittest.TestCase):
    
    def setUp(self):
        """Set up test fixtures"""
        self.driver = webdriver.Chrome(
            service=Service(ChromeDriverManager().install())
        )
        self.driver.implicitly_wait(10)
        self.driver.maximize_window()
    
    def test_successful_login(self):
        """Test login with valid credentials"""
        driver = self.driver
        wait = WebDriverWait(driver, 10)
        
        # Navigate to login page
        driver.get("https://example.com/login")
        
        # Enter credentials
        email_field = wait.until(
            EC.presence_of_element_located((By.NAME, "email"))
        )
        email_field.send_keys("testuser@example.com")
        
        password_field = driver.find_element(By.NAME, "password")
        password_field.send_keys("SecurePass123")
        
        # Click login
        login_button = driver.find_element(By.CSS_SELECTOR, "button[type='submit']")
        login_button.click()
        
        # Verify dashboard
        wait.until(EC.url_contains("dashboard"))
        self.assertIn("dashboard", driver.current_url)
        
        # Verify welcome message
        welcome_msg = wait.until(
            EC.presence_of_element_located((By.CLASS_NAME, "welcome-message"))
        )
        self.assertIn("testuser", welcome_msg.text)
        
        print("✓ Login test passed")
    
    def tearDown(self):
        """Clean up after test"""
        self.driver.quit()

if __name__ == "__main__":
    unittest.main()
```

**Trainer Commentary:**

> "Claude converted the test to a completely different framework! Same logic, different syntax. This is powerful for teams migrating between tools or working across tech stacks."

---

### **Topic 3: API Test Generation (20 minutes)**

**Demonstration:**

```
Generate API automation tests for a user registration endpoint.

Endpoint: POST https://api.example.com/v1/users/register

Request body:
{
  "email": "user@example.com",
  "password": "SecurePass123",
  "firstName": "John",
  "lastName": "Doe"
}

Success response (201):
{
  "userId": "12345",
  "email": "user@example.com",
  "createdAt": "2026-04-02T10:30:00Z"
}

Error responses:
- 400: Invalid email format
- 409: Email already registered
- 422: Password too weak

Generate tests using:
1. Python with requests library
2. Include positive and negative test cases
3. Validate response structure and status codes
4. Include setup/teardown for test data cleanup
```

**Expected Output:**

```python
import requests
import pytest
import json
from datetime import datetime

class TestUserRegistration:
    
    BASE_URL = "https://api.example.com/v1"
    
    @pytest.fixture(autouse=True)
    def setup(self):
        """Setup test data"""
        self.valid_user = {
            "email": f"testuser_{datetime.now().timestamp()}@example.com",
            "password": "SecurePass123!",
            "firstName": "Test",
            "lastName": "User"
        }
        self.created_user_ids = []
        
        yield
        
        # Cleanup: Delete created test users
        for user_id in self.created_user_ids:
            requests.delete(f"{self.BASE_URL}/users/{user_id}")
    
    def test_successful_registration(self):
        """Test user registration with valid data"""
        response = requests.post(
            f"{self.BASE_URL}/users/register",
            json=self.valid_user,
            headers={"Content-Type": "application/json"}
        )
        
        # Verify status code
        assert response.status_code == 201, f"Expected 201, got {response.status_code}"
        
        # Verify response structure
        data = response.json()
        assert "userId" in data
        assert "email" in data
        assert "createdAt" in data
        
        # Verify data correctness
        assert data["email"] == self.valid_user["email"]
        
        # Store for cleanup
        self.created_user_ids.append(data["userId"])
        
        print(f"✓ User registered successfully: {data['userId']}")
    
    def test_registration_invalid_email(self):
        """Test registration with invalid email format"""
        invalid_user = self.valid_user.copy()
        invalid_user["email"] = "not-an-email"
        
        response = requests.post(
            f"{self.BASE_URL}/users/register",
            json=invalid_user
        )
        
        assert response.status_code == 400
        assert "error" in response.json()
        assert "email" in response.json()["error"].lower()
    
    def test_registration_duplicate_email(self):
        """Test registration with already registered email"""
        # First registration (should succeed)
        first_response = requests.post(
            f"{self.BASE_URL}/users/register",
            json=self.valid_user
        )
        assert first_response.status_code == 201
        self.created_user_ids.append(first_response.json()["userId"])
        
        # Second registration (should fail - duplicate)
        second_response = requests.post(
            f"{self.BASE_URL}/users/register",
            json=self.valid_user
        )
        
        assert second_response.status_code == 409
        error_data = second_response.json()
        assert "already registered" in error_data["error"].lower()
    
    def test_registration_weak_password(self):
        """Test registration with weak password"""
        weak_pass_user = self.valid_user.copy()
        weak_pass_user["password"] = "123"
        
        response = requests.post(
            f"{self.BASE_URL}/users/register",
            json=weak_pass_user
        )
        
        assert response.status_code == 422
        assert "password" in response.json()["error"].lower()
    
    @pytest.mark.parametrize("field", ["email", "password", "firstName", "lastName"])
    def test_registration_missing_required_fields(self, field):
        """Test registration with missing required fields"""
        incomplete_user = self.valid_user.copy()
        del incomplete_user[field]
        
        response = requests.post(
            f"{self.BASE_URL}/users/register",
            json=incomplete_user
        )
        
        assert response.status_code == 400
        assert field in response.json()["error"].lower()
```

**Trainer Commentary:**

> "API tests in minutes! Notice:
> - Proper setup/teardown (test data cleanup)
> - Parametrized tests (one test, multiple scenarios)
> - Comprehensive coverage (happy path + all error cases)
> - Real-world patterns (unique emails using timestamps)
>
> This is production-ready code."

---

**Hands-On (remaining time):**

Participants generate API tests for an endpoint of their choice or use this:

```
POST /api/v1/orders
Create an order with items, calculate total, validate stock availability
Include tests for:
- Valid order creation
- Out-of-stock items
- Invalid product IDs
- Exceeding quantity limits
```

---

## 📖 Section 2.2: Page Object Model & Framework Design (60 min)

### **Topic: Building POM with Claude (40 minutes)**

**Explanation (5 minutes):**

> "Page Object Model separates test logic from page interactions. Instead of repeating `page.click('.login-button')` everywhere, you have `loginPage.clickLoginButton()`. 
>
> Maintenance becomes easy: if a locator changes, update ONE place, not 50 tests."

---

**Demonstration (25 minutes):**

**[TYPE IN CLAUDE]**

```
Design a Page Object Model structure for an e-commerce application with these pages:

1. Home Page
   - Search for products
   - Navigate to categories
   - View cart

2. Product Page
   - Add to cart
   - Select quantity
   - Read reviews

3. Cart Page
   - Update quantities
   - Remove items
   - Proceed to checkout

4. Checkout Page
   - Enter shipping info
   - Select payment method
   - Complete order

Generate:
- Folder structure
- Base page class (with common methods)
- Individual page classes (with locators and methods)
- Sample test using these page objects
- Use Playwright with TypeScript
```

**Expected Output:**

```
Folder Structure:
project/
├── pages/
│   ├── BasePage.ts
│   ├── HomePage.ts
│   ├── ProductPage.ts
│   ├── CartPage.ts
│   └── CheckoutPage.ts
├── tests/
│   └── checkout.spec.ts
└── playwright.config.ts
```

**BasePage.ts:**
```typescript
import { Page } from '@playwright/test';

export class BasePage {
  constructor(protected page: Page) {}

  async navigate(url: string) {
    await this.page.goto(url);
  }

  async click(selector: string) {
    await this.page.click(selector);
  }

  async fill(selector: string, value: string) {
    await this.page.fill(selector, value);
  }

  async getText(selector: string): Promise<string> {
    return await this.page.textContent(selector) || '';
  }

  async waitForElement(selector: string, timeout = 5000) {
    await this.page.waitForSelector(selector, { timeout });
  }

  async takeScreenshot(name: string) {
    await this.page.screenshot({ path: `screenshots/${name}.png` });
  }
}
```

**HomePage.ts:**
```typescript
import { BasePage } from './BasePage';
import { Page } from '@playwright/test';

export class HomePage extends BasePage {
  // Locators
  private readonly searchInput = 'input[name="search"]';
  private readonly searchButton = 'button[type="submit"]';
  private readonly cartIcon = '.cart-icon';
  private readonly cartCount = '.cart-count';

  constructor(page: Page) {
    super(page);
  }

  async searchProduct(productName: string) {
    await this.fill(this.searchInput, productName);
    await this.click(this.searchButton);
    await this.page.waitForURL('**/search**');
  }

  async viewCart() {
    await this.click(this.cartIcon);
    await this.page.waitForURL('**/cart');
  }

  async getCartCount(): Promise<number> {
    const text = await this.getText(this.cartCount);
    return parseInt(text) || 0;
  }
}
```

**ProductPage.ts:**
```typescript
import { BasePage } from './BasePage';
import { Page } from '@playwright/test';

export class ProductPage extends BasePage {
  private readonly addToCartButton = 'button.add-to-cart';
  private readonly quantityInput = 'input[name="quantity"]';
  private readonly productTitle = 'h1.product-title';
  private readonly productPrice = '.product-price';
  private readonly successMessage = '.alert-success';

  constructor(page: Page) {
    super(page);
  }

  async setQuantity(quantity: number) {
    await this.fill(this.quantityInput, quantity.toString());
  }

  async addToCart() {
    await this.click(this.addToCartButton);
    await this.waitForElement(this.successMessage);
  }

  async getProductName(): Promise<string> {
    return await this.getText(this.productTitle);
  }

  async getProductPrice(): Promise<number> {
    const priceText = await this.getText(this.productPrice);
    return parseFloat(priceText.replace('$', ''));
  }
}
```

**Sample Test Using POM:**
```typescript
import { test, expect } from '@playwright/test';
import { HomePage } from '../pages/HomePage';
import { ProductPage } from '../pages/ProductPage';
import { CartPage } from '../pages/CartPage';

test.describe('E-commerce Checkout Flow', () => {
  
  test('should complete product purchase', async ({ page }) => {
    // Initialize page objects
    const homePage = new HomePage(page);
    const productPage = new ProductPage(page);
    const cartPage = new CartPage(page);

    // Navigate and search
    await homePage.navigate('https://example-shop.com');
    await homePage.searchProduct('Laptop');

    // Click first product (simplified - would use product list page)
    await page.click('.product-item:first-child');

    // Add to cart
    await productPage.setQuantity(2);
    const productName = await productPage.getProductName();
    await productPage.addToCart();

    // Verify cart
    await homePage.viewCart();
    const itemsInCart = await cartPage.getItemCount();
    expect(itemsInCart).toBe(1);

    const cartProductName = await cartPage.getProductName(0);
    expect(cartProductName).toBe(productName);

    console.log('✓ Checkout test passed');
  });
});
```

**Trainer Commentary:**

> "Look at this architecture:
> - **BasePage:** Common methods all pages use (click, fill, wait)
> - **Individual Pages:** Each page has its locators and methods
> - **Tests:** Clean, readable—no raw selectors!
> - **Maintenance:** Change '.cart-icon' locator? Fix it once in HomePage.ts
>
> Claude designed this entire structure. You'd typically spend hours setting this up. Claude did it in 30 seconds."

---

**Hands-On (10 minutes):**

Participants create a POM for a simple login flow:
- Login page
- Dashboard page
- Test that uses both

---

## 📖 Section 2.3: AI Debugging & Test Stability (60 min)

### **Topic 1: Debugging Flaky Tests (30 minutes)**

**Scenario:**

> "You have a test that passes sometimes, fails sometimes. Classic flaky test. Let's use Claude to debug."

**Demonstration:**

**[SHOW FAILING TEST]**

```typescript
test('verify product details', async ({ page }) => {
  await page.goto('https://shop.com/product/123');
  
  // ❌ Sometimes fails here
  const price = await page.textContent('.price');
  expect(price).toBe('$99.99');
  
  // ❌ Sometimes fails here
  await page.click('.add-to-cart');
  expect(await page.textContent('.cart-count')).toBe('1');
});
```

**Failure log:**
```
Error: Timeout 5000ms exceeded waiting for selector ".price"
```

---

**[TYPE IN CLAUDE]**

```
My Playwright test is flaky. Sometimes it passes, sometimes fails with timeout errors.

Failing test:
[paste test above]

Error:
[paste error]

The page loads dynamic content via JavaScript. Help me:
1. Identify likely causes of flakiness
2. Suggest fixes with robust waiting strategies
3. Rewrite the test to be stable
4. Add debugging tips for future failures
```

**Expected Claude Response:**

```markdown
## Flaky Test Analysis

### Likely Causes:
1. **Race Condition:** Test tries to access `.price` before JavaScript renders it
2. **No Explicit Waits:** Relying on implicit timeouts
3. **Dynamic Content Loading:** Elements appear after data fetch completes
4. **Network Variability:** Sometimes API responds fast, sometimes slow

### Recommended Fixes:

**Issue 1: Element Not Ready**
Instead of:
```typescript
const price = await page.textContent('.price');
```

Use:
```typescript
// Wait for element to be visible
await page.waitForSelector('.price', { state: 'visible' });
const price = await page.textContent('.price');
```

**Issue 2: State After Click**
Instead of:
```typescript
await page.click('.add-to-cart');
expect(await page.textContent('.cart-count')).toBe('1');
```

Use:
```typescript
await page.click('.add-to-cart');
// Wait for cart update animation/API call to complete
await page.waitForFunction(
  () => document.querySelector('.cart-count')?.textContent === '1',
  { timeout: 10000 }
);
const cartCount = await page.textContent('.cart-count');
expect(cartCount).toBe('1');
```

### Rewritten Stable Test:

```typescript
test('verify product details - stable version', async ({ page }) => {
  // Navigate
  await page.goto('https://shop.com/product/123');
  
  // Wait for page to be fully loaded
  await page.waitForLoadState('networkidle');
  
  // Wait for price element and verify
  await page.waitForSelector('.price', { state: 'visible', timeout: 10000 });
  const price = await page.textContent('.price');
  expect(price).toBe('$99.99');
  
  // Get initial cart count
  const initialCartCount = await page.textContent('.cart-count');
  
  // Click add to cart
  await page.click('.add-to-cart', { force: false }); // Don't force - ensure clickable
  
  // Wait for cart count to change
  await page.waitForFunction(
    (initial) => {
      const current = document.querySelector('.cart-count')?.textContent;
      return current !== initial;
    },
    initialCartCount,
    { timeout: 10000 }
  );
  
  // Verify final count
  const finalCartCount = await page.textContent('.cart-count');
  expect(finalCartCount).toBe('1');
});
```

### Debugging Tips:

1. **Add Screenshots on Failure:**
```typescript
test.afterEach(async ({ page }, testInfo) => {
  if (testInfo.status !== 'passed') {
    await page.screenshot({ 
      path: `screenshots/failure-${testInfo.title}.png`,
      fullPage: true 
    });
  }
});
```

2. **Log Network Requests:**
```typescript
page.on('request', request => console.log('>>>', request.method(), request.url()));
page.on('response', response => console.log('<<<', response.status(), response.url()));
```

3. **Slow Down Execution (Debug Mode):**
```typescript
test.use({ launchOptions: { slowMo: 100 } });
```

4. **Use Playwright Inspector:**
```bash
PWDEBUG=1 npx playwright test
```

### Prevention Checklist:
- [ ] Use explicit waits instead of sleeps
- [ ] Wait for network idle when appropriate
- [ ] Check element state before interacting (visible, enabled)
- [ ] Don't use fixed `wait(5000)` - use dynamic conditions
- [ ] Add retry logic for known intermittent issues
- [ ] Run tests multiple times locally before committing
```

**Trainer Commentary:**

> "Claude not only fixed the test but taught WHY it was flaky and HOW to prevent it. This is learning while debugging. Over time, you internalize these patterns."

---

### **Topic 2: Error Analysis (15 minutes)**

**Quick Demo:**

**[SHOW ERROR]**
```
Error: element not found: .submit-button
  at ProductPage.submitOrder (ProductPage.ts:45)
  at tests/checkout.spec.ts:23
```

**[TYPE IN CLAUDE]**

```
My test failed with this error:
[paste error]

The test was trying to submit an order. This worked yesterday. Help me:
1. Interpret the error
2. Suggest debugging steps
3. List possible causes (ranked by likelihood)
4. Provide updated code if it's a code issue
```

**Claude provides:**
- Diagnosis: Element selector changed or element not rendered
- Steps: Inspect page, check selector, check JavaScript errors
- Fixes: Updated selector or wait strategy

---

### **Hands-On (15 minutes):**

Give participants a broken test to fix using Claude:

```typescript
// This test is broken - use Claude to fix it
test('filter products by price', async ({ page }) => {
  await page.goto('/products');
  await page.click('#filter-price');
  const results = await page.$$('.product-item');
  expect(results.length).toBe(10);
});

// Errors encountered:
// - Sometimes filter doesn't apply
// - Product count varies
// - Occasionally timeout errors
```

---

## 📖 Section 2.4: Regression & Smoke Suite Execution (60 min)

### **Topic: Building Test Suites with Claude (30 minutes)**

**Demonstration:**

**[TYPE IN CLAUDE]**

```
Design a test automation strategy for an e-commerce platform with:

1. Smoke Test Suite: Quick validation (< 10 minutes)
   - Login works
   - Home page loads
   - Search works
   - Add to cart works
   - Checkout page accessible

2. Regression Test Suite: Comprehensive validation (< 60 minutes)
   - All smoke tests
   - User registration
   - Product filtering/sorting
   - Complete checkout flow
   - Order history
   - Profile management

For each suite, provide:
- Which tests to include
- POM-based test structure
- How to tag/organize tests
- Playwright config for running each suite
- CI/CD integration approach

Use Playwright test annotations and tags.
```

**Expected Output will include:**

```typescript
// tests/smoke/login.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Smoke: Login', () => {
  test('critical: user can login @smoke @critical', async ({ page }) => {
    // Test implementation
  });
});

// tests/regression/checkout.spec.ts
test.describe('Regression: Checkout Flow', () => {
  test('complete purchase flow @regression', async ({ page }) => {
    // Full checkout test
  });
});
```

**playwright.config.ts:**
```typescript
export default defineConfig({
  projects: [
    {
      name: 'smoke',
      testMatch: /.*smoke.*.spec.ts/,
      retries: 2,
      timeout: 30000,
    },
    {
      name: 'regression',
      testMatch: /.*spec.ts/,
      retries: 1,
      timeout: 60000,
    },
  ],
});
```

**Run commands:**
```bash
# Smoke tests only
npx playwright test --project=smoke

# Regression suite
npx playwright test --project=regression

# By tags
npx playwright test --grep @smoke
npx playwright test --grep @critical
```

---

### **Topic: Execution with Sonnet vs Opus (15 minutes)**

**Explain:**

> "Sonnet vs Opus choice matters in execution:
>
> **Use Sonnet for:**
> - Generating straightforward tests
> - Quick script fixes
> - Smoke test suite
> - Fast iteration
>
> **Use Opus for:**
> - Complex test scenarios
> - Deep framework architecture
> - Regression suite analysis
> - Root cause debugging"

---

### **Hands-On: Build Your Own Suite (15 minutes)**

Participants create a mini test suite:

```
Task: Create 3 tests for your domain
- 1 smoke test (critical path)
- 2 regression tests (detailed scenarios)

Use Claude to generate:
- Test code
- Page objects
- Test configuration
- Documentation
```

---

## 🎯 Module 2 Wrap-Up (10 minutes)

### **Key Takeaways**

1. **Code Generation:** AI writes tests fast, YOU review critically
2. **Framework Design:** Claude can architect entire test frameworks
3. **Debugging:** AI accelerates root cause analysis
4. **Test Suites:** Strategic organization (smoke vs regression)

### **Practice Exercise (Take Home)**

```
Build a complete test automation project:

Feature: Shopping cart in your favorite e-commerce site
- Create POM structure
- Write 5 smoke tests
- Write 10 regression tests
- Add CI/CD configuration
- Document setup instructions

Use Claude for ALL code generation, but review and customize.
```

---

## 📚 Trainer Resources

### **Common Issues:**

**"Claude's code doesn't run"**
- Check syntax for correct framework version
- Verify imports are available
- Ask Claude: "Update this for Playwright v1.40"

**"Locators are wrong"**
- Claude guesses locators without seeing the actual page
- Always verify and update selectors
-Ask Claude to suggest multiple locator strategies

**"Test is too simple/complex"**
- Refine prompt: "Make it more robust" or "Simplify this"
- Iterate with Claude

---

**Module 2 Complete!**

**Next:** Lunch break, then Day 2 - MCP Integration & Agentic AI

---

**Trainer Note:** Ensure participants have at least one working automation script generated by Claude before ending Module 2.
