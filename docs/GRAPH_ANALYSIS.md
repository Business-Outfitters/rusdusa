# Graph Analysis: Medusa, Saleor, Sylius

Knowledge-graph extraction run used to map the three reference backends.
Built: 2026-12-03. Tool: graphify 0.9.95 on Python 3.13.11.

This document records what was extracted, how, what it showed, and what it cannot answer.

---

## 1. Run mode

- **Code-only AST extraction** (`graphify extract --code-only`). No LLM, no API key, **0 tokens**.
- No `GEMINI_API_KEY`, `GOOGLE_API_KEY`, `OPENAI_API_KEY`, or `ANTHROPIC_API_KEY` was present.
- Consequence: Markdown/MDX docs, PDFs, and images were **not** indexed. These graphs describe code structure only.
- Node provenance: **EXTRACTED** = direct AST evidence; **INFERRED** = resolver heuristic (not LLM reasoning in this mode). Merged graph: 94% EXTRACTED / 6% INFERRED, average confidence 0.91.

Corpus gate: all three repos exceed the 500-file / 2M-word threshold. They were built as three separate corpora plus one merged graph rather than narrowed to subfolders.

### Corpus size (tracked files)

| Repo | Tracked files | Dominant extensions |
|---|---:|---|
| Medusa (`rusdusa-legacy/`) | 25,582 | `.ts` 8,405 · `.tsx` 3,354 · `.json` 8,733 · `.yaml` 1,670 · `.mdx` 1,079 · `.md` 513 |
| Saleor (`saleor/`) | 4,731 | `.py` 4,385 · `.yaml` 143 · `.md` 32 |
| Sylius (`Sylius/`) | 12,054 | `.php` 4,966 · `.yml` 2,439 · `.twig` 1,624 · `.feature` 856 · `.md` 90 |

---

## 2. Exclusions

The first pass was materially polluted. Both graphs were rebuilt with excludes.

### Medusa

Patterns:

- `www/apps/api-reference/specs/**` — OpenAPI YAML schemas (data, not code). This alone produced 72,709 of 147,213 nodes.
- `.yarn/**` — vendored Yarn 4 bundle (3,946 nodes).
- `www/utils/generated/**` — generated docs artifacts.

Effect: **147,213 → 70,121 nodes** (pruned 77,092 nodes from 3,769 files).

### Sylius

Pattern:

- `**/translations/**` — YAML translation catalogs. Their keys dominated the graph; top “god nodes” were `ui`, `abandoned`, `accept`.

Effect: **143,767 → 57,270 nodes** (pruned 86,497 nodes from 2,269 files).

Saleor needed no exclusions.

---

## 3. Outputs

| Graph | Nodes | Edges | Communities | Commit | Directory |
|---|---:|---:|---:|---|---|
| Merged | 170,706 | 445,552 | 5,434 | — | `graphify-out/` (workspace root) |
| Medusa | 70,121 | 175,665 | 2,054 | `6791517b` | `rusdusa-legacy/graphify-out/` |
| Saleor | 43,322 | 151,928 | 1,859 | `db4d503f` | `saleor/graphify-out/` |
| Sylius | 57,270 | 117,959 | 2,431 | `7a0a593e` | `Sylius/graphify-out/` |

Each directory contains:

- `graph.json` — raw graph (90.7 MB / 70.9 MB / 73.7 MB / 265 MB merged)
- `GRAPH_REPORT.md` — audit report (god nodes, communities, suggested questions)
- `graph.html` — interactive view; aggregated to community level because every graph exceeds 5,000 nodes
- `.graphify_labels.json` — curated + hub-filled community names
- `cache/`, `manifest.json`, `2026-12-03/` backup — for incremental `--update`

The merged HTML needed `GRAPHIFY_VIZ_NODE_LIMIT=6000` because its aggregated view is 5,434 nodes.

> The merged graph was built when the Medusa checkout lived at `rusdusa/`. Its nodes carry `repo: "rusdusa"` and source paths relative to that root. The per-project graph moved to `rusdusa-legacy/graphify-out/` with the repo rename; the merged graph was not rebuilt.

---

## 4. Community labeling

For each graph, the top communities were named from their hub nodes and source paths (16–26 per graph). All remaining communities were filled deterministically by their hub node (`label_communities_by_hub`) during `cluster-only`.

This keeps navigation useful without an LLM. Re-label with `graphify label` if a backend is configured.

---

## 5. God nodes

Most-connected nodes; they identify each system’s true center of gravity.

### Merged

1. `get_graphql_content()` — 7,806
2. `ResolveInfo` — 1,483
3. `WebhookEventAsyncType` — 1,389
4. `Context` — 1,307
5. `to_global_id_or_none()` — 1,245
6. `get_plugins_manager()` — 1,211
7. `MedusaError` — 991
8. `Modules` — 958
9. `HttpTypes` — 954
10. `StepResponse` — 939

### Medusa

`Context` 1,307 · `MedusaError` 991 · `Modules` 958 · `HttpTypes` 954 · `StepResponse` 939 · `WorkflowResponse` 664 · `react-i18next` 659 · `Heading()` 597 · `createStep()` 568 · `transform()` 566

Interpretation: the center is the module/workflow contract (`Context`, `Modules`, `StepResponse`, `createStep`, `transform`), plus a universal error type. The design-system nodes (`Heading`, `react-i18next`) are UI coupling, not commerce logic.

### Saleor

`get_graphql_content()` 7,806 · `ResolveInfo` 1,483 · `WebhookEventAsyncType` 1,389 · `to_global_id_or_none()` 1,245 · `get_plugins_manager()` 1,211 · `Order` 865 · `fetch_checkout_lines()` 864 · `assert_no_permission()` 847 · `fetch_checkout_info()` 799 · `User` 603

Interpretation: the center is the GraphQL execution layer (test helper, resolver info, global IDs) and the checkout/order pricing path. The test helper dominates because every GraphQL test calls it.

### Sylius

`ChannelInterface` 931 · `OrderInterface` 901 · `ProductInterface` 653 · `ProductVariantInterface` 447 · `SharedStorageInterface` 412 · `CustomerInterface` 332 · `SectionProviderInterface` 306 · `OrderRepositoryInterface` 302 · `TaxonInterface` 266 · `StateMachineInterface` 263

Interpretation: the center is the domain model interfaces, not a framework class. `ChannelInterface` is the cross-cutting scope; `StateMachineInterface` confirms the lifecycle-first design.

---

## 6. Surprising connections

### Saleor (INFERRED `uses` edges)

- `ExternalNotificationTriggerInput` → `JSONString` — `graphql/notifications/mutations/external_notification_trigger.py` → `graphql/core/fields.py`
- `filter_sale_type()` → `PromotionRule` — `graphql/discount/filters.py` → `discount/models.py`
- `test_plugin_dont_change_default_help_text_config_value()` → `AdminEmailPlugin` — `plugins/admin_email/tests/test_plugin.py` → `plugins/admin_email/plugin.py`
- `WebhookURLField` → `AppURLValidator` — `webhook/models.py` → `app/validators.py`
- `filter_where_has_invoices()` → `Invoice` — `graphql/order/filters.py` → `invoice/models.py`

### Sylius (EXTRACTED)

- `{closure#1}()` → `ShippingMethodInterface` — `tests/Functional/Repository/ShippingMethodRepositoryTest.php` → `src/Sylius/Component/Core/Model/ShippingMethodInterface.php`
- `{closure#1}()` → `CatalogPromotionInterface` — `tests/Functional/EligibleCatalogPromotionsProcessorTest.php` → `src/Sylius/Component/Core/Model/CatalogPromotionInterface.php`
- `{closure#1}()` → `OrderItemInterface` — `tests/Functional/CartCollectorTest.php` → `src/Sylius/Component/Core/Model/OrderItemInterface.php`
- `PaymentRequestRepositoryTest` → `PaymentMethodInterface` — `tests/Functional/Repository/PaymentRequestRepositoryTest.php` → `src/Sylius/Component/Core/Model/PaymentMethodInterface.php`
- `{closure#1}()` → `Kernel` — `public/index.php` → `src/Kernel.php`

### Medusa

Top “surprises” are `package.json` dependency declarations (`ioredis@^6.0.0` → `ioredis`, `eslint@^10.13.0` → `eslint`). These are graph artifacts from indexing package manifests, not architectural findings.

---

## 7. Traced questions

### 7.1 Why does Saleor’s `get_graphql_content()` bridge every test community?

**Verdict: universal test-response unwrapper; not architectural coupling.**

- Node: `saleor/saleor/graphql/tests/utils.py` L10. It does `json.loads(response.content.decode())` and asserts no `errors`.
- 7,806 edges: 7,106 `calls`, 698 `imports`; 7,703 EXTRACTED / 103 INFERRED.
- Neighbour communities: GraphQL Query Tests 1,081 · Test Utilities & Meta Queries 484 · Test Framework & Scalars 418 · Checkout GraphQL Tests 411 · Product Variant Models & Tests 320 · Checkout Models & Completion 280.
- BFS depth 2 reached 12,424 nodes — a degree-7,806 star, not a sparse bridge.

### 7.2 Are the 103 INFERRED edges on it correct?

**Verdict: yes in the sampled cases; the label reflects unresolved relative imports, not doubtful relations.**

- All 103 are `calls`, score 0.85, all from `saleor/tests/e2e/**`.
- Cause: `from ...utils import get_graphql_content` — relative import the AST resolver could not pin.
- Verified: `account_address_delete.py` L29 calls it (edge points L30); `test_staff_login_customers_only_mode.py` L71/L76 call it (edge points at the function definition L28).

### 7.3 Why does Sylius’s `ChannelInterface` connect everything?

**Verdict: central domain interface injected across fixtures, tests, and Behat contexts. Expected.**

- Core node `src/Sylius/Component/Core/Model/ChannelInterface.php`: 931 edges — 534 `references`, 359 `imports`, all EXTRACTED.
- Declared as `extends BaseChannelInterface, CurrenciesAwareInterface, LocalesAwareInterface`.
- Neighbours: Channel & Admin UI Contexts 180 · PHPUnit & Symfony Test Base 74 · Behat API Resource Helpers 42 · Product & Variant Contexts 35 · Behat Context Infrastructure 34 · Channel & Locale Contexts 29.
- Caveat: 69 nodes carry the label `ChannelInterface` (namespace/import variants); only the Core one is the hub.

### 7.4 Should Sylius’s “API Platform Section Filters” community be split?

**Verdict: no code split justified; it is a cross-cutting framework layer.**

- 770 members, 2,099 internal vs 1,232 external edges, cohesion 0.0071.
- Composition: 680 under `src/Sylius/Bundle`, 18 `Component`, 72 with no source file; 221 are `*Extension.php` / `*Filter.php`.
- Held together by shared ApiPlatform imports (`QueryBuilder`, `QueryNameGeneratorInterface`), not mutual references.

If navigation is the goal, split the *view* by bundle (Order, Product, Customer…); the low cohesion is the expected signature of an extension layer.

### 7.5 Why does Medusa’s `MedusaError` bridge errors, workflows, HTTP, and loaders?

**Verdict: by design — it is the project-wide error constructor.**

- 991 edges: 578 `calls`, 407 `imports`, all EXTRACTED.
- Neighbours: HTTP Request Framework 132 · Errors & BigNumber Math 114 · Module SDK Decorators 71 · Workflow Data & Order DTOs 49 · Framework Core & Modules 45 · Workflow SDK Composer 32 · loyalty types 29 · AuthModuleService 27.
- Source comment: “Standardized error to be used across Medusa project.”

### 7.6 Merged graph: `main()` → `random_data.py` → `isObject`

**Verdict: artifact, dismissed.** 40+ distinct `main()` nodes across the three repos and **0 cross-repo edges**; the report’s question generator joined same-label nodes. The merged graph is a co-location/navigation artifact, not a cross-language dependency graph.

---

## 8. Caveats

- **Code-only.** Documentation is not indexed. Counts of tracked docs: Medusa 1,079 `.mdx` + 513 `.md`; Saleor 32 `.md`; Sylius 90 `.md`. Architectural intent in docs is not represented.
- **Snapshot.** Graphs reflect the commits above (2026-12-03). Code may have changed since.
- **Duplicate labels are expected.** The same short label can appear in multiple namespaces/files; the report’s hub is the highest-degree instance, not the only one.
- **Manifest noise.** Medusa’s graph indexes `package.json`, producing dependency-declaration edges that surface as “surprising connections”.
- **Merged graph has 0 cross-repo edges.** Every community is single-repo. Do not use it to infer cross-language calls or shared types.
- **INFERRED ≠ LLM in this mode.** With `--code-only`, INFERRED edges come from resolver heuristics (e.g., unresolved relative imports).
- **HTML is aggregated.** All four HTML files show community-level aggregation (>5,000 nodes); node-level detail is in `graph.json`.
- **Working-tree footprint.** `graphify-out/` is not gitignored in the three reference repos. The workspace root is not a git repository.

---

## 9. How to use and refresh

Query a project graph:

```bash
graphify query "how does checkout become an order?" \
  --graph E:/Workspace/rusdusa/saleor/graphify-out/graph.json

graphify explain "MedusaError" \
  --graph E:/Workspace/rusdusa/rusdusa-legacy/graphify-out/graph.json

graphify path "Order" "Checkout" \
  --graph E:/Workspace/rusdusa/Sylius/graphify-out/graph.json
```

Re-extract changed code (no LLM):

```bash
graphify update E:/Workspace/rusdusa/saleor
graphify cluster-only E:/Workspace/rusdusa/saleor
```

Full rebuild with the same excludes:

```bash
graphify extract rusdusa-legacy --code-only --force \
  --exclude 'www/apps/api-reference/specs/**' \
  --exclude '.yarn/**' \
  --exclude 'www/utils/generated/**'

graphify extract saleor --code-only --force

graphify extract Sylius --code-only --force \
  --exclude '**/translations/**'

graphify merge-graphs \
  rusdusa-legacy/graphify-out/graph.json \
  saleor/graphify-out/graph.json \
  Sylius/graphify-out/graph.json \
  --out graphify-out/graph.json
```

`--exclude` patterns persist in `graphify-out/.graphify_build.json`; pass them again on a fresh checkout.

The graph is a navigation aid. For any decision that matters, read the source at the cited path.
