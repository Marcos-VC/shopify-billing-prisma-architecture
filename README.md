# Shopify 3-Tier Billing + Prisma Sync Architecture (React Router)

Reference architecture and notes for wiring up recurring subscriptions in a Shopify app using React Router, Prisma, PostgreSQL, and the GraphQL Admin API.

## Problems this pattern solves
- **Webhook drift & race conditions:** Instead of relying blindly on redirect params or webhook ordering, `syncShopSubscriptionFromShopify()` queries `currentAppInstallation.activeSubscriptions` as the single source of truth and updates the local `PlanTier` enum (`FREE` / `PRO` / `BUSINESS`).
- **Accidental charges on dev stores:** Passes `test: process.env.NODE_ENV !== "production"` in `appSubscriptionCreate`.
- **Bypassed frontend limits:** Enforces tier quotas (`10` / `100` / `1,000`) strictly server-side via `assertCanPublishItem()` before any write mutation.
- **Clean separation:** Keeps pricing UI (`app/routes/app.billing.tsx`) and EN/ES admin i18n (`app/shared/admin-i18n.ts`) decoupled.

## Included in this repo
- `docs/ARCHITECTURE.md` — flow diagram and data model notes.

## Full Starter Boilerplate
If you want the complete, working React Router + Prisma + PostgreSQL skeleton (3-tier GraphQL billing, sync helper, backend gating, responsive pricing UI, EN/ES i18n, and `.env.example`), it is available on Gumroad for $19:

→ [Shopify SaaS Starter on Gumroad](https://vicasmarcos.gumroad.com/l/shopify-saas-starter)
