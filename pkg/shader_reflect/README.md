# shader_reflect

Pure-Blood shader layout reflection, slot mapping, module validation and variant caching for
headless compute and offscreen raster pipelines. Depends only on `gpu`; no capabilities, FFI,
native bindings or unchecked-memory constructs.

## layout.blood

- Stage masks: `STAGE_VERTEX_BIT`, `STAGE_FRAGMENT_BIT`, `STAGE_COMPUTE_BIT`,
  `STAGE_ALL_BIT` and `StageMask` with `empty/vertex/fragment/compute/all`, `union`,
  `intersect`, `contains`, `is_empty`, `stage_count` and `is_single`.
- `ResourceKind` covers uniform, read-only/read-write/atomic storage buffers, 1D/2D/3D/2D-array/cube
  sampled textures, 2D/2D-array depth textures, 2D/3D/2D-array storage textures, samplers and
  comparison samplers, with stable numeric codes and buffer/texture/sampler/access predicates.
  `texture_format_code` assigns a stable code to every `gpu.TextureFormat` variant.
- `StructDesc.build` computes exact std140/std430 offsets, alignment, array stride and trailing
  padding from `FieldDesc` lists, rejecting empty struct/field names, empty structs, duplicate
  fields, zero-length arrays and overflow. `StructDesc.verify` validates manual layouts against
  the selected rule, including alignment, stride, size, ascending non-overlapping fields and unique
  non-empty struct and field names. Uses `gpu.is_pow2_u64` and `gpu.align_up_u64`.
- `BindingEntry` describes one binding: group, binding, name, `ResourceKind`, `StageMask`,
  `min_binding_size`, `struct_stride`, optional `gpu.TextureFormat`, read/write flags, dynamic
  offset and array count. `build_bind_group_layout`, `build_pipeline_layout` and
  `pipeline_layout_from_entries` validate and canonically sort entries/groups, enforce
  `LayoutLimits` (groups, per-group bindings, storage/uniform buffers, dynamic offsets, textures,
  samplers, push constants) and reject inconsistent flags, invalid stage bits, dynamic-offset
  arrays, non-storage-capable or depth storage-texture formats, formats on non-textures and
  writable bindings in vertex stages unless `LayoutOptions.allow_writable_in_vertex` is set.
  Fingerprints are `gpu.CacheKey` values from `gpu.CacheKey.hash_bytes` over a canonical
  `std.bytes.Bytes` encoding, so they are insertion-order independent.
- `merge_stage_layouts` and `merge_stage_layouts_with_push` merge vertex and fragment entries,
  unioning stages and rejecting conflicts in kind, format, stride, binding size, dynamic offset,
  access, array count or name. `merge_compute_layout` builds a compute-only pipeline layout,
  accepting empty or compute-only stages, rejecting vertex/fragment or unknown stage bits and
  taking optional push-constant bytes (`0` for none).
- `check_bind_group_compatible` validates runtime `ActualBinding` lists against a
  `BindGroupLayout`: kind, minimum size, offset/range, offset and array-stride alignment,
  array span with checked arithmetic, optional format match, and missing, extra or duplicate
  bindings.

## mapping, module and cache

- `mapping.blood`: deterministic Vulkan, Metal and WebGPU slots from a canonical
  `PipelineLayout`, with lookups and structural mapping verification.
- `module.blood`: SPIR-V, MSL source and metallib validation, plus module metadata and digests.
- `cache.blood`: canonical variant keys and a bounded, versioned shader-variant cache.
