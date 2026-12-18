# bobgpu

**bobgpu — the GPU/compute category library** of the b[lib] family.

Status: **STAGING (2026-12-18)** — repository created and reference submodules
pinned under Robert's Dec 18, 2026 direction. No combining work has been
done; it follows the stabilization gate (library/tooling/language first).

One category library per domain, each combining that category's major
libraries as pinned reference submodules — these become "the libs for the
other software eventually": the standard library layer the rest of the stack
(btk/bobui, blang, bobwm, bobos) builds on. Registry:
`~/workspace/explorer-os-split/SPLIT-REGISTRY.md`, §8. Build instructions:
[BUILDER-PROMPT.md](BUILDER-PROMPT.md).

## Reference submodules (`libs/`)

| Path | Source | Pin |
|---|---|---|
| libs/vulkan-headers | KhronosGroup/Vulkan-Headers | b32b336a4e540ca06c830c48deee337b6f5bca20 |
| libs/wgpu | gfx-rs/wgpu | 22e1e01d3cc0d9749d3af0f3c47025a4d2e7e63b |
| libs/bgfx | bkaradzic/bgfx | 991098b5e9bd56d09c09c8d97ed144b098557d86 |
| libs/glslang | KhronosGroup/glslang | 3bd74a3775e0a65710cbc2d40e9e5e1fc9046342 |
| libs/spirv-tools | KhronosGroup/SPIRV-Tools | 233e5476792e94b8db96db8e6680e3d543537e91 |
