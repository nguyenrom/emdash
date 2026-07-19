# Architecture Reviewer Gate — Rubric Review

**Target:** `ARCHITECTURE-SPINE.md`  
**Review type:** Good-spine checklist  
**Date:** 2026-07-19

## Verdict

**NEEDS REVISION.** The spine correctly ratifies the two authoring contracts, identifier split, and docs build, but AD-1 and AD-5 claim to prevent divergence without a defined enforcement seam; source provenance for the slug rule is also incomplete.

## Evidence collected

- `lint_spine.py --workspace …/architecture-emdash-2026-07-19`: **pass** — 0 findings.
- `pnpm --filter emdash exec vitest run tests/unit/plugins/standard-format.test.ts`: **pass** — 1 file, 11 tests.
- `pnpm --filter docs build`: **pass** — including `/plugins/platform-map/`.
- Brownfield source check: AD-2 and AD-3 agree with `definePlugin()`, `SandboxedPlugin`, the manifest schema, and the generated descriptor path. The existing CI `docs` job runs `pnpm --filter docs build`.

## Checklist assessment

| Check | Result | Notes |
| --- | --- | --- |
| Fixes real divergence points for the level below | Partial | The authoring-format, id-domain, docs-render, and package-export seams are identified. The two anti-drift rules below are not yet enforceable. |
| Every AD rule is enforceable and prevents its stated divergence | Fail | AD-1 and AD-5 lack an enforcement seam. AD-2 through AD-4 are grounded in executable owners/tests. |
| Deferred items cannot create current divergence | Pass | All four deferred items name bounded, future decisions rather than a presently unspecified authoring path. |
| Named technology is verified-current | N/A | The spine binds no versioned technology choice. |
| Ratifies the brownfield codebase | Partial | The behavioral claims match source; the provenance omission and unvalidated package-export contract need correction. |
| Covers the companion spec's capabilities | Pass | The map, authoring split, id boundary, docs CI gate, and generated-package distribution all land in AD-1 through AD-5. |
| Parent-spine compatibility | N/A | No inherited parent spine is declared. |
| Every owned dimension is decided, deferred, or open | Pass | For this documentation/CI feature, ownership, authoring boundaries, identifier data, distribution, and CI operation are covered. |

## Findings

### High — R1: AD-1 does not actually prevent documentation and skill drift

**Checklist failure:** enforceable rule / real divergence point.

AD-1 says the Platform Map is canonical and the cross-cutting convention requires updates to the map, relevant skill/docs, and owner test whenever an authoring contract changes. The only bound CI mechanism in AD-4 is a documentation build. It detects MDX/navigation/render failures, but a change to an executable owner can omit the map or coding-skill update and still pass both the owner tests and the docs build. The companion spec deliberately forbids regex-scanning prose, so that restriction cannot be used as an enforcement mechanism either.

**Evidence:** `.github/workflows/ci.yml` runs `pnpm --filter docs build`; the successful build confirms render integrity, not that the map and skill still reflect a changed source contract.

**Action: discuss, then autofix.** Bind a named non-prose enforcement seam for source-owner changes—for example, an ownership/review policy that requires the Platform Map and skill to be reviewed when their listed executable owners change. If the project intentionally accepts a manual convention without a gate, narrow AD-1's `Prevents` claim so it does not promise anti-drift prevention.

### High — R2: AD-5 mandates package exports without an owner enforcement path

**Checklist failure:** enforceable rule / brownfield ratification.

AD-5 requires an importable sandboxed package to declare both `.` and `./sandbox` exports. `packages/plugin-cli/src/build/api.ts` documents that `./sandbox` is required and generates a descriptor whose entrypoint is `${packageName}/sandbox`, but the build only requires a sibling `package.json` and package name before generating the descriptor. It does not validate the export map. The checked-in `minimal-plugin` fixture has a `package.json` with no `exports`, and the scaffold test only proves that the generated scaffold includes the exports. A user-authored importable package can therefore satisfy the build path while yielding a descriptor that cannot resolve its sandbox entrypoint.

**Action: discuss.** Either make the CLI's package-export requirement executable with a focused owner test, or make AD-5 an explicit documentation-only responsibility and remove its claim to prevent an incompatible package. The choice matters because the first path changes CLI validation behavior while the second accepts runtime/module-resolution feedback.

### Medium — R3: AD-3 omits the canonical slug-rule owner from spine provenance

**Checklist failure:** source-backed ratification.

AD-3 binds the sandboxed grammar to `PLUGIN_SLUG_RE`, but the spine's `sources` list names the manifest-schema consumer rather than the definition at `packages/plugin-types/src/index.ts`. That is the module that defines `PLUGIN_SLUG_RE` and the 64-character limit; `packages/plugin-cli/src/manifest/schema.ts` imports it. A future map maintainer following only the spine can point at a consumer and miss the canonical grammar owner.

**Action: autofix.** Add `packages/plugin-types/src/index.ts` to the spine's source provenance (or name it directly in AD-3), while retaining the manifest schema as the author-facing validation consumer.

## Positive findings

- AD-2 makes the sandboxed/native boundary unambiguous and matches the runtime error path tested in `standard-format.test.ts`.
- AD-3 preserves the real distinction between registry slugs and native runtime ids.
- AD-4 correctly limits CI to documentation integrity and leaves behavioral contracts to owner tests, consistent with the spec's prohibition on prose parsing.
- The diagram and capability map are compact and align with the feature altitude; they do not duplicate schema/type surface.

