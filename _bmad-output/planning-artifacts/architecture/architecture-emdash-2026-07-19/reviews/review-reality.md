# Reality Review — Plugin Platform Context

Reviewed `ARCHITECTURE-SPINE.md` against the live working tree on 2026-07-19. This is read-only review evidence; the spine was not changed.

## Decision-by-decision result

| Decision | Result | Evidence |
| --- | --- | --- |
| AD-1 — one canonical map | Partially supported | `docs/src/content/docs/plugins/platform-map.mdx:106-115` is a source/test map and `skills/creating-plugins/SKILL.md:8` points to it. Its claim to name *every* owner/test is not met for the importable-package export contract; see findings 1–2. |
| AD-2 — two authoring contracts | Supported, with an ownership gap | `packages/core/src/plugin-types.ts:222-227` exposes the bare sandboxed shape; `packages/core/src/plugins/define-plugin.ts:65-83` rejects that shape in the native helper. `packages/core/src/astro/integration/virtual-modules.ts:265-287` selects adapter/default import for `standard` and named `createPlugin` for native. The named spine sources do not own the native descriptor-factory / `createPlugin` convention; see finding 3. |
| AD-3 — identifier domains | Behavior supported; spine owner incomplete | `packages/plugin-cli/src/manifest/schema.ts:298-305` consumes `PLUGIN_SLUG_RE`; its defining owner is `packages/plugin-types/src/index.ts`, not a spine source. `packages/core/src/plugins/define-plugin.ts:100-128` owns native-id validation, covered by `packages/core/tests/unit/plugins/define-plugin.test.ts:23-114` and `standard-format.test.ts:43-54`. |
| AD-4 — docs release gate | Supported | `.github/workflows/ci.yml:37-51` has a dedicated docs job that runs `pnpm --filter docs build`. The decision has no clear owner in the spine's `sources` field; see finding 2. |
| AD-5 — importable sandbox package exports | Rule is not enforced | The init template writes the two exports (`packages/plugin-cli/src/init/templates.ts:219-250`) and its unit test checks them (`packages/plugin-cli/tests/init-templates.test.ts:181-188`). The build pipeline only validates `name` and `version` (`packages/plugin-cli/src/build/pipeline.ts:196-233`) before emitting a descriptor whenever `package.json` exists (`packages/plugin-cli/src/build/api.ts:185-200`). See finding 4. |

## Findings

### Adversarial

1. **Location:** AD-1 / `docs/src/content/docs/plugins/platform-map.mdx:106-115`

   **Trigger condition:** The map says it links each public contract to source and tests, but its owner table has no row for the AD-5 `package.json` export contract.

   **Guard snippet:** Add a distinct row naming `packages/plugin-cli/src/init/templates.ts`, `packages/plugin-cli/src/build/pipeline.ts`, and the exact export/import regression test.

   **Potential consequence:** A change to package exports can ship while the purported canonical map still appears complete.

2. **Location:** Spine front matter `sources` and AD-3 through AD-5

   **Trigger condition:** The listed sources omit the actual slug owner (`packages/plugin-types/src/index.ts`), native loading owner (`packages/core/src/astro/integration/virtual-modules.ts`), package-export/template/build owners, and the CI workflow.

   **Guard snippet:** List every executable owner that the decision relies on, or link to the map row that does.

   **Potential consequence:** The spine cannot itself be used to trace a decision to its executable owner.

3. **Location:** AD-2 native clause

   **Trigger condition:** `definePlugin()` owns validation/normalisation, but not the descriptor-factory or named `createPlugin` export; that convention is implemented by the virtual-module generator.

   **Guard snippet:** Name `packages/core/src/astro/integration/runtime.ts` and `virtual-modules.ts` as the native descriptor/loading owners alongside `define-plugin.ts`.

   **Potential consequence:** A reader following only the stated source owner can change native validation without seeing the loader contract.

4. **Location:** AD-5

   **Trigger condition:** A `package.json` without `.` or `./sandbox` exports passes `resolveSources()` and causes `buildPlugin()` to emit `dist/index.mjs`; `tests/fixtures/minimal-plugin/package.json:1-6` is such a package and `bundle.test.ts:37-96` accepts it.

   **Guard snippet:** Either validate both exports for npm-importable packages, or explicitly classify and test a package-without-exports as registry-only.

   **Potential consequence:** A package can build/bundle successfully yet fail when a site imports its descriptor or resolves its sandbox entrypoint.

5. **Location:** Mermaid flow in the spine

   **Trigger condition:** The single sandboxed path places the in-process adapter before `runner / PluginContext`, but the adapter is only for `plugins: []` (`adapt-sandbox-entry.ts:1-10`); `sandboxed: []` embeds bytes and loads them through `SandboxRunner` (`virtual-modules.ts:604-673`).

   **Guard snippet:** Split the diagram after descriptor generation into explicit in-process (`adaptSandboxEntry`) and isolated (`SandboxRunner`) branches.

   **Potential consequence:** Implementers may assume isolated sandbox execution always traverses the in-process adapter.

6. **Location:** Deferred section

   **Trigger condition:** All four deferred items name a needed decision or budget but none names a responsible package, workflow, or maintainer boundary.

   **Guard snippet:** Give each deferred item an owning module/workflow and the condition that promotes it from deferred work.

   **Potential consequence:** Known compatibility and coverage gaps have no accountable follow-up path.

### Edge-case hunter

1. **Location:** AD-5 package-distribution boundary

   **Trigger condition:** A package has valid `name`/`version` but omits one or both required exports.

   **Guard snippet:** `assertPackageExports(pkg.exports, { ".": "./dist/index.mjs", "./sandbox": "./dist/plugin.mjs" })`

   **Potential consequence:** Build success produces an unresolvable package entrypoint.

2. **Location:** Mermaid sandboxed execution branch

   **Trigger condition:** A descriptor is registered in `sandboxed: []` rather than `plugins: []`.

   **Guard snippet:** `descriptor -> SandboxRunner (isolated); descriptor -> adaptSandboxEntry (in-process)`

   **Potential consequence:** The documented execution path does not match the selected runtime.

### Verification gap

1. **Location:** AD-5 / `packages/plugin-cli/src/build/pipeline.ts:196-233`

   **Trigger condition:** No test found for `buildPlugin()` rejecting a package lacking root and sandbox exports; `init-templates.test.ts:181-188` only checks freshly scaffolded JSON and `bundle.test.ts:37-96` successfully processes the no-export fixture.

   **Guard snippet:** Add a build/integration test with a valid manifest/package name/version and missing exports, asserting either a structured rejection or an intentional registry-only result.

   **Potential consequence:** Regressions in the claimed importability gate do not make the checked tests fail.

   **gap_shape:** regression-gap

   **consumer:** A site resolving the generated descriptor or its `${packageName}/sandbox` entrypoint.

   **evidence:** Read `build/api.ts:185-200`, `build/pipeline.ts:196-233`, `init-templates.test.ts:181-188`, and `bundle.test.ts:37-96`; searched `packages/plugin-cli/tests` for `buildPlugin`, `exports`, `dist/index.mjs`, and `dist/plugin.mjs`.

## Verification notes

- The targeted plugin-CLI test invocation initially could not resolve unbuilt workspace packages. After `pnpm build` completed successfully, no source files were edited by this review. The normal CI docs build is present as noted above.
- The repository's requested baseline `pnpm lint:json | jq '.diagnostics | length'` was already not clean: oxlint reported 61 diagnostics and the piped parser errored because the command emitted non-JSON text. This review does not attribute that pre-existing state to the spine.
