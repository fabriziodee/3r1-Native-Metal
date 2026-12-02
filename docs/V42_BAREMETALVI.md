# V42 — BareMetalVI native host integration (planning and source checkpoint)

**Status: upstream source fetched locally; no integration, build, launch, or FPS improvement verified.** Updated 2026-12-02.

## Verified baseline

- Upstream: [BareMetalVI/BareMetalVI](https://github.com/BareMetalVI/BareMetalVI), GPL-3.0. Local shallow clone at `~/Developer/3r1-Native-UMA/External/BareMetalVI`; maintainer terminal reports revision `31ec834e583b49942413437665aba5c0834a07a7` (not a vendored copy in this repo).
- Working 3r1 hybrid V41.3.5 and 3r1 Graphics macOS V10 remain unchanged. The hybrid checkpoint is retained as a fallback.
- The upstream `tools/macos/native-setup.sh` explicitly builds `x86_64-apple-darwin` for Rosetta using pinned Rust **1.98.1**; this is **Wine-free but not ARM64-native execution**. Do not equate its default build with AOT.
- Upstream's optional ARM64 AOT path is tracked in [#196](https://github.com/BareMetalVI/BareMetalVI/issues/196) and [#543](https://github.com/BareMetalVI/BareMetalVI/issues/543), with preparation described by `tools/macos/lift-all.sh`. Evaluate this independently before calling it operational.
- Upstream native host loads title code in a macOS process, implements HLE in Rust and graphics through Metal; its README explicitly reports open-world rendering with substantial FPS, picture and stability defects. Those are upstream claims, not 3r1 measured gameplay.
- Local disk free: **21 GiB**, 95% full, at source checkout. Do not launch an expensive build or duplicate title files without establishing a storage budget first.

## Integration strategy

1. **Keep upstream as its own Git repository** at `External/BareMetalVI`, pinned to the above SHA for reproducibility. Do not copy upstream sources into the 3r1 Git history or push a proprietary game file; a future Git submodule or documented dependency is preferable to a source dump.
2. **Maintain two tracks**: existing hybrid graphics runtime (V41; Wine/CrossOver/D3DMetal, rollback intact) and experimental Wine-free BareMetalVI host (V42; upstream first, no invasive 3r1 patches). The source checkout alone does not establish a working V42 runtime.
3. **Prove upstream unmodified** using selected compile/test checks and then a bounded gameplay baseline on the M1 Max; distinguish the Rosetta baseline from the ARM64 AOT variant. Only build when disk and prerequisites are confirmed. Keep logs, traces and title data outside Git.
4. Map 3r1's ARM64 `N41BufferViews` cache and V41.2–V41.4.1 buffer/descriptor contracts to upstream's `baremetal-metal` / `baremetal-gpu` ownership and resource-generation model. **These patches target VIctory internals and are not directly applicable to BareMetalVI.** Require a porting design and tests, not blind `git apply`.
5. Performance work must be guided by the upstream measurement harness and identified hotspots ([#23](https://github.com/BareMetalVI/BareMetalVI/issues/23), [#128](https://github.com/BareMetalVI/BareMetalVI/issues/128), [#536](https://github.com/BareMetalVI/BareMetalVI/issues/536), [#537](https://github.com/BareMetalVI/BareMetalVI/issues/537)). Protect descriptor lifetime, aliased allocations, GPU ordering and shader correctness.
6. Only claim R1 native integration or 15/30 FPS once replayable GPU evidence and representative measured gameplay support it. Maintain the historical hybrid runtime untouched.

## Licensing and security

BareMetalVI is GPL-3.0, with preserved upstream VIctory/macOS attribution/history. For any integrated or distributed derivative, retain copyright/license notices, make corresponding source available as required and ensure all copied 3r1 code can be distributed under compatible terms. Apple converter binaries, game files, shader dumps, GDK materials, credentials and personal absolute paths must never be published. Respect upstream CONTRIBUTING/AGENTS rules if contributing patches upstream.

## Next gate

On the local Mac, run an **inspection-only**, low-disk-impact check of `rust-toolchain.toml`, `tools/macos/lift-all.sh` help or source, relevant source interfaces, the Metal Shader Converter installation and available disk capacity. No gameplay or build until those inspections show a safe path. This plan is not a claim that BareMetalVI has been imported into the 3r1 runtime.
