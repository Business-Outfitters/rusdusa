# Reference Architecture: Medusa, Saleor, Sylius

Research baseline for the Rust-native commerce backend in this repository.
Captured: 2026-12-10.

All source paths below are relative to the workspace root `E:/Workspace/rusdusa/`.
Snapshots analyzed:

| System | Local path | Commit |
|---|---|---|
| Medusa (legacy TypeScript monorepo) | `rusdusa-legacy/` | `6791517b` |
| Saleor (Django / GraphQL) | `saleor/` | `db4d503f` |
| Sylius (Symfony / PHP) | `Sylius/` | `7a0a593e` |

Supporting evidence: the knowledge graphs and reports described in `GRAPH_ANALYSIS.md`.

---

## 0. Three archetypes

| | Medusa | Saleor | Sylius |
|---|---|---|---|
| Shape | Modular monolith, runtime-composed | Django monolith, API-only | Symfony framework + bundles |
| Language/runtime | TypeScript / Node.js | Python / Django + Celery | PHP / Symfony |
| Domain boundaries | Hard: module-owned schema + explicit links | Soft: one app per domain, one DB | Medium: `Component` (domain) vs `Bundle` (integration) |
| Mutation model | Workflow/saga with compensation | GraphQL mutation → domain functions | State-machine transition + processor chain |
| Public API | REST `/admin` + `/store` | GraphQL only | REST via API Platform (admin + shop) |
| Extension model | Modules, links, workflows, subscribers, providers | Apps (out-of-process) + plugins (legacy) | Bundles, service decoration, state machines, Twig hooks |

The three systems solve the same problem with different center-of-gravity choices:

- **Medusa puts composition in the runtime.** Commerce primitives are separate modules; behavior is assembled from workflows.
- **Saleor puts composition in the schema.** One database and one GraphQL schema; channels scope the data.
- **Sylius puts composition in configuration and state machines.** The domain is a set of PHP components wired by Symfony bundles.

---

## 1. Medusa (`rusdusa-legacy/`)

### 1.1 Mental model

An application is an assembly of isolated commerce modules. Every mutation goes through a workflow (a saga) with compensation; API routes are thin adapters. This is stated explicitly in `rusdusa-legacy/AGENTS.md`:

> Commerce features live in modules (`packages/modules/*`), resolved from the container with `Modules.<NAME>`… Mutations go through workflows, not direct service calls from routes, so they get rollback (compensation) and hooks.

### 1.2 Code layout

| Path | Role |
|---|---|
| `packages/core/framework` | Runtime: container, config, database, HTTP, jobs, links, subscribers, workflows |
| `packages/core/utils` | DML (`model.define`), module definitions, `defineLink`, decorators, shared utilities |
| `packages/core/types` | Cross-package TypeScript contracts (HTTP types, module interfaces, DTOs) |
| `packages/core/modules-sdk` | Module loading, registration, migrations |
| `packages/core/workflows-sdk` | `createStep`, `createWorkflow`, hooks, `StepResponse`, `WorkflowResponse` |
| `packages/core/core-flows` | Prebuilt commerce workflows, grouped by domain (cart, order, payment, inventory, …) |
| `packages/core/orchestration` | Workflow transaction engine |
| `packages/core/query` | Cross-module graph query layer over links |
| `packages/core/js-sdk` | Storefront/admin JavaScript client |
| `packages/modules/*` | ~30 modules: cart, product, pricing, inventory, payment, promotion, order, tax, fulfillment, sales_channel, customer, auth, notification, stock_location, region, store, currency, file, search, locking, translation, rbac, audit, … |
| `packages/modules/providers/*` | Provider implementations: Stripe, Adyen, SendGrid, S3, GitHub/Google/OIDC auth, Postgres search/locking, Redis cache/event-bus |
| `packages/medusa` | Server: loaders, file-based API routes, subscribers, jobs, commands |
| `packages/admin` | Admin dashboard (React) and admin SDK |
| `integration-tests` | Cross-module HTTP/workflow tests |

### 1.3 Module system

A module is a DML schema plus a service.

- Schema: `packages/modules/product/src/models/product.ts` uses `model.define("Product", { id: model.id({ prefix: "prod" }).primaryKey(), title: model.text().searchable().translatable(), ... })`.
- Service: `packages/modules/product/src/services/product-module-service.ts` extends `MedusaService` and uses `@InjectManager`, `@InjectTransactionManager`, `@EmitEvents`, `@MedusaContext`.
- Isolation: modules own their tables and migrations. Cross-module relationships are explicit links, not shared ORM relations.
- Links: `packages/core/utils/src/modules-sdk/define-link.ts` declares a relationship between two modules; the `link-modules` module materializes a join table and joiner config.
- Cross-module reads: the `query` module traverses links (`query.graph()`), so a module never imports another module's ORM models.

Module registry: `packages/core/utils/src/modules-sdk/definition.ts` (`Modules`, `MODULE_PACKAGE_NAMES`).

### 1.4 Workflow engine

`packages/core/workflows-sdk/src/utils/composer/create-workflow.ts` builds a workflow from steps. Steps return `StepResponse`; failures trigger the step's compensation. Workflows support hooks (`createHook`), conditional branches (`when`), parallel branches (`parallelize`), and a durable engine (in-memory or Redis).

Canonical example: `packages/core/core-flows/src/cart/workflows/complete-cart.ts`.

Order of operations:

1. `acquireLockStep({ key: cart_id })`
2. Parallel read of the `order_cart` link and the cart snapshot
3. Validate items, payments, shipping, tax country
4. `compensatePaymentIfNeededStep` (refund/cancel if a prior attempt captured)
5. `validate` hook
6. `when("create-order")` → reserve inventory, authorize payment, create order + lines, create links
7. `beforePaymentAuthorization`, `orderCreated` hooks
8. Events emitted after commit

The docstring is explicit about the invariants:

- Idempotent by `cart_id`; repeated completion returns the same order.
- Order is created **before** payment authorization to minimize the rollback window.
- On failure, compensation cancels an authorized payment or refunds a captured one, unless another completion already placed an order.
- Hooks must not mutate the cart: the order is built from the snapshot taken at the start.

### 1.5 Runtime and bootstrap

`packages/medusa/src/loaders/index.ts` loads, in order: config → Postgres connection → feature flags → `MedusaAppLoader` (modules) → links → workflows → subscribers → jobs → Express → admin → API.

`workerMode` (`shared` / `worker`) decides whether background processors load in the same process as HTTP.

The DI container is awilix-based; services are resolved by name (`Modules.PRODUCT`, `ContainerRegistrationKeys.*`).

### 1.6 API, admin, data, events

- REST surface: `packages/medusa/src/api/admin/*` and `packages/medusa/src/api/store/*`; file-based routes, Zod validation, middlewares in `packages/medusa/src/api/middlewares.ts`.
- Inbound payment webhooks: `packages/medusa/src/api/hooks/payment/[provider]`; `packages/medusa/src/subscribers/payment-webhook.ts`.
- Admin: React dashboard in `packages/admin/dashboard`; widgets and routes are file-based.
- Data: MikroORM per module; DML defines entities, relations, indexes, and migrations.
- Events: local/Redis event bus; subscribers in `packages/medusa/src/subscribers`; workflow events are emitted as part of steps.
- Search: `search` module with a Postgres provider; the `index` module is deprecated in favor of `query.graph()`.

### 1.7 Strengths and limits

Strengths:

- Clean module ownership and explicit link tables.
- First-class compensation, idempotency, locks, and hooks.
- Widest post-purchase surface of the three: returns, claims, exchanges, order edits, draft orders, fulfillment sets, stock locations, RBAC, audit.
- Provider abstractions for payment, fulfillment, file, auth, notification, search, locking, caching.

Limits:

- Heavy runtime indirection: DI container, dynamic module loading, decorators, proxied services.
- Dynamic typing at module boundaries; contracts exist in `packages/core/types` but are not enforced at runtime.
- No first-class outbound webhook module (subscribers/event bus instead).
- No gift cards, invoices, CMS pages/menus/SEO, product reviews.
- Workflows are code + runtime orchestration, not a static state machine.

---

## 2. Saleor (`saleor/`)

### 2.1 Mental model

One Django project, one database, one GraphQL schema. Domain apps sit side by side; GraphQL resolvers project domain models. Channels scope almost every query. Deployment assumes many identical pods against shared Postgres and Redis.

### 2.2 Code layout

`saleor/settings.py` registers 38 apps, 27 of them `saleor.*` domain apps:

`account`, `app`, `attribute`, `channel`, `checkout`, `core`, `csv`, `discount`, `giftcard`, `graphql`, `invoice`, `menu`, `order`, `page`, `payment`, `permission`, `plugins`, `product`, `seo`, `shipping`, `site`, `tax`, `thumbnail`, `translations`, `warehouse`, `webhook`, `schedulers`.

Per-domain GraphQL code lives under `saleor/graphql/<domain>/`:

```
schema.py      # Query/Mutation mixins for this domain
types.py       # graphene object types + resolvers
mutations/     # one file per mutation
filters/       # filter inputs and querysets
sorters.py
dataloaders/   # batch loaders
tests/
```

### 2.3 Schema composition

`saleor/graphql/api.py` composes the schema by multiple inheritance:

```python
class Query(AccountQueries, AppQueries, AttributeQueries, ChannelQueries, CheckoutQueries, ...):
    pass

class Mutation(AccountMutations, AppMutations, ..., WebhookMutations):
    pass
```

Each domain's `schema.py` contributes a `*Queries` / `*Mutations` class. The printed schema is `saleor/graphql/schema.graphql`.

### 2.4 Request context and dataloaders

`saleor/graphql/context.py` creates a per-request context:

- attaches `request.dataloaders = {}`
- resolves the app/user from the token
- sets `allow_replica` for read-replica routing
- clears dataloaders after the request to avoid cross-request leakage

Dataloaders are the N+1 defense. `saleor/graphql/product/dataloaders/__init__.py` exports 30+ loaders, e.g. `ProductByIdLoader`, `ProductVariantsByProductIdAndChannel`, `VariantChannelListingByVariantIdAndChannelIdLoader`, `ThumbnailByProductMediaIdSizeAndFormatLoader`.

### 2.5 Checkout → order

- `saleor/checkout/fetch.py` builds `CheckoutInfo` / `CheckoutLineInfo`.
- `saleor/checkout/calculations.py` recomputes prices, discounts, tax, and payment statuses.
- `saleor/checkout/complete_checkout.py` runs completion transactionally: lock the checkout, validate stock/payment, create `Order` + `OrderLine`s from the checkout snapshot, create payment transactions, consume vouchers, emit `order_created`.
- `saleor/checkout/lock_objects.py` uses `select_for_update`.
- Async work is scheduled with `on_commit` so a Celery task cannot run before the row is committed.

Order history is an explicit event log: `saleor/order/models.py` + `saleor/order/events.py` (`OrderEvent`), with actions in `saleor/order/actions.py`.

### 2.6 Extensibility

Two mechanisms:

1. **Apps** (modern, out-of-process): `saleor/app/models.py` (`App`, `AppToken`, `AppExtension`, `AppProblem`), webhook subscriptions in `saleor/webhook/`, sync and async event types in `saleor/webhook/event_types.py`.
2. **Plugins** (legacy, in-process): `saleor/plugins/manager.py` aggregates plugin methods for tax, payment gateways, email, and external access tokens. Plugin configuration is stored in the DB (`PluginConfiguration`).

Apps can mount dashboard extensions (`AppExtension.mount/target`), receive webhooks, and implement payment/tax gateways. They cannot extend the GraphQL schema.

### 2.7 Concurrency and deployment contract

`saleor/AGENTS.md` defines the contract:

- Many identical Kubernetes pods (web + Celery workers) against shared Postgres (with read replicas) and shared Redis/Valkey.
- No in-process state as source of truth; the next request may hit another pod.
- Assume every operation runs concurrently with itself; use atomic DB operations (`F()`, `update_or_create`, `select_for_update`).
- Never block a request/worker thread; bounded retries only.
- Schedule background work after commit (`on_commit` / `call_event`).
- Protect the database: avoid N+1 and per-row writes; keep `select_for_update` transactions short.
- Make tasks idempotent.
- Multi-tenancy: resolve `Site.objects.get_current()` (or the `get_site_promise` dataloader); never rely on `settings.SITE_ID`.

### 2.8 Strengths and limits

Strengths:

- Strong typing at the edge and a single schema.
- Channel scoping is pervasive and consistent.
- Dataloader discipline is built into the request context.
- Explicit order event log.
- First-class webhooks/apps, gift cards, invoices, pages/menus/SEO, typed attributes, customer types, multi-site.

Limits:

- Large GraphQL layer over a Django monolith; schema composition is inheritance-based.
- Plugin system is in-process and legacy.
- Boundary leak: `saleor/checkout/complete_checkout.py` imports `..graphql.checkout.utils` for error formatting — domain depends on the API layer.
- No claims/exchanges, no backorder flag, no generic saga, idempotency key only on `transactionInitialize`.

---

## 3. Sylius (`Sylius/`)

### 3.1 Mental model

Domain components are framework-agnostic PHP; Symfony bundles wire them into the framework. The order lifecycle is a set of state machines, and the order total is recomputed by a processor chain on every transition. CRUD, grids, forms, and routing are generated from resource configuration.

### 3.2 Code layout

Two layers:

| Layer | Path | Role |
|---|---|---|
| Domain | `src/Sylius/Component/*` | Addressing, Attribute, Channel, Core, Currency, Customer, Inventory, Locale, Order, Payment, Product, Promotion, Review, Shipping, Taxation, Taxonomy, User |
| Integration | `src/Sylius/Bundle/*` | 20+ bundles: CoreBundle, ApiBundle, AdminBundle, ShopBundle, PayumBundle, UiBundle, … |

External framework packages (from `composer.json`):

`sylius/resource`, `sylius/resource-bundle`, `sylius/grid`, `sylius/grid-bundle`, `sylius/mailer`, `sylius/mailer-bundle`, `sylius/registry`, `sylius/theme-bundle`, `sylius/twig-hooks`, `api-platform/*`, Doctrine ORM, `lexik/jwt-authentication-bundle`.

### 3.3 Resource and grid engine

- Resources are configured per entity (classes, repositories, forms, controllers, routing). The resource bundle generates CRUD and routing from that config.
- API resources are API Platform metadata XML: `src/Sylius/Bundle/ApiBundle/Resources/config/api_platform/resources/{admin,shop}/*.xml`.
  Example: `admin/Product.xml` declares `GET /admin/products` with normalization groups and search/channel/order filters.
- Admin grids: `src/Sylius/Bundle/AdminBundle/Resources/config/grids/*.yml` (filters, sorting, actions, bulk actions).
- Admin/shop UI: Twig templates + Twig hooks + theme bundle.

### 3.4 Order lifecycle

State machines are configured under `src/Sylius/Bundle/CoreBundle/Resources/config/app/winzou_state_machine/`:

`sylius_order.yml`, `sylius_order_checkout.yml`, `sylius_order_payment.yml`, `sylius_order_shipping.yml`, `sylius_payment.yml`, `sylius_shipment.yml`, `sylius_product_review.yml`.

Checkout graph (`sylius_order_checkout.yml`):

```
cart → addressed → shipping_selected | shipping_skipped → payment_selected | payment_skipped → completed
```

Transitions: `address`, `select_shipping`, `skip_shipping`, `select_payment`, `skip_payment`, `complete`.

Callbacks:

- `after` on address/shipping/payment transitions calls `@sylius.order_processing.order_processor.process`.
- `complete` cascades into the `sylius_order` graph's `create` transition.
- `complete` also saves the completion date, resolves payment/shipping states, and assigns customer IP.

Order recalculation is a chain: `src/Sylius/Component/Order/Processor/CompositeOrderProcessor.php` runs `OrderProcessorInterface` implementations. Core processors in `src/Sylius/Component/Core/OrderProcessing/`:

`OrderPaymentProcessor`, `OrderPromotionProcessor`, `OrderTaxesProcessor`, `OrderShipmentProcessor`, `ShippingChargesProcessor`, `OrderPricesRecalculator`, `OrderAdjustmentsClearer`, `OrderItemUnitAdjustmentsPreloader`.

So: the state machine says *where* the order is; the processor chain says *what it costs*.

### 3.5 API, admin, testing

- API: API Platform resources for admin and shop, JWT authentication (`lexik/jwt-authentication-bundle`), serialization groups, filters, pagination.
- Admin: Twig + grids; dashboard; resource CRUD; bulk actions; menu builder.
- Shop: Twig + theme bundle; checkout state machine drives the flow.
- Tests: PHPUnit functional/API (`tests/Functional`, `tests/Api`) + Behat (`src/Sylius/Behat/Context`, `features/`).
- Fixtures: `sylius/fixtures-bundle` + `src/Sylius/Bundle/CoreBundle/Fixture/*` (Faker-based).

### 3.6 Strengths and limits

Strengths:

- Explicit lifecycle modeling via state machines.
- Deterministic recalculation pipeline (processor chain).
- Domain components independent of the web framework.
- Deep promotion engine (RuleChecker/ActionApplicator chains, catalog promotions, coupons, customer groups).
- Strong BDD/testing culture.

Limits:

- Config-heavy: YAML/XML wiring, resource metadata, service decoration.
- Runtime magic: DI container, resource metadata, state-machine callbacks spread across config and services.
- Narrow post-purchase scope in CE: no returns/claims/exchanges, gift cards, invoices, draft orders, stock locations, or search engine.
- No generic idempotency keys; no saga/orchestration layer.

---

## 4. Cross-cutting comparison

| Dimension | Medusa | Saleor | Sylius |
|---|---|---|---|
| Domain boundaries | Hard, module-owned schema | Soft, app-per-domain, one DB | Medium, Component vs Bundle |
| Data ownership | One schema per module + link tables | One Django DB, ORM relations | Doctrine entities + associations |
| Cross-domain reads | `query` graph over links | ORM joins + dataloaders | Doctrine associations |
| Mutation model | Workflow/saga + compensation | GraphQL mutation → domain functions | State-machine transition + processors |
| Checkout → order | `completeCartWorkflow` | `complete_checkout` transaction | Checkout SM `complete` → order SM `create` |
| Concurrency | Locks + idempotent workflows | Explicit pod-safe DB contract | Request-scoped Doctrine |
| Async | Event bus + durable workflow engine | Celery + `on_commit` | Symfony EventDispatcher |
| Extension | Modules/links/workflows/subscribers/providers | Apps/webhooks + legacy plugins | Bundles/decoration/SM callbacks/Twig hooks |
| Multi-channel | `sales_channel` module | `Channel` pervasive | `Channel` + channel pricing |
| Admin | React dashboard in repo | Separate dashboard + AppExtensions | Twig admin + grids |
| Testing | Integration tests + module tests | Pytest + GraphQL API tests | PHPUnit + Behat |

---

## 5. Invariants for the Rust port

The three systems converge on four invariants worth encoding structurally.

### 5.1 Checkout is a priced state object; order creation is a transactional snapshot

All three rebuild prices before completion and copy the cart/checkout into immutable order lines. Model `Cart`/`Checkout` and `Order` as separate aggregates. `complete()` takes a row lock, validates, writes the order + lines + links + outbox event in one transaction.

### 5.2 Lifecycle is a state machine

Sylius makes it explicit; Medusa encodes it in workflows; Saleor in status fields + events. In Rust: enums with exhaustive transition functions, persisted state, and side effects in explicit handlers — not stringly-typed status columns and not callbacks hidden in config.

### 5.3 Modules own their data

Medusa's link tables are the cleanest model: no cross-module foreign keys; explicit join tables; cross-module reads through a query layer. This maps to separate crates + Postgres schemas.

### 5.4 Every mutation needs idempotency and compensation

`completeCartWorkflow` is the reference: lock by aggregate id, idempotency key, ordered steps, compensating actions, events emitted after commit.

### 5.5 What to copy and what to avoid

Copy:

- Medusa: module ownership, link tables, saga compensation, hooks, idempotency, provider traits.
- Saleor: channel scoping, dataloader discipline, explicit order event log, transactional completion, pod-safe DB rules.
- Sylius: explicit state machines, deterministic recalculation pipeline, domain components free of framework code.

Avoid:

- Runtime DI/container magic and dynamic module loading (use compile-time wiring).
- GraphQL-schema-by-inheritance and domain→API imports.
- YAML/XML-driven resource CRUD and callbacks scattered across config.
- Stringly-typed statuses.
- N+1 resolvers without a dataloader/batching layer.

### 5.6 Proposed crate map

```
crates/
  domain/{catalog,pricing,inventory,cart,checkout,order,payment,fulfillment,tax,promotion,customer,channel}
  app/            # use cases / sagas: complete_checkout, fulfill_order, capture_payment
  infra/{postgres,events,payments,tax,search}
  api/{http,graphql}   # thin: auth, validation, error mapping, dataloaders
  admin/          # separate binary or embedded SPA
```

Keep the boundaries; make them compile-time. The feature scope is tracked in `FEATURE_MATRIX.md`.
