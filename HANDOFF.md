# HANDOFF

Session handoff for the Rust-native commerce backend.
Last updated: 2026-12-10.

## 1. Context

Goal: build a Rust-native ecommerce backend in this repository (`E:/Workspace/rusdusa/rusdusa`).

Three reference implementations were studied to establish the architecture baseline:

| System | Local path | Commit | Role |
|---|---|---|---|
| Medusa (legacy) | `E:/Workspace/rusdusa/rusdusa-legacy/` | `6791517b` | TypeScript modular monolith; module + workflow architecture |
| Saleor | `E:/Workspace/rusdusa/saleor/` | `db4d503f` | Django/GraphQL monolith; channel-scoped API |
| Sylius | `E:/Workspace/rusdusa/Sylius/` | `7a0a593e` | Symfony framework; state machines + resource CRUD |

The old Medusa checkout was moved from `rusdusa/` to `rusdusa-legacy/`; `rusdusa/` is now the new Rust project.

## 2. Current repository state

- Path: `E:/Workspace/rusdusa/rusdusa`
- Branch: `dev.plan.2026.12.10.01`
- HEAD: `6791517b41` (the Medusa history)
- Working tree: all 25,582 tracked Medusa files are deleted (`D`); the tree has been reset for the Rust project. **Confirm before restoring or committing those deletions.**
- New files added this session: `docs/` and `HANDOFF.md` only. No Rust code yet.
- No commits were made this session.

## 3. Work completed

### 3.1 Knowledge graphs (2026-12-03)

Built with graphify 0.9.95, code-only AST, no LLM, 0 tokens.

| Graph | Nodes | Edges | Communities | Output |
|---|---:|---:|---:|---|
| Merged | 170,706 | 445,552 | 5,434 | `E:/Workspace/rusdusa/graphify-out/` |
| Medusa | 70,121 | 175,665 | 2,054 | `E:/Workspace/rusdusa/rusdusa-legacy/graphify-out/` |
| Saleor | 43,322 | 151,928 | 1,859 | `E:/Workspace/rusdusa/saleor/graphify-out/` |
| Sylius | 57,270 | 117,959 | 2,431 | `E:/Workspace/rusdusa/Sylius/graphify-out/` |

Each directory has `graph.json`, `GRAPH_REPORT.md`, `graph.html`, and `.graphify_labels.json`.

Exclusions were required to remove non-code noise:

- Medusa: `www/apps/api-reference/specs/**`, `.yarn/**`, `www/utils/generated/**` (147,213 → 70,121 nodes).
- Sylius: `**/translations/**` (143,767 → 57,270 nodes).
- Saleor: none.

### 3.2 Documentation (2026-12-10)

Written into this repo:

- `docs/ARCHITECTURE.md` — per-system deep dive, comparison, invariants, proposed crate map.
- `docs/FEATURE_MATRIX.md` — 70-row feature comparison with mechanisms and `Port?` checkboxes.
- `docs/GRAPH_ANALYSIS.md` — graph run details, god nodes, traced questions, caveats, refresh commands.
- `docs/README.md` — index and source snapshot table.

## 4. Key findings

### 4.1 Three archetypes

- **Medusa**: commerce primitives as isolated modules, composed at runtime by workflows with compensation. Hard data boundaries via link tables.
- **Saleor**: one Django database, one GraphQL schema, channels scope the data. Strong API typing and dataloader discipline; pod-safe concurrency contract.
- **Sylius**: framework-agnostic domain components wired by Symfony bundles. Lifecycle is explicit state machines; totals are recomputed by a processor chain.

### 4.2 Feature coverage

- **Medusa** is widest on post-purchase/ops: returns, claims, exchanges, order edits, draft orders, fulfillment sets, stock locations, RBAC, audit, workflows.
- **Saleor** is widest on catalog/content/integration: typed attributes, pages/menus/SEO, translations, gift cards, invoices, webhooks/apps, customer types, multi-site.
- **Sylius** is deepest on lifecycle modeling: winzou state machines, processor chain, promotion rule/action engine, catalog promotions, reviews, customer groups. Narrowest post-purchase scope in CE.

### 4.3 Invariants to encode in Rust

1. Checkout is a priced state object; order creation is a transactional snapshot.
2. Lifecycle is an explicit state machine (enums + exhaustive transitions), not string statuses.
3. Modules own their data; cross-module relationships are explicit link tables, not shared FKs.
4. Every mutation needs idempotency and compensation (lock by aggregate id, ordered steps, events after commit).

### 4.4 Traced questions

- Saleor `get_graphql_content()`: test-response unwrapper; 7,806 edges from tests, not production coupling.
- Its 103 INFERRED edges: unresolved relative imports in e2e tests; sampled calls are correct.
- Sylius `ChannelInterface`: central domain interface; expected hub. 69 same-label nodes is a graph artifact.
- Sylius “API Platform Section Filters”: cross-cutting framework layer; low cohesion (0.0071) is expected; no code split.
- Medusa `MedusaError`: project-wide error constructor; expected hub.
- Merged `main()` question: artifact; merged graph has **0 cross-repo edges**.

## 5. Decisions pending

1. **Feature scope** — tick `Port?` in `docs/FEATURE_MATRIX.md` and return row IDs.
2. **Stack setup** — user will provide the technical insight (runtime, DB, async, API, deployment).
3. **API protocol** — REST (Medusa/Sylius style) vs GraphQL (Saleor style) vs both.
4. **Workflow model** — saga/orchestrator (Medusa) vs state machines (Sylius) vs transactional use cases (Saleor).
5. **Tenancy** — single store + channels (Medusa), host-based sites + channels (Saleor), or channels only (Sylius CE).
6. **Data layer** — Postgres schema-per-module + link tables vs single schema with strict crate ownership.
7. **Async/eventing** — outbox + workers; whether a durable workflow engine is in scope.
8. **Admin surface** — embedded SPA, separate app, or API-only initially.
9. **Providers** — payments/tax/search/file/notification: trait-based ports + which first implementations.
10. **Auth** — staff RBAC, customer auth, API keys, OIDC.

## 6. Next steps

1. Review `docs/ARCHITECTURE.md` and `docs/FEATURE_MATRIX.md`.
2. Tick the desired features and send the row IDs.
3. Provide the stack/technical constraints.
4. Turn the selected scope into:
   - aggregate boundaries and invariants,
   - checkout/order/payment state machines,
   - Cargo workspace and crate map,
   - build order with vertical slices.
5. Only then start implementation. Define the checkout state machine and order snapshot semantics before writing domain code.

## 7. Using the graphs

```bash
# Broad context
graphify query "how does checkout become an order?" \
  --graph E:/Workspace/rusdusa/saleor/graphify-out/graph.json

# One node and its neighbours
graphify explain "MedusaError" \
  --graph E:/Workspace/rusdusa/rusdusa-legacy/graphify-out/graph.json

# Shortest path between concepts
graphify path "Order" "Checkout" \
  --graph E:/Workspace/rusdusa/Sylius/graphify-out/graph.json
```

Refresh after code changes:

```bash
graphify update E:/Workspace/rusdusa/saleor
graphify cluster-only E:/Workspace/rusdusa/saleor
```

See `docs/GRAPH_ANALYSIS.md` for full rebuild commands and caveats.

## 8. Caveats

- Graphs are code-only; Markdown/MDX docs were not indexed.
- Graphs are snapshots at the commits above (2026-12-03); code may have moved.
- The merged graph was built before the Medusa rename; its `repo` tag `rusdusa` refers to `rusdusa-legacy/`.
- Merged graph has no cross-repo edges; it is for co-location/navigation only.
- `graphify-out/` is not gitignored in the reference repos; the workspace root is not a git repo.
- INFERRED edges in code-only mode are resolver heuristics, not LLM reasoning.

## 9. Session notes

- No code changes; no commits.
- The 25,582 deletions in the working tree are the existing reset of the Medusa tree. Leave them untouched unless asked.
- New docs are untracked; commit them when the user asks.
