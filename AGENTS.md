# AGENTS.md

# E-Commerce Platform Engineering Constitution

**Technology Stack (current repository)**
- Frontend: Next.js 16 App Router with React 19
- Backend: Next.js App Router Route Handlers under `app/api/`; no Server Actions are currently defined
- Language: TypeScript in strict mode (`tsconfig.json`); a few tooling scripts are plain ESM `.mjs`
- Database: SQLite via Node's built-in `node:sqlite` (`DatabaseSync`), file at `.data/dbgfoodboxng.db`; no networked database service
- ORM: none. SQL is written directly in server-side modules such as `lib/db.ts`, `lib/auth.ts` and `lib/orders.ts`
- Catalogue: `data/products.json`, read through `lib/catalog.ts`; source of truth for flavours and prices
- Payment Processor: Paystack, integrated directly in `lib/paystack.ts`, with pay-on-delivery as an alternative
- Styling: Tailwind CSS 3 via PostCSS and autoprefixer
- Validation: hand-written checks today; no Zod or equivalent is installed
- Tests: no test runner or committed suite yet. CI runs typecheck, build, `npm audit`, CodeQL and Lighthouse CI
- Architecture: a compact App Router codebase with focused `lib/` modules; not a modular monolith with separate application and infrastructure layers

Future-state lists in this document are targets, not descriptions of implemented features. Do not introduce their technologies without explicit authorization.

---

# 1. PROJECT OBJECTIVE

Build and maintain a secure, scalable, performant, and production-ready e-commerce application.

The platform must support:

- Customer registration and authentication.
- Product browsing and discovery.
- Product categories and variants.
- Product search and filtering.
- Shopping cart management.
- Checkout and order creation.
- Third-party payment processing.
- Payment verification and reconciliation.
- Inventory management.
- Order tracking and fulfillment.
- Customer account management.
- Administrative management.
- Refunds and cancellations.
- Transactional notifications.

The application must be designed to handle real customers, real financial transactions, sensitive customer information, and increasing transaction volumes.

## Engineering priorities

Always prioritize these principles in order:

1. Security.
2. Financial and data integrity.
3. Correctness.
4. Reliability.
5. Performance.
6. Maintainability.
7. Accessibility.
8. Developer experience.

Never sacrifice security or data integrity to implement features faster.

---

# 2. MANDATORY AGENT BEHAVIOR

Before implementing anything:

1. Inspect the existing repository.
2. Read this AGENTS.md file.
3. Inspect package.json and lockfiles.
4. Identify the installed Next.js, React and TypeScript versions, and confirm which tooling actually exists before assuming it.
5. Inspect the existing directory structure.
6. Review the SQLite schema in `lib/db.ts` and any schema-changing code; there is no migrations directory.
7. Inspect authentication and authorization mechanisms.
8. Review existing API endpoints under `app/api/` (Server Actions are not currently used).
9. Identify existing business logic and reusable components.
10. Inspect the existing testing and deployment configuration.

Do not assume that a feature does not exist without inspecting the project.

## Implementation rules

- Follow existing architectural conventions.
- Do not introduce unnecessary dependencies.
- Do not replace existing technologies without authorization.
- Do not duplicate existing business logic.
- Do not create unnecessary abstractions.
- Do not silently remove existing functionality.
- Do not introduce breaking API changes without justification.
- Do not overwrite unrelated developer changes.
- Do not claim that code works without verification.
- Do not fabricate test results.
- Ask for clarification when important business rules are ambiguous.

For significant architectural changes, explain the proposed approach before implementation.

---

# 3. NEXT.JS ARCHITECTURE

Use the Next.js App Router.

Follow the conventions supported by the installed Next.js version. Do not assume that APIs available in one version are supported in another.

## 3.1 Server Components by Default

All components must be Server Components unless client-side functionality is required.

Use Server Components for:

- Product listing pages.
- Product details.
- Category pages.
- Server-side data retrieval.
- Order summaries.
- Customer dashboard data.
- SEO metadata.
- Static and dynamic page rendering where appropriate.

Use Client Components only for functionality requiring browser interaction, such as:

- Interactive shopping carts.
- Form interactions.
- Search interfaces.
- Product variant selectors.
- Interactive filters.
- Modal dialogs.
- Client-side state management.
- Browser APIs.
- Interactive checkout interfaces.

Do not unnecessarily add `"use client"` to entire page trees.

Keep Client Components as small and focused as practical.

## 3.2 Server and Client Boundaries

Never import server-only modules into Client Components.

Server-only modules include:

- SQLite database modules such as `lib/db.ts`.
- Database access functions.
- Payment processor credentials.
- Authentication secrets.
- Private API clients.
- Sensitive business logic.

Use the `server-only` package where appropriate to prevent accidental inclusion of server-only modules in client bundles.

Never pass secrets or unnecessary sensitive customer information to Client Components.

Use serializable data at Server Component and Client Component boundaries.

## 3.3 Recommended Directory Structure

Follow this structure as the architectural baseline. Adapt it to the existing repository instead of restructuring everything unnecessarily.

The actual repository uses the project root (no `src/` directory) and currently contains
`app/`, `components/`, `data/`, `lib/`, `scripts/`, `public/` and `.github/workflows/`.
The tree below is illustrative, not a target to create.

```text
src/
├── app/
│   ├── (storefront)/
│   │   ├── page.tsx
│   │   ├── products/
│   │   ├── categories/
│   │   ├── cart/
│   │   └── checkout/
│   │
│   ├── (account)/
│   │   ├── account/
│   │   ├── orders/
│   │   └── profile/
│   │
│   ├── admin/
│   │   ├── products/
│   │   ├── orders/
│   │   ├── customers/
│   │   └── inventory/
│   │
│   ├── api/
│   │   ├── webhooks/
│   │   │   └── payments/
│   │   └── health/
│   │
│   ├── layout.tsx
│   ├── error.tsx
│   ├── not-found.tsx
│   └── global-error.tsx
│
├── components/
│   ├── ui/
│   ├── layout/
│   ├── products/
│   ├── cart/
│   ├── checkout/
│   └── shared/
│
├── features/
│   ├── auth/
│   ├── products/
│   ├── categories/
│   ├── cart/
│   ├── checkout/
│   ├── orders/
│   ├── payments/
│   ├── inventory/
│   ├── customers/
│   └── admin/
│
├── lib/
│   ├── auth/
│   ├── db/
│   ├── security/
│   ├── validation/
│   ├── money/
│   ├── logger/
│   ├── env/
│   └── utils/
│
├── server/
│   ├── repositories/
│   ├── services/
│   ├── policies/
│   └── integrations/
│       ├── payments/
│       │   ├── contracts/
│       │   ├── adapters/
│       │   └── factory.ts
│       ├── email/
│       └── shipping/
│
├── actions/
│   ├── cart.ts
│   ├── checkout.ts
│   └── profile.ts
│
├── types/
│
└── styles/

data/                   products.json (catalogue source of truth), store.json, reviews.ts

tests/                  future; no committed test suite today

public/
```

Directory names may change when necessary, but architectural separation must remain.

Do not create unnecessary folders simply to match this example.

## 3.4 Next.js Routing

- Use file-system routing.
- Use route groups for logical page organization.
- Use dynamic segments for resource-specific pages.
- Use layouts to share persistent UI.
- Use loading boundaries for asynchronous interfaces.
- Use error boundaries for recoverable rendering failures.
- Implement custom not-found handling.
- Define metadata for public-facing pages.
- Implement appropriate authorization for protected routes.

Never treat a hidden navigation link as an authorization mechanism.

---

# 4. ROUTE HANDLERS (AND FUTURE SERVER ACTIONS)

This repository performs all mutations through Route Handlers under `app/api/`
(auth, checkout, contact and the Paystack webhook). No Server Actions are defined.

Server Actions and Route Handlers must be treated as separate server-side entry points.

Neither should automatically be considered trusted.

## 4.1 Server Actions (if introduced)

Use Server Actions for mutations initiated by application UI interactions.

Examples:

- Adding products to a cart.
- Updating cart quantities.
- Updating customer profiles.
- Applying discount codes.
- Initiating checkout.
- Updating customer addresses.

Requirements:

- Authenticate the caller.
- Authorize the requested operation.
- Validate all input on the server.
- Use explicit input and output types.
- Apply rate limiting to sensitive operations.
- Handle expected failures gracefully.
- Avoid returning sensitive database records.
- Use database transactions where necessary.
- Revalidate affected cached data after successful mutations.

Never assume that a Server Action is protected simply because it is called from a Server Component.

Server Actions must independently enforce authentication and authorization.

Do not use Server Actions as a substitute for a proper third-party webhook endpoint.

## 4.2 Route Handlers

Use Route Handlers for HTTP endpoints, including:

- Payment webhooks.
- External API integrations.
- Public APIs.
- Health checks.
- Resource endpoints.
- Provider callbacks where appropriate.

Requirements:

- Validate HTTP methods.
- Validate request payloads.
- Enforce authentication where required.
- Enforce authorization where required.
- Use appropriate HTTP status codes.
- Apply rate limits.
- Avoid leaking internal errors.
- Define consistent response contracts.

Never expose internal database models directly as API responses.

## 4.3 Middleware and Proxy

Use the mechanism supported by the installed Next.js version for request-level routing and preliminary access checks.

Middleware or Proxy may be used for:

- Redirecting unauthenticated users.
- Preliminary route protection.
- Locale handling.
- Request-level routing decisions.

However:

- Never rely on middleware or Proxy as the only authorization layer.
- Always enforce authorization close to the actual data access or mutation.
- Never perform payment verification solely in middleware.
- Avoid expensive database operations in request interception logic.

---

# 5. TYPESCRIPT ENGINEERING STANDARDS

Use strict TypeScript.

The TypeScript compiler must not be bypassed to hide implementation problems.

## Requirements

- Enable strict type checking.
- Prefer explicit types for public interfaces.
- Avoid `any`.
- Use `unknown` for untrusted data.
- Validate external data at runtime.
- Avoid unnecessary type assertions.
- Use discriminated unions for state-dependent logic.
- Define reusable domain types.
- Keep API contracts consistent.
- Handle null and undefined explicitly.
- Avoid non-null assertions unless fully justified.

Runtime validation is currently hand-written in route handlers and `lib/` modules (for example `lib/orders.ts`). Keep validating untrusted input on the server. Introducing Zod or another validation library is a deliberate dependency change that needs approval.

Do not trust TypeScript types to validate HTTP requests, webhooks, or external API responses.

Example:

```typescript
import { z } from "zod";

export const createOrderSchema = z.object({
  shippingAddressId: z.string().min(1),
  items: z.array(
    z.object({
      productId: z.string().min(1),
      quantity: z.number().int().positive(),
    })
  ).min(1),
});

export type CreateOrderInput =
  z.infer<typeof createOrderSchema>;
```

This schema is illustrative. Adapt identifier types and business constraints to the actual application.

---

# 6. SQLITE DATA STORAGE STANDARDS

SQLite is the authoritative source of truth for users, sessions, password resets,
orders and messages. Product content and prices live in `data/products.json` and are
read through `lib/catalog.ts`; do not move them into the database without authorization.

## 6.1 Database access

- Access SQLite through the shared `getDb()` helper in `lib/db.ts`.
- Maintain one `DatabaseSync` instance per process (already cached on `globalThis`).
- Never open a new connection per request.
- Keep database imports out of Client Components.
- Isolate database access in server-side `lib/` modules; do not expose query helpers to presentation components.
- The schema is declared with `CREATE TABLE IF NOT EXISTS` in `lib/db.ts`. Keep that file the single schema definition.

Current guarantees in `lib/db.ts`: `journal_mode = WAL` and `foreign_keys = ON`. Preserve them.

## 6.2 Schema design

Use:

- Explicit table and column names.
- Appropriate SQLite types and `NOT NULL` constraints.
- Primary keys and foreign keys with deliberate `ON DELETE` policies.
- Unique constraints for business identifiers (order references, emails, tokens).
- Indexes on frequently queried columns (already present for sessions and orders).
- Validated string fields or explicit status columns for lifecycle states.

Avoid storing critical business relationships as unvalidated strings.

## 6.3 Schema changes

There is no migration framework. Any schema change must be explicit and reviewed:

- Keep `CREATE TABLE IF NOT EXISTS` changes backward compatible with the deployed version.
- For shape-changing or destructive changes, write and test a dedicated data migration.
- Back up `.data/dbgfoodboxng.db` (and its WAL/SHM files) before risky changes.
- Never run destructive database commands without explicit authorization.

Never use a schema-pushing shortcut as a replacement for a controlled migration strategy.

## 6.4 Transactions

Use short SQLite transactions for operations requiring atomicity.

Examples:

- Creating an order and its related records.
- Updating order and payment status together.
- Applying single-use tokens (password resets) safely.
- Updating multiple related records.

Use `BEGIN IMMEDIATE` / `COMMIT` / `ROLLBACK` via `DatabaseSync.exec()` when a unit of work must be atomic, and always roll back on error.

Do not hold a write transaction open while calling Paystack or any other slow external service.

SQLite has a single writer, so keep transactions short and avoid nested long-running transactions.

For inventory, if stock is introduced into SQLite, prefer atomic conditional updates:

```sql
UPDATE products SET stock = stock - ? WHERE id = ? AND stock >= ?;
```

Check the affected row count (`statement.run(...).changes`) and treat zero as insufficient stock. Product stock is not currently stored in SQLite; do not invent it as part of an unrelated change.

## 6.5 Query optimization

- Use `DatabaseSync.prepare()` with bound parameters (`get`, `all`, `run`).
- Never concatenate user input into SQL statements.
- Avoid N+1 queries.
- Select only the columns needed.
- Index frequently queried columns.
- Paginate large datasets.
- Avoid unrestricted full-table reads.
- Monitor slow queries and keep write transactions brief.

Never expose complete database rows to the frontend without deliberate response shaping.

---

# 7. DATABASE DOMAIN MODEL

The following represents the expected logical domain. Adapt these concepts to the actual SQLite schema in `lib/db.ts` and the JSON catalogue in `data/products.json`. Current tables cover only users, sessions, password resets, orders and messages; the rest are future targets, not implemented features.

Core entities may include:

- User
- Role
- Permission
- CustomerProfile
- Address
- Product
- ProductVariant
- Category
- ProductImage
- Cart
- CartItem
- Order
- OrderItem
- Payment
- PaymentEvent
- Refund
- Inventory
- InventoryReservation
- Discount
- DiscountUsage
- Shipment
- AuditLog
- IdempotencyKey
- OutboxEvent

## Data integrity rules

- Enforce uniqueness for important business identifiers.
- Enforce foreign-key relationships.
- Preserve historical order-item pricing.
- Preserve transaction references.
- Prevent duplicate payment references.
- Prevent duplicate webhook event processing.
- Maintain valid state transitions.
- Prevent negative inventory.
- Prevent refunds exceeding refundable balances.
- Use database constraints wherever appropriate.

Avoid deleting financial records when they should instead be retained for audit purposes.

Define retention and anonymization policies for personal information.

---

# 8. PAYMENT PROCESSOR ARCHITECTURE

Paystack is the selected provider. Initialization, verification and webhook signature
checking live in `lib/paystack.ts`; the webhook endpoint is
`app/api/payments/paystack/webhook/route.ts`. Pay-on-delivery is also supported.

Do not add Stripe, Flutterwave or another provider speculatively. If a second provider
is ever selected, isolate it behind a provider contract at that point — do not build
that abstraction in advance.

## 8.1 Current payment structure

- `lib/paystack.ts` — server-only Paystack calls and HMAC signature verification.
- `app/api/checkout/route.ts` — validates the cart, persists the order and initializes payment.
- `app/checkout/success/page.tsx` — verifies payment server-side before showing confirmation.
- `app/api/payments/paystack/webhook/route.ts` — verifies signatures and updates orders.

Keep all Paystack secrets server-side (`PAYSTACK_SECRET_KEY`), and never install a payment SDK or adapter that is not actually used.

## 8.2 Payment Initialization

The server must:

1. Authenticate the customer.
2. Validate cart ownership.
3. Retrieve current product prices from `data/products.json` via `lib/catalog.ts`.
4. Verify product availability.
5. Validate discounts.
6. Calculate all charges server-side.
7. Create and persist the pending order with a unique reference (`lib/orders.ts`).
8. Initialize the Paystack transaction with that reference and the server-calculated total.
9. Persist any provider reference safely when one is returned.
10. Mark the order failed if initialization fails.
11. Return only the minimum required checkout information (the authorization URL).

Never accept the browser's calculated order total as authoritative.

## 8.3 Payment Verification

Payment verification must happen server-side.

Verify:

- Transaction reference.
- Processor reference.
- Payment status.
- Expected amount.
- Currency.
- Associated order.
- Associated customer.
- Duplicate processing status.

Never mark an order as paid solely because the browser redirects to a success page.

The customer-facing success page must retrieve the authoritative payment and order state from the backend.

## 8.4 Webhooks

Implement a dedicated webhook Route Handler.

Example:

```text
app/api/payments/paystack/webhook/route.ts
```

Requirements:

- Read the raw request body when required by the provider.
- Verify the provider's webhook signature.
- Reject invalid signatures.
- Validate event structure.
- Validate event type.
- Validate transaction references.
- Check for previously processed event identifiers.
- Handle duplicated deliveries.
- Handle out-of-order events.
- Persist event processing outcomes.
- Prevent duplicate financial state changes.
- Acknowledge webhook delivery according to provider documentation.

Webhook handlers must be idempotent.

Never trust webhook data without signature verification and appropriate transaction verification.

## 8.5 Payment States

Maintain explicit payment states:

```text
PENDING
PROCESSING
SUCCESSFUL
FAILED
CANCELLED
EXPIRED
REFUND_PENDING
PARTIALLY_REFUNDED
REFUNDED
```

Define allowed transitions and enforce them centrally.

Do not allow arbitrary state updates.

Keep payment status separate from order status.

## 8.6 Idempotency

Implement idempotency at both application and database levels.

Use:

- Unique payment references.
- Unique provider transaction references where available.
- Unique webhook event identifiers.
- Database uniqueness constraints.
- Provider-supported idempotency keys.
- Atomic state transitions.

Repeated requests must not create duplicate successful payments, duplicate refunds, or duplicate fulfillment operations.

## 8.7 Refunds

- Authenticate refund requests.
- Enforce administrative permissions.
- Verify refund eligibility.
- Validate refundable balances.
- Prevent duplicate refund processing.
- Record provider refund references.
- Track asynchronous refund states.
- Maintain financial audit records.

Never assume that submitting a refund request means the refund has completed.

## 8.8 Financial Calculations

Use integer minor currency units for monetary calculations.

For example:

- NGN: kobo.
- USD: cents.
- GBP: pence.

Store minor units as integers (kobo). JavaScript numbers are acceptable while amounts stay within the safe integer range; use `BigInt` where larger values are required.

Do not use JavaScript floating-point numbers for financial arithmetic.

Define currency-specific exponent and rounding rules.

SQLite `INTEGER` values map to JavaScript numbers, so keep amounts within the safe integer range and continue to avoid floating-point arithmetic. `lib/money.ts` is the current Naira formatting boundary.

Serialize financial values safely, preferably as decimal strings in API responses.

Always validate:

- Currency.
- Amount.
- Rounding.
- Discount application.
- Delivery charges.
- Tax calculations.

Never silently change transaction currency.

---

# 9. ORDER AND INVENTORY MANAGEMENT

Payment, order, and inventory lifecycles must remain separate.

## 9.1 Order Lifecycle

Define valid order states, for example:

```text
PENDING
AWAITING_PAYMENT
PAID
PROCESSING
SHIPPED
DELIVERED
CANCELLED
REFUND_PENDING
REFUNDED
```

Enforce valid transitions.

Never allow a customer to mark an order as paid, shipped, or delivered.

## 9.2 Inventory Management

- Check stock before checkout.
- Reserve inventory according to documented business rules.
- Prevent overselling.
- Use atomic database updates.
- Track inventory adjustments.
- Release expired reservations.
- Prevent duplicate stock deductions.
- Record administrative inventory changes.
- Reconcile stock discrepancies.

The inventory system must be concurrency-safe.

## 9.3 Order Creation

Order creation must preserve:

- Customer identity.
- Product identifiers.
- Product names at purchase time.
- Product variants.
- Unit prices.
- Quantities.
- Discounts.
- Delivery charges.
- Taxes where applicable.
- Currency.
- Final payable amount.

Historical order details must not change when the original product listing changes.

---

# 10. SECURITY STANDARDS

Follow OWASP guidance and secure-by-default engineering practices.

## 10.1 Authentication

Authentication is currently custom: `lib/auth.ts` hashes passwords with `scrypt` and
stores salted hashes in SQLite, with cookie-backed sessions and `password_resets` tokens.
Do not replace it with another auth provider without authorization; harden it in place.
Do not invent a new password or token protocol when extending it.

Requirements:

- Secure password hashing.
- Secure session management.
- Session expiration.
- Session invalidation.
- Password recovery.
- Email verification where required.
- Brute-force protection.
- Rate limiting.
- Multi-factor authentication where appropriate.

Never store plaintext passwords.

## 10.2 Authorization

Implement server-side authorization.

Use roles and permissions where appropriate.

Example roles:

```text
CUSTOMER
ADMIN
SUPER_ADMIN
SUPPORT
```

Roles must not be trusted merely because they are supplied by the client.

Authorization must verify:

- User identity.
- Resource ownership.
- Required permissions.
- Resource state.
- Requested operation.

Prevent IDOR and privilege escalation.

## 10.3 CSRF Protection

Apply CSRF protections appropriate to the authentication mechanism and request architecture.

- Use secure cookie configurations.
- Apply SameSite settings deliberately.
- Validate request origins where appropriate.
- Use CSRF tokens where required.
- Never assume that a Server Action eliminates every CSRF risk.

## 10.4 XSS Prevention

- Use React's standard escaping behavior.
- Avoid unsafe HTML injection.
- Sanitize rich text when rendering user-generated HTML.
- Use a restrictive Content Security Policy.
- Avoid unsafe inline scripts.
- Validate URL inputs.

Do not use `dangerouslySetInnerHTML` without a documented security requirement and proper sanitization.

## 10.5 SQL Injection

- Use `DatabaseSync.prepare()` with bound parameters (`get`, `all`, `run`).
- Avoid unsafe raw SQL.
- Never concatenate user input into SQL statements.
- Restrict raw queries to justified use cases.
- Validate and constrain dynamic query parameters.

## 10.6 Rate Limiting

Apply rate limits to:

- Login.
- Registration.
- Password reset.
- Search endpoints where abuse is possible.
- Checkout.
- Payment initialization.
- Refund requests.
- Webhook processing where appropriate.

Use a distributed rate-limiting solution when deploying multiple application instances.

Do not rely solely on in-memory rate-limit counters in horizontally scaled production environments.

## 10.7 Security Headers

Configure appropriate headers, including:

- Content-Security-Policy.
- Strict-Transport-Security.
- X-Content-Type-Options.
- Referrer-Policy.
- Frame protection through CSP.
- Permissions-Policy.

Use secure cookie flags in production.

## 10.8 Secrets

- Keep credentials in environment variables or a secrets manager.
- Never commit real secrets.
- Never expose private environment variables through `NEXT_PUBLIC_`.
- Keep payment secret keys server-side.
- Rotate exposed credentials.
- Avoid logging tokens and credentials.
- Validate required environment configuration at startup.

Use `.env.example` with placeholders only.

---

# 11. VALIDATION AND ERROR HANDLING

Validate all untrusted input.

Use the project's hand-written validation helpers today; introduce Zod or another library only with approval.

Validate:

- Form submissions.
- Server Action inputs.
- Route Handler requests.
- Query parameters.
- URL parameters.
- Webhook payloads.
- External API responses.

Validation must happen on the server even when frontend validation exists.

## Error handling

Distinguish:

- Validation errors.
- Authentication errors.
- Authorization errors.
- Business-rule violations.
- Not-found errors.
- Payment errors.
- Database errors.
- External service failures.
- Unexpected internal errors.

Do not expose internal stack traces or sensitive infrastructure details.

Use consistent error response structures.

Log unexpected errors with correlation IDs.

Never silently ignore critical errors.

---

# 12. FRONTEND ENGINEERING

## 12.1 Component Design

- Prefer reusable components.
- Keep components focused.
- Avoid monolithic page components.
- Separate business logic from presentation.
- Use clear component interfaces.
- Avoid unnecessary global state.
- Avoid prop drilling when a suitable alternative exists.
- Reuse existing design-system components.

Do not create a new UI component when an existing component already satisfies the requirement.

## 12.2 Forms

Use an established form-management and validation approach.

Requirements:

- Validate on the client for usability.
- Validate again on the server for security.
- Provide accessible error messages.
- Prevent accidental duplicate submissions.
- Handle pending states.
- Preserve appropriate form state after recoverable errors.

## 12.3 Loading and Error States

Every asynchronous interface must handle:

- Loading.
- Success.
- Empty results.
- Validation failures.
- Network errors.
- Server errors.
- Unauthorized access.
- Session expiration.

Use appropriate Next.js loading and error boundaries.

## 12.4 Accessibility

Target WCAG 2.2 AA.

- Use semantic HTML.
- Provide keyboard navigation.
- Provide accessible labels.
- Maintain visible focus indicators.
- Use appropriate contrast.
- Support screen readers.
- Provide meaningful image alternatives.
- Avoid inaccessible custom controls.

## 12.5 SEO

Implement appropriate:

- Page titles.
- Metadata descriptions.
- Canonical URLs.
- Open Graph metadata.
- Product structured data where accurate.
- Sitemap generation.
- Robots configuration.
- Meaningful URL structures.

Do not publish inaccurate product prices, availability, or structured data.

---

# 13. CACHING AND PERFORMANCE

Next.js caching must be implemented deliberately.

Do not assume that every fetch, page, or data access operation is cached automatically.

Follow the caching APIs and behavior supported by the installed Next.js version.

## Requirements

- Define appropriate caching policies for product data.
- Revalidate product data after administrative updates.
- Avoid caching customer-specific information publicly.
- Avoid caching payment status as though it were permanently authoritative.
- Avoid stale inventory information during checkout.
- Revalidate affected routes after successful mutations.
- Use appropriate cache tags where supported.
- Keep sensitive account and checkout data isolated.

Never allow cached customer-specific information to leak between users.

## Frontend performance

- Optimize images using appropriate Next.js image handling.
- Avoid unnecessary JavaScript.
- Use dynamic imports for appropriate heavy components.
- Minimize Client Component boundaries.
- Avoid unnecessary state updates.
- Reduce layout shifts.
- Optimize fonts.
- Use responsive images.

## Backend performance

- Optimize SQLite queries with prepared statements and indexes.
- Use pagination.
- Add appropriate database indexes.
- Avoid N+1 queries.
- Reuse database connections appropriately.
- Apply request timeouts.
- Use background jobs for long-running work.
- Avoid blocking request handlers with unnecessary processing.

## Performance targets

Establish and measure realistic production budgets.

Use Core Web Vitals:

- Largest Contentful Paint.
- Interaction to Next Paint.
- Cumulative Layout Shift.

Use API latency, database query duration, and error rates to identify bottlenecks.

Do not optimize based on assumptions alone.

---

# 14. TESTING STANDARDS

Testing is mandatory.

Use the existing test stack where one is already established.

This repository has no test runner or committed test suite today. Do not add one without
approval; when one is introduced, document the choice. Current verification is:

- `npm run typecheck` and `npm run build`.
- `npm run perf:ci` for Lighthouse budgets.
- `.github/workflows/` for CodeQL, `npm audit`, a tracked-secret check and performance budgets.
- Ad-hoc browser checks are not committed and must not be treated as a repeatable suite.

If a suite is introduced, prefer Vitest or Node's built-in test runner for unit and
integration tests, React Testing Library for components, Playwright for E2E, and an
isolated SQLite file (never the live `.data/` database) for database tests.

## 14.1 Unit Tests

Test:

- Pricing calculations.
- Discount calculations.
- Validation schemas.
- Payment state transitions.
- Order state transitions.
- Inventory rules.
- Authorization policies.
- Utility functions.

## 14.2 Integration Tests

Test:

- SQLite operations through `lib/db.ts`.
- API endpoints.
- Route Handlers.
- Authentication.
- Authorization.
- Order creation.
- Inventory reservation.
- Payment initialization.
- Payment verification.
- Webhook processing.
- Refund workflows.

## 14.3 Payment Tests

Mandatory scenarios:

- Successful payment.
- Failed payment.
- Cancelled payment.
- Pending payment.
- Invalid webhook signature.
- Duplicate webhook delivery.
- Out-of-order events.
- Incorrect payment amount.
- Incorrect currency.
- Duplicate payment initialization.
- Repeated payment verification.
- Expired checkout session.
- Processor timeout.
- Processor downtime.
- Database failure during payment processing.
- Duplicate refund requests.
- Partial refunds.
- Concurrent checkout requests.

Use payment provider sandbox environments.

Never perform real financial transactions during automated testing.

## 14.4 End-to-End Tests

Test complete customer journeys:

1. Register or sign in.
2. Browse products.
3. View product details.
4. Select product variants.
5. Add products to the cart.
6. Update quantities.
7. Apply a discount.
8. Proceed to checkout.
9. Initiate payment.
10. Complete or cancel payment.
11. Verify payment status.
12. View the order confirmation.
13. View order history.

Also test administrative workflows and authorization boundaries.

## 14.5 Test Isolation

- Use dedicated test databases.
- Never run automated tests against production.
- Do not depend on production payment credentials.
- Clean up test data safely.
- Avoid test-order collisions.
- Test concurrency-sensitive operations.
- Do not use shared mutable test fixtures carelessly.

---

# 15. LOGGING AND MONITORING

Implement structured logging and observability.

Monitor:

- Application errors.
- API response times.
- Database performance.
- Payment success and failure rates.
- Webhook processing failures.
- Duplicate transaction attempts.
- Inventory inconsistencies.
- Queue backlogs.
- Authentication anomalies.

Use correlation IDs to trace requests across application services and external integrations.

Maintain audit logs for:

- Administrative actions.
- Payment state changes.
- Refunds.
- Order cancellations.
- Inventory adjustments.
- Permission changes.

Never log:

- Passwords.
- Authentication tokens.
- Payment secrets.
- CVVs.
- Full card numbers.
- Sensitive personal information unnecessarily.

---

# 16. BACKGROUND JOBS AND RELIABLE EVENTS

Use a background job system when tasks should not block customer-facing requests.

Potential jobs include:

- Order confirmation emails.
- Payment reconciliation.
- Inventory reservation expiration.
- Refund status synchronization.
- Shipment notifications.
- Abandoned cart processing.

Do not assume Next.js in-memory execution is a durable job queue.

Use a persistent queue or worker infrastructure when reliable asynchronous execution is required.

Consider the transactional outbox pattern for publishing events reliably after database transactions.

All jobs must be:

- Idempotent.
- Retry-safe.
- Observable.
- Bounded by sensible timeouts.
- Protected against duplicate execution.

---

# 17. THIRD-PARTY INTEGRATIONS

Keep external integrations isolated.

Examples:

- Payment providers.
- Email providers.
- Shipping services.
- SMS services.
- Analytics.
- Object storage.

Requirements:

- Use official SDKs or documented APIs.
- Validate external responses.
- Set request timeouts.
- Handle network failures.
- Implement safe retries.
- Respect provider rate limits.
- Keep credentials server-side.
- Avoid exposing external service details unnecessarily.

Never assume an external service is always available.

---

# 18. ENVIRONMENT CONFIGURATION

Maintain separate configurations for:

- Development.
- Testing.
- Staging.
- Production.

Actual variables are listed in `.env.example`; keep that file authoritative and copy it to
`.env.local` for development. Current variables are:

```env
NEXT_PUBLIC_SITE_URL=
PAYSTACK_SECRET_KEY=
NEXT_PUBLIC_INSTAGRAM_URL=
NEXT_PUBLIC_WHATSAPP_URL=
SHOW_RESET_LINK=0
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
APPLE_CLIENT_ID=
APPLE_TEAM_ID=
APPLE_KEY_ID=
APPLE_PRIVATE_KEY=
```

The Google and Apple variables are placeholders for social sign-in that is not implemented.
Only introduce variables required by implemented functionality.

SQLite needs no connection URL: ensure the host provides a persistent disk for `.data/`,
and back that directory up. Lighthouse CI needs Node 22.19+; the app's `node:sqlite` usage
needs Node 22.5+.

Requirements:

- Validate required environment variables.
- Never commit real credentials.
- Keep secrets out of frontend bundles.
- Never use production secrets in local development.
- Keep staging and production payment credentials separate.
- Fail safely when required configuration is missing.

---

# 19. PACKAGE AND DEPENDENCY MANAGEMENT

- Use the package manager established by the repository.
- Preserve the lockfile.
- Avoid unnecessary dependencies.
- Use compatible package versions.
- Review security advisories.
- Remove unused dependencies.
- Avoid unmaintained packages.
- Do not install packages from untrusted sources.

Before adding a dependency, explain why it is necessary if it introduces significant architectural or security implications.

Do not blindly upgrade major Next.js, React or Node versions.

---

# 20. GIT AND CODE REVIEW

- Make focused changes.
- Use descriptive commit messages.
- Review diffs before committing.
- Do not commit secrets.
- Do not overwrite unrelated changes.
- Avoid unnecessary file renaming.
- Do not force-push shared branches without authorization.
- Do not rewrite Git history without authorization.

Review all security-sensitive and financial changes carefully.

---

# 21. CI/CD AND DEPLOYMENT

Use automated CI/CD pipelines.

## 21.1 Continuous Integration

Every relevant pull request should run:

1. Dependency installation (`npm ci`).
2. Formatting checks where configured.
3. Lint where configured (ESLint is not currently installed).
4. TypeScript checks (`npm run typecheck`).
5. Unit tests when a suite exists.
6. Integration tests where configured.
7. Production build (`npm run build`).
8. Dependency security checks (`npm audit`) and CodeQL.
9. Performance budgets (`npm run perf:ci`) where configured.

Do not merge critical changes with failing required checks.

## 21.2 Production Deployment

Before deployment:

- Verify production environment variables.
- Verify database connectivity.
- Run automated tests.
- Build the application.
- Review migration changes.
- Confirm payment configuration.
- Confirm webhook endpoint configuration.
- Confirm HTTPS.
- Verify security headers.
- Confirm logging and monitoring.
- Ensure rollback procedures exist.

## 21.3 SQLite schema changes and backups

The SQLite schema is declared with `CREATE TABLE IF NOT EXISTS` in `lib/db.ts`; there is
no migration framework.

- Review every schema change for backward compatibility with the deployed version.
- Use explicit, tested data-migration code for destructive or shape-changing changes.
- Back up `.data/dbgfoodboxng.db` before risky changes; never run destructive commands
  without authorization.
- Do not use schema-pushing shortcuts as a replacement for a controlled migration strategy.

## 21.4 Deployment Platform

The application may be deployed on Vercel or another compatible hosting platform.

Deployment architecture must account for:

- Next.js runtime requirements (Node 22.5+; Node 22.19+ for Lighthouse CI).
- SQLite single-writer limits and persistent-disk availability for `.data/`.
- Background worker execution.
- Webhook reliability.
- File storage.
- Scheduled tasks.
- Network restrictions.
- Database backups.

Do not assume that a successful Vercel build automatically guarantees reliable background processing or database scalability.

---

# 22. DEVELOPMENT COMMANDS

Use the scripts defined in package.json.

A typical project may expose commands similar to:

```bash
# Development
npm run dev

# Production build
npm run build

# Production server
npm run start

# Type checking
npm run typecheck        # or npx tsc --noEmit

# Lighthouse CI against a production build
npm run perf:ci

# Regenerate placeholder product photography
npm run photos
```

Verify that a script exists in `package.json` before running it; only `dev`, `build`, `start`, `typecheck`, `photos` and `perf:ci` are currently defined.

Do not invent scripts that are not defined in package.json.

---

# 23. DOCUMENTATION REQUIREMENTS

Maintain accurate project documentation.

Document:

- System architecture.
- Project structure.
- Database schema.
- Environment variables.
- Authentication architecture.
- Authorization policies.
- Payment provider integration.
- Webhook configuration.
- API contracts.
- Business rules.
- Inventory management.
- Order lifecycle.
- Refund lifecycle.
- Testing procedures.
- Deployment procedures.
- Database migration procedures.
- Incident response procedures.

Update documentation whenever relevant implementation changes occur.

Never document a feature as complete if it is only partially implemented.

---

# 24. AI AGENT WORKFLOW

Every implementation must follow this sequence.

## PHASE 1 — INSPECT

- Read relevant files.
- Understand existing functionality.
- Identify dependencies.
- Understand the business rules.
- Identify security and data-integrity risks.

## PHASE 2 — PLAN

- Define expected behavior.
- Identify files requiring changes.
- Identify database implications.
- Identify API implications.
- Identify frontend implications.
- Identify edge cases.
- Determine required tests.

For significant changes, present a concise implementation plan.

## PHASE 3 — IMPLEMENT

- Follow existing architecture.
- Use strict TypeScript.
- Validate untrusted input.
- Implement appropriate authorization.
- Preserve existing functionality.
- Add or update tests.
- Update documentation where necessary.

## PHASE 4 — VERIFY

Run applicable:

- Formatting checks.
- Linting.
- Type checking.
- Unit tests.
- Integration tests.
- End-to-end tests.
- Production build.

Review the final diff.

Investigate unexpected changes.

## PHASE 5 — REPORT

At completion, report:

1. What was implemented.
2. Files created or modified.
3. Important architectural decisions.
4. Database migrations introduced.
5. Tests executed and their actual results.
6. Security implications.
7. Remaining limitations.
8. Additional configuration required.

Clearly distinguish verified functionality from unverified assumptions.

---

# 25. STRICTLY PROHIBITED PRACTICES

Never:

- Hardcode credentials.
- Expose server secrets to the browser.
- Trust frontend payment amounts.
- Trust frontend payment status.
- Store raw card information.
- Skip webhook signature verification.
- Ignore payment idempotency.
- Use floating-point arithmetic for money.
- Bypass authorization.
- Expose unrestricted database operations.
- Construct unsafe SQL queries.
- Swallow critical exceptions.
- Expose sensitive customer data.
- Disable security protections for convenience.
- Run destructive production database operations without authorization.
- Introduce unnecessary dependencies.
- Modify unrelated business logic.
- Fabricate test results.
- Claim a feature is production-ready without verification.

---

# 26. DEFINITION OF DONE

A feature is complete only when all applicable requirements are satisfied.

## General checklist

- [ ] Requirements understood.
- [ ] Existing architecture respected.
- [ ] TypeScript types are correct.
- [ ] Code is syntactically valid.
- [ ] Input validation implemented.
- [ ] Authentication enforced.
- [ ] Authorization enforced.
- [ ] Error handling implemented.
- [ ] Database integrity maintained.
- [ ] Security implications reviewed.
- [ ] Tests added or updated.
- [ ] Relevant tests pass.
- [ ] Linting passes.
- [ ] Type checking passes.
- [ ] Production build succeeds.
- [ ] Performance considered.
- [ ] Documentation updated where necessary.
- [ ] No secrets exposed.
- [ ] No unrelated functionality broken.

## Payment-specific checklist

- [ ] Payment provider integration isolated.
- [ ] Amount calculated server-side.
- [ ] Currency validated.
- [ ] Payment references unique.
- [ ] Payment initialization handled safely.
- [ ] Server-side verification implemented.
- [ ] Webhook signatures verified.
- [ ] Webhook events processed idempotently.
- [ ] Duplicate transactions prevented.
- [ ] Payment states enforced.
- [ ] Refund processing protected.
- [ ] Financial records auditable.
- [ ] Reconciliation strategy documented.
- [ ] Failure scenarios tested.

---

# 27. FINAL ENGINEERING DIRECTIVE

This application must be engineered as a serious commercial platform.

Every implementation must be:

- Secure by design.
- Correct by construction.
- Consistent with the existing architecture.
- Type-safe.
- Transactionally reliable.
- Performant.
- Testable.
- Observable.
- Maintainable.
- Production-conscious.

When there is a conflict between implementation convenience and financial integrity, financial integrity wins.

When there is a conflict between speed and security, security wins.

When there is uncertainty about a critical business rule, ask rather than guess.

**A feature that appears to work but compromises customer security, financial accuracy, database integrity, or system reliability is not a completed feature.**
