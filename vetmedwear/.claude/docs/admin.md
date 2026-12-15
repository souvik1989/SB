# VetMedWear — Admin Panel (`vetmedwear-admin`)

Paths relative to `vetmedwear-admin/src/`.

## Stack
React 19 + Vite 8 (dev/preview port **5086**, strictPort), react-router-dom 7 (`BrowserRouter` + JSX `<Routes>`), TanStack Query 5, react-hook-form 7 + zod 4 (`zodResolver`), Tailwind 4 (`@theme` tokens in `index.css`: `main-theme-green #19997C`, `brand-50…950`, `ink`, `muted`), lucide-react icons, sonner toasts. **No UI kit** — hand-rolled components. No WYSIWYG: HTML in a monospace Textarea + preview via `components/ui/RichText.jsx` (DOMPurify in `lib/richText.js`). Custom PDF writer `lib/pdf.js` → `lib/invoice.js` (`downloadInvoice`).

Env (names): `VITE_API_BASE_URL` (required), `VITE_API_TIMEOUT`, `VITE_AUTH_TOKEN_KEY` (default `vetmed_admin_token`), `VITE_APP_NAME`, `VITE_STOREFRONT_URL` — read only in `config/index.js`.

## Bootstrap & auth
- `main.jsx`: QueryClientProvider + `<Toaster/>`. `lib/queryClient.js`: staleTime 30s, no refetch on focus, no retry on 4xx.
- `App.jsx`: `/` → Login; `/admin/*` → `admin/routes/AdminRoutes.jsx` (all pages `lazy()`), wrapped in `RequireAdmin` (isAuthenticated && isAdmin) → `AdminLayout` (Sidebar, AdminTopbar).
- `hooks/AuthProvider.jsx` + `hooks/authContext.js` (`useAuth` → `{user, isAuthenticated, login, logout}`); boot `GET /admin/me`, 401/403 clears session.
- `lib/session.js`: remember-me → localStorage else sessionStorage; `safely()` wrapper.
- `lib/roles.js`: `ROLES {ADMIN:1, CUSTOMER:2, WHOLESALE:3}`.

## API layer (`services/api.js`)
- axios instance; request interceptor adds `Authorization: Bearer`, `X-Market`, `X-Cart-Token`; drops Content-Type for FormData.
- Response: `status === false` → throws `ApiError` even on 200; otherwise returns the **full envelope** `{status, data, message}` — **services unwrap** (`envelope.data`, lists `data.items/meta/links`).
- `ApiError {status, errors, raw}`, `isValidation` (422), `isUnauthorized`, `fieldError()`. No global 401 redirect.
- **Multipart updates use `POST` + `_method=PUT`** (PHP only parses files on POST).
- All URLs live in `ENDPOINTS` in `config/index.js` — never inline in services.

## Per-module pattern (reference: Categories)
1. `config/index.js` → `ENDPOINTS.categories = {list, create, detail(id), update(id), remove(id)}`.
2. `services/categoryServices.js` → `normalizeCategory`, `normalizeList` → `{items, meta, links, message}`, `getCategories({page, perPage, search, status, signal})`, `createX` returns `{category, message}`, `updateX` (FormData→POST, else PUT), `deleteX`, `setXStatus`; STATUS constant; default export object.
3. `admin/hooks/useCategories.js` → `categoryKeys {all, lists, list(f), details, detail(id)}`; `useQuery` with `keepPreviousData`; shared `useXMutation` (toast success + `invalidateQueries(keys.all)`; toast error unless validation). Cross-invalidate related keys (e.g. productKeys).
4. `admin/schemas/categorySchema.js` → zod schema (all fields strings; status `z.enum(['0','1'])`), spreads `seoSchema`; `xDefaults`, `toXForm`, `toXPayload`.
5. `admin/pages/categories/CategoryList.jsx` → PageHeader, Card, TableToolbar (debounced search), AdminSelect filter, TableSkeleton/ErrorState/EmptyState/DataTable(columns with render)/Pagination, ConfirmDialog delete.
6. `CategoryFormModal.jsx` → Modal + useForm in FormProvider; reset on open; tabs Details/SEO (`SeoFields`); 422 errors → `setError`, otherwise `root` banner. Inputs from `components/ui/Field.jsx`.
Large records use full pages (+ `FormTabs`, `FormActionBar`): products, pages, templates, size guides.

## Module inventory (`admin/config/navigation.js` ↔ `AdminRoutes.jsx`)
| Route /admin/… | Endpoints |
|---|---|
| (index) Dashboard | categories |
| orders, orders/:id | GET /orders, /orders/:idOrNumber, PATCH /orders/:id/status, /payment; invoice PDF |
| shipping | PUT /site-settings `{settings:{shipping:{rates}}}` per market `{fee, free_over}` |
| users, users/:id | /users, /users/:id/orders, /user-roles, PATCH /users/:id/role |
| reviews (reviews + questions tabs) | /reviews, /questions (status, answer, delete) |
| categories, sub-categories | CRUD |
| attributes | CRUD (+ values) |
| products, new, :id, :id/edit | /products (multipart) + /products/:id/audiences, /prices, /sections, /input-fields |
| templates | /templates CRUD, PATCH status |
| size-guides | CRUD (multipart, metric/imperial JSON) |
| home | /home-sections, POST /home-sections/sync |
| menus, menus/:id/items | /menus?manage=1, CRUD, POST /menus/:id/items (whole tree), DELETE per node type |
| collections, collections/:id/products | CRUD, POST/DELETE products |
| faqs | /faq-categories, /faqs (CRUD, status, reorder) |
| pages | /pages CRUD |
| seo | /redirects, POST /seo/import (tabs hidden; sitemap/robots info visible) |
| settings | /site-settings (POST `_method=PUT`, FormData) |
| topbar NotificationBell | /notifications, unread-count, read, read-all |

## Special subsystems
- **Product form** (`admin/pages/products/ProductForm.jsx`, ~720 lines): TABS basics/pricing/sections/questions/visibility/seo; per-tab error badges + issue summary (`lib/formIssues.js`, `form/issueLabels.js`). Panels in `form/`. Audience overlays via `form/audienceScope.js` (retail = base record; others write to `audiences.N.<field>`). Schema `admin/schemas/productSchema.js`. Multipart: simple product sends sku/prices/`images[]`; variant product sends `variants` JSON + `variant_images[i][]`; `removed_image_ids`. Images ≤2MB jpg/png/webp, max 6. **Save sequence:** validate sections → create/update product → `Promise.all(saveAudiences, savePrices, saveSections, saveInputFields)`. Price grid = audience × COUNTRIES (US, CA, EU, GB, AU, NZ, INT fallback); blank = fall back to INT. Status toggle from list must resend all variant ids (omitted variant = deleted).
- **Section templates**: `admin/config/sectionTemplates.js` (`BUILT_IN_TEMPLATES`, `FIELD_TYPES`, groups, layouts) + custom from API merged in `config/templateStore.js` (module cache for sync lookup). Payload `{template_code, sequence, status, content}`.
- **Home CMS**: `config/homeSections.js` 11 singleton blocks; reuses SectionFields; save via `/home-sections/sync` + `setQueryData`.
- **Site settings**: `config/siteSettings.js` groups, rendered with SectionField.
- **Menus builder**: up/down buttons, whole tree posted.
- **SEO**: `admin/schemas/seoSchema.js` (`seoSchema`, `seoDefaults`, `toSeoForm`, `seoChanged`, `withSeoBody`, `appendSeoFormData`; 60/160 guides), `components/SeoFields.jsx`. URL builders `lib/routes.js`.

## Leftover storefront code
The admin was copied from the storefront. `hooks/useWebMenus.js`, `useWebCollections.js`, `useProductReviews.js`, `services/webProductServices.js`, `lib/cartToken.js`, `ENDPOINTS.web.*`, marketing constants — leftovers, still cross-imported (query keys, `normalizeWebProduct`). Invalidating `web*` keys here is a no-op. Only `COUNTRIES`/`FALLBACK_COUNTRY`/`findCountry` from constants are really used. `ADMIN_USER` in navigation.js is a hard-coded placeholder.

## Adding a new admin module (checklist)
1. `ENDPOINTS.x` in `config/index.js`. 2. `services/xServices.js`. 3. `admin/hooks/useXs.js` (keys + mutation helper). 4. `admin/schemas/xSchema.js`. 5. `admin/pages/x/XList.jsx` + `XFormModal.jsx` (or `XForm.jsx`). 6. lazy route in `AdminRoutes.jsx` + nav item in `navigation.js`.
Style: single quotes, no semicolons, Tailwind with brand tokens, `cn()` from `lib/utils`, *why*-comments. Status numeric 1/0 in API, `'1'/'0'` strings in forms. Kebab-case routes.

## Staff & permissions (added 2026-11-26)
- `lib/permissions.js` (`can`, `canOpen`, `isSuperAdmin`, `SUPER_ONLY`). Each `navigation.js` item has `module` (matches backend `config/admin_access.php` keys); Sidebar filters by it; Staff item is `SUPER_ONLY` under "Administration".
- `AdminRoutes.jsx`: every route wrapped in `RequireModule module=… [level='manage' for new/edit]`, which provides `ModuleAccessContext` (`admin/routes/moduleAccess.js`). `PageHeader` shows a "View only" pill, `FormActionBar` and `EmptyState` actions hide, and `<ManageOnly>` wraps header create/save buttons when the account can only view. Row-level edit/delete icons are NOT hidden — the API refuses with "You can view X but not change it."
- `saveSiteSettings({ settings, only })` sends only the listed groups (SiteSettings page = groups without `editedAt`; ResourcePageSettings = `resources_page`) because the API checks each group's module.
- Pages `admin/pages/staff/StaffList.jsx`, `StaffForm.jsx` (permission matrix from `GET /staff/modules`). `AuthProvider` re-fetches `/admin/me` on focus (≤1/min) so permission changes apply without re-login.
- **My profile** `/admin/profile` (`admin/pages/profile/Profile.jsx`, no module guard): details + picture (`services/profileServices.js`, multipart), password with live checklist, account card. `AuthProvider.updateUser()` + `lib/session.updateStoredUser()` refresh the cached account. `admin/components/UserAvatar.jsx` (picture or initials, falls back on load error) used in topbar `AccountMenu` (My profile / Sign out), sidebar footer (links to profile) and Staff list.

## Invoices (added 2026-11-26)
- Orders list has an **Invoice** column: "Create invoice" (manage only) → `/admin/orders/:id/invoice`, or the invoice number with a Sent / Not sent pill. OrderDetail's Invoice button opens the same page.
- `pages/orders/OrderInvoice.jsx`: products (qty, rate, total) as sold; "Additional amounts" rows (type + amount, negative = deduction); notes; live summary (order total, added amounts, invoice total, amount paid, balance due); Generate/Update invoice; Send invoice (disabled while there are unsaved changes; confirm dialog). The editor is keyed on `issued_at`.
- `services/orderInvoiceServices.js`, `admin/hooks/useOrderInvoice.js`. `lib/invoice.js` `buildInvoice(order, invoice)` adds the invoice number, the added amounts, paid and balance; `invoiceBase64()` is the PDF attached to the email.
