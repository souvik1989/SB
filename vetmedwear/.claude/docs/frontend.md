# VetMedWear — Storefront (`vetmedwear-frontend`)

Paths relative to `vetmedwear-frontend/src/`.

## Stack & basics
React 19 + Vite 8 (port **5072**, strictPort), react-router-dom 7 (`BrowserRouter`), TanStack Query 5, axios, react-hook-form + zod 4, Tailwind 4 (`@theme` in `index.css`: DM Sans / DM Serif Display, `main-theme-green #19997C`, `ink`, `muted`, `brand-*`), swiper, DOMPurify, lucide-react, sonner. No SSR/prerender, no tests, no path aliases (relative imports). `public/` has no robots.txt/sitemap.
Env (names): `VITE_API_BASE_URL` (required), `VITE_API_TIMEOUT`, `VITE_AUTH_TOKEN_KEY`, `VITE_APP_NAME` — read only in `config/index.js`.
`scripts/check-templates.mjs`: asserts template layouts ↔ `components/product/layouts/layoutRegistry.js` ↔ `sectionRegistry.js` stay in sync. Run `node scripts/check-templates.mjs` after template changes.

**`src/admin/**` is an unmounted copy of the admin** (now the separate `vetmedwear-admin` app) but storefront still imports from it: `admin/config/templateStore.js`, `sectionTemplates.js`, `homeSections.js`, `siteSettings.js`, `admin/schemas/sectionSchema.js`. **Don't delete `src/admin`.** Shared configs exist in both apps — keep them in sync.

## Routes (`App.jsx`, all under `layouts/MainLayout.jsx`, pages `lazy()` except Home)
| Path | Page |
|---|---|
| `/` | `pages/Home.jsx` |
| `/collections/:slug` | `Listing.jsx` (tries category → falls back to collection on 404) |
| `/products/:slug`, `/collections/:collection/products/:slug` | `Detail.jsx` |
| `/product/:slug`, `/category/:slug`, `/collection/:slug` | Legacy → Navigate (`LEGACY_REDIRECTS` in `lib/routes.js`) |
| `/search?q=&page=` | `Search.jsx` |
| `/cart`, `/checkout` | `Cart.jsx`, `Checkout.jsx` |
| `/orders` | `Orders.jsx` (signed-in) |
| `/order/:orderNumber` | `OrderConfirmation.jsx` |
| `/faq` | `Faq.jsx` |
| `/pages/:slug` | `StaticPage.jsx` (CMS) |
| `/category/01..04`, `/recovery-suit`, `/sympathy-card`, `/product-preview` | demo pages |
| `*` | `NotFound.jsx` |
Always build links with `lib/routes.js` (`productPath`, `collectionPath`/`categoryPath`, `pagePath`) — Shopify-compatible URL shapes.

## SEO (client-side)
`components/layout/Seo.jsx` + `hooks/useSeo.js` → `GET /web/seo?path=` on every pathname → `{status, redirect, meta{title, description, robots, canonical, og, twitter}, jsonld[], analytics{}}`. 301/302 → navigate/replace (**this is how the backend `redirects` table applies**). Writes `[data-seo]` head tags + JSON-LD; installs GTM/GA4/Meta Pixel (`lib/analytics.js`). New pages need nothing for SEO.

## API layer (`services/api.js`)
- Headers: `Authorization: Bearer` (`lib/session.js`), `X-Market` (`lib/market.js`, localStorage `vetmed_market`), `X-Cart-Token` (`lib/cartToken.js`, `vetmed_cart_token` UUID). Guest order access: `X-Order-Token` (`lib/orderToken.js`).
- Response interceptor returns the envelope `{status, data, message, pagination?}`; `status===false` throws. Services unwrap + `normalizeX`. Errors → `ApiError {message, status, errors, raw}` (`fieldError`, `isValidation`, `isUnauthorized`).
- Market: COUNTRIES US/CA/EU/GB/AU/NZ/INT; `useMarket()`/`useMarketCode()` via `useSyncExternalStore`. Audience is **never** sent — server derives it from role.

## Pattern: service → hook → page (example: product detail)
`services/webProductServices.js` `getWebProduct(slug)` → `GET /web/products/{slug}` → `normalizeWebProduct` → `hooks/useWebProduct.js` key `['web-products','detail',slug,market]` (market in key!) → `pages/Detail.jsx` with `category/*` (Breadcrumb, ProductGallery, OptionPills, SizeGuideModal, CartActions, TrustBadges) and `product/*` (InputFields, ProductSections, ReviewsAndQuestions, VideoTestimonials) components.

## Feature flows
- **Home**: `useWebHomeSections()` (`/web/home-sections`) → filter by `components/home/homeRegistry.js` (hero, partners, recovery_redefined, product_lines, material_quality, featured_products, comparison, audiences, testimonials, faq, cta_banner) + status 1 → `createElement(Comp, {content})`; fallback `DEFAULT_HOME_BLOCKS`. Components read via `lib/sectionContent.js` helpers with fallback copy from `constants/index.js`. `featured_products` content.pinned is priced server-side.
- **Hero banners**: `hero.content.slides[]` (admin field type `slides`, with `layouts` + per-field `layouts`/`group`), each `{layout: 'content'|'image', ...}`, plus `content.autoplay` (seconds, 0 = still, default 6). More than one → Swiper slider (rewind, not loop, to avoid duplicate h1). No slides → the legacy flat fields (`badge`, `title`, `primaryLabel`…) render as one banner with shipped defaults; the admin seeds Banner 1 from those flat fields via the field's `seed()`.
- **Product sections**: `components/product/ProductSections.jsx` resolves `template_code`: (1) `sectionRegistry.js` components → (2) built-in template (`templateStore`) via `TemplateSection` + `lib/sectionSlots.js` + `layouts/layoutRegistry.js` → (3) admin-authored template from `/web/templates` via `DynamicSection.jsx` → (4) skip.
- **CMS pages**: `useWebPage(slug)` → `/web/pages/{slug}` → `ui/RichText`. **Site settings**: `useWebSiteSettings()` / `useSiteSettingGroup(code)` (`/web/site-settings`).
- **Menus**: `useWebMenus()` → `/web/menus` (+ `/web/menus/{slug}` for empty ones) → `{key,label,slug,href,items}`; `components/layout/Header.jsx` = Home + menus + hard-coded Help; fallback `NAV_LINKS`.
- **Listing**: `useWebCategoryProducts` → `/web/categories/{slug}/products?page`, else `/web/collections/{slug}/products`. Pagination only — **no filters/sort**. Cards: `lib/productCard.js` + `ui/ProductCard`.
- **Detail logic**: `lib/variants.js` (`initialSelection`, `findVariant`, `isValueAvailable`, `selectValue`; selection derived not effect-set). Price = `variant.pricing ?? product.pricing` (`{currency, mrp, price, discount_percent, min/max_price, has_range, min_order_qty, audience, country}`) — resolved on server. Input fields: `fieldsForVariant`, file uploaded immediately to `POST /web/input-uploads` → id; `lib/inputAnswers.js` `validateAnswers`/`answersFor` → `addToCart({options})`. Reviews/Q&A: `/web/products/{slug}/reviews|questions` (moderated).
- **Cart** (`hooks/useCart.js`, `services/cartServices.js`): `GET /web/cart`, `/web/cart/count`, `POST /web/cart {product_variant_id, quantity, options, mode?, confirm_currency?}`, `PATCH/DELETE /web/cart/{id}`, `DELETE /web/cart`. 409 `currency_conflict` → `CurrencyChangeDialog` (`lib/currencyPrompt.js`). Guest→user merge happens **server-side** using the same cart token.
- **Checkout** (`pages/Checkout.jsx`, `components/checkout/schema.js`): customer, ship*/bill* fields, `billingSameAsShipping`, `paymentMethod` cod|online, notes. Guards: unavailable items, min qty, mixed currency. `POST /web/orders` (items come from cart server-side) → navigate `/order/:no`; guests store order token + clear cart token. **No payment gateway** ("online" = unpaid order).
- **Orders**: `useMyOrders` (`/web/orders`), `useReorder` (`POST /web/orders/{no}/reorder`), no invoice download any more - invoices are raised and emailed from the admin (`lib/invoice.js` and `hooks/useInvoice.js` are now unused).
- **Auth**: `components/auth/AuthModal.jsx` (LoginForm, 3-step SignupForm; `schemas.js`). `POST /login`, `POST /web/registration`. `?signin=1&next=` opens modal. No address-book page.
- **FAQ**: `/web/faqs?search=`. **Search**: `/web/products?search=&page=`.

## Conventions for new storefront features
1. `ENDPOINTS.web.x` in `config/index.js`. 2. `services/webXServices.js` (unwrap + normalize, accept `{signal}`). 3. `hooks/useWebX.js` with `webXKeys`; **include `useMarketCode()` in keys for priced data**; retry skips 404. 4. `pages/X.jsx` with skeleton/error/empty states, lazy route in `App.jsx`. 5. Home block → `homeRegistry.js` + admin `homeSections.js`. 6. Product section → `sectionRegistry.js` or template+layout, then run check script. 7. Toasts on mutations. Style: block comments, single quotes, no semicolons, plain JS, `cn()` from `lib/utils.js`. Shared UI in `components/ui/` (Button variants dark/brand/outline/outline-dark/light, Container, Field, Modal, Pagination, ProductCard, RichText, …).

## Known issues
- Logout doesn't clear cart token (`clearCartToken` unused) and doesn't call server logout.
- Category/collection listing and home-sections query keys omit market → stale currency after region switch.
- `NotFound.jsx` links `/contact` (should be `/pages/contact-us`).
- Stray `components/layout/Header - Copy.jsx`.
