# Worked Example: Third-Party SSO Login

This example shows how the methodology applies end-to-end to a realistic, narrow product change: adding a single third-party SSO (e.g., Google, GitHub, Apple, or a regional provider) to an existing app that already has its own account system.

It is intentionally generic. Use it as a shape — not a copy-paste answer for your own product.

## Sample User Prompt

```text
Apply AI-DLC. We want to add Provider X as a sign-in option on our web app's login page, similar to the existing email/password flow. We are NOT building a deeper Provider X integration (no contact sync, no document integration, no enterprise tenant logic).
```

## Recommended Workflow

```text
Inception / Workspace Detection:   minimal
Inception / Requirements Analysis: standard
Inception / User Stories:          minimal
Inception / Workflow Planning:     minimal
Inception / Application Design:    skip unless engineering handoff is requested
Construction:                      skip unless user asks to implement
```

## Scope Boundary

In scope:

- Login page entry point for Provider X
- Provider X OAuth authorization and callback
- Account creation or binding after authorization
- Account settings: bind / unbind for Provider X
- Error handling (denied authorization, expired code, network failure)
- Analytics for the new entry point
- Acceptance criteria

Common out-of-scope items to make explicit:

- Provider X workplace / suite app
- Contact or organization sync
- Document or file integration
- Messaging or bots
- Enterprise tenant / seat-ownership logic
- Broad Provider X integration
- International or regional variants of Provider X unless explicitly requested

Calling out non-goals is the single most valuable habit this example demonstrates. SSO requirements drift fastest, and `Out of Scope` is what stops it.

## Suggested Identity Binding Model

```text
provider          = provider-x
external_user_key = <stable id from provider, e.g. sub, uid, union_id>
mapping target    = your internal user id
```

Default rules to discuss explicitly with stakeholders:

- Do not silently bind by email or phone — emails can change ownership.
- If the third-party identity is unbound, ask the user to either create a new internal account or sign in to an existing internal account before binding.
- If the third-party identity is already bound to another internal account, block the action and explain the conflict instead of merging accounts automatically.

These rules are conservative defaults; the right answer depends on your account model and regional compliance. Surface them as questions, not assumptions.

## Sample Question File

```md
# Provider X Login Questions

## Question 1: Feature Boundary

What is the correct boundary for this requirement?

A) Provider X sign-in only, similar to existing third-party sign-in options
B) Provider X workplace / suite integration
C) Provider X organization or contact sync
X) Other

Why this matters:
This determines whether contact permissions, tenant sync, and workplace distribution are in scope.

[Answer]:

## Question 2: Account Binding

When an authorized Provider X identity is not bound to any internal account, what should happen?

A) Create a new internal account automatically
B) Ask the user to sign in to an existing internal account and bind
C) Let the user choose between creating a new account and binding an existing one
X) Other

Why this matters:
This decides default UX, churn risk, and how account-takeover edge cases are handled.

[Answer]:

## Question 3: Conflict Handling

If the Provider X identity is already bound to a different internal account, what should happen?

A) Block and explain the conflict; user must unbind on the other account first
B) Offer an account-merge flow (requires separate design)
C) Silently switch the binding to the current session
X) Other

Why this matters:
Account-takeover and data-loss risk live here.

[Answer]:
```

## Sample Engineering Units

Use only after the PRD is approved.

```text
Unit 1: Login page entry and OAuth initiation
Unit 2: OAuth callback and Provider X identity parsing
Unit 3: Internal account creation / binding and conflict handling
Unit 4: Account settings: bind / unbind
Unit 5: Analytics, error states, QA scenarios
```

Each unit should ship with its own acceptance criteria and test scenarios — see `templates/engineering-handoff.md`.

## Why This Pattern Generalizes

The same shape — `entry + provider auth + callback + identity mapping + bind/unbind + errors + analytics` — applies to most third-party identity integrations (OAuth 2.0, OIDC, SAML-like flows). The valuable artifacts are not the steps themselves but:

1. An explicit `Out of Scope` list that prevents scope drift.
2. A named identity binding model so engineering doesn't reinvent it.
3. A short question file that surfaces the 2–4 decisions that actually matter.

You can adapt this template to other narrow features (e.g., adding a single export format, a single payment method, a single notification channel) by keeping the same structure and rewriting the domain-specific parts.
