---
name: "Plugin Platform Context"
type: architecture-spine
purpose: build-substrate
altitude: feature
paradigm: source-backed contract map
scope: "Plugin authoring context, documentation and anti-drift checks"
status: final
created: "2026-07-19"
updated: "2026-07-19"
binds: ["plugin-authoring", "plugin-documentation", "plugin-ci"]
sources:
  - "packages/core/src/plugin-types.ts"
  - "packages/core/src/plugins/define-plugin.ts"
  - "packages/plugin-cli/src/manifest/schema.ts"
  - "packages/plugin-cli/tests/fixtures/minimal-plugin"
companions:
  - "_bmad-output/implementation-artifacts/spec-plugin-development-foundation.md"
---

# Architecture Spine — Plugin Platform Context

## Design Paradigm

**Source-backed contract map.** Docs index stable ownership and regression evidence; TypeScript/schema/fixtures remain the executable truth.

## Invariants & Rules

### AD-1 — One canonical map, no duplicate graph

- **Binds:** Plugin authoring docs and coding skill
- **Prevents:** Separate graph artifacts diverging from code
- **Rule:** `plugins/platform-map` names every contract owner and regression test; it does not reproduce a schema or type surface. CI verifies that the map renders, while contract changes update the map and owner evidence in the same review.

### AD-2 — Two authoring contracts

- **Binds:** CLI, runtime, docs, skill
- **Prevents:** Calling native `definePlugin()` for a sandboxed source file
- **Rule:** Sandboxed authors use manifest + bare `SandboxedPlugin`; native authors use descriptor factory + `createPlugin`/`definePlugin`.

### AD-3 — Identifier domains stay separate

- **Binds:** Sandboxed manifest and native runtime docs
- **Prevents:** Applying one regex to the other contract
- **Rule:** Registry slug follows `PLUGIN_SLUG_RE`; native runtime id follows `definePlugin()` validation. A locally generated sandboxed descriptor projects `id = slug`; registry installation may replace that value with an opaque runtime id.

### AD-4 — Documentation is a release gate

- **Binds:** CI and public docs
- **Prevents:** Broken MDX/navigation reaching users
- **Rule:** CI builds the docs workspace; contract behavior remains covered by owner tests, not prose parsing.

### AD-5 — Importable sandboxed packages declare their generated exports

- **Binds:** Sandboxed package authors, plugin CLI, and authoring docs
- **Prevents:** Treating a registry-only bundle as a package a site can import
- **Rule:** A sandboxed plugin intended for `astro.config.mjs` includes `package.json` with `.` → `dist/index.mjs` and `./sandbox` → `dist/plugin.mjs`; registry-only bundles are publishable but have no importable descriptor.

```mermaid
flowchart LR
	SM[Sandboxed: manifest + src/plugin.ts] --> CLI[plugin-cli build]
	CLI --> WD[wire manifest + descriptor]
	WD --> IP[plugins: core adapter]
	IP --> RUN[PluginContext]
	WD --> ISO[sandboxed: runner]
	ISO --> RUN
	NM[Native: descriptor factory] --> VITE[Vite virtual module]
	VITE --> CREATE[createPlugin + definePlugin]
	CREATE --> RUN
```

## Consistency Conventions

| Concern | Convention |
| --- | --- |
| Terminology | “Sandboxed” and “native” are public authoring formats; “standard” is internal descriptor/loading terminology only. |
| Data & formats | Do not conflate sandboxed `slug` and native `id`; link each to its validating owner. |
| State & cross-cutting | Update the map, relevant skill/docs, and owner test whenever an authoring contract changes. |

## Capability → Architecture Map

| Capability / Area | Lives in | Governed by |
| --- | --- | --- |
| Sandboxed authoring | plugin CLI manifest/schema, `PLUGIN_SLUG_RE`, and `SandboxedPlugin` | AD-2, AD-3 |
| Native authoring | core descriptor/runtime and `definePlugin` | AD-2, AD-3 |
| Context discoverability | Platform Map and creating-plugins skill | AD-1 |
| Documentation integrity | CI docs build | AD-4 |
| Sandboxed package distribution | `package.json` exports and CLI build | AD-5 |

## Deferred

- Legacy `emdash plugin` command migration: requires an explicit backwards-compatibility decision.
- Scaffold dependency-version policy: requires one version source rather than a documentation-only bump.
- External consumer fixture across Node and Cloudflare: requires dedicated CI budget and ownership.
- Scoped native IDs with plugin API routes: route dispatch needs an encoded-id design and regression coverage.
- Validation of `.` / `./sandbox` package exports: plugin CLI scaffolds the expected mappings but does not yet reject an incompatible hand-written package.
- Automated verification of external source-owner links in the map: docs build validates rendering but not mutable `main` URLs.
