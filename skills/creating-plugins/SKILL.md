---
name: creating-plugins
description: Create EmDash CMS plugins with hooks, storage, settings, admin UI, API routes, and Portable Text block types. Use this skill when asked to build, scaffold, or implement an EmDash plugin, or when creating plugin features like custom block types, admin pages, or content hooks.
---

# Creating EmDash Plugins

Start with the canonical [Plugin Platform Map](../../docs/src/content/docs/plugins/platform-map.mdx). It links the public contracts to their source and regression tests. Choose one authoring format before creating files; do not blend the two flows.

## Select the format

| Choose | When | Authoring contract |
| --- | --- | --- |
| **Sandboxed** | Default for a marketplace-capable plugin with hooks, routes, KV, storage, Block Kit, and declared capabilities | `emdash-plugin.jsonc` + bare `src/plugin.ts` default export that `satisfies SandboxedPlugin` |
| **Native** | The plugin needs React admin UI, Astro Portable Text components, page fragments, or another in-process integration | Descriptor factory + `createPlugin()` that calls `definePlugin()` |

Use [Choosing a plugin format](../../docs/src/content/docs/plugins/creating-plugins/choosing-a-format.mdx) when the request does not make the choice clear. Do not infer native solely because a plugin has hooks, routes, storage, settings, or Block Kit; sandboxed plugins support those features.

`format: "standard"` is a generated descriptor/runtime term for sandboxed packages. It is not a third public format and is never written in a sandboxed manifest or source file.

## Sandboxed authoring

Use this flow unless a native-only feature is required.

1. Create `emdash-plugin.jsonc` with the registry identity and trust contract: `slug`, `publisher`, capabilities, allowed hosts, storage, and optional admin placement.
2. Create `src/plugin.ts` with a type-only import and bare default object.
3. For a package a site imports, create `package.json` with `"."` exported from generated `dist/index.mjs` and `"./sandbox"` from `dist/plugin.mjs`.
4. Run `emdash-plugin validate`, then `emdash-plugin build`. With `package.json`, the CLI emits the package descriptor and sandbox runtime artifacts under `dist/`; a registry-only source tree can build and bundle for publishing, but has no importable descriptor.
5. Register the generated package default export in `sandboxed: []` with a sandbox runner, or in `plugins: []` to run the same sandboxed plugin in-process.

```ts title="src/plugin.ts"
import type { SandboxedPlugin } from "emdash/plugin";

export default {
	hooks: {
		"content:afterSave": async (event, ctx) => {
			ctx.log.info("Content saved", { id: event.content.id });
		},
	},
	routes: {
		health: async (_routeCtx, _ctx) => ({ ok: true }),
	},
} satisfies SandboxedPlugin;
```

Do not import runtime values from `emdash`, call `definePlugin()`, or add `id` and `version` to this source object. The manifest supplies identity and the build produces the descriptor.

Sandboxed hooks take `(event, ctx)`. Sandboxed routes take `(routeCtx, ctx)`. `SandboxedPlugin` infers these parameters, so do not add broad `any` annotations.

### Sandboxed identity

`slug` is a registry identifier, not an npm package name or native runtime id. It follows `/^[a-z][a-z0-9_-]*$/`, has a 64-character maximum, and may contain underscores. Use a scoped npm package name separately when publishing.

Read the matching docs before implementing the relevant surface:

- [First sandboxed plugin](../../docs/src/content/docs/plugins/creating-plugins/your-first-plugin.mdx)
- [Manifest and trust contract](../../docs/src/content/docs/plugins/creating-plugins/manifest.mdx)
- [Hooks](../../docs/src/content/docs/plugins/creating-plugins/hooks.mdx)
- [API routes](../../docs/src/content/docs/plugins/creating-plugins/api-routes.mdx)
- [Storage and KV](../../docs/src/content/docs/plugins/creating-plugins/storage.mdx)
- [Capabilities](../../docs/src/content/docs/plugins/creating-plugins/capabilities.mdx)
- [Block Kit](../../docs/src/content/docs/plugins/creating-plugins/block-kit.mdx)

## Native authoring

Use native only when an in-process, build-time integration is necessary. A native package exposes a descriptor factory for `astro.config.mjs` and a runtime `createPlugin()` that returns `definePlugin(...)`.

```ts title="src/index.ts"
import { definePlugin } from "emdash";
import type { PluginDescriptor } from "emdash";

export function analyticsPlugin(): PluginDescriptor {
	return {
		id: "analytics",
		version: "1.0.0",
		format: "native",
		entrypoint: "@my-org/plugin-analytics",
	};
}

export function createPlugin() {
	return definePlugin({
		id: "analytics",
		version: "1.0.0",
	});
}
```

Keep `id`, `version`, capabilities, storage, and compatible admin declarations consistent between the descriptor and `definePlugin()` result. Native plugins register only in `plugins: []`; they are npm-distributed and run in the host process.

Native hooks take `(event, ctx)`. Native routes take one `RouteContext` argument, which includes `input`, `request`, and `requestMeta` alongside the plugin context.

### Native identity

The runtime accepts either `/^[a-z0-9-]+$/` or `/^@[a-z0-9-]+\/[a-z0-9-]+$/`. It allows lowercase letters, digits, and hyphens; underscores are rejected. This differs from a sandboxed manifest slug, where underscores are valid.

Plugin API route dispatch identifies a plugin with one URL segment. Until a separate route-encoding fix ships, a native plugin that exposes plugin API routes must use an unscoped id; scoped ids are valid only when the plugin has no plugin API routes.

Read the [first native plugin guide](../../docs/src/content/docs/plugins/creating-native-plugins/your-first-native-plugin.mdx) before adding [React admin UI](../../docs/src/content/docs/plugins/creating-native-plugins/react-admin.mdx), [Portable Text components](../../docs/src/content/docs/plugins/creating-native-plugins/portable-text-components.mdx), or [page fragments](../../docs/src/content/docs/plugins/creating-native-plugins/page-fragments.mdx).

## Implementation rules

- Declare only the capabilities, hosts, and storage that the plugin needs. A sandboxed trust-contract change requires a version bump.
- Keep sandboxed route handlers portable: use the supplied `routeCtx` and `ctx`, not process globals or Node built-ins.
- For a sandboxed admin surface, declare page/widget placement in the manifest and serve it through an `admin` Block Kit route. Native plugins can also use `admin.settingsSchema` or React UI.
- Use the documented `PluginContext` APIs for content, media, users, HTTP, email, KV, and storage. Do not access host internals from a sandboxed plugin.
- Treat package name, sandboxed `slug`, and native `id` as separate namespaces. Never copy a grammar from one into another.

## Verification

For sandboxed work, run the plugin's `emdash-plugin validate`, build, typecheck, and tests. For native work, typecheck and test the package in a minimal Astro site that registers its descriptor. When changing an authoring contract, update its executable owner and regression test, then update the Platform Map and the matching public guide.
