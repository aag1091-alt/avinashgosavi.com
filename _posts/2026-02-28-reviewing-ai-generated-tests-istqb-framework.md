---
layout: post
title: "Are These AI-Generated Tests Good?"
permalink: /post/reviewing-ai-generated-tests-istqb-framework/
read_time: 8
tags: ["AI tools", "Testing"]
image: /assets/og/reviewing-ai-generated-tests-istqb-framework.png
description: "A simple, repeatable way to review AI-generated tests, using ISTQB test-design ideas to spot the cases fast output tends to miss."
---

A password reset test passes. The endpoint returned 200. Did we actually send anyone a reset link?

That's the question I keep coming back to when I review AI-generated tests. What could break while this test stays green?

I used to look for gaps by instinct. The [ISTQB glossary](https://istqb-glossary.page/) terms for test level and test type gave me a way to explain what I was looking for in a pull request.

---

## Test Level vs Test Type

**ISTQB defines *test level* as:**

> "A group of test activities that are organized and managed together."

**ISTQB defines *test type* as:**

> "A group of test activities aimed at testing specific characteristics."

That gives me a clear way to evaluate AI-generated tests: classify by level, classify by type, then check coverage and signal.

---

## Running Example

**Feature:** password reset

**Expected behavior:**

- User requests reset link
- Email is sent with token
- Token expires
- Token is single-use
- Password updates
- Old password no longer works

---

## Low Signal vs High Signal

**Low-signal test:**

```ruby
it "returns success" do
  post :create, params: { email: user.email }
  expect(response).to have_http_status(:ok)
end
```

**Higher-signal test:**

```ruby
it "creates a single-use token and sends reset email" do
  expect {
    post :create, params: { email: user.email }
  }.to change(PasswordResetToken, :count).by(1)

  token = PasswordResetToken.last

  expect(token.used_at).to be_nil
  expect(ActionMailer::Base.deliveries.last.to).to include(user.email)
end
```

The second test checks that we created an unused token and addressed the email to the right person. It still doesn't tell me what happens if the email provider fails. I'd test that separately.

---

## Actionable Review Algorithm

When I review a PR with AI-generated tests, I run through this sequence:

1. **Collect** all new and changed tests in the PR.
2. **Classify** each test by ISTQB test level.
3. **Classify** each test by ISTQB test type.
4. **Map** tests to Jira acceptance criteria.
5. **Cross-check** requirement docs for edge cases and failure paths.
6. **Check external impact coverage:**
   - API contracts
   - Downstream consumers
   - DB side effects
   - Jobs and events
   - Third-party boundaries
7. **Decide which failures matter most for this change.** For this password reset, here's how I'd prioritize the checks.
   - *Highest:* system + acceptance + functional
   - *Medium:* integration + change-related regression
   - *Lower:* component-only checks
   - *Lowest:* smoke/startup/load-only checks
8. **Publish** a short gap summary in the PR.

{% include diagrams/ai-test-review-flow.html %}

---

## Scoring Example

PR contains:

- 2 component functional tests
- 1 component integration test
- 1 system functional test
- 1 acceptance regression test
- 2 smoke checks

**Initial result:** Decent baseline, but incomplete if no system integration test validates the email provider failure path.

**Action:** Add one integration contract test and re-score.

---

## AI Test Quality Checklist

Use this when reviewing a PR that includes AI-generated tests:

- [ ] Tests classified by **level** (Component, Component Integration, System, System Integration, Acceptance)
- [ ] Tests classified by **type** (Functional, Non-functional, Black-box, White-box, Change-related)
- [ ] Jira acceptance criteria mapped to explicit assertions
- [ ] Requirement doc edge cases and failure paths covered
- [ ] External impact covered (API contracts, downstream consumers, jobs/events, side effects)
- [ ] Regression protection added for changed behavior
- [ ] High-signal vs low-signal mix summarized
- [ ] Known gaps documented with a follow-up plan

---

My last question on this PR would be, “If we stopped sending reset emails tomorrow, which test would fail?”

**Sources:**

- [ISTQB Glossary: Test Level](https://istqb-glossary.page/test-level/)
- [ISTQB Glossary: Test Type](https://istqb-glossary.page/test-type/)
- [ASTQB: Test Levels and Test Types](https://astqb.org/2-2-test-levels-and-test-types/)

*Related: how I work with LLMs day to day is in [I Fell in Love with Coding Again]({% post_url 2026-02-13-i-fell-in-love-with-coding-again %}), and how I review AI-generated changes diff by diff is in [Doing the Right Thing, Fast]({% post_url 2026-04-25-doing-the-right-thing-fast %}).*
