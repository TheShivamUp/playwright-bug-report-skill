# playwright-bug-report-skill

I wrote this skill because I kept doing the same job over and over. A Playwright test fails. I read the output. I work out what broke. Then I write it up so a developer can fix it without chasing me for details. This skill does that write-up for me.

## What it does

You give it a failed Playwright test run. It gives you back a bug report with a title, steps, expected and actual behaviour, the useful error lines, and the environment. It also says whether it looks like a real bug, a flaky test, or a test problem. If it is not sure, it says so.

## How to use it

You need an AI tool that supports skills. Claude Code is one. Copy the SKILL.md file into your skills folder. In Claude Code that is ~/.claude/skills/playwright-bug-report-skill/SKILL.md. Then ask the tool to use the skill and paste your failed test output. That is it.

## Example

Here is a sample failed run from a checkout flow test, and the report the skill produced from it. The example uses a sample failure, not a run from my own project. Swap in your own test output and it works the same way.

Input:

```
FAIL tests/checkout.spec.ts
  x should complete checkout with a valid card (12.4s)
  Error: expect(locator).toBeVisible() failed
  Locator: getByRole('button', { name: 'Pay now' })
  Expected: visible
  Received: hidden
  Test ran in Chromium, 1280x720
```

Output:

Title: Pay now button never appears on the checkout page

Steps:
1. Go to the checkout page with one item in the cart.
2. Fill in valid card details.
3. Look for the Pay now button.

Expected: the Pay now button shows once the card details are valid.
Actual: the button stays hidden. The page shows no error.
Error: expect(locator).toBeVisible() failed. Locator: getByRole('button', { name: 'Pay now' }). Expected visible, received hidden.
Environment: Chromium, 1280x720. Test: tests/checkout.spec.ts.

This looks like a real product bug, not a test problem. The locator matches the button in the code, and the button is in the page but hidden.

## How I tested it

I ran the skill on three sample failures. A checkout button that stayed hidden. A login test where the wrong error message showed. And a search filter that did not update the results. The reports came out clean each time. Each one said what broke, what kind it was, and what was missing.

## About me

I am Shivam Upadhyay, a Senior QA Engineer and SDET. I work at Armakuni. I build Playwright and TypeScript test frameworks from scratch, and I test APIs and AI chatbots and voice agents. This skill comes from that day to day work.
