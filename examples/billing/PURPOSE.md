# Purpose

What a workspace pays us, kept in step with Stripe.

## Responsibilities

- stripe.gateway.ts — every call to Stripe: customers, subscriptions, checkout sessions and the customer portal
- webhooks.ts — Stripe's events turned into our own subscription changes, each applied once
- plans.ts, plans.constants.ts — the plans we sell, their limits and their Stripe price ids
- subscription.ts — a workspace's current plan, trial and renewal date, as the rest of the app reads them
- usage/ — what a workspace has used this period, counted against its plan
- billing-routes.ts — the API the billing settings page calls

## Not here

- The invoices a workspace receives, their PDFs and emails — `../invoices/`
- Who in a workspace may change billing — `../auth/permissions/`
- The billing settings screen — `web/src/settings/billing/`

## Entry

`subscription.ts`, `plans.ts`, `billing-routes.ts`, `webhooks.ts`, `usage/limits.ts`
