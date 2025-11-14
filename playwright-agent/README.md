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

## 4. Planner mode
* Add file `seed.spec.ts` to context
```
Generate a test plan for buy 2 americano from https://seleniumbase.io/coffee/
and go to cart and checkout with name and email

finally save test plan to file demo-plan.md in specs folder
```

## 5. Generator mode :: create test case from plan
```
Generate test case of ....
```

## 6. Healer mode :: fix test case
```
fix test case
```