# gpu

Pure-Blood, zero-FFI core primitives designed for GPU hosts (such as `pkg/ui` and native or
WebGPU backends; used in-repo by `pkg/ui/render_plan` and `pkg/ui`). `caps: []`, zero
dependencies beyond `std`, zero raw-language escape hatches, and every
post-construction hot path in the core modules (`layout`, `lease`, `ring`, `cache`, including
`CacheKey.hash_bytes` and `CacheKey.hash_pair`) carries `@budget(max_heap_allocs: 0)`. The
in-memory `Gpu.Sim` test layer allocates backing byte vectors and command records for simulation
and does not rasterize render-pass attachment ops (`ClearColor` / `LoadOp` / `StoreOp`) or
scan index-buffer contents / `base_vertex` values during `draw_indexed` (it validates index-buffer
offset/range, all required vertex-buffer slots, and per-instance bounds). Each `provide { Gpu.Sim }` automatically mints a unique `SIM_ISSUER_TAG`-tagged issuer ID via
`std.sync.next_unique_id()`; passing a `move`-consumed handle into another scope traps instead
of silently leaking it.

Backend drivers (Metal, D3D12, Vulkan/wgpu, browser WebGPU) stay outside this package and own the
hardware last mile. They report limits through `DeviceCapabilities` and adapt native surfaces,
external-memory sharing, and ray tracing through the `extensions.blood` services.

## Modules

| File | Responsibility |
| --- | --- |
| `layout.blood` | Checked power-of-two alignment, `RowLayout` 2D texture pitch math, `copy_rows`, `next_cap_pow2`, and `DeviceBox` clipped device-pixel boxes. |
| `lease.blood` | Exact-fence, generational `LeaseTracker` (`ResourceId`, `Fence`) stamped with a caller-supplied tracker `epoch`, separating slot reuse from deferred release under out-of-order completion. |
| `ring.blood` | `FrameRing`: N-slot per-frame bump allocator tracking unique busy fences and idle-only growth, decoupled from GPU buffer pointers. |
| `cache.blood` | `CacheKey` (streaming domain-separated 128-bit BLAKE3), bounded `LruIndex` with optional byte budget, and 48-byte `CacheHeader` binary-cache envelope. |
| `handles.blood` | Linear handles (`Buffer`, `Texture`, `Shader`, `Pipeline`, `ComputePipeline`, `BindGroup`, `BindGroupBuilder`, `Encoder`, `ComputePass`, `RenderPass`, `RenderPassBuilder`, `CommandBuffer`, `Sampler`, `QuerySet`, `Surface`), usage masks, descriptors, and `Error`. |
| `descriptors.blood` | Copyable pipeline, sampler, depth/stencil, blend, vertex-layout, viewport, barrier, query, and device-capability descriptors with pull-only validation and explicit indirect-argument layouts. |
| `bridge.blood` | Raw-handle bridge (`Issuer`, `mint_*` / `peek_*` / `unwrap_*`) translating backend raw IDs into unforgeable linear handles; issuer bit 63 stays clear so IDs never collide with `Gpu.Sim` issuers. |
| `service.blood` | Capability-safe `service Gpu` contract with typestate encoder/pass transitions, explicit `Fence` submission, samplers, extended pipelines, dynamic bindings, push constants, indirect draws/dispatches, multi-attachment render builders, barriers, and timestamp queries. |
| `extensions.blood` | `Swapchain`, `Interop`, and `RayTracing` services with native surface handles, present modes, `SurfaceConfig` validation, external-memory handles, and ray-tracing capabilities. |
| `sim/sim.blood` (with `sim/{ops,state}.blood`) | Sealed multi-service `Gpu.Sim` layer (`provide { Gpu.Sim }` supplies both `Gpu` and `SimGpuTape`) with automatic `SIM_ISSUER_TAG`-tagged issuer IDs, fault injection, deferred fences, device loss, and canonical `SimOp` tracing. |

## Conventions

- All alignment arguments must be non-zero powers of two (`WEBGPU_ROW_ALIGN = 256`,
  `WEBGPU_COPY_ALIGN = 4`). Invalid alignments, overflows, and non-finite coordinates fail closed
  with `.None` / `false` rather than wrapping or trapping. `RowLayout` and `DeviceBox` keep their
  fields private so invariants hold on every value.
- Pass a fresh monotonic `epoch` whenever creating a new `LeaseTracker` so delayed callbacks from
  a prior incarnation sharing `device_gen` cannot retire or release new leases.
- `LeaseTracker` and `FrameRing` never assume GPU completions arrive in submission order; callers
  match exact `(epoch, device_gen, serial)` `Fence` values.
- `LruIndex.insert` never evicts implicitly: check `peek`/`touch` for a miss first (so a duplicate
  key never displaces an existing entry), then loop on `next_evict`, retire the underlying GPU
  resource (destroying it only after `LeaseTracker.reclaim` confirms no fence still holds it),
  call `remove`, and call `insert`.
