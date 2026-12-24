# Steven Sorrentini

**I spent 10+ years running bars and restaurants. Now I build and test the software I wished we'd had.**

SaaS product builder and QA automation practitioner with a background in hospitality operations and creative leadership. I build software around real business problems, then validate the workflows, calculations and security boundaries that matter to users.

Tampa Bay, FL · [LinkedIn](https://www.linkedin.com/in/steven-sorrentini/) · [Shakewise](https://www.shakewise.app) · [Searwise](https://www.searwise.app)

## Live products

| Product | What it solves | Explore |
| --- | --- | --- |
| **Shakewise** | Beverage costing, recipe pricing, inventory, batch scaling and multi-venue operations for bars. Live with paying customers. | [Live app](https://www.shakewise.app) · [Repository](https://github.com/stevesorrentini-droid/shakewise) · [Testing](https://github.com/stevesorrentini-droid/shakewise#testing) |
| **Searwise** | Plate costing, recipe engineering, inventory and allergen workflows for commercial kitchens. | [Live app](https://www.searwise.app) · [Repository](https://github.com/stevesorrentini-droid/searwise) |

**2,040 documented automated test runs across both products** (Shakewise: 1,517; Searwise: 523), as reported in the repository READMEs on December 23, 2026.

## Quality engineering — start here

These are real issues and engineering decisions from the applications, not tutorial exercises.

- [Pricing regression: 12,50 became $1,250](https://github.com/stevesorrentini-droid/shakewise/issues/11) — monetary input and calculation correctness.
- [Authentication regression: sign-in tokens returned with the Back button](https://github.com/stevesorrentini-droid/shakewise/issues/12) — session behavior and browser navigation.
- [Safari-only flaky tests](https://github.com/stevesorrentini-droid/shakewise/issues/14) — cross-browser synchronization and test reliability.
- [CI, page objects and bug reporting improvements](https://github.com/stevesorrentini-droid/shakewise/pull/9) — automated checks on every push, reusable test structure and clearer defect documentation.
- [Shakewise workflow runs](https://github.com/stevesorrentini-droid/shakewise/actions) · [More bug reports](https://github.com/stevesorrentini-droid/shakewise/issues?q=is%3Aissue+label%3Abug)

## How I test

- Define acceptance criteria from actual operator workflows; build and validate against them.
- Use known-answer checks on financial calculations, Playwright end-to-end tests, TypeScript unit tests and PostgreSQL security checks.
- Validate cross-browser behavior, responsive layouts down to 320 px, venue data isolation and failure scenarios.
- Use page objects, mocked backends and repeatable test fixtures; document reproduction steps, root cause and regression coverage.
- Review automated results before release and use CI to catch regressions early.

## Tools

Playwright · TypeScript · JavaScript · Next.js · React · SQL · PostgreSQL/Supabase · GitHub Actions · Stripe · Vercel

## How I work

I use Claude Code as an AI pair programmer. I own product requirements, acceptance criteria, feature decisions, test strategy and release validation. My operations background helps me identify the problems worth solving, and my creative background helps me communicate the solutions clearly.

**Open to:** QA Automation Engineer, SDET, software implementation and product roles in hospitality tech. Remote or Tampa Bay hybrid. [Connect on LinkedIn](https://www.linkedin.com/in/steven-sorrentini/)
