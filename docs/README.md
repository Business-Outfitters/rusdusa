# Research Docs

Reference material for the Rust-native commerce backend. Source snapshots analyzed on 2026-12-03; docs written 2026-12-10.

| Document | Contents |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | How Medusa, Saleor, and Sylius are structured; request/checkout/order lifecycles; cross-cutting comparison; invariants and proposed crate map for the Rust port |
| [FEATURE_MATRIX.md](FEATURE_MATRIX.md) | Feature-by-feature comparison with mechanisms and a `Port?` checkbox column; row IDs for scope decisions |
| [GRAPH_ANALYSIS.md](GRAPH_ANALYSIS.md) | Graphify run metadata, corpus stats, exclusions, god nodes, traced questions, caveats, and refresh commands |
| [../HANDOFF.md](../HANDOFF.md) | Session handoff: current state, decisions pending, next steps |

## Source snapshots

| System | Local path | Commit |
|---|---|---|
| Medusa (legacy TypeScript monorepo) | `E:/Workspace/rusdusa/rusdusa-legacy/` | `6791517b` |
| Saleor (Django / GraphQL) | `E:/Workspace/rusdusa/saleor/` | `db4d503f` |
| Sylius (Symfony / PHP) | `E:/Workspace/rusdusa/Sylius/` | `7a0a593e` |

Graph outputs:

| Graph | Path |
|---|---|
| Merged | `E:/Workspace/rusdusa/graphify-out/` |
| Medusa | `E:/Workspace/rusdusa/rusdusa-legacy/graphify-out/` |
| Saleor | `E:/Workspace/rusdusa/saleor/graphify-out/` |
| Sylius | `E:/Workspace/rusdusa/Sylius/graphify-out/` |

## How to use this material

1. Read `ARCHITECTURE.md` for the mental models and the four invariants.
2. Tick the features you want in `FEATURE_MATRIX.md`; cite row IDs (C1, P4, K6, …).
3. Use the graphs for navigation, not as authority; read the cited source before deciding.
4. Keep `HANDOFF.md` current when scope or stack decisions land.
