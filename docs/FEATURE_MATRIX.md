# Feature Matrix: Medusa vs Saleor vs Sylius

Scope checklist for the Rust port. Tick the `Port?` column and reference row IDs in scope discussions.

Legend: **✅** first-class in core · **◐** partial / provider-dependent / config-only · **—** absent.
Sylius is Community Edition unless marked Plus.

---

## Catalog & content

| ID | Feature | Medusa | Saleor | Sylius | Port? |
|---|---|---|---|---|---|
| C1 | Product/variant/option model | ✅ Product → ProductVariant; ProductOption/Value drive variants; SKU, barcode, `manage_inventory` per variant | ✅ ProductType → Product → ProductVariant; variant attributes define axes; SKU + channel listings per variant | ✅ Product → ProductVariant; options/values generate variants; per-channel `ChannelPricing` | ☐ |
| C2 | Product types & typed attributes | ◐ ProductType is a value label; no typed attribute schema; custom fields via `metadata` + custom modules | ✅ ProductType with assigned `Attribute` definitions (input types, values, refs, validation) for product/variant/page/customer type | ✅ `ProductAttribute` + `ProductAttributeValue` (text/select/date/etc.), not grouped into typed product types | ☐ |
| C3 | Categories/collections/tags | ✅ ProductCategory tree + ProductCollection + ProductTag | ✅ Category tree + Collection; no tags | ◐ Taxon/Taxonomy tree; no collections/tags | ☐ |
| C4 | Media & thumbnails | ◐ ProductImage rows (URLs); uploads via file module (local/S3) | ✅ ProductMedia (image/video) + thumbnail app (size/format renderers) | ✅ product images/videos; LiipImagine thumbnails + Flysystem | ☐ |
| C5 | Translations | ✅ translation module + `translatable()` fields | ✅ per-entity Translation models (product, category, collection, page, attribute, promotion, voucher) + translation app | ✅ Gedmo translatable + translation entities; locale per channel | ☐ |
| C6 | Pages/menus/SEO | — | ✅ Page/PageType, Menu/MenuItem, SEO fields | — | ☐ |
| C7 | Associations/reviews | — | — | ✅ ProductAssociation/Type + ProductReview (SM new→accepted/rejected, average-rating updater) | ☐ |
| C8 | Metadata/custom fields | ✅ `metadata` JSON on models + custom modules | ✅ public/private metadata + metafields on most objects, permission-scoped | ◐ no generic metadata; product attributes + custom entities | ☐ |

## Pricing, promotions, tax

| ID | Feature | Medusa | Saleor | Sylius | Port? |
|---|---|---|---|---|---|
| P1 | Price resolution | ✅ pricing module: Price/PriceSet/PricePreference; currency/region-aware; `calculatePrices` | ✅ per-channel `ProductChannelListing`/`ProductVariantChannelListing` (price, cost, margin) | ✅ `ChannelPricing` per variant/channel/currency; catalog promotions adjust | ☐ |
| P2 | Price lists / scheduled prices | ✅ PriceList + PriceListRule (attribute/value JSON, e.g. customer group/region) + PriceRule | — (no price lists; promotions instead) | ◐ catalog promotions (scheduled start/end, scopes/actions); no price lists | ☐ |
| P3 | Currency/exchange | ✅ currency module; store supported currencies; BigNumber math | ◐ one currency per channel; Money/quantize; no exchange rates | ✅ currencies + ExchangeRate; per-channel currency | ☐ |
| P4 | Promotion engine | ✅ Campaign + Promotion + PromotionRule + ApplicationMethod (fixed/percentage, buy/target rules, allocation, max qty, budget usage) | ✅ Promotion + PromotionRule (catalogue/order predicates); discounts materialized as Checkout/Order/LineDiscount rows | ✅ Promotion RuleChecker/ActionApplicator chains, usage limits, eligibility; CatalogPromotion (scope/action + SM) | ☐ |
| P5 | Coupons/codes | ✅ promotion `code` unique; code-based application | ✅ Voucher + VoucherCode (multi-code), channel listing, customer usage tracking | ✅ PromotionCoupon, usage limits, coupon-aware subject | ☐ |
| P6 | Automatic promotions | ✅ campaigns + code-less application methods | ✅ Promotion without voucher code applies automatically | ✅ CatalogPromotion (separate from cart promotions) | ☐ |
| P7 | Gift cards | — | ✅ GiftCard/Tag/Event + giftcard gateway + checkout/order application | — (Plus) | ☐ |
| P8 | Tax engine | ✅ TaxRegion/TaxRate/TaxRateRule/TaxProvider; rates by region/country/product type | ✅ tax rates per channel/country; `TaxCalculationStrategy` flat vs app; tax-inclusive; Avatax plugin | ✅ TaxCategory/TaxRate/TaxZone; unit vs order-total strategies; tax-inclusive | ☐ |
| P9 | External tax provider | ◐ TaxProvider interface; no bundled external provider | ✅ tax apps + Avatax plugin | ◐ calculators are services; custom integration only | ☐ |

## Cart & checkout

| ID | Feature | Medusa | Saleor | Sylius | Port? |
|---|---|---|---|---|---|
| K1 | Cart/checkout aggregate | ✅ Cart + LineItem + ShippingMethod + PaymentCollection; mutable, recalculated by workflows | ✅ Checkout + CheckoutLine + discounts + payment; priced via `fetch_checkout_info`/`calculations` | ✅ Order in `cart` state doubles as cart; checkout SM + processor chain | ☐ |
| K2 | Guest checkout | ✅ cart without customer; email at completion | ✅ `Checkout.user` nullable; email | ✅ anonymous cart; email at checkout | ☐ |
| K3 | Address book | ✅ cart/order addresses + customer module address book | ✅ Address model + customer address book | ✅ Address + customer address book | ☐ |
| K4 | Shipping selection | ✅ fulfillment-module shipping options + shipping profiles; add/refresh method workflows | ✅ shipping zones/methods per channel, weight limits, channel listings | ✅ shipping methods + rules (zone/weight/total) + calculators; `select_shipping` transition | ☐ |
| K5 | Payment selection | ✅ payment collection + per-provider sessions | ✅ transaction API + legacy `checkoutPaymentCreate`; gateways via apps/plugins | ✅ payment method selection + Payum gateway; `select_payment` transition | ☐ |
| K6 | Completion semantics | ✅ lock by cart id, idempotent by cart id, order-first/payment-last, compensation, events after commit | ✅ `select_for_update`, transactional order creation, `on_commit` tasks; idempotency key only on transactionInitialize | ◐ SM `complete` → cascade order `create`; processors set payment/shipping states; no generic idempotency key | ☐ |
| K7 | Draft orders | ✅ draft-order core-flows + admin API | ✅ draftOrderCreate/Update/Complete/Delete | — | ☐ |

## Orders & post-purchase

| ID | Feature | Medusa | Saleor | Sylius | Port? |
|---|---|---|---|---|---|
| O1 | Order aggregate | ✅ Order/OrderItem/OrderShippingMethod + totals; links to cart/payment/fulfillment | ✅ Order/OrderLine/Fulfillment/OrderEvent + transactions | ✅ Order/OrderItem/OrderItemUnit + adjustments + shipments/payments | ☐ |
| O2 | Status model | ✅ order status + payment/fulfillment statuses driven by workflows | ✅ order/authorize/charge statuses + OrderEvent | ✅ `checkoutState`/`paymentState`/`shippingState` via winzou SMs | ☐ |
| O3 | Order edits | ✅ order-edit/order-change workflows with actions + preview/confirm/decline | ✅ orderLineCreate/Update/Delete + orderUpdate | ◐ limited admin edits; no change-set/audit model | ☐ |
| O4 | Returns | ✅ begin/confirm/receive return, return reasons, return shipping, refund | ✅ fulfillmentReturnProducts + refund/grant refund | — (Plus) | ☐ |
| O5 | Claims/exchanges | ✅ claim + exchange workflows (begin/add item/shipping/confirm/cancel) | — (returns + new orders) | — | ☐ |
| O6 | Refunds | ✅ refund workflows tied to payment module | ✅ orderRefund/orderGrantRefund + transactionRequestAction | ◐ payment SM + Payum; no core refund workflow (plugin) | ☐ |
| O7 | Fulfillment/shipments | ✅ fulfillment module, fulfillment sets, shipments/tracking, cancel/mark delivered | ✅ per-warehouse Fulfillment, tracking, approve/cancel/return | ✅ Shipment per method + shipment SM + tracking | ☐ |
| O8 | Invoices | — | ✅ Invoice/InvoiceEvent + invoiceRequest | — (CE) | ☐ |
| O9 | Order event log | ◐ event bus + workflow events + order changes | ✅ explicit OrderEvent log | ◐ state fields; no generic event log | ☐ |

## Payments

| ID | Feature | Medusa | Saleor | Sylius | Port? |
|---|---|---|---|---|---|
| M1 | Providers | ✅ payment module + Stripe/Adyen providers | ✅ Stripe/Adyen plugins + apps via PaymentGateway | ✅ Payum gateways (Stripe/PayPal/etc.) | ☐ |
| M2 | Session/intent model | ✅ PaymentCollection + PaymentSession; initialize/authorize/capture/refund | ✅ TransactionItem + transactionInitialize/Process; legacy payment create | ✅ Payment + gateway config; Payum capture/authorize | ☐ |
| M3 | Lifecycle | ✅ authorize/capture/refund/cancel workflows with compensation | ✅ transaction actions (charge/refund/cancel) with request/event flow | ✅ payment SM: new→processing→authorized/completed/failed/cancelled/refunded | ☐ |
| M4 | PSP webhooks | ✅ inbound `/hooks/payment/[provider]` + `payment-webhook` subscriber | ✅ app/webhook deliveries + transaction webhooks | ◐ Payum gateway callbacks/notify | ☐ |
| M5 | Provider extensibility | ✅ provider modules registered in config | ✅ plugin or app (`PaymentGateway` interface) | ✅ Payum gateway factory + DI config | ☐ |

## Inventory & fulfillment

| ID | Feature | Medusa | Saleor | Sylius | Port? |
|---|---|---|---|---|---|
| I1 | Stock locations | ✅ stock_location module + inventory items per location | ✅ Warehouse + Stock per variant/warehouse; channels map to warehouses | — (single pool per variant) | ☐ |
| I2 | Stock levels/reservations | ✅ InventoryItem + ReservationItem; reserve/release workflows | ✅ Stock.quantity/quantity_allocated + Allocation rows | ✅ InventoryUnit on-hand/on-hold; AvailabilityChecker | ☐ |
| I3 | Backorders | ✅ `allow_backorder` on reservation/inventory | — (allocation blocks oversell) | — | ☐ |
| I4 | Allocations to cart/order | ✅ reservation items linked to cart/order lines | ✅ Allocation model per checkout/order line | ✅ order item units held during checkout | ☐ |
| I5 | Shipping profiles/options | ✅ shipping profiles + options + fulfillment sets; provider calculates | ◐ shipping zones/methods per channel (no profiles) | ✅ shipping methods + rules + calculators | ☐ |

## Customers & auth

| ID | Feature | Medusa | Saleor | Sylius | Port? |
|---|---|---|---|---|---|
| A1 | Accounts/addresses | ✅ customer module + addresses | ✅ User (customer/staff) + addresses + CustomerType/notes/events | ✅ Customer + ShopUser + addresses | ☐ |
| A2 | Groups/segments/types | ✅ customer groups (module + workflows) | ✅ CustomerType + attributes (segmentation); no customer groups | ✅ CustomerGroup + promotion rule checker | ☐ |
| A3 | Staff/permissions | ✅ user + RBAC + audit modules | ✅ staff users + permission Groups + app permissions | ✅ AdminUser + roles (Symfony security) | ☐ |
| A4 | Storefront auth | ✅ auth module: emailpass/Google/GitHub/OIDC; JWT sessions | ✅ JWT access/refresh; external auth plugin/OIDC | ✅ Symfony firewall + JWT for API (lexik) | ☐ |
| A5 | API keys/service auth | ✅ api-key module (publishable/secret) | ◐ app tokens; staff JWT (no generic API keys) | ◐ JWT; no API-key module | ☐ |
| A6 | Password reset/email verification | ✅ auth flows via providers + notification | ✅ account mutations (reset, confirm, email change) | ✅ UserBundle reset + verification | ☐ |
| A7 | B2B | ◐ customer groups + price lists; no company/approval | ◐ customer types/attributes; no company/approval | — (Plus) | ☐ |

## Multi-store/channel

| ID | Feature | Medusa | Saleor | Sylius | Port? |
|---|---|---|---|---|---|
| S1 | Channels | ✅ sales_channel module + store default; products/prices/orders scoped | ✅ Channel pervasive; listings; channel slug in queries | ✅ Channel + channel pricing + channel-aware config | ☐ |
| S2 | Regions/markets | ✅ region module (countries, currency, tax region, payment providers) | ◐ channel currency/default country; shipping zones; no region object | ◐ channel currency/locale/tax zone; no region object | ☐ |
| S3 | Multi-site/tenancy | ◐ single store per app; channels for segmentation | ✅ Site model (host-based multi-tenant) + channels | ◐ channels; multi-store Plus | ☐ |

## Extensibility & operations

| ID | Feature | Medusa | Saleor | Sylius | Port? |
|---|---|---|---|---|---|
| E1 | Extension model | ✅ modules/links/workflows/subscribers/routes/admin widgets/providers; runtime DI | ✅ apps (out-of-process) + plugins (in-process legacy) | ✅ bundles/decoration/SM callbacks/Twig hooks/resource-grid config | ☐ |
| E2 | Webhooks | ◐ no generic outbound webhook module; subscribers/event bus; inbound PSP hooks | ✅ first-class sync/async webhooks, subscriptions, signing, delivery tracking | — | ☐ |
| E3 | Event bus | ✅ local/Redis event bus + workflow events + subscribers | ◐ Celery tasks + webhook EventDelivery; internal `call_event` | ✅ Symfony EventDispatcher + SM callbacks | ☐ |
| E4 | Background jobs | ✅ jobs + workflow engine (in-memory/Redis) + worker mode | ✅ Celery workers + beat schedulers | ◐ console commands/cron; no core queue | ☐ |
| E5 | Workflow/saga | ✅ first-class workflows with compensation/hooks/long-running engine | — (transactional functions + tasks) | ◐ state machines + processor chain; no saga | ☐ |
| E6 | Custom API endpoints | ✅ file-based `/src/api` routes + middlewares + Zod | — (fixed GraphQL schema; apps/webhooks) | ✅ API Platform resource XML + Symfony controllers | ☐ |
| E7 | Admin UI extension | ✅ React admin widgets/routes + admin SDK | ✅ AppExtensions (iframe mount/target) in separate dashboard | ✅ Twig hooks/templates/grids/menu | ☐ |
| E8 | Search | ✅ search module + Postgres provider (`index` deprecated) | ✅ Postgres full-text search vectors | ◐ DB filtering only; no search engine in CE | ☐ |
| E9 | File storage | ✅ file module + local/S3 providers | ✅ Django storage (S3) + thumbnail service | ✅ Flysystem + LiipImagine | ☐ |
| E10 | Notifications | ✅ notification module + local/SendGrid providers | ✅ email plugins (admin/user email) + events | ✅ Mailer/MailerBundle + templates/events | ☐ |
| E11 | Import/export | ◐ order export workflow; no product import | ◐ product CSV export; no import | ◐ fixtures/seeding; no core CSV | ☐ |
| E12 | Observability | ✅ OpenTelemetry instrumentation + telemetry package | ✅ OpenTelemetry + metrics | ◐ Symfony profiler/logging; no core OTel | ☐ |

## API & admin

| ID | Feature | Medusa | Saleor | Sylius | Port? |
|---|---|---|---|---|---|
| X1 | Protocol | ✅ REST `/admin` + `/store`; JS SDK | ✅ GraphQL only; printed schema | ✅ API Platform REST (JSON-LD/OpenAPI) admin+shop | ☐ |
| X2 | Filtering/sorting/pagination | ✅ REST query params (fields/filters/pagination) + `query` graph | ✅ cursor pagination, filters, sorters, search | ✅ API Platform filters/pagination/serialization groups | ☐ |
| X3 | Idempotency | ✅ workflow-level idempotency + locks | ◐ idempotency key only on transactionInitialize | — (SM guards only) | ☐ |
| X4 | Schema/OpenAPI | ✅ OpenAPI specs in docs; generated reference | ✅ GraphQL introspection/schema | ✅ API Platform OpenAPI/Hydra | ☐ |
| X5 | Admin app | ✅ React dashboard in repo | ✅ separate dashboard app (not in repo) + AppExtensions | ✅ Twig admin + grids | ☐ |

---

## Reading the matrix

- **Medusa** has the widest post-purchase and operations surface (returns, claims, exchanges, order edits, fulfillment sets, stock locations, RBAC, audit, workflows). Weakest on content (no CMS/pages/menus/SEO), gift cards, invoices, and first-class outbound webhooks.
- **Saleor** has the widest catalog/content and integration surface (typed attributes, pages/menus/SEO, translations, gift cards, invoices, webhooks/apps, customer types, multi-site). Weakest on claims/exchanges, backorders, sagas, and generic idempotency.
- **Sylius** has the deepest lifecycle modeling (winzou state machines, processor chain, promotion rule/action engine, catalog promotions, reviews/associations, customer groups) but the narrowest post-purchase scope: no returns/claims/exchanges, gift cards, invoices, draft orders, stock locations, or search in CE.

## Suggested cut lines (not decisions)

These are reference groupings for scoping, not commitments:

- **Core commerce MVP:** C1–C5, P1, P3, P4, P5, P8, K1–K6, O1, O2, O6, O7, M1–M3, I1–I4, A1, A3, A4, S1, E1, E3, X1, X2.
- **Post-purchase:** O3–O5, O9, K7, E2.
- **Merchandising:** C2, C6–C8, P2, P6, P7, P9, E8.
- **Scale/ops:** A5, E4, E5, E11, E12, S2, S3.
