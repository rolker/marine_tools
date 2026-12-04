# Plan: garmin_sidescan: retire radar-style control panel; use marine_control only

## Issue

https://github.com/rolker/marine_tools/issues/64

## Context

`garmin_sidescan` runs two control surfaces: the radar-style `RadarControlSet`/`RadarControlValue` pair
(`~/state`, `~/change_state`, `_controls` mirror) and the marine_control `ControlServer` (`transmit`, `range_m`).
The issue keeps marine_control and drops the radar surface and the GCV-10-only tvg/interference controls
(deployed unit is a GCV-20). Branch `feature/issue-64` carries an unreviewed, never-built WIP commit 81254ca
(2026-11-12; ci.yml, README, node.py, package.xml, test_safety.py, verify_range_scale.py) forked at 5df5c11;
origin/jazzy is 223 commits ahead. A trial merge conflicts only in `garmin_sidescan/garmin_sidescan/node.py`.

## Approach

1. **Bring the branch up to jazzy by merge.** The branch is published, so no rebase. In the worktree:
   `git fetch origin && git merge origin/jazzy`. Expect one conflict, `node.py`; README auto-merges. Commit the
   merge (identity script first) before any further edits, so the resolution is one reviewable commit.
2. **Resolve node.py by hand, WIP intent over jazzy structure.** Take jazzy's file as the base (its shutdown
   work from #78 and startup work from #92 must survive untouched: join/stop ordering, `main` shutdown path,
   startup handling) and re-apply the WIP removals on top. Do not take the WIP side of any hunk outside the
   control-surface code. Check with `git diff origin/jazzy -- node.py`: the diff must contain only the
   control-surface removals and the `_commanded_range_m` moves.
3. **Remove the radar surface from node.py.** Delete the `marine_radar_control_msgs` import, `_pub_state`,
   the `~/change_state` subscription, `_publish_control_set`, `_on_control_value`, the `_controls` dict, the
   `expose_gcv10_controls` parameter and `_expose_gcv10`, and the `build_tvg_cmd`/`build_interference_cmd`
   imports. Keep the `~/set_transmit` service and the marine_control bindings.
4. **Move jazzy's mirror uses onto `_commanded_range_m`.** Sites on jazzy: the `_controls['range']` write at
   ~L585 (range-set success), the read at ~L1008 feeding `derive_sample_rate` (a missing value must keep the
   current fallback to 0.0), the write at ~L1137 (range request), and the `_publish_control_set()` calls at
   ~L631 and ~L1082 (drop; the transmit state still reaches `~/transmitting`, the `transmit` param via
   `_reconcile_transmit_param`, diagnostics and the marine_control `transmit` binding). Re-check
   `_reconcile_transmit_param` and the status heartbeat read nothing from `_controls`. Also reword the
   `_publish_tx_state` comment (WIP: "republishes the ControlSet on the next reconcile tick") to match
   jazzy: `_reconcile_transmit_param` (0.5 s timer) mirrors the state into the `transmit` parameter, and the
   `ControlServer` republishes `control/state` on that change and on its own 1 Hz heartbeat.
5. **Keep protocol knowledge.** Keep `docs/gcv_protocol.md` TVG/interference rows (L83, L469-470) and
   `commands.py` `build_tvg_cmd`/`build_interference_cmd` with their byte-exact tests in `test_commands.py`.
   They are pure encoders with their own tests, and the driver moves to its own repository in #103.
   Add one line to each builder's docstring: not wired to any control (GCV-10 only; unused on GCV-20).
   README states this in one sentence under the protocol notes. Not removing them is the chosen direction
   (host checkpoint); the owner may veto.
6. **Tests.** Update `test_safety.py` to the commanded-range attribute (jazzy asserts `_controls['range']`
   at L163/176/194/425/455/484; the stubs at L117/136 drop `_controls` and `_publish_control_set`). Update the
   two shutdown tests that landed after the WIP: `test_main_shutdown.py` (drop the `_publish_control_set`
   stub, ~L110) and `test_shutdown_joins.py` (drop `_controls={}`, ~L230; add `_commanded_range_m` if the
   code under test reads it). In `test_safety.py` the stub starts with `_commanded_range_m = 0.0`, so the
   failure-path asserts (L176/L194) read "unchanged from 0.0" rather than "attribute missing". Add one
   behavioural test: a fresh interpreter (`subprocess`, `python -I -c`) importing `garmin_sidescan.node`
   must not have `marine_radar_control_msgs` in `sys.modules`. The commanded-range path is already covered
   by the updated L425/455/484 cases. `grep` the tree for any remaining `_controls`,
   `RadarControl`, `expose_gcv10`.
7. **Packaging and CI.** Confirm `package.xml` no longer lists `marine_radar_control_msgs` and ci.yml no longer
   clones `unh_marine_radar` (both from the WIP; recheck after merge). Check `launch/` and any params file
   for `expose_gcv10_controls`.
8. **README.** Remove the "Operator controls (radar-style)" section, the `state`/`change_state` topic rows and
   the `expose_gcv10_controls` row; document marine_control (`transmit`, `range_m`) as the control surface.
9. **verify_range_scale.py.** The WIP reads marine_control `ControlSet` on `<ns>control/state`. Verify that
   name against `marine_control_py`'s `ControlServer` (its publisher topic and message type) before keeping it;
   the script is a bag tool, so also run it on one bag if a recent one is on the host. Past bags lose the
   commanded-range overlay (docstring already says so).
10. **Build and test.** From the package worktree, build first, then test:
    `MAKEFLAGS=-j4 ./build.sh --parallel-workers 2 --packages-up-to garmin_sidescan`, then
    `./test.sh --parallel-workers 2` (`test.sh` builds with no job count if `install/` is missing, so never
    run it first). `MAKEFLAGS` bounds make inside a package; `--parallel-workers` bounds colcon. Include
    flake8/pep257. Fix until green; list what ran.
11. **Merge-order note** in the PR: rolker/rqt_operator_tools#82 (inline waterfall panel) lands close to this
    change, so the operator keeps a control surface. Name the companion change beside it:
    `unh_echoboats_project11` `bizzyboat_project11/config/bizzyboat.yaml` (L952, verified), record
    `/bizzy/sensors/sidescan/garmin_sidescan/control/state` in place of `.../garmin_sidescan/state`
    (a separate PR in that repo; otherwise new bags carry no commanded range).

## Files to Change

| File | Change |
|------|--------|
| `garmin_sidescan/garmin_sidescan/node.py` | Merge-resolve; remove radar surface, tvg/interference, `expose_gcv10_controls`; `_commanded_range_m` |
| `garmin_sidescan/garmin_sidescan/commands.py` | Docstring note only (builders kept) |
| `garmin_sidescan/test/test_safety.py`, `test_main_shutdown.py`, `test_shutdown_joins.py` | Drop removed names; commanded-range asserts; one new test |
| `garmin_sidescan/README.md` | Drop radar section/topics/param row; marine_control as the surface |
| `garmin_sidescan/package.xml`, `.github/workflows/ci.yml` | Drop `marine_radar_control_msgs`, `unh_marine_radar` clone |
| `garmin_sidescan/tools/verify_range_scale.py` | Verify state topic; keep WIP rewrite |
| `garmin_sidescan/docs/gcv_protocol.md`, `test_commands.py` | Unchanged (kept on purpose) |

## Prior Art

The WIP commit 81254ca is the starting point for content; its direction is taken, its node.py text is not
(it predates #78/#92). The marine_control `ControlServer` binding for transmit/range already exists in
`node.py`. Nothing new is built.

## Serves

None (marine_tools keeps no goals or design document). In practice it removes the `marine_radar_control_msgs`
dependency, step one of moving the driver into its own repo (#103).

## Design Picture

No change to the design picture; the project has no design document.

## Principles Self-Check

| Principle | Consideration |
|---|---|
| Only what's needed | Removes a redundant surface and a cross-repo dependency; builders kept as protocol knowledge, not wired |
| Test what you change | Merge first, then tests updated and run with counted jobs before the PR |
| Never work around a bug in code we own | Enum limit in `ControlServer` stays; no enum support added |
| Keep one current design | README and docstrings updated with the code |

## ADR Compliance

| ADR | Triggered | How addressed |
|---|---|---|
| ADR-0013 | Yes | Plan Authored entry in progress.md |
| Others | No | Dependency only removed; no workspace infrastructure change |

## Consequences

| If we change... | Also update... | Included in plan? |
|---|---|---|
| Removal of `~/state` / `~/change_state` | rqt_sonar_waterfall inline panel (rqt_operator_tools#82) | No, separate repo; merge-order note |
| `_controls['range']` removal | `derive_sample_rate` input, shutdown tests | Yes (steps 4, 6) |
| `~/state` in the BizzyBoat record list | `unh_echoboats_project11` `bizzyboat_project11/config/bizzyboat.yaml` L952: record `.../garmin_sidescan/control/state` instead | No, separate repo; companion PR named in merge-order note (step 11) |
| Old bags with `RadarControlSet` | `verify_range_scale.py` overlay | Yes (documented, step 9) |
| Dependency removal | driver extraction #103 | No, follow-up |

## Open Questions

- Keeping the TVG/interference builders and protocol rows is the host's direction; the owner may veto.
- The `control/state` topic name in `verify_range_scale.py` matches `marine_control_py` `ControlServer` per the plan review; step 9 re-confirms it.

## Estimated Scope

Single PR.
