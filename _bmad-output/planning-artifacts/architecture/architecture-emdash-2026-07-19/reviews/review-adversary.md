# Adversarial review — Plugin Platform Context spine

Scope: `_bmad-output/planning-artifacts/architecture/architecture-emdash-2026-07-19/ARCHITECTURE-SPINE.md`.

## Counterexample: two AD-compliant authoring units that do not interoperate

Both units below use a valid manifest (`slug: "audit_log"`), a bare `src/plugin.ts` default export satisfying `SandboxedPlugin`, no `definePlugin()` call, a native package only when required, a platform map that links source/test owners, and a CI docs build. They therefore satisfy AD-1 through AD-4. Both are importable packages with `.` and `./sandbox` exports, so they satisfy the literal rule in AD-5 as well.

| Unit | `package.json` exports | Generated descriptor | Result |
| --- | --- | --- | --- |
| A — current runtime contract | `.` → `./dist/index.mjs`; `./sandbox` → `./dist/plugin.mjs` | `{ id: "audit_log", format: "standard", entrypoint: "@acme/audit/sandbox" }` | Root import yields the descriptor; the subpath yields the bare plugin runtime. Both `plugins` and `sandboxed` can load it. |
| B — equally permitted by the spine | `.` → `./dist/index.mjs`; `./sandbox` → `./dist/index.mjs` | `{ id: "@acme/audit", format: "standard", entrypoint: "@acme/audit/sandbox" }` | The isolate loader reads a generated JavaScript descriptor instead of the plugin runtime. The in-process adapter receives that descriptor as the alleged bare plugin and silently has no hooks/routes. Its slash-bearing `id` also changes or breaks route addressing. |

The current implementation rejects neither variation in B: `resolveSources()` reads only package name/version, `writeDescriptor()` assumes `${packageName}/sandbox`, and `generateSandboxedPluginsModule()` rejects only TypeScript source extensions before embedding the resolved JavaScript. The spine has no decision that forbids B.

**BUG: AD-5 does not define either export's artifact contract**

File: `ARCHITECTURE-SPINE.md:53-57`
Category: Data integrity
Severity: HIGH

`"generated . and ./sandbox exports"` does not assign either subpath to an artifact, state who writes the export map, or require the runtime subpath to resolve to the compiled bare plugin. Unit B exports two generated files and therefore complies, but its `./sandbox` subpath resolves to `dist/index.mjs`, which default-exports the descriptor rather than `{ hooks?, routes? }`.

Trigger: A package author or scaffolder follows AD-5, emits both generated artifacts, and maps both subpaths to `dist/index.mjs`. `sandboxed: [descriptor]` embeds the descriptor module as isolate code; `plugins: [descriptor]` adapts its descriptor object as an empty plugin.

Fix: Replace AD-5 with an exact, lifecycle-aware projection: authors declare (the CLI does not rewrite) `.` to generated `./dist/index.mjs` with optional `./dist/index.d.mts` types, and `./sandbox` to generated `./dist/plugin.mjs` (and its types if offered). State that the root default export is a `PluginDescriptor`, while `./sandbox` default-exports the bare sandboxed runtime. Bind it to `build/api.ts`, `build/pipeline.ts`, `init/templates.ts`, and both in-process and isolate loaders.

**BUG: AD-3 leaves the sandboxed descriptor identity projection undefined**

File: `ARCHITECTURE-SPINE.md:41-45,53-57`
Category: Data integrity
Severity: HIGH

AD-3 separates only registry slug validation from native-id validation. It never states how a valid sandboxed `slug`, an npm package name, and `PluginDescriptor.id` project into one another. Unit B can correctly avoid applying either regex to the other domain while generating `id: "@acme/audit"` from the npm name. Nothing in an AD requires local sandboxed descriptors to use `manifest.slug` or reserves an opaque id for registry installs.

Trigger: The manifest has `slug: "audit_log"` and the package is `@acme/audit`. A second CLI/docs implementation emits the package name as descriptor id. Its entrypoint remains valid, but the runtime uses the slash-bearing value as a plugin id/route identity instead of the manifest slug.

Fix: Add a sandboxed identity-projection AD: for a locally built package, generated descriptor `id === manifest.slug`, `version === reconciled manifest/package version`, `format === "standard"`, and `entrypoint === "${package.json.name}/sandbox"`; npm name is module namespace only. State the separate registry-install opaque-id rule and its owner. Cover an underscore slug plus a scoped npm name through descriptor generation and both loader paths.

**BUG: AD-1 cannot determine or prove its required ownership coverage**

File: `ARCHITECTURE-SPINE.md:12-16,29-33,78-86`
Category: Logic errors
Severity: HIGH

The spine names four sources but omits the actual AD-5 producer (`packages/plugin-cli/src/build/api.ts` / `build/pipeline.ts`), package scaffold (`init/templates.ts`), in-process loader (`adapt-sandbox-entry.ts`), and isolate loader (`astro/integration/virtual-modules.ts`). `minimal-plugin` has a `package.json` with no exports, so it cannot evidence an importable-package contract. “Every contract owner” has no finite contract inventory, so two maps can select different owner/test sets and both claim compliance without duplicating a schema.

Trigger: A change moves descriptor emission, changes the `${packageName}/sandbox` convention, or changes isolate loading. The map can remain unchanged while satisfying its prose-only CI gate because those owners are not required by any enumerated row.

Fix: Add a bounded authoring-surface inventory to the spine (not a copied type graph): sandbox source shape; manifest/slug; package metadata/version; runtime artifact; descriptor projection; export projection; in-process loader; isolate loader; native factory/id. Require each row to name its owning source and executable regression evidence. Make the platform map link every inventory row; this is an index of owners, not a duplicated schema.

**BUG: AD-5's only end-to-end evidence is explicitly deferred**

File: `ARCHITECTURE-SPINE.md:53-57,88-93`
Category: Error handling
Severity: HIGH

AD-5 declares a package-consumption contract but supplies no regression owner. The listed fixture is not importable, `init-templates.test.ts` only checks that `.` exists while it checks the `./sandbox` string, and the only consumer fixture spanning Node and Cloudflare is deferred. A broken export map ships as valid docs, valid MDX, and a successful CLI build, then fails only after a site consumes the published package.

Trigger: Publish Unit B. The CLI produces all `dist` files and CI builds the docs. A site first discovers the wrong `./sandbox` target during integration build/runtime, after the authoring release has passed.

Fix: Make a Node external-consumer fixture an acceptance requirement for AD-5: pack/build a scoped package, import its root descriptor, resolve its `./sandbox` entrypoint, and assert the latter default export is the bare plugin. Retain Cloudflare isolate execution as a separately owned deferred item with an explicit trigger and CI budget; it must not be the sole regression barrier for the basic package contract.

**BUG: AD-4 validates rendering but not the source-backed links that give the map its authority**

File: `ARCHITECTURE-SPINE.md:47-51`
Category: Error handling
Severity: MEDIUM

The docs build validates MDX and navigation. It does not establish that the platform map's external `github.com/.../blob/main/...` owner/test links still name files at the checked-out revision. A source move can leave a polished, successfully built map sending authors to a 404; AD-4 still reports the documentation release gate as satisfied.

Trigger: Rename `build/api.ts`, a test fixture, or a source owner and leave its GitHub `main` URL in the map. The docs workspace builds because the external target is not resolved during the build.

Fix: Add a narrow map-link verification step that validates only the platform map's source/test target paths against `HEAD` (or render its links from a checked-in ownership inventory). This checks link existence, not prose semantics, so it preserves AD-4's prohibition on regex-testing documentation behavior.

## Required decision changes before implementation continues

1. Make AD-5 an exact package export and artifact/lifecycle contract.
2. Add sandboxed identity projection as a distinct AD rather than treating it as a side effect of keeping slug and native id separate.
3. Define the finite owner/test inventory that AD-1 requires, including both loaders.
4. Promote a Node package-consumer regression from Deferred to AD-5 acceptance; retain Cloudflare execution as scoped deferred work with named ownership.
5. Extend AD-4 with platform-map source/test-link existence verification.
