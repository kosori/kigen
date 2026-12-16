# Node 26 baseline

We decided Node.js 26 becomes the minimum supported runtime, superseding ADR-0004's Node 24 baseline. `@types/node` tracks the 26 line, `engines.node` is `>=26.15.0`, and the tsdown target is `node26`. TypeScript remains pinned to exactly `7.0.2` until 7.1 stable ships; the exact pin (not `^`) is deliberate because rolldown-plugin-dts peer ranges reject future TS minors.

Considered Options: stay on Node 24 (Maintenance LTS) vs move to Node 26 (Active LTS). Stay on Node 24 forever vs deliberate, reviewed bumps. ADR-0004 rejected Node 26 as newer than the target baseline; that rationale expired once 26 became Active LTS.

Consequences: Node 24 users are no longer supported — this is a breaking change for template consumers. Biome 2.6.11 + Ultracite 8.3.2 move in lockstep (splitting the pair breaks `check`/`doctor`) and require Node `>=24.15.0`, which the 26 floor satisfies. The Ultracite 8.3 Markdown formatter is opted out in `biome.jsonc` for this refresh; enabling it is a separate, reviewed change. `es2024` lib/target is unchanged. No CI was added in this refresh.
