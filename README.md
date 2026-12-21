<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <img src="assets/header-light.svg" alt="PURPOSE.md" width="100%">
  </picture>
</p>

<p align="center"><b>A minimal feature map for coding agents.</b></p>

A short file in each module folder that tells a coding agent what the folder is
for. Before the agent writes code, it reads the folder's `PURPOSE.md` and its
parents', and decides whether the code belongs there at all. If it doesn't,
it looks elsewhere.

The problem it fixes is scope creep. Agents write good code and bad code, and
nobody knows which they'll write when. The bigger problem is when either ends
up in the wrong module and spreads into a structure that was built well.
`PURPOSE.md` keeps the seams between modules clean, and the agents write and
update the files themselves.

The background is in the blog post: [PURPOSE.md: a minimal feature map for coding agents](https://dev.to/linards_liepenieks/purposemd-a-minimal-feature-map-for-coding-agents-5p1).

## The format

```md
# Purpose

<One sentence, no "and". Name a product concept.>

## Responsibilities

- <child> — <what it owns>

## Not here

- <related logic> — <where it lives>

## Entry

<the files other folders import>
```

The rules that make it work:

- **One sentence, no "and".** If the purpose needs an "and", the folder is
  probably doing two things, so split it.
- **Every file or subfolder fits under exactly one responsibility.** One that
  fits none is in the wrong place, dead, or a responsibility nobody wrote down.
- **Each responsibility has one owner.** Two folders claiming it is duplicated
  knowledge.
- **Each folder describes its own level.** A subfolder is one line in its
  parent and has its own `PURPOSE.md`, so the lower you go, the more specific
  the purpose gets.
- **It changes in the same commit** that adds, moves or removes a child.

## Examples

These are made up for a typical SaaS app, in the same shape and length as the
ones in a real codebase.

A broad one, the module that handles what a workspace pays
([examples/billing](examples/billing/PURPOSE.md)). It's a big module, so the
purpose stays general:

```md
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
```

A smaller scope. Its parent lists it as one line,
`usage/ — what a workspace has used this period, counted against its plan`,
and its own purpose gets more specific
([examples/billing/usage](examples/billing/usage/PURPOSE.md)):

```md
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
```

## Use it

**Claude Code.** Copy the skill into your project, or into `~/.claude/skills/`
for every project:

```sh
mkdir -p .claude/skills
cp -r skills/purpose-md .claude/skills/
```

**Codex, Cursor and other agents.** Paste
[AGENTS.snippet.md](AGENTS.snippet.md) into your `AGENTS.md`, and copy
`skills/purpose-md/SKILL.md` somewhere it can point to.

**Or just ask.** Point your agent at this repo and ask it to set it up for your
codebase.

Then start small. Pick your three biggest folders and ask your agent:

> Write a PURPOSE.md for `src/<folder>`. List anything that fits none of its
> responsibilities, but don't move code yet.

The list of files that fit nowhere is usually where your scope creep already is.

## Make the rules yours

Keep the format, but adjust the rules to how you work. Mine lean against
shared functionality, for example. If you like a lot of helpers and shared
utilities, you'll probably want a rule for where those live.

## What's here

| Path | What it is |
| --- | --- |
| [skills/purpose-md/SKILL.md](skills/purpose-md/SKILL.md) | The agent skill: reading, writing and keeping `PURPOSE.md` true |
| [AGENTS.snippet.md](AGENTS.snippet.md) | The same, as a section for `AGENTS.md` |
| [template/PURPOSE.md](template/PURPOSE.md) | A blank `PURPOSE.md` |
| [examples/](examples/) | Example `PURPOSE.md` files for a made-up SaaS app |

## License

[MIT](LICENSE)
