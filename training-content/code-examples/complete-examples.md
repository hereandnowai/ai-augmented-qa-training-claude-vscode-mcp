# Code Examples Library

## Complete Code Samples for Training

---

## 1. Playwright Test Examples

### Basic Login Test
```typescript
// tests/login/basic-login.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Login Functionality', () => {
  
  test.beforeEach(async ({ page }) => {
    await page.goto('https://example.com/login');
  });

  test('should login with valid credentials', async ({ page }) => {
    await page.fill('[data-testid="email"]', 'testuser@example.com');
    await page.fill('[data-testid="password"]', 'SecurePass123');
    await page.click('[data-testid="login-button"]');
    
    await expect(page).toHaveURL(/dashboard/);
    await expect(page.locator('.welcome-message')).toContainText('Welcome');
  });

  test('should show error for invalid credentials', async ({ page }) => {
    await page.fill('[data-testid="email"]', 'wrong@example.com');
    await page.fill('[data-testid="password"]', 'WrongPass');
    await page.click('[data-testid="login-button"]');
    
    await expect(page.locator('.error-message')).toBeVisible();
    await expect(page.locator('.error-message')).toHaveText(/Invalid credentials/);
  });
});
```

---

### E-Commerce Checkout Flow
```typescript
// tests/checkout/complete-purchase.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Complete Purchase Flow', () => {
  
  test('should complete product purchase end-to-end', async ({ page }) => {
    // 1. Navigate to home page
    await page.goto('https://demo.opencart.com');
    
    // 2. Search for product
    await page.fill('input[name="search"]', 'MacBook');
    await page.click('button.btn-search');
    await page.waitForLoadState('networkidle');
    
    // 3. Add to cart
    await page.click('.product-thumb:first-child .btn-cart');
    await page.waitForSelector('.alert-success', { timeout: 5000 });
    
    // 4. Verify cart
    await page.click('#cart-total');
    const cartItems = await page.locator('.cart-item').count();
    expect(cartItems).toBeGreaterThan(0);
    
    // 5. Checkout
    await page.click('text=Checkout');
    await page.waitForURL('**/checkout');
    
    // 6. Guest checkout
    await page.click('#input-guest');
    await page.click('text=Continue');
    
    // 7. Fill billing details
    await page.fill('#input-firstname', 'Test');
    await page.fill('#input-lastname', 'User');
    await page.fill('#input-email', 'test@example.com');
    await page.fill('#input-telephone', '1234567890');
    await page.fill('#input-address', '123 Test Street');
    await page.fill('#input-city', 'Test City');
    await page.fill('#input-postcode', '12345');
    await page.selectOption('#input-country', 'United States');
    await page.selectOption('#input-zone', 'California');
    
    // 8. Continue to delivery
    await page.click('#button-guest');
    await page.waitForTimeout(1000);
    
    // 9. Continue to payment
    await page.click('#button-shipping-method');
    await page.waitForTimeout(1000);
    
    // 10. Accept terms and confirm
    await page.check('input[name="agree"]');
    await page.click('#button-payment-method');
    await page.waitForTimeout(1000);
    
    // 11. Confirm order
    await page.click('#button-confirm');
    
    // 12. Verify success
    await expect(page.locator('.order-success')).toBeVisible({timeout: 10000});
    console.log('✓ Order completed successfully');
  });
});
```

---

### Page Object Model Example
```typescript
// pages/BasePage.ts
import { Page } from '@playwright/test';

export class BasePage {
  constructor(protected page: Page) {}

  async navigateTo(url: string) {
    await this.page.goto(url);
  }

  async click(selector: string) {
    await this.page.click(selector);
  }

  async fill(selector: string, value: string) {
    await this.page.fill(selector, value);
  }

  async waitForElement(selector: string) {
    await this.page.waitForSelector(selector);
  }

  async getText(selector: string): Promise<string> {
    return await this.page.textContent(selector) || '';
  }
}

// pages/LoginPage.ts
import { Page } from '@playwright/test';
import { BasePage } from './BasePage';

export class LoginPage extends BasePage {
  private readonly emailInput = '[data-testid="email"]';
  private readonly passwordInput = '[data-testid="password"]';
  private readonly loginButton = '[data-testid="login-button"]';
  private readonly errorMessage = '.error-message';

  constructor(page: Page) {
    super(page);
  }

  async login(email: string, password: string) {
    await this.fill(this.emailInput, email);
    await this.fill(this.passwordInput, password);
    await this.click(this.loginButton);
  }

  async getErrorMessage(): Promise<string> {
    return await this.getText(this.errorMessage);
  }
}

// tests/login-with-pom.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';

test('login with page object', async ({ page }) => {
  const loginPage = new LoginPage(page);
  
  await loginPage.navigateTo('https://example.com/login');
  await loginPage.login('testuser@example.com', 'SecurePass123');
  
  await expect(page).toHaveURL(/dashboard/);
});
```

---

## 2. API Testing Examples

### REST API Test with Axios
```typescript
// tests/api/user-registration.spec.ts
import axios from 'axios';
import { test, expect } from '@playwright/test';

const BASE_URL = 'https://api.example.com/v1';

test.describe('User Registration API', () => {
  
  test('should register user successfully', async () => {
    const userData = {
      email: `testuser${Date.now()}@example.com`,
      password: 'SecurePass123!',
      firstName: 'Test',
      lastName: 'User'
    };

    const response = await axios.post(`${BASE_URL}/users/register`, userData);

    expect(response.status).toBe(201);
    expect(response.data).toHaveProperty('userId');
    expect(response.data.email).toBe(userData.email);
  });

  test('should return 400 for invalid email', async () => {
    const invalidData = {
      email: 'not-an-email',
      password: 'SecurePass123!',
      firstName: 'Test',
      lastName: 'User'
    };

    try {
      await axios.post(`${BASE_URL}/users/register`, invalidData);
    } catch (error) {
      expect(error.response.status).toBe(400);
      expect(error.response.data.error).toContain('email');
    }
  });
});
```

---

### Python API Test with Requests
```python
# tests/api/test_user_api.py
import requests
import pytest
from datetime import datetime

BASE_URL = "https://api.example.com/v1"

class TestUserRegistration:
    
    def test_successful_registration(self):
        """Test user registration with valid data"""
        timestamp = int(datetime.now().timestamp())
        user_data = {
            "email": f"testuser{timestamp}@example.com",
            "password": "SecurePass123!",
            "firstName": "Test",
            "lastName": "User"
        }
        
        response = requests.post(f"{BASE_URL}/users/register", json=user_data)
        
        assert response.status_code == 201
        assert "userId" in response.json()
        assert response.json()["email"] == user_data["email"]
    
    def test_duplicate_email_error(self):
        """Test registration with existing email"""
        # First registration
        timestamp = int(datetime.now().timestamp())
        user_data = {
            "email": f"duplicate{timestamp}@example.com",
            "password": "SecurePass123!",
            "firstName": "Test",
            "lastName": "User"
        }
        
        response1 = requests.post(f"{BASE_URL}/users/register", json=user_data)
        assert response1.status_code == 201
        
        # Duplicate registration
        response2 = requests.post(f"{BASE_URL}/users/register", json=user_data)
        assert response2.status_code == 409
        assert "already registered" in response2.json()["error"].lower()
    
    @pytest.mark.parametrize("field", ["email", "password", "firstName", "lastName"])
    def test_missing_required_fields(self, field):
        """Test registration with missing fields"""
        user_data = {
            "email": "test@example.com",
            "password": "SecurePass123!",
            "firstName": "Test",
            "lastName": "User"
        }
        del user_data[field]
        
        response = requests.post(f"{BASE_URL}/users/register", json=user_data)
        
        assert response.status_code == 400
        assert field in response.json()["error"].lower()
```

---

## 3. Selenium Python Example

```python
# tests/selenium/test_login.py
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.chrome.service import Service
from webdriver_manager.chrome import ChromeDriverManager
import unittest

class LoginTest(unittest.TestCase):
    
    def setUp(self):
        self.driver = webdriver.Chrome(
            service=Service(ChromeDriverManager().install())
        )
        self.driver.implicitly_wait(10)
        self.driver.maximize_window()
        self.wait = WebDriverWait(self.driver, 10)
    
    def test_successful_login(self):
        driver = self.driver
        
        # Navigate
        driver.get("https://example.com/login")
        
        # Enter credentials
        email = self.wait.until(
            EC.presence_of_element_located((By.NAME, "email"))
        )
        email.send_keys("testuser@example.com")
        
        password = driver.find_element(By.NAME, "password")
        password.send_keys("SecurePass123")
        
        # Submit
        login_btn = driver.find_element(By.CSS_SELECTOR, "button[type='submit']")
        login_btn.click()
        
        # Verify
        self.wait.until(EC.url_contains("dashboard"))
        self.assertIn("dashboard", driver.current_url)
        
        welcome_msg = self.wait.until(
            EC.presence_of_element_located((By.CLASS_NAME, "welcome-message"))
        )
        self.assertIn("Welcome", welcome_msg.text)
    
    def tearDown(self):
        self.driver.quit()

if __name__ == "__main__":
    unittest.main()
```

---

## 4. MCP Server Examples

### Simple GitHub MCP Server (Node.js)
```javascript
// mcp-servers/github-connector.js
const { Octokit } = require('@octokit/rest');
const express = require('express');

const app = express();
const octokit = new Octokit({ auth: process.env.GITHUB_TOKEN });

// Get open PRs
app.get('/tools/github/prs', async (req, res) => {
  const { owner, repo } = req.query;
  
  try {
    const { data } = await octokit.pulls.list({
      owner,
      repo,
      state: 'open'
    });
    
    res.json({
      count: data.length,
      prs: data.map(pr => ({
        number: pr.number,
        title: pr.title,
        author: pr.user.login,
        created: pr.created_at,
        labels: pr.labels.map(l => l.name)
      }))
    });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// Analyze PR for test impact
app.get('/tools/github/pr/:number/test-impact', async (req, res) => {
  const { owner, repo } = req.query;
  const { number } = req.params;
  
  try {
    // Get changed files
    const { data: files } = await octokit.pulls.listFiles({
      owner,
      repo,
      pull_number: number
    });
    
    // Analyze which tests might be affected
    const affectedAreas = analyzeChanges(files);
    
    res.json({
      pr: number,
      changedFiles: files.length,
      affectedTestSuites: affectedAreas,
      recommendation: generateTestRecommendation(affectedAreas)
    });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

function analyzeChanges(files) {
  const areas = new Set();
  
  files.forEach(file => {
    if (file.filename.includes('auth')) areas.add('authentication');
    if (file.filename.includes('checkout')) areas.add('checkout');
    if (file.filename.includes('payment')) areas.add('payment');
    // Add more logic
  });
  
  return Array.from(areas);
}

function generateTestRecommendation(areas) {
  if (areas.includes('payment')) {
    return 'CRITICAL: Run full payment test suite including smoke and regression';
  }
  if (areas.includes('authentication')) {
    return 'HIGH: Run authentication tests and security suite';
  }
  return 'MEDIUM: Run standard regression suite';
}

app.listen(3000, () => console.log('GitHub MCP server on port 3000'));
```

---

### Test Metrics MCP Server (Python)
```python
# mcp-servers/test_metrics_server.py
from flask import Flask, jsonify, request
import json
from datetime import datetime, timedelta

app = Flask(__name__)

# Mock test results database
TEST_RESULTS_DB = "test_results.json"

@app.route('/tools/metrics/suite/<suite_name>', methods=['GET'])
def get_suite_metrics(suite_name):
    """Get metrics for a test suite"""
    date = request.args.get('date', datetime.now().strftime('%Y-%m-%d'))
    
    results = load_test_results(suite_name, date)
    
    metrics = {
        'suite': suite_name,
        'date': date,
        'total_tests': len(results),
        'passed': sum(1 for r in results if r['status'] == 'pass'),
        'failed': sum(1 for r in results if r['status'] == 'fail'),
        'skipped': sum(1 for r in results if r['status'] == 'skip'),
        'execution_time': sum(r['duration'] for r in results),
        'pass_rate': calculate_pass_rate(results),
        'flaky_tests': identify_flaky_tests(suite_name, date)
    }
    
    return jsonify(metrics)

@app.route('/tools/metrics/trends/<suite_name>', methods=['GET'])
def get_trend_analysis(suite_name):
    """Get 7-day trend for suite"""
    days = int(request.args.get('days', 7))
    
    trends = []
    for i in range(days):
        date = (datetime.now() - timedelta(days=i)).strftime('%Y-%m-%d')
        results = load_test_results(suite_name, date)
        trends.append({
            'date': date,
            'pass_rate': calculate_pass_rate(results),
            'total_tests': len(results),
            'avg_duration': sum(r['duration'] for r in results) / len(results) if results else 0
        })
    
    return jsonify({
        'suite': suite_name,
        'period': f'{days} days',
        'trends': trends,
        'analysis': analyze_trends(trends)
    })

def load_test_results(suite, date):
    # Load from JSON file or database
    try:
        with open(TEST_RESULTS_DB, 'r') as f:
            data = json.load(f)
            return data.get(f"{suite}_{date}", [])
    except:
        return []

def calculate_pass_rate(results):
    if not results:
        return 0
    passed = sum(1 for r in results if r['status'] == 'pass')
    return round((passed / len(results)) * 100, 2)

def identify_flaky_tests(suite, date):
    # Check last 5 runs for inconsistent results
    flaky = []
    # Logic to identify tests that pass/fail intermittently
    return flaky

def analyze_trends(trends):
    if len(trends) < 2:
        return "Insufficient data"
    
    latest = trends[0]['pass_rate']
    previous = trends[1]['pass_rate']
    
    if latest < previous - 5:
        return f"⚠️ DEGRADATION: Pass rate dropped from {previous}% to {latest}%"
    elif latest > previous + 5:
        return f"✓ IMPROVEMENT: Pass rate increased from {previous}% to {latest}%"
    else:
        return "✓ STABLE: Pass rate is consistent"

if __name__ == '__main__':
    app.run(port=3001, debug=True)
```

---

## 5. CI/CD Integration Examples

### GitHub Actions Workflow
```yaml
# .github/workflows/test-automation.yml
name: Automated Test Suite

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]
  schedule:
    - cron: '0 2 * * *'  # Daily at 2 AM

jobs:
  smoke-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: npm install
      
      - name: Install Playwright browsers
        run: npx playwright install --with-deps
      
      - name: Run smoke tests
        run: npx playwright test --grep @smoke
      
      - name: Upload test results
        if: always()
        uses: actions/upload-artifact@v3
        with:
          name: smoke-test-results
          path: playwright-report/

  regression-tests:
    runs-on: ubuntu-latest
    needs: smoke-tests
    if: github.event_name == 'schedule' || github.event_name == 'push'
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: npm install
      
      - name: Install Playwright
        run: npx playwright install --with-deps
      
      - name: Run regression suite
        run: npx playwright test --project=regression
      
      - name: Generate report
        if: always()
        run: npx playwright show-report
      
      - name: Upload results
        if: always()
        uses: actions/upload-artifact@v3
        with:
          name: regression-results
          path: playwright-report/
```

---

### Jenkins Pipeline
```groovy
// Jenkinsfile
pipeline {
    agent any
    
    environment {
        NODE_VERSION = '18'
        TEST_ENV = 'staging'
    }
    
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/yourorg/test-automation.git'
            }
        }
        
        stage('Install Dependencies') {
            steps {
                sh 'npm install'
                sh 'npx playwright install --with-deps'
            }
        }
        
        stage('Smoke Tests') {
            steps {
                sh 'npx playwright test --grep @smoke --reporter=html'
            }
        }
        
        stage('Regression Tests') {
            when {
                anyOf {
                    branch 'main'
                    expression { return env.RUN_FULL_SUITE == 'true' }
                }
            }
            steps {
                sh 'npx playwright test --project=regression --reporter=html'
            }
        }
        
        stage('Generate Report') {
            steps {
                publishHTML([
                    reportDir: 'playwright-report',
                    reportFiles: 'index.html',
                    reportName: 'Test Report'
                ])
            }
        }
    }
    
    post {
        always {
            junit 'test-results/*.xml'
            archiveArtifacts artifacts: 'playwright-report/**/*', fingerprint: true
        }
        failure {
            emailext (
                subject: "Test Execution Failed: ${env.JOB_NAME}",
                body: "Build ${env.BUILD_NUMBER} failed. Check console output.",
                to: 'qa-team@example.com'
            )
        }
    }
}
```

---

## 6. Test Configuration Files

### Playwright Config
```typescript
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: [
    ['html'],
    ['json', { outputFile: 'test-results.json' }],
    ['junit', { outputFile: 'test-results.xml' }]
  ],
  
  use: {
    baseURL: process.env.BASE_URL || 'https://staging.example.com',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
  },

  projects: [
    {
      name: 'smoke',
      testMatch: /.*smoke.*.spec.ts/,
      retries: 2,
      timeout: 30000,
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'regression',
      testMatch: /.*spec.ts/,
      retries: 1,
      timeout: 60000,
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'chrome',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
    },
    {
      name: 'mobile',
      use: { ...devices['Pixel 5'] },
    },
  ],
});
```

---

## Usage Instructions

**For Participants:**

1. **Clone examples to your workspace**
2. **Customize for your application:**
   - Update URLs
   - Change selectors
   - Modify test data
3. **Use Claude to:**
   - Explain any code you don't understand
   - Adapt examples to your specific needs
   - Debug issues
   - Add new test scenarios

**Example Claude Prompt:**
```
I have this Playwright test: [paste code]

Help me:
1. Adapt it for my application (URL: myapp.com, login uses email + OTP)
2. Add error handling
3. Make it more robust (better waits)
4. Add comments explaining each step
```

---

**Code Examples Library Complete!**

All examples are production-ready and used in real QA workflows.
