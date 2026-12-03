---
issue: 64
---

# Issue #64 — garmin_sidescan: retire radar-style control panel; use marine_control only

## Issue Review
**Status**: complete
**When**: 2026-12-03 16:05 -05:00
**By**: Claude Code Agent (Claude Sonnet 5.5)

**Issue**: #64

### Scope Assessment

**Well-scoped?** Yes. One driver package (`garmin_sidescan`) plus its CI and README; the decision (keep `transmit` + `range_m` on marine_control, drop the radar surface and the GCV-10 `tvg`/`interference` controls) is stated. One gap: the issue does not say what happens to `commands.py` `build_tvg_cmd`/`build_interference_cmd` (still imported by `node.py`, tested in `test_commands.py`) or to the `expose_gcv10_controls` parameter and its README row. They become dead code once the controls go.
**Right repo?** Yes. The driver and its dependency list live in marine_tools. The companion UI change is tracked in rolker/rqt_operator_tools#82.
**Serves**: none stated (marine_tools keeps no goals document that was checked); in practice it removes the `marine_radar_control_msgs` dependency, which is step one of moving the driver into its own repo (#103).
**Design picture?** No change.
**Dependencies**: rqt_operator_tools#82 should land close behind, so the operator is not left without a control surface. #103 follows this issue.

**State of the existing WIP commit 81254ca (2026-11-12, unreviewed).** It touches the six right files (ci.yml, README, node.py, package.xml, test_safety.py, tools/verify_range_scale.py) and its direction matches the issue. It is a sound starting point for content, but it cannot be used as is. It was never built or tested, and it forked from jazzy at 5df5c11. origin/jazzy has since moved: a trial merge conflicts in `garmin_sidescan/garmin_sidescan/node.py` only (README auto-merges). The June-to-now driver work on jazzy is mostly shutdown and startup handling (#78, #92), which added `test_main_shutdown.py` and `test_shutdown_joins.py`. I found no range-ladder or auto-range commits in `5df5c11..origin/jazzy`, but jazzy's `node.py` still uses the radar mirror in places the WIP predates:
- `_controls['range']` is read at about L1008 (`commanded` range fed to `derive_sample_rate`) and written at about L1137 together with `_publish_control_set()`. The WIP replaces the mirror with `_commanded_range_m`; those jazzy sites must be moved to it, or the sample-rate derivation silently falls back.
- `test_main_shutdown.py` (stubs `_publish_control_set`) and `test_shutdown_joins.py` (`_controls={}`) are new on jazzy and carry the old names; `test_safety.py` asserts on `_controls['range']` in several places.
- `docs/gcv_protocol.md` and `commands.py` still describe TVG/interference.
- The WIP rewrites `verify_range_scale.py` to read marine_control `ControlSet` on `<ns>control/state`. That topic name is an assumption and must be checked against `marine_control_py`'s `ControlServer`.

### Principle Alignment

| Principle | Status | Notes |
|---|---|---|
| Only what's needed | OK | Removes a redundant surface and a cross-repo dependency. |
| Put each thing at the level it applies to | OK | Driver change in the driver repo; UI change in its own repo. |
| Keep one current design | OK | No design change; the decision is recorded in the issue. |
| Test what you change | Watch | The WIP was never built or tested. The new jazzy shutdown tests and `test_safety.py` rely on the removed names. |
| Never work around a bug in code we own | OK | The enum limit in `ControlServer` is left as is and enum support stays out of scope, as the issue says. |

### ADR Applicability

| ADR | Triggered | Notes |
|---|---|---|
| ADR-0013 (progress timeline) | Yes | This entry. |
| Others | No | No workspace infrastructure, ROS layer or dependency-policy change; the dependency is only removed. |

### Consequences

- Dead code and docs after removal: `build_tvg_cmd`, `build_interference_cmd`, their tests, the `expose_gcv10_controls` parameter and README row, and the TVG/interference rows in `docs/gcv_protocol.md`.
- Past bags recorded `RadarControlSet` on `state`; `verify_range_scale.py` loses the commanded-range overlay for them (the WIP notes this in its docstring).
- The README control section and topic table, `package.xml` and the `unh_marine_radar` clone in ci.yml all change (already in the issue's checklist).

### Recommendations

- Rebase or re-apply the WIP onto current origin/jazzy rather than merging it: take its intent, resolve the `node.py` conflict by hand, and move jazzy's new `_controls['range']` uses (about L1008 and L1137) onto `_commanded_range_m`.
- Update the shutdown tests added since June (`test_main_shutdown.py`, `test_shutdown_joins.py`) and the `test_safety.py` assertions for the removed names, and run the package tests (job count named) before the PR.
- Decide in the plan what happens to the now-unused `build_tvg_cmd` / `build_interference_cmd`, their tests, `expose_gcv10_controls` and the `docs/gcv_protocol.md` rows (remove, or keep the protocol docs and drop only the node wiring).
- Verify the `ControlServer` state topic name that `verify_range_scale.py` now subscribes to, and that `_reconcile_transmit_param` and the status heartbeat still reflect transmit state without the mirror (the issue's own checklist item).
- Coordinate merge order with rolker/rqt_operator_tools#82.

### Actions
- [ ] Rebase or re-apply the WIP onto current origin/jazzy rather than merging it: take its intent, resolve the `node.py` conflict by hand, and move jazzy's new `_controls['range']` uses (about L1008 and L1137) onto `_commanded_range_m`.
- [ ] Update the shutdown tests added since June (`test_main_shutdown.py`, `test_shutdown_joins.py`) and the `test_safety.py` assertions for the removed names, and run the package tests (job count named) before the PR.
- [ ] Decide in the plan what happens to the now-unused `build_tvg_cmd` / `build_interference_cmd`, their tests, `expose_gcv10_controls` and the `docs/gcv_protocol.md` rows (remove, or keep the protocol docs and drop only the node wiring).
- [ ] Verify the `ControlServer` state topic name that `verify_range_scale.py` now subscribes to, and that `_reconcile_transmit_param` and the status heartbeat still reflect transmit state without the mirror (the issue's own checklist item).
- [ ] Coordinate merge order with rolker/rqt_operator_tools#82.

## Checkpoint
**Status**: complete
**When**: 2026-12-03 16:05 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Decided-by**: host (the issue body already decides scope; every open action is how-to, not goal)
**After**: issue-actions
**Decision**: proceed

The issue's own Decision section drops the tvg/interference operator controls (GCV-10-only, the deployed unit is a GCV-20) and keeps transmit + range_m via marine_control. The five open actions are mechanism for the plan: re-apply the 2026-11-12 WIP (81254ca) onto current origin/jazzy and resolve node.py by hand; move jazzy's _controls['range'] uses (incl. derive_sample_rate) to the commanded range; update the shutdown tests and test_safety.py; verify the ControlServer state topic for tools/verify_range_scale.py and that the transmit reconcile and heartbeat hold; note merge order with rolker/rqt_operator_tools#82 (inline waterfall panel), which lands close to this one.

Host direction for the plan (owner may veto): remove the operator controls and the expose_gcv10_controls parameter if it gates only them; keep the protocol knowledge (docs/gcv_protocol.md TVG/interference rows, and the command builders if they are pure protocol encoders with their own tests), since the driver is moving to its own repository (#103) where the protocol notes are part of what it carries.

## Plan Authored
**Status**: complete
**When**: 2026-12-03 16:20 -04:00
**By**: Claude Code Agent (claude-sonnet-5-5)
**Plan**: `.agent/work-plans/issue-64/plan.md` at `044abb7`

Merge origin/jazzy into the branch (no rebase), resolve node.py by taking jazzy as base and re-applying the WIP removals, moving jazzy's `_controls['range']` uses onto `_commanded_range_m`. Remove the radar surface, tvg/interference controls and `expose_gcv10_controls`; keep `build_tvg_cmd`/`build_interference_cmd`, their tests and the gcv_protocol.md rows. Update the shutdown and safety tests, verify the ControlServer state topic, build and test with counted jobs.
