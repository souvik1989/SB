# VetMedWear — Backend API & Logic (`vetmedwear-backend`)

Laravel 12, Passport 13 (personal access tokens, 1-year expiry), spatie/laravel-sluggable, flysystem S3, **PostgreSQL**. Real docs: `docs/SEO.md`, `docs/SERVER-SETUP.md`. Postman: `postman/vetmed-api.postman_collection.json`. No real tests. Schema → see [database.md](database.md).

## Request flow
route (`routes/api.php`, prefix `/api/v1`) → middleware (`auth:api`, alias `admin` = `app/Http/Middleware/EnsureAdmin.php`) → FormRequest (`app/Http/Requests/API/V1/{Admin|Web}`) → Controller (extends `API/V1/BaseController`, uses `HelperTrait`) → Trait/Service (`app/Traits`, `app/Services`, `app/Support`) → Model → Resource (`app/Http/Resources/API/V1[/Web]`) → envelope.

- `bootstrap/app.php`: registers `admin` alias; renders `AuthenticationException` as 401 `{status:false, message:'Unauthenticated.'}`.
- Default guard `api`. Public endpoints read optional user via `auth('api')->user()`.

### Envelope (`BaseController.php`)
- `sendResponse($result, $message)` → `{status:true, data, message}`
- `sendPaginatedResponse($resource, $message, $extra=[])` → `{status:true, data:[…], pagination:{total, per_page, current_page, last_page, from, to}, message, …extra}` (extras: `status_counts`, `market`, `category`, `collection`). **Use this for new lists.**
- Legacy pagination (Attribute, Category, Collection, Menu, Notification, Redirect, SubCategory, Template): `data:{items, links, meta:{total,count,per_page,current_page,total_pages}}`.
- `sendError($msg, $errors=[], $code=404)` → `{status:false, message, errors?}`.
- FormRequests override `failedValidation` → 422 `{status:false, message: first error}` (no `errors` map). Exceptions: RedirectAPIController & SeoImportAPIController use `$request->validate()` (Laravel default shape).
- Cart 409 `{currency_conflict:{…}}`; checkout problems 422 `errors.stock[]`.

## Route map
- `POST /api/v1/login` — legacy storefront login (no throttle, enumerates users).
- **Admin CRUD: `['auth:api','admin']` group with NO `/admin` prefix** → `/api/v1/categories`, `sub-categories`, `size-guides`, `products` (+ `/{product}/audiences|prices|sections|input-fields`), `attributes`, `templates`, `menus` (+ `/{menu}/items`, `DELETE /{menu}/{categories|collections|products|submenus}/{id}`), `collections` (+ `/products`), `faq-categories`, `faqs` (+ reorder), `pages` (+ `/sections`), `site-settings`, `home-sections` (sync, reorder, status; id or template_code), `orders` (+ status, payment), `notifications`, `redirects`, `seo/import`, `reviews`, `questions`, `users`, `user-roles`. Most have `PATCH {id}/status`. Controllers in `app/Http/Controllers/API/V1/Admin/`.
- `/api/v1/admin`: `POST login` (throttle 5,1), `POST logout`, `GET me`.
- `/api/v1/web` (storefront, `Web/` controllers; some reuse Admin controllers' `web`/`index` methods):
  - Public: `registration`, `login`, `pages[/{slug}[/sections]]`, `site-settings` (returns ALL groups incl. shipping/seo), `seo?path=`, `redirect?path=`, `home-sections`, `faqs`, `menus`, `collections[/{slug}[/products]]`, `categories[/{slug}[/products]]`, `sub-categories/{slug}/products`, `products[/{slug}[/similar|/sections|/reviews|/questions]]` (POST reviews/questions throttle 6,10), `input-uploads` (guest-open), `templates`.
  - Guest token or user (no middleware): `cart` (GET, count, POST, PUT/PATCH/DELETE item, DELETE all), `POST orders`, `GET orders/{order_number}` (guest needs `X-Order-Token` or `?access_token`).
  - `auth:api`: `logout`, `cart/merge`, `GET orders`, `POST orders/{no}/reorder`.
- `routes/web.php`: `sitemap.xml`, `sitemap-{products|collections|pages}.xml`, `robots.txt`, `seo/render`, unauthenticated `clear-config`/`clear-cache`/`storage-link`, fallback → `Seo\SeoController@fallback` (SPA + crawler rendering).
- Console: `products:migrate-images {--to=} {--delete-source}`, ProductImageDoctor.

## Auth
- Roles: ADMIN=1, USER=2 (retail), WHOLE_SELLER=3. `EnsureAdmin`: 401 no user, 403 if role ≠ 1.
- Admin login (`Admin/Auth/AdminAuthAPIController.php`): uniform refusal message, token `'Admin Access Token'`, `UserAPIResource`.
- Storefront login (`Web/AuthAPIController.php`): role 2/3 only, `issueToken()` + `attachGuestCart()` (merges guest cart, returns `cart_token`).
- Registration: transaction creating user + billing/shipping addresses; **assigns `Role::WHOLE_SELLER`** to every signup (role 3 not seeded) — the storefront sign-up is the wholesale application.
- **Wholesale approval** (added 2026-11-11): `users.approval_status` pending|approved|rejected (null = never applied), `reviewed_at`, `reviewed_by` (no FK), `rejection_reason`. Migration backfills existing role-3 users to approved. Signup → pending + `AdminNotification::wholesaleApplication()` (type `wholesale_application`, data.user_id), no token. `User::signInBlockedReason()` gates **both** `v1/web/login` and legacy `v1/login` (the storefront uses `/login`; after password check → 403 with message for pending or rejected; null status on role 3 = approved). (Letting pending accounts sign in at retail prices was tried on 2026-11-11 and reverted at the user's request.) Admin `PATCH /users/{user}/approval {status: approved|rejected, reason?}` (wholesale only; reject revokes Passport tokens) emails `WholesaleApprovedMail`/`WholesaleRejectedMail` in `app()->terminating`. `PATCH /users/{user}/role` to wholesale also approves. `GET /users?approval_status=`. Admin UI: Customers list (Approval column/filter, amber "awaiting approval" banner, sidebar alert badge via `usePendingApprovals`), UserDetail `ApprovalCard`.

## Pricing (core rule: shopper prices ONLY via PriceResolver)
- `app/Support/Market.php`: `fromRequest()` (`?country=` / `X-Market`), currencies US→USD … INT→USD, `audienceFor()` (role 3 → wholesale, else retail — client can't choose), `countryFallbacks()` [country, INT], `audienceFallbacks()` [wholesale, retail] / [retail].
- `app/Services/PriceResolver.php`: `forProducts($products, Market)` one query; `match()` walks audience → [variant, product-level] → [country, INT]; `quote()` → `{currency, mrp, price, discount_percent, audience, country, min_order_qty, from_grid}` (case_size dropped 2026-11-24: no longer quoted, saved or enforced); fallback to legacy variant columns in INT/USD; `range()`, `quotesIn()`.
- `app/Traits/ResolvesPricing.php`: `XResource::attachPricing($request, $items)` caches resolver in `$request->attributes` (`vetmed.pricing`, `vetmed.audience`) — controllers must call it before returning priced resources (ProductList, ProductVariant, Cart, CartItem).
- Admin grid `ProductPriceAPIController`: rows keyed by `variant_sku`, updateOrCreate on (product, variant, audience, country), missing rows deleted.
- Bug: storefront price filter/sort (`Web/ProductAPIController.php` ~302-372) still uses legacy `variants.sale_price`.

## Audiences
`app/Services/AudienceResolver.php`: retail = no query; wholesale loads active `ProductAudienceContent` + images; `text()` overrides only non-blank, `images()`, `sections()` (null = use product's). Admin `ProductAudienceAPIController` updateOrCreate per audience, deletes dropped ones. `ProductSectionAPIController@web` serves audience sections when present.

## Input fields / custom answers
- Admin `ProductInputFieldAPIController`: whole-list upsert in transaction, sequence by order, config keys filtered per type (`choices`, `max_length`, `rows`, `accept`, `max_size_kb`), `applies_to_value_id` must belong to product.
- `app/Services/InputAnswers.php`: `fieldsFor($variant)`, `validate()` → `[$answers, $error]`, `hash()` sha256 of sorted answers, `describe()` labelled summary.
- `Web/InputUploadAPIController`: guest upload to `uploadDisk()` `uploads/inputs`, ≤5MB; `claimed_at` set on add-to-cart. No pruner exists. Bug: `checkFile()` doesn't tie upload to field/product; SVG allowed.

## Cart (`app/Traits/CartTrait.php`, `Web/CartAPIController.php`)
- **One cart per market** (added 2026-11-10, migration `2026_11_10_000000_add_market_to_carts_table`): `carts.market`. Accounts: `accountCart($user, $market)` by `X-Market` header only (not `?country=`, which re-quotes the same cart); legacy null-market carts adopted by the first market that asks. Guests: storefront keeps one `X-Cart-Token` per market (`lib/cartToken.js`, key `vetmed_cart_token_{MARKET}`). Guest→account merge only within the same market. Storefront country is chosen on the region page only (`lib/market.js` `openRegionPicker`); checkout delivery country is fixed/narrowed by market (`lib/addressCountries.js`).
- `resolveCart($request, $create)`: guest by `X-Cart-Token` (UUID else 422); user → latest cart; guest cart claimed/merged on login (`attachGuestCart`, `mergeCarts` in transaction, qty capped by stock — bug: ignores `options_hash`).
- `store()`: active variant/product → InputAnswers validate+hash → PriceResolver → `currencyConflict()` (409 unless `confirm_currency=1`) → line by (variant, options_hash), `mode=increment|set` → stock + wholesale `min_order_qty` → save → claim uploads → `respondWithCart()` (CartResource + attachPricing).

## Order placement (`Web/OrderAPIController@store`, `app/Traits/OrderTrait.php`)
1. `StoreOrderRequest` (guest name/email, phone regex, shipping required, billing when not same, payment cod|online).
2. Market + `resolveCart(false)` + `checkoutProblems()` (all problems at once → 422).
3. `placeOrder()` in one `DB::transaction`: `lockForUpdate` variants, recheck stock/price/single currency, `snapshotLine()`, decrement stock, shipping `ShippingCalculator::quote()['fee']` (discount/tax 0), `Order::create` (number `VMW-Ymd-XXXXXX`, currency, audience, market_country, placed_at), `createMany` items, `AdminNotification::orderPlaced()`, empty cart.
4. COD: `OrderPayments::sendConfirmation()` → `OrderPlacedMail` in `app()->terminating()` (not queued; failures logged). Online: no mail yet - sent by `markPaid`.
5. Response `OrderResource->withAccessToken()->withCheckoutUrl()` (online: Stripe page URL, null if Stripe failed → order page "Pay now").

## Stripe (added 2026-11-18)
- Stripe Checkout (hosted page), via Laravel `Http` in `app/Services/StripeGateway.php` - **no stripe-php package**. Config `services.stripe.secret` / `webhook_secret` (`STRIPE_SECRET`, `STRIPE_WEBHOOK_SECRET`); empty secret = online off (`GET /web/payment-methods` → `online:false`, store() 422s `online` before writing).
- One line item = order total (minor units, zero-decimal list), metadata `order_id`/`order_number` on session and PaymentIntent; success/cancel URLs `FRONTEND_URL/order/{n}?payment=success|cancelled`.
- `app/Services/OrderPayments.php`: `checkoutUrl()` reuses the order's open session (no double pay), `applySession()` checks metadata order + amount/currency, `markPaid()` locks row, idempotent, sets `paid_at`/`stripe_payment_id`, sends confirmation once. `markFailed`, `markRefunded` (full refund only).
- Routes (web, public): `POST orders/{n}/pay`, `POST orders/{n}/payment/confirm` (both `canView`), `POST stripe/webhook` (`StripeWebhookAPIController`, HMAC `Stripe-Signature`, 300s tolerance; events: checkout.session.completed / async_payment_succeeded / async_payment_failed, charge.refunded).
- Columns on `orders`: `stripe_session_id`, `stripe_payment_id`, `paid_at`. Admin `OrderResource` adds `stripe_dashboard_url`. Tests: `tests/Feature/StripePaymentTest.php`.
- Unpaid online orders keep their stock until an admin cancels them; cancelling a paid order does not refund (refund in Stripe dashboard).
- `ShippingCalculator`: site setting `shipping` → `content.rates[audience][country] = {fee, free_over}`; only countries matching bill currency; none → `configured:false, fee:0`.
  - **US per-state rates** (added 2026-11-10): `rates[audience].US.states[State name] = {fee, free_over}`. `quote($market, $currency, $subtotal, $country, $state)`: a US delivery address billed in USD tries state → US flat → market ladder, per audience (wholesale before retail). State row is self-contained (blank free_over = always charge). Blank state = US flat. Returns `varies_by_state`. Names in `ShippingCalculator::US_STATES` (50 + DC + Puerto Rico) must match admin `US_STATES` and storefront `REGIONS.US`.
  - Cart reads `?shipping_country=&shipping_state=` (checkout passes them, `useCartDelivery`); order uses `$data['shipping_country'/'shipping_state']`. Cart totals expose `shipping_varies_by_state`.
- `canView`: owner only; guest via `hash_equals(access_token)`. `reorder` re-prices and reports skipped lines.
- Admin status: `Order::TRANSITIONS` (pending→confirmed/processing/shipped/cancelled; confirmed→processing/shipped/cancelled; processing→shipped/cancelled; shipped→delivered/cancelled). `applyStatus()` in transaction: cancel → `restoreStock()` + `cancelled_at`; first ship → `OrderShippedMail`. `@payment` sets payment_status/method only.

## Reviews / questions
Web POST → `pending`. Admin moderates; question can't be published unanswered. Rating summary via `ProductReview::booted`. Admin review/question/size-guide search hardcodes `ilike` (others choose per driver).

## Menus, categories, collections
`MenuTrait::menuTree()/branch()` recursive eager-load of `visible()` nodes to `MenuNode::MAX_DEPTH`; `navigationMenus()`. `CategoryTrait::activeCategory()`, `categoryWithContext()`, `sellableProductsCount()`. `CollectionTrait::activeCollection()`. Categories & collections share `/collections/{slug}` (SeoBuilder tries category first).

## Sections / templates / settings
- Templates define fields; sections store `template_code` + JSON `content`.
- `SectionUploadTrait`: `storeSectionFiles($request, 'section_images', $dir, $disk)` + `resolveSectionUploads()` replaces `{upload:"dotted.key"}` markers with `{url}` (absolute URLs); `HelperTrait::refreshSectionUrls()` rebuilds them on output.
- Section editors replace the whole list (upsert by id, renumber, delete rest, in transaction). Home: `sync` by template_code.
- Site settings: `updateOrCreate` per group `code`; saving `seo` clears sitemap cache.

## Starter kits / Limited-Time Offers (added 2026-11-12)
- Tables (migration `2026_11_12_000000_create_starter_kits_tables.php`): `starter_kits` (id, title, slug unique, template(40), content json, status smallint=1, sequence int=0) and `starter_kit_enquiries` (starter_kit_id FK cascade, kit nullable, first_name, last_name, clinic_name, clinic_address text, phone(40), comments text nullable; **no email**). Models `StarterKit` (`TEMPLATES = flyer, kit_cards, feature_offer, price_bars, kit_list, full_image` (full_image = one `image` + order button, no logo/heading), scopes `active`, `ordered` = sequence ASC, id DESC, `uniqueSlug($src, $ignoreId)` appends -2, -3…) and `StarterKitEnquiry` (relation is `starterKit()`, not `kit()`, because `kit` is a column).
- Admin (`['auth:api','admin']`, no prefix, `Admin/StarterKitAPIController`, `StarterKitRequest`, `StarterKitResource` with `summary()`): `GET starter-kits?search=` (summary rows + enquiries_count), `POST starter-kits`, `GET starter-kits/{id}`, `PUT|POST starter-kits/{id}` (content replaced; slug absent = kept, blank = regenerated from title, typed collision = 422), `PATCH starter-kits/{id}/status`, `DELETE starter-kits/{id}`, `GET starter-kits/{id}/enquiries` (`StarterKitEnquiryResource`). Images via `section_images[<path>]` into `starter-kits/` on the product disk; `content` may be a JSON string on multipart.
- Web (`Web/StarterKitAPIController`): `GET web/starter-kits` (active, `{title, slug, template, cover, summary}`; cover = `content.cover` url), `GET web/starter-kits/{slug}` (active only, else 404 'Kit not found.'), `POST web/starter-kits/{slug}/enquiry` (`throttle:5,1`, `StoreStarterKitEnquiryRequest`), which saves the row + `AdminNotification::kitEnquiry()` (type `kit_enquiry`) in one transaction, then sends `StarterKitEnquiryMail` (view `emails/starter-kits/enquiry`, no replyTo, links to `{frontend_url}/limited-time-offers/{slug}`) to `mail.support_address ?: mail.from.address` in `app()->terminating`.
- **Offer Orders desk** (added 2026-11-12): migration `2026_11_12_000001` adds `starter_kit_enquiries.status` (new|contacted|completed|cancelled, default new, indexed) + `notes`. `Admin/StarterKitEnquiryAPIController`: `GET starter-kit-enquiries` (search, status, starter_kit_id, from/to, sort=oldest; paginated with `status_counts`; `export=1` = all rows), `PATCH starter-kit-enquiries/{id}` (status/notes only), `DELETE`. Admin page `/admin/offer-orders` (`OfferOrderList`, `?offer=&status=` prefilter; CSV export; sidebar "Offer Orders" under Sales with new-count badge). Storefront offer pages render inside MainLayout; `/limited-time-offers` stacks every live offer in full.

## SEO
`HasSeo` (auto slug, auto 301 via `Redirect::record`), `SavesSeo::seoData()` (og_image to public disk), `SeoRequestRules::seoRules($table, $id)`, `SeoResource::seo()`. `app/Services/Seo/SeoBuilder.php` `forPath()` (legacy singular → plural 301, canonical product URLs, pages, faq, `missing()` → `Redirect::resolve()`), sitemap/robots/JSON-LD/analytics. `SeoController@fallback`: crawlers (`Crawler::detect`) get Blade `seo.page`; humans get SPA index with injected head. Shopify CSV import in `SeoImportAPIController` (dry_run supported).

## Files
`product_disk`/`upload_disk` default s3; `HelperTrait::uploadFile($file, $dir, $old, $disk)` (default `public`), `fileUrl`, `productImageUrl`, `productImageDisk`, `deleteProductImage`, `uploadUrl`, `generateFileName` (keeps client extension). Category/collection/page/og images → `public`; product/audience/section images → `productDisk()`. Store paths (sections store URLs). `app/Helper/BulkUploadAWS.php`: token-protected zip → s3 script.

## Conventions for a new backend module
- Controller `app/Http/Controllers/API/V1/Admin/{Name}APIController.php` (Web: `.../Web/`), extends BaseController.
- One FormRequest for store+update (`$this->isMethod('POST') ? 'required' : 'sometimes'`), `authorize(): true`, friendly `messages()`, **always override `failedValidation`**; SEO models spread `...$this->seoRules('table', $id)`; status `integer|in:0,1`.
- Resource in `app/Http/Resources/API/V1/` (Web-specific in `/Web`); explicit arrays, `whenLoaded`, URLs via HelperTrait.
- Routes: admin inside `['auth:api','admin']` group (no prefix); fixed sub-paths (`status`, `reorder`) **above** `apiResource`; `->parameters([...])` for kebab names; public reads under `v1/web` by slug.
- `Model::find` → `sendError('X not found.')`; business errors `sendError(msg, [], 422)`; messages `'X created successfully.'`.
- Status toggle: `$request->has('status') ? (int)$request->status : (int)!$model->status`.
- Filters with `->when($request->filled('x'))`, `ilike`/`like` by driver; order `sequence`, `id`; new `sequence` = max+1.
- Child lists: whole-list replace in `DB::transaction`, `whereNotIn('id', $keep ?: [0])`, return `$this->index($parent)`.
- Multi-row writes in `DB::transaction`; abort with `HttpResponseException`. Risky code: `try/catch`, `\Log::error`, `sendError('Something went wrong.', [], 500)`.
- Mail in `app()->terminating()` (no queue worker).
- Models: enum constants, `TRANSITIONS` maps, scopes (`active`, `ordered`, `sellable`), named constructors; SEO models `use HasSeo` + `static seoPath()`.
- Long "why" docblocks on methods and route groups.

## Security / robustness flags
1. XAMPP serves the whole project folder (no root `.htaccess`) → `.env`/`storage` may be exposed locally; production DocumentRoot must be `public/`.
2. Unauthenticated artisan routes in `routes/web.php`.
3. SVG allowed in public uploads + client extension kept → stored XSS risk.
4. Legacy `/api/v1/login` unthrottled, enumerates accounts.
5. Files deleted inside DB transactions (product update) — rollback leaves dangling rows.
6. Bugs: mergeCarts ignores options_hash; checkFile ownership; price filter/sort legacy columns; hardcoded ilike; all signups wholesale; SEO import `from_slug` reports new slug; `paginate((int)$request->limit ?? 20)` → 15.

## Staff & permissions (added 2026-11-26)
- Migration `2026_11_26_000000_add_staff_access_to_users_table`: `users.is_super_admin` (bool), `admin_permissions` (json `{module: view|manage}`), `is_active` (bool, default true), `last_login_at`, `created_by` (no FK). Every pre-existing role-1 user is backfilled to super admin.
- Registry `config/admin_access.php`: `modules` (key → label, group, `paths` = first path segment(s) under /api/v1, `view_only`), `settings_groups` (site-settings group code → module: shipping→shipping, resources_page→resources, rest→settings), `always` (admin/me, admin/logout, notifications), `shared_reads` (GET catalogue lookups + site-settings open to all staff).
- `App\Support\AdminAccess::deny()` is called by `EnsureAdmin` on every admin request after the role check and an `is_active` check. Super admin always passes; GET = view, other methods = manage; an unmapped path is super-admin-only (e.g. `staff`). **Add every new admin route's segment to a module** — `StaffAccessTest::test_every_admin_route_is_assigned_to_a_module` fails otherwise.
- `Admin/StaffAPIController` (`/staff`, `/staff/modules`, `/staff/{id}`, `PATCH /staff/{id}/status`): can't demote/deactivate/delete yourself; always one active super admin; deactivate, delete or another user's password change revokes Passport tokens. Admin login refuses inactive (403) and sets `last_login_at`. `UserAPIResource` adds `is_super_admin` + `permissions` for admins.
- Customers endpoints: sub-admins don't see admin accounts in `/users`, get 404 on an admin's `/users/{id}`, and get 403 when granting ADMIN or changing an admin's role via `PATCH /users/{id}/role`.
- **Admin profile** (added 2026-11-26): migration `2026_11_27_000000_add_avatar_to_users_table` (`users.avatar`, path on `public` disk, folder `avatars`; `User::avatarUrl()`). `Admin/Auth/AdminProfileAPIController`: `POST|PUT /v1/admin/profile` (name, email unique, phone, avatar jpg/png/webp ≤2MB — no SVG, remove_avatar) and `PUT /v1/admin/profile/password` (current_password checked, min 8, confirmed, different; revokes every other token, keeps the current one). `admin/profile` is in `always` of config/admin_access.php. `avatar_url` on `UserAPIResource` (admins) and staff rows. Tests: `AdminProfileTest`.
- **Admin-raised invoices** (added 2026-11-26): nothing is invoiced at checkout any more. Migration `2026_11_28_000000_create_order_invoices_table` (`order_invoices`: order_id unique, invoice_number `INV-YYYY-00042` from its id, currency, order_total, paid_amount, adjustments json `[{type, amount}]`, adjustments_total, total, balance_due, notes, issued_at, created_by, sent_at/sent_to/sent_count/sent_by). `Order::invoice()` hasOne. `Admin/AdminOrderInvoiceAPIController`: `GET /orders/{id}/invoice` (order + invoice + recipient + paid_amount preview + can_invoice), `POST /orders/{id}/invoice` (`OrderInvoiceRequest`: ≤20 adjustments, type ≤100, amount non-zero; regenerating keeps the number; cancelled orders refused), `POST /orders/{id}/invoice/send` (optional `pdf` base64 from the admin's browser, must start `%PDF-`, ≤5MB; `OrderInvoiceMail` → `emails/orders/invoice.blade.php`, sent synchronously to `customer_email`, 502 on mail failure). paid_amount = order total when `payment_status=paid`, else 0. `OrderListResource` has an `invoice` summary. `customer_email` is now required at checkout for everyone. Tests: `OrderInvoiceTest`.
