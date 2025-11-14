# Playwright Agent
* https://playwright.dev/docs/test-agents

## 1. Initial Agent for VS Code
```
$npx playwright init-agents --loop=vscode

Writing file: .github/chatmodes/🎭 generator.chatmode.md
Writing file: .github/chatmodes/🎭 healer.chatmode.md
Writing file: .github/chatmodes/ 🎭 planner.chatmode.md
Writing file: .vscode/mcp.json
Writing file: seed.spec.ts
```

## 2. Create playwright project
```
$npm init playwright@latest 
```

## 3. Edit file `seed.spec.ts`
```
import { test, expect } from '@playwright/test';

test.describe('Test group', () => {
  test('seed', async ({ page }) => {
    // Navigate to the specified URL
    await page.goto('https://seleniumbase.io/coffee/');
    // Open cart
    await page.click('text=cart');
  });
});
```