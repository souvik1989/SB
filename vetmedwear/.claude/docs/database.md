# VetMedWear — Database & Data Model

Backend: `vetmedwear-backend` (Laravel + Passport). Migrations: `database/migrations/`, models: `app/Models/`.

## Environment
- **DB is PostgreSQL** (`DB_CONNECTION=pgsql`, remote host, db `vetmedwear`), not MySQL despite XAMPP. `config/database.php` default falls back to sqlite.
- JSON is mostly stored as `longText`/`text` + model `array` cast (driver-agnostic). Native `json` only on: users.product_interests, order_items.options/options_summary, size_guides.metric/imperial, admin_notifications.data.
- Filesystems: custom keys `product_disk` (env `PRODUCT_IMAGE_DISK`, default `s3`), `product_local_fallback`, `upload_disk` (env `UPLOAD_DISK`, default `s3`). `.env` leaves these unset and `AWS_BUCKET` empty → check before touching image/upload code.

## Tables (`?` nullable, `=x` default, FK→t(rule))

### Auth
- **users**: name, role_id (NOT NULL, no FK), email unique, password, + phone, position_type, hear_about_us, hear_about_other, product_interests json, same_as_shipping bool=true.
- **roles**: name, display_name, is_visible. Constants on `Role`: ADMIN=1, USER=2, WHOLE_SELLER=3 (role 3 is NOT seeded).
- Passport oauth_* tables; standard cache/jobs/sessions tables.

### Catalog
- **products**: product_code?, category_id?, sub_category_id? (no FK), name, slug (unique in code only), sequence?, status=1, is_variant=0, tags (longText→array), short_description, description, featured, rating_avg, rating_count, size_guide_id? FK(set null), SEO cols.
- **product_variants**: product_id (no FK!), sku, stock? (null = unlimited), cost_price/mrp/sale_price/wholesale_price (**legacy** — real pricing is product_prices), status.
- **attributes** (slug unique) → **attribute_values** (FK cascade; slug unique globally).
- **variant_attributes**: product_id, product_variant_id, attribute_id, attribute_value_id (all FK cascade) — variant ↔ attribute values.
- **categories**: parent_id? (self, no FK; 2 levels), name, slug, description, sequence, status, image, SEO cols.
- **product_images**: product_id FK, product_variant_id? FK, image, sequence.
- **product_audience_contents**: product_id, audience ('retail'|'wholesale'), name/short_description/description/sections overrides (null = inherit product). Unique (product_id, audience). → **product_audience_images**.
- **product_prices**: product_id, product_variant_id? (null = product-level), audience, country (ISO or `INT`), currency, mrp, sale_price, min_order_qty, case_size (unused since 2026-11-24 - column kept, not read or written), status. Unique (product, variant, audience, country) — NULL variant not protected by PG index; controller upsert enforces.
- **product_sections**: product_id, template_code (no FK), sequence, content (array), status.
- **product_input_fields**: product_id, key (unique per product), label, type (select|text|textarea|file), required, placeholder, help, config (array: choices, limits, accepted types), applies_to_value_id? FK attribute_values (field shown only for that variant value), sequence, status.
- **input_file_uploads**: path, original_name, mime, size, user_id?, claimed_at? (unclaimed = temp, prunable).
- **size_guides**: name, metric/imperial json (rows, first row header), instructions, image, video, status.
- **collections** (+SEO) ↔ products via **collection_products** (sequence; unique pair).

### Commerce
- **carts**: user_id? FK cascade, token uuid unique (guest token).
- **cart_items**: cart_id, product_id, product_variant_id, quantity, options (array of answers; file answer = upload id), options_hash. Unique (cart_id, variant, options_hash).
- **orders**: order_number `VMW-YYYYMMDD-XXXXXX`, access_token uuid (hidden; guest order access), user_id? (set null), cart_token, customer_*, shipping_* (required), billing_* (all null = same as shipping), shipping/billing_company, status='pending', payment_method='cod'|'online', payment_status, subtotal/discount/shipping_charge/tax/total, currency (default 'INR' legacy), audience, market_country, notes, placed_at, cancelled_at.
- **order_items**: snapshot — product_name, slug, code, sku, variant_label, thumbnail, mrp, unit_price, quantity, line_total, audience, options, options_summary (labelled answers). Catalog FKs set null.
- **user_addresses**: user_id, type (billing|shipping, unique per user), names, company, phone, address_line_1/2, city, state, zip, country='US'.

### Content
- **menus** → **menu_nodes** (current; menu_items is legacy, still present): type category|submenu|collection|product, parent_id, category_id/collection_id/product_id, name/slug (submenus), sequence. Max depth 3. Children rules: category→products only; submenu/collection→submenu/collection/product; product→none.
- **templates**: name, code unique, group, layout, icon_name, description, options (array), fields (array), sequence, status.
- **home_sections**: template_code unique, sequence, content (array), status.
- **pages** (slug unique, content HTML, excerpt, meta, status, sequence, SEO) → **page_sections** (template_code, content, sequence, status).
- **site_settings**: code unique, content (array) — one row per group (brand, announcement, contact, social, footer, video_testimonials…).
- **faq_categories** → **faqs**.
- **redirects**: from_path unique, to_path, status_code=301, source manual|slug|import, hits, last_hit_at.
- SEO columns on products/categories/collections/pages: meta_title, meta_description, canonical_url, og_image, no_index.

### Reviews / notifications
- **product_reviews**: product_id, user_id?, name, email, rating 1-5, title, body, status pending|approved|hidden. Save/delete → `product->refreshRatingSummary()`.
- **product_questions**: …question, answer, answered_by, answered_at, status pending|published|hidden. `recordAnswer()` publishes.
- **admin_notifications**: type, title, message, data json, read_at. `AdminNotification::orderPlaced(Order, units)`.

## Model conventions
- `$guarded = []` everywhere except User/UserAddress/Role. No SoftDeletes, no observer classes (use `booted()` + traits).
- Slugs: Spatie HasSlug (Attribute, AttributeValue, FaqCategory, Menu); `HasSeo` trait (Product, Category, Collection, Page) — auto unique slug (`-2`, `-3`) and **auto 301 redirect on slug change** via `Redirect::record()`. SEO paths: `/products/{slug}`, `/collections/{slug}` (both Category and Collection — possible collision), `/pages/{slug}`.
- `status` int 1/0 for catalog/content; string statuses for orders/reviews/questions. Ordering by `sequence` then `id`.
- Key relations on Product: `variants` (active only), `all_variants`, `category`, `sub_category`, `collections`, `sizeGuide`, `images`, `variant_attributes`, `prices`, `audiences`, `inputFields`, `sections`, `reviews`, `approvedReviews`, `questions`. Scope `sellable` = status 1 + active variant.
- `Order::TRANSITIONS` defines allowed status moves (delivered/cancelled terminal); `canTransitionTo()`.
- `ProductPrice::scopeFor(audience, country, variantId)` matches country IN (country, 'INT').
- Snake_case relation names exist (`all_variants`, `sub_category`, `variant_attributes`). `ProductVariant::attributes()` shadows Eloquent `$attributes` — careful.

## Market & audience
- `app/Support/Market.php`: country from `?country=` or `X-Market` header → US/CA/EU/GB/AU/NZ/INT (USD,CAD,EUR,GBP,AUD,NZD,USD). Unknown → INT. Fallback chain [country, INT].
- Audience: `role_id == 3` (WHOLE_SELLER) → 'wholesale', else 'retail'. Wholesale falls back to retail price if no trade row.
- Legacy INR/India defaults linger in orders; `CartItem::unitPrice()` still uses legacy variant prices.

## Seeders
- `DatabaseSeeder` → RoleTableSeeder (1 admin, 2 user) + UserTableSeeder (admin@yopmail.com role 1, user@yopmail.com role 2).
- Content seeders (run with `--class`), reading `database/seeders/data/*.json`: FaqSeeder, HomeSectionSeeder (hero, partners, recovery_redefined, product_lines, material_quality, featured_products, comparison, audiences, testimonials, faq, cta_banner), PageSeeder (contact-us, shipping-policy, privacy-policy, terms-of-service, return-policy), SiteSettingSeeder.

## Known gaps / gotchas
- Missing FKs: users.role_id, products.category_id/sub_category_id, categories.parent_id, product_variants.product_id.
- Registration assigns `Role::WHOLE_SELLER` (3) but no roles row 3 is seeded.
- UserFactory lacks role_id → fails NOT NULL.
