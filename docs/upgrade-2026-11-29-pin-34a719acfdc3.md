# Pin bump 2026-11-29: d20bb1cfa25b → 34a719acfdc3 (4751 commits, post-1.0.1)

Previous notes: `upgrade-2026-11-12-pin-d20bb1cfa25b.md`,
`upgrade-2026-10-22-pin-1f6a1df4cf36.md`, `upgrade-2026-10-v1.0.0-jump.md`.

## Summary

- **Old pin:** `d20bb1cfa25b8ce7866d7cb8cc6df35e9a221436` (2026-11-12)
- **New pin:** `34a719acfdc33497585877c9b2161073cfc33aa3` (2026-11-29, upstream main HEAD)
- **Delta:** 4751 commits, all post-1.0.1 `Unreleased` (v1.0.1 was already
  crossed at the previous pin — no release boundary crossed)
- **Tag:** `legoesm-34a719acfdc3-20261129`

Pre-flight: canonical upstream confirmed `climate-federation/legoESM`
(`gentine/legoESM` is a GitHub redirect; checkout remote already canonical).
The dirty checkout was the applied patch chain (verified by reverse-apply) —
stashed (`git stash push -u`) before the fast-forward, not destroyed; the
chain is re-applied from `patches/` after the bump.

## What upstream changed that mattered

- **Patch 005 superseded upstream.** `barotropic_slow_forcing_depth_evaluation`
  is now a native config key in `build_tripole` AND `build_latlon_bathy`
  (wired in both config lists), with CLI flag
  `--barotropic-slow-forcing-depth-evaluation` (choices
  `nemo_literal`/`min_rule_live` — same decision-90 semantics), main()
  forwarding on both lanes, and raise-gates (`nemo_literal` refused in
  incompatible combos). **Flag rename:** `--bt-slow-depth-eval` →
  `--barotropic-slow-forcing-depth-evaluation`.
  → patch 005 DROPPED;
  `templates/global_ocean/omip_faithful_card.yaml` extra_args updated to the
  new flag (comment records the rename; `requires_patches` never listed 005).
- **`run_omip_core2.py` heavy churn** (+1515/−77; new `--days`,
  `--synthetic-forcing`, `--forcing-scale` flags; `nemo_literal` raise-gates).
  `load_runoff_monthly` gained `regrid` ("idw4"/"volume_nearest"/"native").
  → patch 004 **regenerated** (same feature: `--runoff-file` override +
  `domain_cfg_file` plumb-through; 8 hunks ported, fesom + main calls,
  regrid-aware signature; NOT superseded upstream). Patches 003/007/008-010
  apply unchanged.
- **Upstream #2113 harness dialect landed:** new upstream template
  `config/templates/ocean/bench_harness.yaml` (`setup:` keys preset/steps/
  warmup_steps/timing_jsonl → `run_bench.py`, optional tripole lane with
  n_lat/levels/dt_seconds). It covers the runners bench template's `run:`
  lanes + tripole + nlev + dt overrides — but NOT `run.extra_args`
  passthrough (--no-x64 etc.) or H_max/lat_max overrides. Graduation
  decision deferred post-BENCH-campaign (disposition: backlog).
- **New upstream lanes dispositioned (backlog):**
  `template:ocean/bench_harness` (#2113 harness dialect, graduation
  candidate), `template:1d/ocean_convective_deepening` (#2103 ocean SCM case,
  run_tested upstream), `template:global_ocean/omip_latlon_kpp_cvmix`
  (CVMix/MOM6 KPP opt-in variant of omip_latlon_kpp).
  `ocean/bench_harness` registered in `_UPSTREAM_TEMPLATE_MODES` ("3d_ocean";
  registry parity is exact-set-tested).
- **License: MIT.** legoESM switched from PolyForm Noncommercial to MIT.
- **BENCH campaign surfaces UNCHANGED** (checked at the new pin):
  `BENCH_PRESETS` identical (orca1_like 360x278 latlon / 331 tripole, dt
  1200 s; orca025_like 1440x1116 / 1206, dt 300 s; orca12_like 4320x3350 /
  3146, dt 120 s; 74 wet levels, lat_max 80°); `bench.py` only added shared
  `BENCH_DEFAULT_STEPS`/`BENCH_DEFAULT_WARMUP_STEPS` (= 1000/5) constants;
  `run_bench.py` flags unchanged (defaults refactored to those constants);
  `EXPERIMENT_RECIPES["bench"] = "legoesm_nemo_like_v1"` unchanged;
  `recipes.py`/`recipe_map.py` unchanged between pins — no recipe renames.

## Patch chain (003-010 minus 005/006; names stable — no renumbering)

Pre-graduation `experiment.tag`s record `patch_sha256_<stem>` by name;
renumbering would orphan them.

| Patch | Disposition |
|---|---|
| `003-omip-core2-mpi.patch` | Kept; applies unchanged (new-file wrapper; upstream has no `run_omip_core2_mpi.py`) |
| `004-runoff-file-override.patch` | **Regenerated** against the new `run_omip_core2.py` (same feature; 8 hunks, regrid-aware `load_runoff_monthly`) |
| `005-bt-slow-depth-eval-decision90.patch` | **Dropped** — merged upstream as `--barotropic-slow-forcing-depth-evaluation` (flag renamed; see above) |
| `007-dino-tke-n2-stage-flag.patch` | Kept; applies unchanged |
| `008-omip2-latlon-bottom-drag.patch` | Kept; applies unchanged |
| `009-omip2-freshwater.patch` | Kept; applies unchanged |
| `010-omip2-auto-resume.patch` | Kept; applies unchanged — only IN CHAIN ORDER (context includes 009's output) |

## Verification (all green before tag)

- `sync_legoesm.sh` (staged): 23/23 templates full-import valid at the new
  pin; chain probe 6/6 in order → atomic pin write. (Green on the first run
  after pre-triage: dispositions + 004 regen + 005 drop + card flag rename
  landed before the run.)
- `sync_legoesm.sh --check-only`: 23/23 (full imports, recipe + consistency
  + lane gates — 171 lanes, 129 dispositions, all covered); README status
  block up to date.
- `apply_patches.sh --check`: 6/6 in chain order at the new pin.
- `../legoESM/.venv/bin/python -m pytest tests/test_templates.py`:
  258 passed (includes the env→manifest e2e against the pinned legoESM).
  (System python3.15 has no pytest module; the venv run is the gate.)
- `uv sync --extra dev`: rebuilt legoesm/legoesm-core (1.0.1) before
  validation; imports OK.
