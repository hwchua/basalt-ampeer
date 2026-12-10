# basalt-ampeer — the peer-cards port

Personal port of the community **peer-cards** work for [basalt](https://github.com/jesdga95/basalt):
lets a pre-Blackwell card serve as the expert-tier **peer** beside an sm_120 (Blackwell) main card.

- `sm_89` (Ada): upstream-supported via the stock `-DPEER_ADA=ON` build flag.
- `sm_86` / `sm_80` (Ampere): the port's `-DPEER_AMPERE=ON` flag.

Upstream is MIT-licensed; this port carries the same license.

## Where it comes from

- Original work: **cooperdk**, branch `peer-cards` on <https://github.com/cooperdk/basalt> —
  proposed and opened as upstream PR <https://github.com/jesdga95/basalt/pull/442>
  ("Peer cards: sm_86 / sm_80 (Ampere) as an expert tier, the LM head built for the peer,
  and no prompt layers on an older peer"). The PR is **open, not merged** (checked 2026-12-10);
  upstream has instead landed its own native sm_89 peer support for several models.
- Cooperdk's branch is 7 commits on top of their base (`3b1d7c11` top): the PEER_AMPERE option,
  sm_80 coverage, the LM-head peer-arch share, the GPUs-page docs, one place deciding the peer
  arch flags, older peers reading experts but never prompt layers, and an NVTX include fix.
  Related upstream discussion: issue #398 and PR #343 (the 4060 Ti peer attempt).

## How this port was built (merge history)

1. **2026-11-29** — cooperdk's peer-cards commits cherry-picked onto upstream main `8ae27925`,
   branch `peer-cards-latest`. One commit (the prefill fp4-guard) was a no-op vs upstream
   (upstream's peer prefill path is MMQ-only); its only surviving change was `mmq_nvfp4.cu`
   in the peer kernel list — which upstream has since absorbed natively.
2. **2026-12-08** — rebased onto main `c9afa045` via "route 2": reset the branch to the target
   base and `git apply` the combined patch (kept in the updater repo as
   `patches/basalt-peer.patch`). 3 conflicts (CMakeLists.txt, docs/configuration/gpus.md,
   docs/platforms.md), resolved per the principle below.
3. **2026-12-09** — moved onto the **v0.7.1 release tag** (`git rebase --onto v0.7.1 c9afa045`),
   zero conflicts. Released as `v0.7.1-ampeer` on the fork.
4. **2026-12-10** — rebased onto the **v0.7.2 release tag**
   (`git rebase --onto v0.7.2 v0.7.1 peer-cards-latest`). 1 conflict (docs/platforms.md —
   upstream gained sm_121/Arm64 wording), resolved per the principle. Released as
   `v0.7.2-ampeer`. Fork branch force-pushed after each rebase.

Pre-rebase state preserved as branch `peer-cards-20261129-backup` (`f0e558ce`).

## Conflict-resolution principle

Upstream moves fast and touches exactly the files the port touches. On every rebase/update:

- **Do NOT re-cherry-pick cooperdk's old commits** — their old bases conflict for their own reasons.
- Either `git rebase <target-base>` on `peer-cards-latest` (git reuses committed resolutions),
  or reset the branch to the target base and `git apply` the combined patch.
- Resolution: **keep upstream's current structure, re-add the peer lines** —
  sm_89 under `#if defined(BASALT_PEER_ADA)`, sm_86/sm_80 under `#if defined(BASALT_PEER_AMPERE)`,
  plus the "peer takes sm_89 ... / peer takes sm_86 / sm_80 in a -DPEER_*-ON build" refusal hints.
- Test expectations must match the CURRENT error-message format — check the neighbouring tests,
  not the patch. The sm_86 expectations in `tests/program/gpu_select_test.cpp` are guarded by
  `#if defined(BASALT_PEER_AMPERE)` (mirroring the Ada block) so they pass with the flag on or off.

## Build

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DBASALT_MODELS=all -DPEER_ADA=ON -DPEER_AMPERE=ON
cmake --build build -j8
```

~35 min at -j8 on the reference box (CUDA 13.5, archs 120+89+86+80; -j16 is much slower there).
Verification: `gpu_select_test` must pass (run `./build/gpu_select_test`; ctest is off by
default). One pre-existing environment-dependent failure in the apply_gpus/CUDA_VISIBLE_DEVICES
check exists on clean upstream and is not port-caused.

v0.7.2 gotchas: (1) configuring fresh with `BUILD_TESTING=ON` trips an upstream `$<CONFIG>`
generator-expression bug for `build/generated/qwen4exp/qwen4exp_kernel_stack.hpp` — build
without tests first, copy `build/generated/qwen4exp/Release/qwen4exp_kernel_stack.hpp` to the
expected path, then reconfigure with `-DBUILD_TESTING=ON`; (2) after moving/renaming the source
dir, `rm -rf build` before reconfiguring (stale CMakeCache paths).

## What the port changes (per file, vs a clean base)

- `CMakeLists.txt` — the `PEER_AMPERE` option beside `PEER_ADA`; `BASALT_PEER_ARCH_FLAGS`
  collects the `--generate-code` arch flags; the peer-kernel source list compiles for those
  archs (includes `deepseek41/prefill_ffn.cu` and `hy4flash/kernels/ops.cu`, which upstream
  added to the sm_89 peer list).
- `src/program/gpu_select.cpp` — `gpu_peer_supported()` accepts sm_86/sm_80 under
  `BASALT_PEER_AMPERE`; refusal messages name the right build flag; split/tensor refusals
  carry the peer hint.
- `tests/program/gpu_select_test.cpp` — sm_86 expectations guarded by the flag.
- `src/prefill/mmq/mmq_common.cuh` — `mmq_nvfp4.cu` in the peer kernel list (later absorbed
  upstream; kept while it was still ours).
- `docs/configuration/gpus.md`, `docs/platforms.md` — the older-peer-card docs.

## Experiment notes (what's model-accepting vs build-accepting)

- `GpuModes::peer_ada` (per-adapter flag) gates only **sm_89** at the model level. sm_86/80
  acceptance is **build-level only** (`gpu_peer_supported`) — in a PEER_AMPERE build the model
  selection does NOT refuse an Ampere peer even for adapters with `peer_ada=false`.
- `peer_ada=true` adapters (as of v0.7.2): qwen4exp (Qwen3.8-Flash-Next AND Qwen4-35B-A3B),
  deepseek41, hy4flash, glm5next. `peer_ada=false`: inkling2, qwen35. gemma4 has no peer mode.
- Whether inkling2/qwen35 expert tiers actually RUN on sm_86 standard kernels is UNTESTED —
  that's the natural experiment for this project (flip nothing, build PEER_AMPERE, run the
  model with a peer; failures are visible early, no silent corruption).
- Extending to another model = flip its adapter's `peer_ada` flag + make sure its PEER kernels
  compile for sm_86/80. Upstream did exactly this for deepseek41/hy4flash/glm5next on sm_89 —
  an upstream-blessed pattern to follow.