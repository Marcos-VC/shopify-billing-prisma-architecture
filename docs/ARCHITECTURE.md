# Architecture Overview

## Stack
- **Framework:** React Router (SSR + Vite)
- **Database:** PostgreSQL + Prisma ORM
- **Billing:** Shopify GraphQL Admin API (appSubscriptionCreate / appSubscriptionCancel)
- **UI:** Shopify Polaris / App Bridge Web Components
- **i18n:** Built-in English / Spanish admin localization

## Billing Flow
1. app/services/billing.server.ts encapsulates all Shopify GraphQL mutations and Prisma synchronization.
2. syncShopSubscriptionFromShopify() reconciles the active subscription returned by Shopify with the local Shop.plan enum (FREE, PRO, BUSINESS).
3. createSubscription() initiates recurring 30-day charges in EUR with configurable trial days and automatic test mode in non-production environments.
4. assertCanPublishItem() enforces server-side tier limits (PLAN_LIMITS) before allowing resource creation/publication.

## Customization Guide
1. Rename product/domain copy in app/shared/admin-i18n.ts.
2. Adjust plan limits, names, and pricing constants at the top of app/services/billing.server.ts.
3. Update prisma/schema.prisma with your domain models while keeping Shop and PlanTier.
4. Add any external origins used by theme extensions under [network_access] allowed_sources in shopify.app.toml.

## Production Edge Cases (Updated from Community Feedback)
- **Test charges on live apps:** Check `shop.plan.partnerDevelopment` via Admin GraphQL alongside `process.env.NODE_ENV !== "production"` so Shopify app reviewers and partner dev stores always receive test charges in production.
- **Silent cancellations / expirations:** Subscribe to `APP_SUBSCRIPTIONS_UPDATE` and use it solely as an invalidation trigger to call `syncShopSubscriptionFromShopify()`—never trust webhook payload order blindly.
- **Unmapped plan names:** Log a warning with the raw Shopify plan name before defaulting to `FREE` to avoid silent misconfiguration bugs.
