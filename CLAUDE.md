# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Next.js version

This is NOT the Next.js you know. This version has breaking changes: APIs, conventions and file structure may all differ from training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code, and heed deprecation notices.

## Design Principle

Phone-first. When prioritizing between features, the one that improves the mobile experience wins. Desktop is secondary.

## Writing Style

- No hyperbole, no "core insight", no "the X IS the Y" declarations
- State things plainly. Present options and tradeoffs, don't evangelize
- Docs and comments should describe what something does and why, not sell it

## Project

PRNTD — AI-powered t-shirt designer. Users describe a design in the Studio, Ideogram renders it, they iterate, then buy it on a shirt fulfilled by Printful. Published designs sell to other people in the Shop. Live at prntd.org.

Session history (every dated record through 2026-11-18) lives in `docs/session-log.md`. This file holds conventions, standing rules, and current state only. Keep it that way: put new session records in the log, and update "Current state" here.

## Tech Stack

- Next.js 16 (App Router) on Vercel; functions pinned to `pdx1`, next to Turso's `aws-us-west-2`
- Turso (libSQL) + Drizzle ORM, versioned migrations in `drizzle/`
- Better-Auth (email/password, plus the anonymous plugin that mints guest users)
- Cloudflare R2 for image storage
- Ideogram (direct API): v4 `generate-transparent` with `json_prompt` for new designs; `/v1/edit` with `transparent_background` for edits and placement re-renders. Replicate is out of the generation path (only ops scripts still import `removeBackground`)
- Claude (Anthropic API, `claude-sonnet-4-6`) turns casual messages into a typed `DesignSpec` brief (`constructDesignBrief`); chat replies (Ask) were removed by #347, 2026-10-17
- Printful API for fulfillment and mockups
- Stripe Checkout for payments: embedded on our own `/checkout` page, hosted as the fail-closed fallback
- Resend for email

## Commands

```bash
npm run dev          # Local dev server
npm run build        # Production build
npm run lint         # ESLint
npm run typecheck    # tsc --noEmit (CI runs it; lint/test/build do not catch type errors)
npm test             # Vitest run (no watch)
npm run test:watch   # Vitest in watch mode
npx vitest run src/lib/__tests__/pricing.test.ts  # Run a single test file
npm run e2e          # Playwright against a local compiled build (next build && next start -p 3100)
npm run e2e:stripe   # One real Stripe test-mode checkout (needs sk_test_ key + Stripe CLI; docs/stripe-e2e.md)
npm run db:generate  # Author a new versioned migration from schema.ts changes → drizzle/000N_*.sql
npm run db:migrate   # Apply pending migrations (defaults to .env.local = prntd-dev; prod/preview via inline creds)
npm run db:push      # Dev-only fast schema sync to prntd-dev. Never prod/preview
npm run db:seed      # Seed the dev DB
npm run db:studio    # Drizzle Studio (database GUI)
```

`db:push`, `db:migrate` and `db:seed` run `scripts/db-preflight.ts` first. It refuses any target that isn't prntd-dev or a `file:`/`:memory:` DB unless `DB_TARGET_CONFIRM=<target>` is set, or `DATABASE_URL` was set in the shell (the inline-creds one-liners below).

## Tooling & CI

`.github/workflows/ci.yml` on every PR and push to main: lint → typecheck → test (+coverage) → build, plus a migration drift gate (`npm run db:generate` must print "No schema changes"). On PRs only, an `e2e` job runs Playwright against a local compiled build on an **ephemeral Turso branch** copied from `prntd-preview` (#108), migrated in CI. It does not exercise the Vercel preview deployment. Branch protection requires the `check` job and one approving review; admins can bypass. A PR with merge conflicts runs **no CI at all** (GitHub can't build its merge ref).

Other workflows: `stripe-e2e.yml` nightly at 08:23 UTC (real Stripe test checkout on its own ephemeral branch, plus a real Printful contract check that creates and deletes one draft order; opens a `stripe-e2e-nightly` issue on failure). `prod-smoke.yml` after each push to main waits for the prod deploy of that SHA and curls testid markers on prntd.org (opens a `prod-smoke` issue on failure).

Lint policy:

- `@typescript-eslint/no-explicit-any` is `error` in product code, `off` in test files (`**/__tests__/**`, `*.test.ts(x)`). Mocks are the canonical case for `any`; production code should type things.
- For `catch` clauses: use `catch (err)` (defaults to `unknown`) and narrow with `err instanceof Error ? err.message : String(err)`. Don't annotate `err: any`.
- `scripts/**` is excluded from lint (also excluded from tsconfig). One-off ops scripts. `.claude/worktrees/**` is ignored too (agent worktrees would otherwise double every lint run).

**Before tightening any lint rule, type-check, or CI gate**: run it locally against the current codebase first. If existing code already violates the new rule, decide between (a) cleaning the violations, (b) scoping the rule narrower (e.g. test-only), or (c) downgrading severity — and do that work _before_ pushing the gate. Don't push a stricter gate without that audit, or the next PR will be blocked for reasons unrelated to that PR.

Local `npm run build` needs env. Use CI's dummy block (copy it from `ci.yml`'s `check` job). Those fake `NEXT_PUBLIC_*` values get inlined into server code too, so rebuild with real values before taking local screenshots.

## Architecture

### Routes

```
/                       → Landing: composer-first hero + Shop feed below
/studio                 → Studio bench: composer on top, one lane per conversation (guests with a session allowed while GUEST_FUNNEL_ENABLED; #248); `?conversation=&image=` is the focused stage (#188 slice 4): one result large on its backdrop, composer under it, other results, history disclosure
/designs                → My Designs (top nav): every owned image, Active/All filter (guests too; #258)
/checkout?session=      → Stripe Embedded Checkout for purchases from the image detail page and the cart; 404 unless EMBEDDED_CHECKOUT_ENABLED is on (#250, #135, #278 slices 6a and 6b)
/design                 → Doorway, never a thread (#188 slice 2c): `?id=` redirects to that conversation's stage in the Studio (primary or newest result), or to the bench when it has no result, is closed, is not the viewer's or does not exist (sessionless: sign-in and back; a GET never reopens); with no id, a visitor with a session goes to `/studio` (carrying `?prompt=` as a seed) and one without gets the guest-session hop first. The landing, the empty cart and "Order not found." link here
/preview?id=            → Redirect to the image detail page with the same picks (#278 slice 4); for the owner, where `/design?id=` would go when the link names no image and the conversation has no primary (#188 slice 2c)
/d/[imageId]            → Image detail page: public for published images, owner view for private ones; buy, add to cart, start a new design from it
/shop                   → Shop feed of published designs
/cart                   → Multi-item cart
/order/confirm          → Post-Stripe confirmation; the order's owner only (signed out → sign-in and back; another account → "Order not found."; #338)
/orders                 → Customer order history (hides pending and abandoned checkouts)
/admin                  → Admin order list, filters, financial summary
/admin/orders/[id]      → Admin order detail, ledger timeline, refund/retry
/admin/published        → Admin moderation of published images
/admin/errors           → Last 50 captured server errors (app_error)
/admin/usage            → Per-user usage: generations, spend, orders, chat; /admin/usage/[userId] lists one user's images (#301)
/(auth)/sign-in, /sign-up, /forgot-password, /reset-password
/api/webhooks/stripe, /api/webhooks/printful, /api/cron/retry-fulfillment, /api/cron/sweep-generations, /api/health
```

Redirect-only: `/studio/library` → `/designs`, `/studio/archive` → `/designs`, `/prints` → `/shop` (308s), `/order` → `/preview` → image detail page. The organizer storefronts (`/dashboard/**`, `/shop/[slug]/**`, `STORES_ENABLED`) were deleted by composition slice 5 (#249, 2026-10-06).

Say "image detail page", not "/d", when talking to Nico.

Auth: `src/proxy.ts` (Next 16's renamed middleware, Node runtime) checks the session cookie; `requireRealUser` guards server-rendered personal pages; anonymous guests are real `user` rows (Better-Auth anonymous plugin) that `onLinkAccount` re-parents on sign-in/up via `reparentUserData` (every user-owned table must be listed there — its integration test seeds one row per table and is the checklist). `/admin` is gated by `isAdminUser()`: `ADMIN_EMAIL` is Nico's gmail; his me.com account is a regular user.

### Core loop

Studio composer → `generateDesign` (`src/app/design/actions.ts`) → quota (per identity + per IP, daily) and capacity (3 in flight per user, enforced by a guarded `INSERT … SELECT … WHERE count < 3`) → `image_generation` job row → work continues in `after()`: Claude builds a `DesignSpec` (`generate` or `edit`; a `clarify` brief still renders, from the user's own words via `fallbackSpec`, with the question attached) → Ideogram v4 generate, or `/v1/edit` on the anchored image (an uploaded-photo anchor is shown to Claude as a downscaled JPEG and renders as a generate, never an edit, #356) → R2 `images/{imageId}.png` → `image` + `conversation_image` rows → the Studio polls job status. Cancel sets `cancelled_at`; a cancelled job's result is discarded. Every Generate renders; there is no readiness gate. A lazy sweep on reads plus a daily cron fail stale jobs, refund their quota, and reclaim orphaned R2 objects.

### Data model (Drizzle + Turso)

Tables use singular names (Better-Auth defaults).

- **Conversation:** `design` (a chat thread; `primary_image_id` is its hero, `closed_at` closes it; idle conversations auto-archive after 3 days) and `chat_message` (append-only turns).
- **Image:** `image` (an artifact owned by a user; `operation` generate/edit/upload and `design_spec_json` record provenance; `luminance` is the mean WCAG relative luminance of the opaque pixels, nullable, #139) and `conversation_image` (links an image to a conversation as `output` or `seed`; reuse is a link, never a copy). Published images are immutable snapshots.
- **Publishing and Shop:** `image_publication` (named `listing` until migration 0014) holds image visibility only (`published_at`, `is_hidden`). `product` is a Shop composition: placements JSON of image ids plus title, backdrop, feed rank, status; `front_image_id` is a virtual generated column with a unique index, so one Shop item per front image is a database rule. The Shop sells compositions (shirts), not bare images.
- **Commerce:** `order` (header; `abandoned_at` for expired checkouts) + `order_item` (authoritative lines; `placements` pins image ids per side), `cart_item`, `ledger_entry` (append-only money log: `sale`, `stripe_fee`, `cogs`, `refund`, `refund_cogs_reversal`; unique on `(order_id, type)`; starts 2026-04-01).
- **Machinery:** `image_generation` (job rows), `generation_usage` (quota counters), `placement_render` (cached per-placement renders), `app_error` (captured server errors).
- **Auth:** `user`, `session`, `account`, `verification`.
- **Dropped by composition slice 5 (migration 0014, applied 2026-10-06):** `store`, `product_offering`, `order.store_id`, `product.store_id`, `product.design_id`.

Plans behind this: `docs/model-b-migration-plan.md` (done), `docs/composition-first-class-plan.md` (all five slices live).

### Payment flow

Stripe Checkout session → webhook claims the order conditionally (`UPDATE … WHERE status='pending'`) and books `sale` + `stripe_fee` in the same `db.batch` (the claim also clears `abandoned_at`, so a paid order is never abandoned, #327) → `submitOrderFulfillment()` (`src/lib/order-fulfillment.ts`, the ONLY Printful submission path; `external_id` = order id with dashes stripped, Printful caps it at 32 chars) books `cogs`. If submission fails after the claim, a daily cron (`/api/cron/retry-fulfillment`) retries paid-but-unsubmitted orders from 10 minutes to 24 hours old; a Printful duplicate rejection adopts the existing Printful order. Checkout sessions expire after 2 hours; `checkout.session.expired` marks the order `abandoned_at`. A new checkout expires the buyer's earlier open sessions at Stripe (`expireEarlierCheckoutSessions`, `src/lib/expire-checkout-sessions.ts`, #328), so `abandoned_at` is also written after a confirmed expiry; `/checkout` expires the session it refuses for hidden artwork. An embedded session's `return_url` carries `from=` (the `/checkout` Back path), and `/order/confirm`'s "Return to checkout" link hands it back, so a resumed checkout's Back goes to the cart or the image detail page (#332, merged 2026-10-13 as `8e4acc7`). Each Checkout or Order click is counted against `USER_CHECKOUT_DAILY_CAP` (30) and `USER_IP_CHECKOUT_DAILY_CAP` (100) through `consumeCheckoutQuota` before any read or write, and a cart holds at most `CART_MAX_LINES` (40) lines through one guarded insert (#333, merged 2026-10-13 as `0c23fc3`). Refunds are an admin-clicked button on canceled orders, never automatic.

Price = `baseCost × 1.4` per size (Nico, 2026-10-01), plus a separate flat shipping line (`FLAT_SHIPPING_USD` $4.69, so % promos skip it), plus `BACK_PLACEMENT_UPCHARGE` $8 when a back design is added. COGS always comes from Printful's invoice, never from `baseCost`.

### Key integration points

- **Ideogram:** $0.03 per generate, $0.20 per edit (`costFor()`; the edit price is secondhand, check it against a bill). No transparency support in v4's text endpoints; only `generate-transparent` and `/v1/edit` have it.
- **R2:** every generated image is kept (`images/{imageId}.png`; legacy `designs/{designId}/{n}.png` keys stay). Mockup keys come from `src/lib/mockup-cache.ts`, the single builder for both the R2 key and the DB cache key.
- **Printful:** product catalog in `src/lib/blanks.ts`; mockups; order submission; status webhooks (redeliveries at the target status return 200 `ignored`). `PRINTFUL_AUTO_CONFIRM` defaults ON. Printful's field constraints are invisible to mocks; the nightly contract check is the only test that sees them.
- **Stripe:** hosted checkout, webhooks, admin refunds. Embedded checkout (`ui_mode: "embedded"`, `/checkout`) is switched by `EMBEDDED_CHECKOUT_ENABLED` (image detail page, #250), which needs `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` in the secret key's mode or fails closed to hosted. The cart uses the same switch and the same fallback (#278 slice 6b), so that one switch turns embedded checkout off for both. Radar is on **Radar Lite** (free: card fraud and card-testing protection, fraud alerts; no custom rules, lists, risk scores or manual review), switched by Nico on 2026-11-04 to avoid Standard's $0.05 per screened transaction from 2027-01-21. Going back to Standard is at the paid rate (the free trial rate can't be restored); revisit if fraud or disputes appear. A publishable key of the right mode from another Stripe account passes the config check, so there is no fallback: the session is embedded and the form never mounts. After any Stripe key change, confirm one checkout from the image detail page and one from the cart reach the payment form.

### Conventions

- **Server Actions**: every page directory has a sibling `actions.ts` containing `"use server"` functions (async exports only; pure helpers that need tests go in `src/lib/`). API routes under `src/app/api/` are for webhooks, crons and health only.
- **Path alias**: `@` maps to `src/` (configured in `tsconfig.json` and `vitest.config.ts`).
- **Claude API**: messages must end with a user turn — no assistant prefill. The API rejects requests where the last message role is `assistant`. See `src/lib/ai.ts:buildMessages` for the workaround.
- **Product catalog**: config-driven in `src/lib/blanks.ts`. Adding a product requires only a new entry in the `BLANKS` array with Printful variant IDs — preview, order, and checkout flows pick it up automatically. Process and discovery scripts documented in `docs/products.md`.
- **Pricing**: `total = baseCost × 1.4` (Nico, 2026-10-01). Generation cost is tracked for internal accounting but is not included in the customer-facing price. **No price is shown before the buyer has picked garment and size** (Nico, 2026-09-08) — the item floor ($19.43) excludes the $4.69 shipping line and was re-added and deleted four times (#131, #214, #215, and the 2026-09-08 removal from Shop cards + the image-detail PRICE row). Price surfaces are the expanded buy panel total, cart, Stripe, receipts. Guard: `src/lib/__tests__/no-preselection-price.test.ts` (fails on any `From $` string or catalog-floor helper in product code). Do not write a price into a brief or a plan. One exception: the back-design upcharge label ("Add a back design (+$8.00)") shows before a size is picked. It is flat, does not depend on garment or size, and prices the choice at the moment it is made; hiding it would make the total jump after the buyer adds a back (Nico left the call to Claude, 2026-10-01).
- **Ledger**: append-only financial log (`ledger_entry`). Money-path changes get real-DB tests and a dedicated adversarial review.
- **`order.quality`**: deprecated column kept nullable for historical orders. Do not use in new code.
- **Copy**: persona C, "The Clean Label" (`docs/design-system.md` Part 1): neutral, nearly invisible copy, zero whimsy. The landing hero ("PRiNT your brAIn" / "Type it — See it — Wear it") is Nico's deliberate exception; don't sweep it. The rate-limited guest-session line ("patience makes the hearth grow fondue", Nico, 2026-11-11; `GUEST_SESSION_RATE_LIMITED` in `src/lib/action-copy.ts`) is a second deliberate exception, shown when the session lookup or guest mint is rate-limited (429); don't sweep it either.
- **Look**: Paper (light only). Tokens in `src/app/globals.css`; ink borders, no shadows, mono uppercase labels; rose is the only accent and appears on exactly the wordmark and the Generate button. No checkerboard. Every text/background pair meets AA.
- **Publishing** requires a real account (`isAnonymousUser` gate in `publishImage`).
- **Tests**: real-DB integration tests run against an in-memory libSQL built from `schema.ts` (`src/lib/__tests__/test-db.ts`); shared seed factories in `src/lib/__tests__/factories.ts`; `src/lib/**` tests run under node, not jsdom.

## Environment Variables

`.env.local` is injected from 1Password via the committed `.env.tpl` and must point at **prntd-dev**. Compare it against the vault with `npx tsx scripts/diff-env.ts` (prints key names only; a raw `diff` prints every secret). `vercel env pull` re-materializes prod values into it — that has pointed local dev at prod twice.

```
DATABASE_URL, DATABASE_AUTH_TOKEN          # Turso (local: prntd-dev)
IDEOGRAM_API_KEY                           # image generation
ANTHROPIC_API_KEY                          # design briefs (and order/publish naming)
R2_ACCOUNT_ID, R2_ACCESS_KEY_ID, R2_SECRET_ACCESS_KEY, R2_BUCKET_NAME (= prntd)
NEXT_PUBLIC_R2_PUBLIC_URL                  # pub-xxx.r2.dev
STRIPE_SECRET_KEY, STRIPE_WEBHOOK_SECRET
PRINTFUL_API_KEY
PRINTFUL_DRY_RUN                           # "true" short-circuits order submission and quotes (local e2e sets it); throws when VERCEL_ENV=production (`src/lib/dry-run.ts`)
R2_DRY_RUN                                 # "true" skips the R2 write in uploadImageObject (local and CI e2e set it; #351); never in a deployment, throws when VERCEL_ENV=production
PRINTFUL_MOCKUP_STUB                       # "true" makes createMockupTask/pollMockupTask throw with no network call (the e2e webServer sets it; separate from PRINTFUL_DRY_RUN because Previews need real mockups); throws when VERCEL_ENV=production (`src/lib/dry-run.ts`)
PRINTFUL_AUTO_CONFIRM                      # defaults ON
BETTER_AUTH_SECRET
RESEND_API_KEY
NEXT_PUBLIC_APP_URL                        # https://prntd.org (Stripe return + reset URLs build from it)
ADMIN_EMAIL                                # gates /admin; matched with ===
OWNER_EMAIL                                # new-order alert recipient (defaults to nico@prntd.org)
CRON_SECRET                                # Bearer token for /api/cron/* (Production scope)
GUEST_FUNNEL_ENABLED, CART_ENABLED, MULTI_PLACEMENT_ENABLED   # all ON in prod
USER_GEN_DAILY_CAP, GUEST_GEN_DAILY_CAP, IP_GEN_DAILY_CAP, USER_IP_GEN_DAILY_CAP   # generation quota overrides
USER_CHECKOUT_DAILY_CAP, USER_IP_CHECKOUT_DAILY_CAP   # checkout attempt caps, defaults 30 and 100 (#333; no guest cap, guests never reach checkout)
USER_CART_QUOTE_DAILY_CAP, USER_IP_CART_QUOTE_DAILY_CAP   # live Printful quotes from getCart, defaults 200 and 500; past either the cart shows flat shipping
EMBEDDED_CHECKOUT_ENABLED                  # embedded checkout for the image detail page and the cart (ON in prod; one switch for both). PREVIEW_EMBEDDED_CHECKOUT_ENABLED was removed by #278 slice 6a (#340, 2026-10-15); the Vercel Preview scope still sets it, with no effect
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY         # pk_ matching STRIPE_SECRET_KEY's mode; without it either switch fails closed to hosted
NEXT_PUBLIC_FEEDBACK_PROJECT_ID            # feedback widget target
REPLICATE_API_TOKEN                        # ops scripts only
```

Vercel env changes apply only to new deployments. A flag a Playwright spec needs must be set in CI's e2e env, and in Vercel's Preview scope to test on a preview deploy.

## Current state (2026-12-05)

Dated records from 2026-09-27 to 2026-11-18 moved to `docs/session-log.md` on 2026-12-05 (its last section). Look there for a PR's rulings, known limits and smokes; plans and ledgers are under `docs/superpowers/`.

- **Prod** is main; CI and the nightly Stripe e2e are green. **Open issues:** #4 (charity, paused). **Smokes owed by Nico:** none. **Backups:** none kept.
- **Owed by Nico:** subscribe `checkout.session.async_payment_succeeded` and `…async_payment_failed` on the Production Stripe webhook before any delayed payment method is enabled (#273). Remove `PREVIEW_EMBEDDED_CHECKOUT_ENABLED` from the Vercel Preview scope, and from `.env.example` if it names it. One manual check (#311): open a Studio stage, scroll to the history, Generate, see whether the page jumps to the top.
- **Deferred:** the prompt-quality eval harness (`docs/async-generation-and-edit-plan.md` slice 4); hosted-checkout fallback when Stripe.js is blocked (#250 ledger).

### Settled decisions

- **One buy surface (#278, option B, complete):** the image detail page is the only buy surface, picks live in the URL (`src/lib/buy-page-picks.ts`), cart lines re-open it to edit, `/preview` and `/order` are redirects. One gate, `resolveBuyableImage` (`src/lib/buyable-image.ts`), decides who may buy an image. Cart quantity is 1 to 12 per line; the header badge counts lines; identical adds stay separate lines.
- **Hidden images (Nico, 2026-10-05):** once an admin hides an image nobody can buy, print, mock up, publish or start from it, the owner included; `image_publication` is the one visibility reader (`product.status` is written, never read); a conversation delete keeps a hidden image; My Designs leaves hidden images out.
- **Uploads are inputs (Nico, 2026-10-19):** an upload may be ordered, never published, and is left out of My Designs and the zip export.
- **The Shop feed** lists an image only when its conversation exists, so it shows what the buy gate would sell.
- **`/design` is a doorway** (#188 slice 2, complete): Ask is removed; the Studio focused stage is the one working surface. Delete and Set primary stay off the stage.
- **Look:** rose `#a83250` stays. Unpublished artwork under 3:1 contrast against Paper sits on `--surface-well-dark` (`image.luminance`, #139); published artwork keeps its pinned backdrop; selection cues on the dark well invert to Paper.
- **Beacon:** `src/components/page-view-beacon.tsx` sends `{path, ref, wd}` (plus `event: "nav"` after the first view) to prompt-lab. No ids, no admin pages. The body is an interface with prompt-lab (its `docs/beacon.md`); change it only after telling them.
- **Payment methods:** live and the nightly's test account both offer cards with Apple Pay and Google Pay, no Link. To see what a session offers: in a run's trace zip, the `.network` entry for `POST api.stripe.com/v1/payment_pages/…/init` carries `payment_method_types` and `account_settings.account_id`.
- **Icons:** regenerate every file with `npx tsx scripts/generate-icons.ts`. **Catalogue:** `scripts/check-blank-variants.ts` checks variant ids against Printful, no key.

### Traps

- **Buy panel history:** `buy-panel.tsx` writes picks with `history.replaceState` and Next's own state on purpose. Passing `null` was built and reverted (#311, #312): the next server-action re-render scrolls to the top and Back breaks. The focused stage uses `pushState(null, …)` and re-reads the URL on mount.
- **Stripe e2e:** a step for a part of Stripe's form that may be absent needs its own timeout (`isVisible()` and `count()` do not wait; `isChecked()`, `click()` and `fill()` do). Clicks inside the iframe go through `clickInStripe`. A change to what a third-party form shows needs a run on the new form before it is called done.
- **Preview deployments:** own test-mode Stripe keys and `PRINTFUL_DRY_RUN`; the Printful key, webhook secret, AI keys and R2 bucket are shared with Production. The sandbox has no webhook endpoint, so a Preview purchase stays `pending` (`/order/confirm` still shows success from the Stripe session). Hosted checkout from a Preview returns to prntd.org. After a Preview env change, push a commit before a smoke. Previews sit behind Vercel login.
- **Local e2e:** Playwright reuses a server already on :3100, which carries neither `PRINTFUL_MOCKUP_STUB` nor `R2_DRY_RUN`. The local Printful key is the live store's. Better-Auth's limiter is keyed ip|path and resets only after 10 s idle; the harness raises it (`src/lib/auth-rate-limit.ts`), and the 429 test runs in its own `rate-limit` project. A suite on one SQLite file needs one worker.
- **Guest sessions:** a 429 on `get-session` shows the rate-limited line, never sign-in (`GuestSessionError.stage` `lookup` or `mint`); a 5xx on the lookup still ends on sign-in.
- **Tests:** a per-user cap is one guarded `INSERT … SELECT … WHERE count < cap` (count-then-insert let 20 concurrent adds through). jsdom cannot fail on `window.location.href` being assigned; assert on the location stub. When gates run in parallel, re-run a timed-out jsdom file alone before reading it as a failure. `studio-client.test.tsx` test 7 flaked once in CI (2026-10-07), not diagnosed.
- **CI:** a PR whose base is not `main` runs no CI; a base change alone does not start it (push a commit). GitHub's "Stripe E2E (nightly)" failure email is a workflow email, not one from Stripe.
- **Tools on the laptop:** Turso CLI at `~/.turso/turso` (`turso db create` needs `--group default`; a fresh copy may not be ready for an immediate migrate); Stripe CLI at `~/.local/bin/stripe`, sandbox-only. A secrets hook blocks any shell command containing the literal `process.env`; edit such lines with the Edit tool. The classifier has refused `gh pr merge --admin`, `turso db destroy` and `rm` of untracked files; try once, then hand Nico a paste block.
- **SDD:** one Sonnet implementer per slice in its own worktree, the main session re-runs the gate, one Opus whole-branch review per branch, an adversarial real-DB review for money paths. Build the combined tree of main plus every open branch before merges. Subagents cannot spawn agents or write report files; ask for the report in the reply. One scratch directory per controller; `git -C <path>`, not `cd`, in parallel calls. For a change that leans on framework behaviour, ask the reviewer to run it. Open a docs PR last. A slice's brief names the consumers of the data it grows.
- **Watch items:** a hidden image's R2 URL stays public (accepted 2026-10-05); anonymous mockup renders append to the seller's `design.mockup_urls`; the admin Refund button has never run on a real Printful cancel; fulfillment recovery can persist `submitted` with no COGS when Printful omits `costs.total` (book it by hand); leftmost `x-forwarded-for` feeds the IP quota, and a NAT shares the IP checkout cap; `quoteCartShipping`'s flat fallback ignores quantity (accepted 2026-10-07); the Ideogram edit price is secondhand; mean luminance does not protect mixed artwork.

## Standing rules

### Migration discipline

- Flow: edit `schema.ts` → `npm run db:generate` → review the SQL in the PR → apply → merge. `db:push` is dev-only.
- **Additive migrations (new tables/columns): apply to prod BEFORE the PR merges.** Old code ignores what it doesn't select, so this order has no window. Main auto-deploys; merging first took prod down twice (0006 on 2026-07-25, 0013 on 2026-09-08). Mark schema PRs HOLD in the title and keep them held.
- **Destructive migrations (drops, renames): neither order is free.** Old code on the new schema fails on dropped columns; new code on the old schema fails on renamed ones. The PR must trace both windows (Stripe webhook, fulfillment, emails, crons) and its runbook names the order. Follow the runbook. Usually migrate-first wins: old code on the new schema tends to fail before anything commits (webhooks 400 and Stripe redelivers), the window is only the merge + build, and a failed migration means simply not merging. Rehearse first on a throwaway branch of prod (`turso db create prntd-<N>-rehearsal --from-db prntd`), since tests only cover the sqlite path, not Turso's hrana path on prod's real schema history. `drizzle-kit migrate` can exit 1 with no error text, so read the exit code.
- Back up first: `turso db create prntd-backup-<YYYYMMDD> --from-db prntd`.
- Prod: `DATABASE_URL=libsql://prntd-nicolovejoy.aws-us-west-2.turso.io DATABASE_AUTH_TOKEN=$(turso db tokens create prntd) npm run db:migrate`. Preview: same with `prntd-preview`. Run from a checkout synced to current main — a stale `drizzle/` folder "succeeds" as a no-op.
- CI migrates only its ephemeral copy. Apply every migration to `prntd-preview` and `prntd-dev` by hand too.
- Verify DB state after every migration with a read-back script; don't trust a clean exit. `scripts/migration-smoke.ts` exits 1 on any dropped table, so it is wrong for drop migrations — use a purpose-built parity check.
- drizzle-kit traps: a table recreate's `INSERT … SELECT` turns unknown double-quoted column names into string literals (hand-patch with `ALTER TABLE … ADD COLUMN` first); `DROP COLUMN` fails on libSQL for a table-level-FK column (recreate the table); expression indexes get mangled (use a generated column); rename prompts are interactive; when resolving a journal merge conflict, restore main's snapshot before `db:generate`.
- Schema history: `drizzle/0000_baseline.sql` onward; `docs/migration-adoption-plan.md`.

### PRs, agents, and review

- Nico merges into main. Claude opens and edits PRs on its own `claude/*` branches.
- Run `npm run typecheck` as well as lint/test/build; agents have skipped it and CI caught it.
- A PR whose CI went green against an older main hasn't validated the combined tree. Merge main into the branch and re-run the gate before calling it ready.
- A stacked PR goes DIRTY once its base squash-merges; fix with `git rebase --onto origin/main <old-base>` (before review) or merge main (after).
- The whole-branch review finds what per-task reviews structurally can't: stale comments a few lines from a change, invariants other modules rely on, a second caller. Always run one before a PR. Re-run tests yourself instead of trusting an implementer's report.
- Never tell a reviewer what not to flag.
- Copy SDD ledgers into `docs/superpowers/ledgers/` before removing a worktree.

### Runtime gotchas

- libSQL over HTTP has no interactive transactions: use `db.batch`, conditional `UPDATE … WHERE status=…`, and guarded `INSERT … SELECT … WHERE`. `isUniqueViolation` walks `.cause` (a bare drizzle insert wraps the libSQL error).
- Prod masks server-action errors. Look in `/admin/errors` or tail `vercel logs prntd.org --json` while reproducing.
- Next.js: route segment config (`revalidate` etc.) can't be re-exported; a `router.replace` right before a server-action call gets cancelled (use `history.replaceState`); sign-in/up hard-navigate with `window.location.href` because a concurrent header action can swallow `router.push`; a random or clock-derived value in a client component's render is a hydration mismatch.
- satori/resvg OG rasters can't render under vitest; verify OG cards against a real `next start`.
- Tailwind v4: unlayered CSS in `globals.css` beats every utility (guard test `src/app/__tests__/globals-css.test.ts`); bare `border-b`/`divide-y` paint `currentColor`.

### Cloud sessions

- prntd.org and `*.vercel.app` are blocked by the egress proxy, and prod DB tokens can't be minted inline. The Turso host is blocked too (the proxy answers 403), so a prod read can't run there even with a token. Live smokes, prod reads, and prod migrations go to Nico.
- A cloud session moves to the laptop with `claude --teleport <session id>`, run from a clean checkout of the repo; it checks out the session's branch and loads the conversation. #319's Production parity read ran that way (2026-10-11). The move is one-way: the laptop copy does not write back to the cloud session. When the session's branch was never pushed, the laptop prints "Session resumed without branch: Failed to checkout branch …"; the conversation still loads, so check out main (or the branch the work is on) by hand.
- Turbopack refuses a symlinked `node_modules`, so `npm run build` needs a checkout with its own install. Lint, typecheck and vitest run in a worktree that symlinks it.
- Playwright here: `chromium.launch({ executablePath: '/opt/pw-browsers/chromium' })`; never `playwright install`.

### Smoke tests

- One smoke per message. Self-contained: full URL, numbered steps, what PASS and FAIL look like.
- Use distinctive strings (not "test") so the result is findable in prod data.

<!-- SHARED-CONVENTIONS:BEGIN v=633863b706bb — auto-managed, do not edit here; source: prompt-lab/workflow/claude-md-shared.md (edit + re-sync) -->
## Shared conventions

<!-- These are Nico's cross-repo output rules. They're materialized into each repo's
CLAUDE.md so every agent (local, cloud, headless) sees them as plain text. Source of
truth: prompt-lab/workflow/claude-md-shared.md — edit there and re-sync, never here. -->

Reasons and incidents: `prompt-lab/docs/shared-conventions-detail.md`.

- **Bare URLs.** Print the full `https://…` or `http://localhost:…` URL. Never a page name alone, never a markdown `[label](url)` link.

- **Number multiple questions** (1., 2., 3.). A single question needs no number.

- **Never ask Nico to recall a past event.** Look it up (history DB, git, logs), then propose something concrete. This overrides the brainstorming skill's "walk me through the last time" questions.

- **Recaps carry no issue numbers, PR numbers or commit hashes.** Lead with the change, then what is live, in flight and owed. If he needs one to act, give one full URL. Numbers belong in CLAUDE.md, PR bodies, handoff notes and the session record.

- **Smoke-test instructions stand alone.** Restate the full URL, the steps in order, and what pass and fail look like.

- **Store UTC; bucket and display days in `America/Los_Angeles`.** Implementation: `prompt-lab/web/day_helper.py`.

- **Above a command block, a plain-text label ending in a colon.** Never a bullet, dash, asterisk or number. For anything Nico pastes elsewhere, put a `================` ruler above the label and below the closing fence, outside the fence, each with a blank line before it. Loud copy targets lead the label with `📋` and bold `COPY THE BELOW`.

- **No backslash in a command block.** Write `';'` for `\;`, and one long line in place of a trailing `\`.

- **Reader-facing text lives in content or copy files, not components.** Where a repo ships French (selected-projects, ibuild4you), every string gets its translation and every English edit updates it. Glossary: `prompt-lab/workflow/localization/fr-glossary.md`.

- **A review another agent must act on is a PR comment** (`gh pr comment`). In-session reviews stay in chat. There is no devlog.md; the history DB is the session record.

- **Browser tests run headless, on Edge** (`channel: 'msedge'`). Never `headless: false`, `--headed`, `--debug`, `--ui` or `PWDEBUG` unless Nico asks in this session. For a visual check, take a screenshot or a trace. Only the Claude-in-Chrome extension drives his real Chrome.

- **WebKit on a Mac records no frames.** For local runs set `trace: { mode: 'retain-on-failure', screenshots: false }` (any mode) and leave video off. CI on Linux may keep them. `page.screenshot` is fine. Never `caffeinate -d` for this.
<!-- SHARED-CONVENTIONS:END -->

## Cross-repo handoff with prompt-lab

This repo coordinates with **prompt-lab** (whose agent surveyed all of Nico's repos for CI/CD + DB patterns) through an append-only log in the private repo `nicolovejoy/handoff`, cloned to `~/src/.handoff`. The matching file is `prntd-prompt-lab.md`. prompt-lab's SessionStart hook auto-injects its `## Active` section; here, read it manually at session start. To reply, append an entry to the top of `## Active` (`### YYYY-MM-DD prntd → prompt-lab: <subject>`) and `cd ~/src/.handoff && git pull --rebase && git commit -am … && git push` (or use prompt-lab's `~/.claude/bin/handoff.sh append`/`sync` if installed). Move acted-on entries to `## Archived` with a one-line outcome.
