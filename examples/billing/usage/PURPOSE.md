# Purpose

What a workspace has used this billing period, counted against its plan.

## Responsibilities

- meter.ts — recording a usage event (seats, projects, API calls), deduplicated by event id
- period.ts — the current billing period's start and end, read from the subscription
- limits.ts — whether an action still fits the plan, and how close the workspace is to its limit
- usage.constants.ts — the metered kinds and the warning threshold

## Not here

- The plans and their limits — `../plans.ts`
- Reporting usage to Stripe for metered prices — `../stripe.gateway.ts`
- The upgrade prompt a user sees at the limit — `web/src/upgrade/`

## Entry

`meter.ts`, `limits.ts`
