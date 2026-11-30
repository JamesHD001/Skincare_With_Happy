# SkinCareWithHappy TODO

## Neon PostgreSQL foundation
- [x] Create Neon project in the requested organization.
- [x] Create PostgreSQL 17 database and application role.
- [x] Select the London (aws-eu-west-2) region.
- [x] Add environment-based Neon configuration to app/config.py.
- [x] Ensure .env files are ignored while allowing .env.example to be committed.
- [x] Add a safe environment-variable template.
- [x] Copy the Neon pooled connection string into local .env as DATABASE_URL.
- [x] Add the Neon direct connection string to local .env as DIRECT_DATABASE_URL.
- [x] Install and pin a PostgreSQL driver.
- [x] Repair and standardize SQLAlchemy models.
- [x] Migrate existing SQLite queries and schema to PostgreSQL-compatible SQLAlchemy models and seeded data.
- [x] Add Flask-Migrate/Alembic migrations.
- [x] Test database connectivity and core product/cart/order flows.
- [x] Add a manual `pg_dump` backup script that exports Neon schema and data.
- [ ] Schedule encrypted offsite backups and verify a restore into a separate disposable database; the script alone is not a completed backup routine.
- [x] Select Vercel as the Flask hosting platform and configure production environment variables.

## Payments (Nigeria launch)
- [x] Implement manual OPay/bank-transfer payment submission.
- [x] Require receipt upload and transaction reference.
- [x] Add admin-side payment verification and audit history.
- [x] Keep payment status separate from order status.
- [x] Validate receipt file type/content and store receipts in private S3-compatible storage.
- [x] Require authenticated admin access to download receipts; block legacy public receipt URLs.
- [x] Calculate checkout totals with Decimal and reserve stock in the order transaction.
- [x] Restore reserved stock when an admin rejects a payment.
- [x] Add a fixed-precision money and inventory-reservation migration with a data preflight.
- [x] Remove request-time schema creation/seeding and add an explicit idempotent product-seed command.
- [x] Add focused SQLite tests and an opt-in fresh PostgreSQL migration test.
- [ ] Configure a private, public-access-blocked receipt bucket in each deployment environment.
- [x] Verify Neon `main` has applied checkout hardening and is at Alembic revision `20261114_product_images` (which descends from `20261113_checkout_hardening`).
- [ ] Confirm the Vercel production `DATABASE_URL` points to this exact Neon project/branch before treating this as the live application database.
- [x] Define a 72-hour maximum reservation window for orders awaiting manual payment verification; expire the payment status without deleting the order or receipt.
- [ ] Revisit OPay merchant API integration after merchant onboarding.

## Admin console
- [x] Protect admin routes with environment-configured login and CSRF validation.
- [x] Replace sample dashboard figures and orders with live store metrics.
- [x] Add payment review with receipt links and audit attribution.
- [x] Add product catalog creation, pricing, and stock editing.
- [x] Add customer rollup view from order history.
- [x] Add persistent admin profile personalization and database-backed password changes.

## Customer accounts
- [x] Add CSRF-protected customer sign-up, sign-in, and sign-out.
- [x] Store customer passwords as hashes and normalize account email addresses.
- [x] Add a protected account page with signed-in order history.
- [x] Associate signed-in checkout orders with the customer while retaining guest checkout.
- [x] Keep legacy guest orders unassociated unless ownership can be safely verified.
- [x] Add and validate the customer-account database migration.
- [ ] Add email verification and password recovery before relying on accounts for sensitive ownership claims.

## Storefront catalog, images, and footer
- [x] Add nullable product image references and a migration assigning original built-in illustrations only to known seeded products with no existing image.
- [x] Add separate optional S3-compatible product-image storage with content validation, WebP normalization, generated object keys, and safe replacement/removal ordering.
- [x] Add authenticated, CSRF-protected admin image upload, replacement, and removal controls.
- [x] Add live client-side previews for newly selected product images in both add-product and replace-image forms.
- [x] Require a valid product image before creating a new catalog product in both the admin form and server-side validation.
- [x] Replace hard-coded homepage and catalog products with database-backed listings and shared responsive product cards.
- [x] Build shop and catalog skin-type filters and category links from the product data.
- [x] Use the active `product_details.html` route template and remove unused conflicting product-detail and filter templates.
- [x] Restore the reference four-column footer layout, forest-green styling, and responsive spacing.
- [x] Remove repeated Shop, About, Contact, and Privacy links from the footer bottom row; retain the copyright line.
- [x] Replace the shared footer across storefront and information pages; show contact and social links only when configured.
- [x] Keep newsletter subscriptions clearly unavailable until a real subscription workflow exists.
- [x] Add product image validation, admin storage lifecycle, catalog rendering, and legacy migration preservation tests.
- [ ] Configure a separate public product-image bucket/CDN and credentials in each deployment environment before enabling uploads.
- [x] Verify migration `20261114_product_images` is applied on the Neon project's default `main` branch.
- [ ] Verify any other database used by Vercel or another deployment separately before release.

## Second-round security and migration corrections
- [x] Use the environment-derived `DEBUG` setting instead of hardcoding debug mode in the direct Flask development-server entry point.
- [x] Require a unique, sufficiently long production `SECRET_KEY`; reject missing and known insecure values without logging the secret.
- [x] Make online Alembic migrations use `DIRECT_DATABASE_URL`, with an intentional `DATABASE_URL` fallback, and normalize conventional PostgreSQL URLs to Psycopg 3.
- [x] Normalize PostgreSQL test URLs, preserve connection options, and isolate the opt-in migration test in a disposable schema with targeted cleanup.
- [x] Add temporary SQLite upgrade tests for both the initial legacy baseline and the historical `db.create_all()` schema, including data preservation and migration preflight failure behavior.
- [x] Preserve offline Alembic SQL generation and warn that offline output cannot run schema checks or the money preflight.
- [x] Document the tested legacy baseline, the manual backup/rehearsal procedure, and PostgreSQL test setup in `README.md`.
- [x] Run the complete local suite after the migration corrections: 50 passed, 1 skipped (51 total); the opt-in PostgreSQL migration test was skipped because no disposable PostgreSQL database was configured.
- [ ] Run the fresh PostgreSQL migration test against a disposable PostgreSQL database; it has not been run unless explicitly configured.
- [ ] Rehearse the legacy migration procedure on a restorable copy of each real database before applying migrations to that database.
- [x] Confirm the Neon default branch's recorded Alembic revision matches the latest migration in the current `main` repository (`20261114_product_images`).
- [ ] Verify Vercel's production database target and configure a direct, non-pooled migration URL before any future production schema change.

## Landing page and storefront experience
- [x] Replace the basic homepage with a premium and clinical editorial-style landing page.
- [x] Add responsive hero, brand philosophy, skin-type discovery, skincare education, routine guidance, featured products, trust values, and final shop call to action.
- [x] Keep featured products connected to the existing database and shared product-card component.
- [x] Limit homepage featured products to the first four catalogue entries.
- [x] Make the shared logo and Home navigation link return to the landing page.
- [x] Remove the default underline from the shared header logo link.
- [x] Improve mobile navigation accessibility and prevent missing page-specific controls from breaking shared JavaScript.
- [x] Make `/shop` the canonical standalone catalogue and redirect the legacy `/products` URL to it.
- [x] Add server-side product-name search, skin-type filtering, sorting by name and price, result counts, and a clear-filters action to the shop.
- [ ] Verify the standalone shop search, filters, sorting, and navigation locally at desktop, tablet, and mobile widths.
- [x] Give the shop a dedicated catalogue introduction rather than repeating the landing-page hero.
- [x] Add a five-slide editorial skincare hero carousel with automatic seven-second transitions, underscore indicators, and reduced-motion support.
- [x] Ensure all hero slides preload so hidden slides are ready when the carousel advances.
- [x] Keep automatic slide rotation enabled for reduced-motion users while disabling fade animations.
- [x] Remove manual slide controls, slide numbering, and the redundant circular brand stamp from the hero.
- [x] Add direct All products, Dry skin, and Oily skin discovery links.
- [x] Include all-skin-type products in specific skin-type catalogue results.
- [x] Add background add-to-cart requests and a shared live cart quantity indicator.
- [x] Rename basket-facing customer copy to Cart.
- [x] Reorder the mobile header so Cart appears before the hamburger menu.
- [x] Move the Account link into the navigation menu so it is not shown as a separate mobile header button.
- [x] Stack the mobile hero carousel above its headline and supporting copy, with clear spacing between sections.
- [ ] Verify the new landing page and shop locally at desktop, tablet, and mobile widths.
- [ ] Confirm featured product cards, add-to-cart, product details, account, and checkout still work end to end.
- [ ] Review editorial image loading and replace temporary remote imagery with approved brand photography when available.
- [ ] Build a real treatment/service management workflow only if the business confirms the treatments it offers.

Email verification and customer password recovery remain incomplete. Do not treat the second-round corrections or SQLite migration tests as evidence of production readiness.

- [x] Use an in-memory product-image storage double in the admin product-creation test so it exercises the required image-upload flow.
- [x] Apply consistent inclusive skin-type filtering to `/shop` and `/products`, including products suitable for all skin types.
- [x] Update catalogue tests to verify shared all-skin-type products appear in filtered results.

## Maintenance and warning cleanup
- [x] Replace deprecated `datetime.utcnow()` model defaults with an explicit UTC clock compatible with the existing timestamp-without-time-zone columns.
- [x] Replace legacy `Query.get_or_404()` calls with Flask-SQLAlchemy's session-backed `db.get_or_404()`.
- [x] Rerun the complete test suite and confirm deprecation warnings are cleared: 52 passed, 1 skipped, 0 failed; no warnings reported.

## 72-hour payment reservation expiry
- [x] Add an idempotent `expire-stale-orders` CLI command with a non-mutating `--dry-run` preview.
- [x] Expire only orders still awaiting verification after 72 hours; retain order and receipt records.
- [x] Restore reserved inventory once and write a system payment-audit event.
- [x] Include expired orders in the admin payment-status filter.
- [x] Document the cleanup command and scheduler requirements.
- [x] Run checkout tests after pulling the implementation: 12 passed, 0 failed.
- [x] Run the complete local test suite after pulling the implementation: 54 passed, 1 skipped, 0 failed in 62.52 seconds.
- [x] Add a GitHub Actions workflow to run `expire-stale-orders` hourly and support manual dispatch.
- [x] Add GitHub Actions secrets `DATABASE_URL` and `FLASK_SECRET_KEY` (user confirmed).
- [x] Merge the scheduler workflow into `main`; verify the workflow checks out the default branch.
- [x] Run the scheduler workflow manually; user confirmed the run completed with a green checkmark.
- [ ] Verify the first automatic hourly run and confirm the GitHub `DATABASE_URL` secret targets the intended Neon branch.
- [ ] Verify Vercel's production deployment is tracking the merged `main` branch and uses the intended Neon database and required production environment variables.


## Production-readiness audit: Neon database (2026-11-30)
- [x] Inspect the Neon project and default branch without modifying application data.
- [x] Confirm the default branch records Alembic revision `20261114_product_images`, the latest migration present in repository `main`.
- [x] Confirm checkout hardening is included in the applied migration chain and money columns use `NUMERIC(14, 2)`.
- [x] Confirm the main application tables, foreign keys, unique payment-reference constraint, and core indexes exist.
- [x] Run read-only integrity checks; no negative product prices, negative stock, negative order totals, or invalid order-item quantities/prices were found.
- [x] Record the existing data baseline without exposing customer details: 4 products, 4 orders, 4 order items, 1 admin profile, 8 payment audit events, and no customer accounts.
- [ ] Create and verify a separate recovery point or backup before any production schema/data operation; current Neon project shows only the default branch and six-hour history retention.
- [ ] Rehearse migrations on a restorable copy of this Neon database and run the opt-in PostgreSQL migration test against a disposable database.
- [ ] Confirm the Vercel production database URL is this Neon project and branch; the secret value is not visible for independent verification.
- [ ] Verify the correct Vercel account/team and link or locate the `JamesHD001/Skincare_With_Happy` project; the currently connected Vercel team does not list this repository.
- [ ] Configure a direct Neon connection URL for future Alembic migrations; the application may continue using the pooled URL for normal traffic.
- [ ] Schedule encrypted offsite backups and test a restore before accepting live customer orders.
