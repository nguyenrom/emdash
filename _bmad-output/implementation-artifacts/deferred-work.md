- source_spec: `_bmad-output/implementation-artifacts/spec-plugin-development-foundation.md`
  summary: Support scoped native plugin IDs in plugin API route dispatch with an encoded-id contract and integration coverage.
  evidence: `definePlugin()` accepts scoped IDs, but the plugin route path identifies the plugin with a single URL segment.
- source_spec: `_bmad-output/implementation-artifacts/spec-plugin-development-foundation.md`
  summary: Normalize canonical capabilities and implication closure at every Workerd sandbox ingress boundary.
  evidence: Workerd bridge and runner paths still enforce legacy capability aliases while current CLI/core contracts emit canonical names.
- source_spec: `_bmad-output/implementation-artifacts/spec-plugin-development-foundation.md`
  summary: Apply declared hook capability policy to isolated sandbox plugins.
  evidence: The in-process hook pipeline gates sensitive hooks, while isolated execution invokes named hooks through a separate path.
- source_spec: `_bmad-output/implementation-artifacts/spec-plugin-development-foundation.md`
  summary: Preserve sandboxed route metadata and validation across bundle, descriptor, and isolated runner boundaries.
  evidence: Isolated artifact paths can discard route `public` and input metadata that in-process adaptation retains.
- source_spec: `_bmad-output/implementation-artifacts/spec-plugin-development-foundation.md`
  summary: Consolidate and harden declared-access validation across registry and core manifests.
  evidence: Current types/docs, parsers, and canonicalization disagree about boolean constraints and unknown keys can be stripped instead of rejected.
- source_spec: `_bmad-output/implementation-artifacts/spec-plugin-development-foundation.md`
  summary: Validate the `.` and `./sandbox` export mappings for hand-written sandboxed npm packages.
  evidence: The CLI scaffold produces the expected mappings, but build currently emits a descriptor without proving the package maps the exports to generated files.
- source_spec: `_bmad-output/implementation-artifacts/spec-plugin-development-foundation.md`
  summary: Add a version-aware check for source-owner links in the Plugin Platform Map.
  evidence: Docs build confirms MDX rendering but does not verify mutable links to source on the current main branch.
