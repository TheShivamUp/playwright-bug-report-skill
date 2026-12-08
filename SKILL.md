---
name: playwright-failure-to-bug-report
description: Turn a failed Playwright test run into a bug report a developer can act on without asking follow-up questions. Use it when a Playwright test fails and you need to report the bug.
---

# Turn a failed Playwright run into a bug report

I use this when a Playwright test fails and I need to tell a developer what broke. The point is simple. They should be able to read the report and start fixing it without asking me anything first.

## What I need from you

Paste the failed test output. I need the test name, the error message, and the page or flow it was on. If you have a trace or a screenshot, share that too. It helps, but I can work without it.

## How I write the report

First I read the failure and work out what actually broke. Not just the error text. What would a user have seen on screen.

Then I decide what kind of failure it is. A real product bug. A flaky test. Or a test problem, like a wrong locator or bad test data. I say which one it is, plainly. If I am not sure, I say that instead of guessing.

Then I write the report.

Title: one line that says what broke and where.

Steps: what I did, in the order I did it. Only the steps that matter.

Expected: what should have happened.

Actual: what happened instead.

Error: the useful lines from the error message. Not the whole stack trace.

Environment: browser, viewport, and the test file and line if I know them.

How often: only if I ran it more than once. I say how many times it failed out of how many runs.

## Rules I follow

I keep it short. If a detail does not help fix the bug, I leave it out. I never invent steps, error text, or numbers. If something is missing, I say what is missing and what to run or check to get it. If the test passes on retry, I say so and call it flaky until I have proof it is not.

## Example

Input, a sample failed run from a checkout flow test:

```
FAIL tests/checkout.spec.ts
  x should complete checkout with a valid card (12.4s)
  Error: expect(locator).toBeVisible() failed
  Locator: getByRole('button', { name: 'Pay now' })
  Expected: visible
  Received: hidden
  Test ran in Chromium, 1280x720
```

Output, the bug report:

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
