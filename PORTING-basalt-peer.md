# basalt-peer: the peer-cards port on this fork

This fork carries a personal port of the community **peer-cards** work (cooperdk/basalt,
upstream PR jesdga95/basalt#442) that lets a pre-Blackwell card serve as the expert-tier
**peer** beside an sm_120 main card:

- `sm_89` (Ada) via the stock `-DPEER_ADA=ON` build flag (upstream-supported)
- `sm_86` / `sm_80` (Ampere) via the fork's `-DPEER_AMPERE=ON` flag

## Branches

- `peer-cards-latest` — the port, rebased onto a upstream release tag (currently **v0.7.1**).
  Port commits on top of the base: the peer-ampere option (sm_86 + sm_80), the LM-head
  peer-arch share, the docs, the prefill MMQ note, and the `gpu_select_test` guards.
- `peer-cards-20261129-backup` — the pre-rebase port state (base 8ae27925, 2026-11-29),
  kept for reference.

## Build

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DBASALT_MODELS=all -DPEER_ADA=ON -DPEER_AMPERE=ON
cmake --build build -j8
```

Verification: `gpu_select_test` must pass (run `./build/gpu_select_test`; ctest is off by
default). One pre-existing environment-dependent failure in the apply_gpus/CUDA_VISIBLE_DEVICES
check is known on clean upstream and is not port-caused.

## Rebase procedure (when upstream moves)

Do not re-cherry-pick cooperdk's old commits. Either `git rebase` the target base onto
`peer-cards-latest` (reusing committed conflict resolutions), or reset the branch and apply
the combined patch kept in the operator's updater repo. Conflict-resolution principle: keep
upstream's current structure and re-add the peer lines — sm_89 under
`#if defined(BASALT_PEER_ADA)`, sm_86/sm_80 under `#if defined(BASALT_PEER_AMPERE)`, plus
the refusal hints; test expectations must match the current error-message format.

Upstream is MIT-licensed; this fork and its port commits carry the same license.