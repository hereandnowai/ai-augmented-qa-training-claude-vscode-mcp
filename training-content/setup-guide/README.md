# 🔧 Environment Setup Guide

## Pre-Training Setup for Participants

**Complete this setup BEFORE Day 1 begins**

---

## 📋 Prerequisites Checklist

- [ ] Computer with at least 8GB RAM (16GB recommended)
- [ ] Stable internet connection
- [ ] Administrator access to install software
- [ ] Claude API access (Anthropic account with Sonnet/Opus)
- [ ] GitHub account
- [ ] Basic understanding of QA concepts

---

## 🛠️ Installation Steps

### Step 1: Install VS Code Insiders

**Why VS Code Insiders?**
- Latest features and AI integrations
- Better Claude Code support
- MCP server compatibility

**Installation:**

**macOS:**
```bash
# Download from official website
open https://code.visualstudio.com/insiders/

# Or use Homebrew
brew install --cask visual-studio-code-insiders
```

**Windows:**
```powershell
# Download installer from
https://code.visualstudio.com/insiders/

# Or use winget
winget install Microsoft.VisualStudioCode.Insiders
```

**Linux:**
```bash
# Download .deb or .rpm from
https://code.visualstudio.com/insiders/
```

---

### Step 2: Install Claude Code Extension

1. Open VS Code Insiders
2. Go to Extensions (Ctrl+Shift+X / Cmd+Shift+X)
3. Search for "Claude Code" or "Anthropic"
4. Click "Install"
5. Reload VS Code

**Alternative: Install from marketplace**
```
https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code
```

---

### Step 3: Configure Claude API Key

1. Get your Anthropic API key:
   - Visit: https://console.anthropic.com/
   - Sign up / Log in
   - Navigate to "API Keys"
   - Create new key or copy existing one

2. Add key to VS Code:
   ```
   1. Open Command Palette (Ctrl+Shift+P / Cmd+Shift+P)
   2. Type "Claude: Set API Key"
   3. Paste your API key
   4. Press Enter
   ```

3. Verify connection:
   ```
   1. Open Claude Code panel (usually on left sidebar)
   2. Type: "Hello, can you help me with QA?"
   3. You should receive a response
   ```

---

### Step 4: Install Node.js (for MCP Servers)

**Required for Day 2 - MCP Integration**

**macOS/Linux:**
```bash
# Using nvm (recommended)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install --lts
nvm use --lts

# Verify
node --version
npm --version
```

**Windows:**
```powershell
# Download from
https://nodejs.org/

# Or use Chocolatey
choco install nodejs-lts
```

---

### Step 5: Install Python (for Automation Scripts)

**macOS/Linux:**
```bash
# Using pyenv (recommended)
curl https://pyenv.run | bash
pyenv install 3.11.0
pyenv global 3.11.0

# Verify
python --version
pip --version
```

**Windows:**
```powershell
# Download from
https://www.python.org/downloads/

# Or use Chocolatey
choco install python
```

---

### Step 6: Install Testing Frameworks

**Playwright (Recommended for this training):**
```bash
# Initialize new project
npm init playwright@latest

# Or install globally
npm install -g playwright
npx playwright install
```

**Selenium (Optional):**
```bash
pip install selenium webdriver-manager
```

**API Testing:**
```bash
npm install -g newman  # Postman CLI
pip install requests pytest  # Python API testing
```

---

### Step 7: Install Git

**macOS:**
```bash
brew install git
```

**Windows:**
```powershell
# Download from
https://git-scm.com/download/win

# Or use winget
winget install Git.Git
```

**Linux:**
```bash
sudo apt-get install git  # Debian/Ubuntu
sudo yum install git      # RHEL/CentOS
```

---

### Step 8: Setup Sample Repository

Clone the training repository:

```bash
# Create workspace directory
mkdir -p ~/qa-training
cd ~/qa-training

# Clone sample application
git clone https://github.com/your-org/sample-qa-app.git
cd sample-qa-app

# Install dependencies
npm install  # For Node.js projects
pip install -r requirements.txt  # For Python projects
```

---

### Step 9: Verify Complete Setup

Run this verification script in VS Code terminal:

```bash
#!/bin/bash

echo "🔍 Verifying setup..."

# Check VS Code Insiders
echo "✓ VS Code Insiders: $(code-insiders --version | head -n 1)"

# Check Node.js
echo "✓ Node.js: $(node --version)"

# Check Python
echo "✓ Python: $(python --version)"

# Check Git
echo "✓ Git: $(git --version)"

# Check Playwright
if command -v playwright &> /dev/null; then
    echo "✓ Playwright: Installed"
else
    echo "✗ Playwright: Not found"
fi

echo ""
echo "🎉 Setup verification complete!"
```

---

## 🧪 Test Your Setup

### Quick Test 1: Claude Code Response

1. Open VS Code Insiders
2. Open Claude Code panel
3. Type:
   ```
   Generate a test case for login functionality with username and password
   ```
4. Expected: You should receive a structured test case

### Quick Test 2: Run Sample Automation

1. Create a file: `test-setup.js`
2. Paste:
   ```javascript
   const { test, expect } = require('@playwright/test');

   test('setup verification', async ({ page }) => {
     await page.goto('https://example.com');
     await expect(page).toHaveTitle(/Example/);
     console.log('✓ Playwright working correctly');
   });
   ```
3. Run: `npx playwright test test-setup.js`
4. Expected: Test should pass

### Quick Test 3: Claude Code Integration

1. Open `test-setup.js` in VS Code
2. Select the code
3. Right-click → "Ask Claude"
4. Type: "Explain this test and suggest improvements"
5. Expected: Claude should analyze the code

---

## 🚨 Common Issues & Solutions

### Issue 1: Claude API Key Not Working

**Symptoms:** "API key invalid" or "Authentication failed"

**Solutions:**
1. Verify key is copied correctly (no extra spaces)
2. Check API key has correct permissions
3. Ensure account has available credits
4. Restart VS Code after setting key

---

### Issue 2: Playwright Installation Fails

**Symptoms:** Browser download errors

**Solutions:**
```bash
# Clear npm cache
npm cache clean --force

# Reinstall Playwright
npm uninstall playwright
npm install playwright
npx playwright install --with-deps
```

---

### Issue 3: VS Code Extension Not Loading

**Symptoms:** Claude panel doesn't appear

**Solutions:**
1. Reload VS Code window (Ctrl+Shift+P → "Reload Window")
2. Check extensions are enabled
3. Reinstall Claude Code extension
4. Check VS Code version (should be Insiders build)

---

### Issue 4: MCP Server Connection Issues

**Symptoms:** Cannot connect to MCP servers (Day 2)

**Solutions:**
1. Check Node.js version (must be v16+)
2. Verify MCP server is running:
   ```bash
   ps aux | grep mcp
   ```
3. Check port availability:
   ```bash
   lsof -i :3000  # Replace with your MCP port
   ```

---

## 📚 Optional: Pre-Training Reading

**Recommended (20-30 minutes):**
1. [Claude Code Documentation](https://docs.anthropic.com/claude-code)
2. [MCP Overview](https://modelcontextprotocol.io/)
3. [VS Code CLI Basics](https://code.visualstudio.com/docs/editor/command-line)

**Optional Deep Dive:**
1. Anthropic's guide on prompt engineering
2. Modern test automation patterns
3. Agentic AI systems overview

---

## ✅ Setup Completion Checklist

Before Day 1 starts, ensure:

- [ ] VS Code Insiders installed and running
- [ ] Claude Code extension active
- [ ] API key configured and tested
- [ ] Node.js and npm working
- [ ] Python environment ready
- [ ] Playwright installed successfully
- [ ] Git configured
- [ ] Sample repository cloned
- [ ] Verification tests passed
- [ ] Stable internet connection confirmed

---

## 📞 Setup Support

If you encounter issues:

**During Setup (Before Training):**
- Email: support@hereandnow.co.in
- Include: Error message, OS details, screenshots

**During Training:**
- Ask trainer immediately
- Use troubleshooting guide above
- Pair with another participant

---

## 🎯 You're Ready!

Once all checkboxes are complete, you're ready for Day 1!

**Next Steps:**
1. Review the README.md in training-content folder
2. Familiarize yourself with VS Code interface
3. Try a few basic Claude prompts
4. Get a good night's sleep 😊

See you on Day 1!

---

**Setup Guide Version:** 1.0  
**Last Updated:** April 2026  
**Estimated Setup Time:** 45-60 minutes
