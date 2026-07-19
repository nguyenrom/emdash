---
title: "Nền tảng context cho phát triển plugin"
type: "feature"
created: "2026-07-19"
status: "done"
review_loop_iteration: 0
baseline_commit: "8903aef771f98fb505911ac8c7c655f3ff9103e4"
context:
  - "/Users/rom/Projects/emdash/AGENTS.md"
  - "/Users/rom/Projects/emdash/_bmad-output/planning-artifacts/architecture/architecture-emdash-2026-07-19/ARCHITECTURE-SPINE.md"
---

<frozen-after-approval reason="Người dùng đã phê duyệt plan và yêu cầu tự động triển khai">

## Intent

**Problem:** Context về plugin đã rộng nhưng phân tán giữa docs, skill, JSDoc và CLI; một số phần vẫn mô tả flow sandboxed cũ dùng `definePlugin()`. Điều này khiến tác giả plugin và agent có thể tạo mã không tương thích với runtime hiện tại.

**Approach:** Thiết lập một Platform Map dựa trên source/test hiện hành, sửa các tài liệu contract trực tiếp liên quan, và biến docs build thành CI gate. Giữ nguyên API/runtime, legacy CLI và cơ chế phát hành để không phá vỡ compatibility.

## Boundaries & Constraints

**Always:** Sandboxed authoring là `emdash-plugin.jsonc` + `src/plugin.ts` bare export `satisfies SandboxedPlugin`; `definePlugin()` là native-only. Tách native runtime id khỏi sandboxed registry slug. Mọi map phải trỏ đến owner source và regression test thực tế.

**Ask First:** Xóa/migrate legacy `emdash plugin` commands; thay đổi grammar hoặc semantics của native id/sandboxed slug; thêm format plugin mới; thay đổi policy version/dependency của scaffold.

**Never:** Tạo graph database/YAML sao chép contract, regex-scan prose như một test, hoặc sửa runtime chỉ để đồng bộ docs.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
| --- | --- | --- | --- |
| Sandboxed author | Manifest + bare `SandboxedPlugin` source | Map/skill chỉ dẫn CLI build và descriptor được sinh | Liên kết tới schema, fixture và test owner |
| Native author | `PluginDescriptor` + `createPlugin` | Map/skill chỉ dẫn `definePlugin()` native-only | Nêu grammar id hiện hành, không áp dụng slug rule |
| Thay đổi docs | Pull request chạm tài liệu plugin | CI build docs phát hiện MDX/link/render regression | Job fail trước merge |

</frozen-after-approval>

## Code Map

- `docs/src/content/docs/plugins/platform-map.mdx` -- canonical, source-backed knowledge map.
- `docs/astro.config.mjs` -- navigation cho plugin authors.
- `skills/creating-plugins/` -- context mà coding agent dùng khi author plugin.
- `packages/core/src/astro/integration/runtime.ts` và `packages/core/src/plugin-types.ts` -- JSDoc contract authoring/load.
- `packages/core/tests/unit/plugins/standard-format.test.ts` -- boundary regression cho native/sandbox adapter.
- `.github/workflows/ci.yml` -- docs build gate.

## Tasks & Acceptance

**Execution:**
- [x] `docs/src/content/docs/plugins/platform-map.mdx` và `docs/astro.config.mjs` -- thêm map, flow diagram, owner/test matrix và navigation entry.
- [x] `docs/src/content/docs/plugins/creating-plugins/your-first-plugin.mdx` và `docs/src/content/docs/plugins/creating-native-plugins/your-first-native-plugin.mdx` -- sửa đường dẫn authoring, identifier domain và liên kết map.
- [x] `skills/creating-plugins/SKILL.md` -- thay stale standard flow bằng routing guide bám canonical docs/source.
- [x] `packages/core/src/astro/integration/runtime.ts`, `packages/core/src/plugin-types.ts`, `packages/core/tests/unit/plugins/standard-format.test.ts` -- khẳng định authoring contract và native-id boundary trong code/test.
- [x] `.github/workflows/ci.yml` -- build docs trong CI.

**Acceptance Criteria:**
- Given một tác giả mới, when họ đọc Platform Map, then họ chọn đúng sandboxed/native flow và biết owner source, fixture, test của mỗi contract.
- Given sandboxed source không có `id`, when `definePlugin()` bị gọi, then regression test xác nhận lỗi chỉ về `SandboxedPlugin` flow; native simple/scoped id hợp lệ còn underscore bị từ chối.
- Given `slug` sandboxed có `_`, when được mô tả cùng native id, then docs nêu rõ đây là hai namespace khác nhau.
- Given pull request chứa MDX lỗi, when CI chạy, then job docs build thất bại.

## Design Notes

Platform Map là index có liên kết source/test, không là bản sao schema. `format: "standard"` chỉ là chi tiết descriptor/runtime; public authoring vocabulary dùng “sandboxed” và “native”.

## Verification

**Commands:**
- `pnpm lint:quick` -- expected: không có diagnostics do thay đổi source/CI.
- `pnpm --filter emdash exec vitest run tests/unit/plugins/standard-format.test.ts` -- expected: native/sandbox boundary xanh.
- `pnpm --filter docs build` -- expected: Platform Map và navigation build thành công.

## Suggested Review Order

**Canonical authoring map**

- Establishes the two public flows and their source/test ownership.
  [`platform-map.mdx:8`](../../docs/src/content/docs/plugins/platform-map.mdx#L8)

- Makes the same routing contract available to coding agents.
  [`SKILL.md:8`](../../skills/creating-plugins/SKILL.md#L8)

**Public contract corrections**

- Anchors sandboxed authors on the generated descriptor and bare source shape.
  [`your-first-plugin.mdx:20`](../../docs/src/content/docs/plugins/creating-plugins/your-first-plugin.mdx#L20)

- Separates native runtime ids from sandboxed registry slugs.
  [`your-first-native-plugin.mdx:146`](../../docs/src/content/docs/plugins/creating-native-plugins/your-first-native-plugin.mdx#L146)

**Runtime evidence and release gate**

- Records the descriptor loading contract without changing runtime behavior.
  [`runtime.ts:73`](../../packages/core/src/astro/integration/runtime.ts#L73)

- Pins native-id validation and the sandboxed misuse error path.
  [`standard-format.test.ts:43`](../../packages/core/tests/unit/plugins/standard-format.test.ts#L43)

- Adds documentation compilation as a required CI job.
  [`ci.yml:37`](../../.github/workflows/ci.yml#L37)

**Follow-up boundaries**

- Records isolated runtime and validation gaps as independently reviewable work.
  [`deferred-work.md:1`](deferred-work.md#L1)
