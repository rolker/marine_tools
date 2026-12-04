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

## Plan Review
**Status**: complete
**When**: 2026-12-03 16:10 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Verdict**: needs-work

**Issue**: #64 — garmin_sidescan: retire radar-style control panel; use marine_control only
**Plan**: `.agent/work-plans/issue-64/plan.md` at `044abb7`
**Branch**: `feature/issue-64`
**Serves**: None (marine_tools keeps no goals or design document; the project is not registered, so `project_setting.sh` has no record either). In practice it removes the `marine_radar_control_msgs` dependency ahead of the driver extraction (#103).

### Evaluation

| Dimension | Verdict | Notes |
|---|---|---|
| Scope | Good | One package plus its CI line; single PR. Verified: branch is 223 behind origin/jazzy, merge base 5df5c11, branch is published (origin/feature/issue-64 = 81254ca), so merge over rebase is justified and answers the issue review's rebase recommendation. |
| Issue alignment | Good | Every checklist item of the issue is a step (3, 4, 7, 8, transmit reconcile check in 4). The issue review's open question on builders/`expose_gcv10_controls`/protocol rows is decided (step 5, host direction). |
| File targeting | Good | Line numbers checked against origin/jazzy `node.py` (L585, L631, L1008, L1082, L1137, `_pub_state` L495, `_controls` L434) and the tests (`test_safety.py` L117/136/163/176/194/425/455/484, `test_main_shutdown.py` L110, `test_shutdown_joins.py` L230): all match. No launch or params file in the package references `expose_gcv10_controls`. |
| Consequences | Needs work | One cross-repo consumer of `~/state` is missing (finding 1). |
| Principle alignment | Good | Only what's needed, A change includes its consequences (apart from finding 1), Verify before claiming (step 2's `git diff origin/jazzy -- node.py` check, step 9's topic check). Keep one current design: no design document, README updated with the code. |
| ADR compliance | Good | ADR-0013 only (progress entries). Nothing else triggered. |
| ROS conventions | Good | `~/set_transmit` kept; marine_control `ControlServer` stays the control surface. Its state topic is `~/control/state` (`ControlSet`, RELIABLE + VOLATILE, 1 Hz heartbeat; `marine_control_py/control_server.py` L70, L118, heartbeat_period_s 1.0), which is what the WIP `verify_range_scale.py` reads, so step 9's name check is confirmed here. |

### Findings

1. **[Consequences]** (must-fix) — The BizzyBoat recording list records the topic being removed and not its replacement: `unh_echoboats_project11` `bizzyboat_project11/config/bizzyboat.yaml` L952 lists `/bizzy/sensors/sidescan/garmin_sidescan/state`, and no `.../garmin_sidescan/control/state` is recorded. After this change new bags carry no commanded range at all, so the `verify_range_scale.py` overlay that step 9 keeps (now reading `control/state`) is empty on new bags too, not only on past ones. Add a Consequences row for that repository (swap `state` for `control/state` in the record list) and track it as a companion change named in the merge-order note next to rqt_operator_tools#82.
2. **[Principle alignment / ROS conventions]** (must-fix) — Step 10's job count does not bound the build: `MAKEFLAGS=-j4` limits make inside one package, not colcon's parallel workers. `build.sh` forwards `"$@"` to `colcon build`, so name the count there (`./build.sh --parallel-workers 2`, optionally `--packages-up-to garmin_sidescan`). Run `build.sh` before `test.sh`: `test.sh` builds with no job count when `install/` is missing.
3. **[Principle alignment]** (suggestion) — Make step 6's new test concrete and behavioural: the commanded-range path is already covered by the updated L425/455/484 cases; for "no radar surface", a check that importing `garmin_sidescan.node` does not import `marine_radar_control_msgs` (fresh interpreter) is simpler than asserting on publishers of a stub node, which tests framework glue.
4. **[File targeting]** (suggestion) — In `test_safety.py`, the stub's `_commanded_range_m` needs a known start value (for example 0.0) so the failure-path assertions at L176/L194 (`'range' not in node._controls`) become "unchanged from the start value", not "attribute missing".
5. **[Issue alignment]** (suggestion) — The WIP comment in `_publish_tx_state` says the panel learns transmit state "on the next reconcile tick"; the ControlServer also republishes on its own 1 Hz heartbeat. Check the comment against jazzy's `_reconcile_transmit_param` (0.5 s timer, L510) when resolving the merge so it states what actually happens.
6. **[Record]** (suggestion) — The `## Plan Authored` entry's `**When**` carries `-04:00`; local time in December is `-05:00`.

### Summary

A sound, well-verified plan: the merge strategy, the node.py resolution rule and every jazzy site and test line it names check out, and the host direction on the TVG/interference encoders and protocol rows is carried through. Two amendments before implementation: the BizzyBoat recording list consequence, and a real job count for the build.

### Recommended Actions

- [ ] Add a Consequences row and merge-order note for the BizzyBoat record list (`unh_echoboats_project11` `bizzyboat_project11/config/bizzyboat.yaml` L952: replace `.../garmin_sidescan/state` with `.../garmin_sidescan/control/state`), tracked as a companion change.
- [ ] Change step 10 to `./build.sh --parallel-workers 2` (then `./test.sh --parallel-workers 2`), build first.
- [ ] Optional: tighten the new test (finding 3) and the stub start value (finding 4); fix the comment (finding 5) during the merge.

## Checkpoint
**Status**: complete
**When**: 2026-12-03 16:11 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Decided-by**: host (plan review needs-work with two must-fixes; revise is the host's answer at plan)
**After**: plan
**Decision**: revise

Must-fixes for plan-task to take in: (1) add a Consequences row and companion change for unh_echoboats_project11 bizzyboat_project11/config/bizzyboat.yaml L952: record .../garmin_sidescan/control/state in place of .../garmin_sidescan/state, named in the merge-order note beside rolker/rqt_operator_tools#82; (2) step 10: ./build.sh --parallel-workers 2 (optionally --packages-up-to garmin_sidescan) with MAKEFLAGS=-j4, build before test.sh. Take the four suggestions too where cheap.

Parked: the owner asked to start nothing new on 2026-12-03 (end of session); plan-task is the next dispatch on resume.

## Plan Authored
**Status**: complete
**When**: 2026-12-04 09:00 -05:00
**By**: Claude Code Agent (claude-sonnet-5-5)
**Plan**: `.agent/work-plans/issue-64/plan.md` at `b4a09b2` (revision of `044abb7`)

Revised per the plan review and host checkpoint. Added a Consequences row and a companion change for `unh_echoboats_project11` `bizzyboat_project11/config/bizzyboat.yaml` L952 (verified; record `.../garmin_sidescan/control/state` in place of `.../state`), named in the merge-order note beside rolker/rqt_operator_tools#82. Step 10 now builds first with `MAKEFLAGS=-j4 ./build.sh --parallel-workers 2 --packages-up-to garmin_sidescan`, then `./test.sh --parallel-workers 2`. Took the suggestions: a fresh-interpreter "no `marine_radar_control_msgs` import" test, a 0.0 start value for the stub's `_commanded_range_m`, a step to correct the `_publish_tx_state` comment against `_reconcile_transmit_param` (0.5 s) and the 1 Hz ControlServer heartbeat, and the -05:00 offset.

## Plan Review
**Status**: complete
**When**: 2026-12-04 08:49 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Verdict**: needs-work

**Issue**: #64 — garmin_sidescan: retire radar-style control panel; use marine_control only
**Plan**: `.agent/work-plans/issue-64/plan.md` at `b4a09b2`
**Branch**: `feature/issue-64`
**Serves**: None (marine_tools keeps no goals or design document). In practice it removes the `marine_radar_control_msgs` dependency, step one of moving the driver into its own repo (#103).

Second review, of the revision `b4a09b2` against the first review at `044abb7`.

### Evaluation

| Dimension | Verdict | Notes |
|---|---|---|
| Scope | Good | Unchanged by the revision; single PR. |
| Issue alignment | Good | Prior suggestion 5 taken (step 4 rewords the `_publish_tx_state` comment). The new wording checks out: jazzy `_reconcile_transmit_param` calls `self._control_server.publish_state()` (node.py L746-747) on the change, and `ControlServer` has a 1 s heartbeat. |
| File targeting | Good | Prior suggestion 4 taken (stub `_commanded_range_m = 0.0`, failure-path asserts read "unchanged from 0.0"). |
| Consequences | Good | Prior must-fix 1 closed: new row and step 11 companion note for `unh_echoboats_project11` `bizzyboat_project11/config/bizzyboat.yaml` L952; re-verified, that line is `/bizzy/sensors/sidescan/garmin_sidescan/state`. |
| Principle alignment | Needs work | Prior must-fix 2 closed for the build (`MAKEFLAGS=-j4 ./build.sh --parallel-workers 2 --packages-up-to garmin_sidescan`; `build.sh` forwards `"$@"` to `colcon build`, build before test). The revision introduced two defects (findings 1, 2). |
| ADR compliance | Good | ADR-0013 only. |
| ROS conventions | Good | Unchanged; `control/state` topic confirmed in the first review. |

### Findings

1. **[Principle alignment]** (must-fix) — Step 6's new test uses `python -I -c`. `-I` ignores `PYTHONPATH`, which is where ROS and the colcon overlay put `rclpy` and `garmin_sidescan`: checked here, with jazzy sourced `python3 -I -c "import rclpy"` raises `ModuleNotFoundError`. The test would fail on import, or pass without checking anything if it only reads the subprocess output. Use `sys.executable` without `-I`, inheriting the test environment, and assert the subprocess exits 0.
2. **[Principle alignment]** (must-fix) — Step 10 builds only `--packages-up-to garmin_sidescan`, then runs `./test.sh --parallel-workers 2`, which runs `colcon test` on every package under `sensors_ws/src` (bag_analysis, kongsberg_em_bridge, marine_tools, sound_speed_bridge, zda_serial_bridge too). `install/` does not exist in this package worktree yet, so those packages stay unbuilt, and colcon-cmake's test step asserts the build directory exists, so the ament_cmake `marine_tools` package errors. Scope the test the same way (`./test.sh --parallel-workers 2 --packages-select garmin_sidescan`), or drop `--packages-up-to` from the build. (The first review offered `--packages-up-to` as an option without making this point.)
3. **[Record]** (nit) — The revision's `## Plan Authored` `**When**` (2026-12-04 09:00 -05:00) is a placeholder, not a clock reading; it is later than this review (08:49).

### Summary

Both earlier must-fixes are closed, and the suggestions taken in are correct. The revision added two small defects of its own, both in commands an implementer would run as written: the `-I` flag in the new test and the test step's scope. Each is a one-line change. The host may make it in the plan, or pass it to the implement dispatch, without another plan round.

### Recommended Actions

- [ ] Step 6: run the fresh-interpreter import check with `sys.executable` and the inherited environment (no `-I`), and assert exit 0.
- [ ] Step 10: `./test.sh --parallel-workers 2 --packages-select garmin_sidescan`, or build the whole workspace instead of `--packages-up-to`.

## Checkpoint
**Status**: complete
**When**: 2026-12-04 08:49 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Decided-by**: host (second plan review: both earlier must-fixes closed; the two new must-fixes are one-line, mechanical test-command corrections with the fix stated and verified by the reviewer, so they go into the implement handoff as directions instead of a third plan round)
**After**: plan
**Decision**: proceed

Directions for the implement pass, from the Plan Review at 6ed194d:
- M1 (step 6 test): do not run the fresh-interpreter check with `python -I`: -I drops PYTHONPATH, where the ROS underlay and build overlay put rclpy and garmin_sidescan (reviewer confirmed `python3 -I -c "import rclpy"` fails with jazzy sourced). Run it with `sys.executable` and no -I, inheriting the test environment, and assert exit 0.
- M2 (step 10 test command): the build covers only garmin_sidescan, so test only it: `./test.sh --parallel-workers 2 --packages-select garmin_sidescan` (after `MAKEFLAGS=-j4 ./build.sh --parallel-workers 2 --packages-up-to garmin_sidescan`).
Record nit: the revision's `## Plan Authored` **When** (2026-12-04 09:00 -05:00) is a placeholder, later than the review at 08:49; left as is.

## Implementation
**Status**: complete
**When**: 2026-12-04 08:53 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Branch**: feature/issue-64 at `ce5c0c5`

- Merged origin/jazzy (`424feb9`). The one conflict, `garmin_sidescan/node.py`, was resolved from jazzy's file with the control-surface removals re-applied: no `marine_radar_control_msgs` import, no `~/state` publisher, `~/change_state` subscription, `_publish_control_set`, `_on_control_value`, `_controls`, `expose_gcv10_controls`/`_expose_gcv10`, and no tvg/interference/`LOW_MED_HIGH` imports. `_commanded_range_m` replaces the mirror at startup, in `_make_sonar_msg` (0.0 when none commanded, as before) and on an accepted `range_m`. The status heartbeat's control-set republish is gone. `git diff origin/jazzy -- node.py` holds only these changes, so the #78 shutdown and #92 startup work is untouched.
- The `_publish_tx_state` comment now says that `_reconcile_transmit_param` (0.5 s) mirrors the state into `transmit` and that `ControlServer` republishes `control/state` on that change and on its 1 Hz heartbeat. The ControlServer comment no longer says TVG/interference "await enum support"; they are GCV-10 only.
- Tests: `test_main_shutdown.py` drops the `_publish_control_set` stub and `test_shutdown_joins.py` drops `_controls={}`; the WIP `test_safety.py` changes merged cleanly. A new test, `test_safety.py::test_node_import_does_not_load_radar_control_msgs`, follows M1: a subprocess runs `sys.executable` without `-I`, imports `garmin_sidescan.node`, and must exit 0 with `marine_radar_control_msgs` absent from `sys.modules`. The radar msgs package is installed in this environment, so the old code would fail the test.
- `commands.py`: the docstrings of `build_tvg_cmd` and `build_interference_cmd` now say they are wired to no control (GCV-10 only; unused on GCV-20). The builders and their byte-exact tests stay. In the README, the existing TVG/interference sentence under Operator controls was reworded to say the same. I did not add a second sentence under Protocol notes, because it would repeat this one.
- `package.xml`, `ci.yml`, `launch/` and the README have no remaining `marine_radar_control_msgs`, `unh_marine_radar`, `expose_gcv10`, `change_state` or `RadarControl`. A grep of the tree finds only the kept `commands.py` builders and `test_commands.py`.
- `verify_range_scale.py`: kept the WIP rewrite. The topic was checked against `marine_control_py` `ControlServer`: `state_topic='~/control/state'`, `ControlSet`, with item name = parameter name (`range_m`) and a 1.0 s heartbeat. The script was not run on a bag: no bag on this host carries `garmin_sidescan/debug/raw` (the 2026-08 bizzyboat_sonar bags have only `raw_status`/`raw_config`), and no bag records `garmin_sidescan/control/state`.
- Build (M2): `MAKEFLAGS=-j4 ./build.sh --parallel-workers 2 --packages-up-to garmin_sidescan` gave `Summary: 1 package finished`.
- Test (M2): `./test.sh --parallel-workers 2 --packages-select garmin_sidescan` gave `98 passed, 16 warnings` / `Summary: 98 tests, 0 errors, 0 failures, 0 skipped`, with flake8 and pep257 included. The first run failed pep257/flake8 D205/D400 on the reworded `_request_transmit` docstring; that was fixed in `ce5c0c5`.
- Left open, outside this pass: the merge-order note for the PR (rolker/rqt_operator_tools#82, and the `unh_echoboats_project11` `bizzyboat.yaml` L952 record-list swap to `.../garmin_sidescan/control/state`). Nothing was pushed.

## Local Review (Pre-Push)
**Status**: complete
**When**: 2026-12-04 08:59 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Verdict**: changes-requested

**Branch**: feature/issue-64 at `6727937`
**Base**: origin/jazzy
**Depth**: Deep (reason: 275 changed lines outside .agent, 200+; ci.yml override trigger)
**Must-fix**: 2 | **Suggestions**: 3
**Round**: 1 | **Ship**: continue — round 1: 2 must-fix; first round always re-reviews after fixes

Specialists: static (ament_flake8, ament_pep257, yamllint, xmllint: clean; 56 focused tests pass), governance, plan drift, Claude adversarial, Gemini (ran, complete), Codex (ran, complete). `verify_range_scale.py` topic, type, item name (`range_m`) and value format (`repr(float)`) checked against marine_control_py `ControlServer` source: match. Not running it on a bag is acceptable. Skipping the second README sentence under Protocol notes is acceptable: the Operator controls paragraph says it, and gcv_protocol.md keeps the rows. Out of scope, for the PR text: bizzyboat.yaml L952 record `.../garmin_sidescan/control/state` (and stale comment L936-937); rqt_operator_tools#82 merge order.

### Findings
- [x] (must-fix) tools/README.md still says the overlay comes from the `state` topic's commanded-range mirror; name `control/state` `range_m` and say pre-migration bags omit it (Claude adversarial + Codex) — `garmin_sidescan/tools/README.md:31-32`
- [x] (must-fix) README Operator controls overstates: the transmit row says "reconciled from the device ... so the panel never lies", but the reconcile mirrors the driver's command-tracked `_transmitting`, not the device status frame (`_device_transmitting`); and "a launch override reach the same controls" is false for `transmit` (the reconcile reverts it; startup is `transmit_on_startup`) (Codex) — `garmin_sidescan/README.md:99-103`
- [x] (suggestion) `_commanded_range_m` starts at the `range_m` parameter before the startup range send, so a failed startup send still leaves it set (pre-existing on jazzy); init to 0.0 or reword the comment that says it is set on success (Gemini) — `garmin_sidescan/garmin_sidescan/node.py:428`
- [x] (suggestion) README range row: say that runtime values outside `range_min_m`..`range_max_m` (and 0) are now rejected, not clamped as the radar path did (Claude adversarial) — `garmin_sidescan/README.md:104`
- [x] (suggestion) Pre-existing race, follow-up issue rather than this PR: the startup thread's range send can overwrite an operator `range_m` set during the ~0.9 s OFF repeats, leaving `control/state` showing the operator value (Codex) — `garmin_sidescan/garmin_sidescan/node.py:565` (deferred: predates the branch; host parked it for a follow-up issue the owner approves)

## Implementation
**Status**: complete
**When**: 2026-12-04 09:00 -05:00
**By**: Claude Code Agent (claude-opus-5-5)

**Branch**: feature/issue-64 at `61d88b5`
**Addressed**: Local Review (Pre-Push) at `6727937` (2026-12-04 08:59 -05:00)
**Commits**: 10e1684, 176a0a5, 2fb523e, 61d88b5

### Actions
- [x] tools README names the overlay source as the `range_m` item of the driver's `control/state`; bags recorded before the marine_control migration have no `control/state`, so the overlay is omitted (matches `verify_range_scale.py` state_topic match) — `garmin_sidescan/tools/README.md:31-35`
- [x] README transmit row now says it mirrors the driver's last commanded state (`_transmitting`, a failed OFF still reads as on) via the 0.5 s reconcile, not the device status frame, whose disagreement is a WARN on the `garmin_sidescan: transmit` diagnostic; launch text now says only `range_m` takes a launch override (sent once at startup when above 0), transmit at startup comes from `transmit_on_startup`, and a `transmit` launch override is reverted by the reconcile. The matching node.py comment at the `transmit` declaration was corrected the same way — `garmin_sidescan/README.md:98-106`, `garmin_sidescan/garmin_sidescan/node.py:353`
- [x] `_commanded_range_m` now starts at 0.0 and is set only when a range command sends (startup send or accepted `range_m` change); comment made true. test_safety.py fakes already start at 0.0, so no test change — `garmin_sidescan/garmin_sidescan/node.py:425-430`
- [x] README range row: a runtime value outside `range_min_m`..`range_max_m` (0 included) is rejected, not clamped as the old radar-style control did, and so is a change whose send fails (checked against `_on_param_set` + `range_in_bounds`) — `garmin_sidescan/README.md:109`
- [x] Startup range send can overwrite an operator `range_m` set during the OFF repeats — `garmin_sidescan/garmin_sidescan/node.py:565` (deferred: predates the branch; host parked it for a follow-up issue the owner approves)

### Checks
- `MAKEFLAGS=-j4 ./build.sh --parallel-workers 2 --packages-up-to garmin_sidescan`: `Summary: 1 package finished [5.12s]`
- `./test.sh --parallel-workers 2 --packages-select garmin_sidescan`: `98 passed, 16 warnings in 12.41s`; `Summary: 98 tests, 0 errors, 0 failures, 0 skipped`
- Every fix commit ran all pre-commit hooks. The four untracked cross-model review files were left in place, not committed.

## Local Review (Pre-Push)
**Status**: complete
**When**: 2026-12-04 09:03 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Verdict**: approved

**Branch**: feature/issue-64 at `9c511c0`
**Base**: origin/jazzy
**Depth**: Deep (reason: whole-diff classification unchanged from round 1: ci.yml override trigger, 200+ changed lines; fix round may not lower it)
**Must-fix**: 0 | **Suggestions**: 3
**Round**: 2 | **Ship**: recommended — no must-fix findings; remaining suggestions can be applied or tracked

Round 1 findings closed: M1 (tools README names `control/state` `range_m`), M2 (README transmit/launch claims), S1 (`_commanded_range_m` starts at 0.0; set only after a successful send at node.py:568 and :1047; one reader at :923, down channel forced to 0; 0.0 falls through cleanly to `sample_rate_hz` in `derive_sample_rate`; rebind is GIL-atomic), S2 (range rejection note). S3 stays deferred (pre-existing). Specialists: static (ament_flake8/pep257 in the suite, yamllint, xmllint: clean; build OK; 98 garmin_sidescan tests pass), governance and plan drift (fix diff is docs + one init value; tools/README.md outside the plan's file list as a consequence of verify_range_scale.py, acceptable), Claude adversarial, Gemini (ran, complete), Codex (ran, complete). Codex rated the overlay label and the bizzyboat recorder as must-fix; downgraded: the first is wording on a dev-only diagnostic in a GCV-unreachable startup case, the second is outside this repo and already carried as a companion item since round 1. Out of scope, for the PR text (unchanged): bizzyboat.yaml L952 still records `.../garmin_sidescan/state`, so new bags lose the overlay until it lists `.../garmin_sidescan/control/state`; rqt_operator_tools#82 merge order. For the S3 follow-up issue: the `range_m` parameter (and so `control/state`) keeps the launch value when the startup range send fails, with no reconcile like `transmit` has (pre-existing).

### Findings
- [ ] (suggestion) tools README calls the overlay "the commanded range", but it is the `range_m` parameter: after a failed startup send it shows the launch value while `_commanded_range_m` stays 0 (Codex reproduced; Gemini, Claude adversarial concur); say "the `range_m` value advertised on `control/state`" or similar — `garmin_sidescan/tools/README.md:32`
- [ ] (suggestion) transmit wording: README row says "last commanded" state, wrong after a failed ON (reads off); node.py comment says the status frame "is not read here", but `_on_status` reads it for the diagnostic; say "tracked transmit state (failed OFF reads on, failed ON reads off)" and "not used for this parameter" — `garmin_sidescan/README.md:106`, `garmin_sidescan/garmin_sidescan/node.py:353`
- [ ] (suggestion) README overview still says the TCP frames are "transmit/range/TVG; works on both generations", now contradicting the operator section's "GCV-10 only" for TVG (pre-existing line, contradiction sharpened by the branch) — `garmin_sidescan/README.md:54`

## Checkpoint
**Status**: complete
**When**: 2026-12-04 09:04 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Decided-by**: host (round 2 pre-push review approved, no must-fix; branch up to date with origin/jazzy)
**After**: publish
**Decision**: publish

Project pass: no host full pre-commit pass (run-issue step 4: project handoffs commit with every hook). Round 2 (bcc9153) left three wording suggestions, open for triage and the owner's merge question: tools/README.md:32 overlay label ("commanded range" is the range_m parameter value); README.md:106 "last commanded" transmit wording after a failed ON, and node.py:353 comment ("status frame is not read here", but _on_status reads it for the diagnostic); README.md:54 TVG line contradicts "GCV-10 only" (predates the branch). S3 (startup range send can overwrite an operator range_m; predates the branch) is parked for an owner-approved follow-up issue.

## Integrated Review
**Status**: complete
**When**: 2026-12-04 09:05 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Reviews-read**: none

**PR**: #105 at `a99de07`
**Sources**: 2 (Local Review (Pre-Push) @ `9c511c0` (covers a99de07 via bookkeeping), CI rollup)
**Cross-source confirmations**: 0
**CI**: pending

No GitHub reviews or conversation comments on the PR (no Copilot review requested; not a gap). Round 1 pre-push findings (`6727937`) are all closed by the round 2 review; its S3 stays deferred, see last bullet. The three round 2 suggestions were checked against the code at the head and are all valid wording issues; none is a must-fix, so none blocks the merge. They are open for the owner's merge question: apply before merge, or merge as is.

### Findings
- [x] (suggestion, Local Review (Pre-Push) @ 9c511c0) tools README calls the overlay "the commanded range", but `verify_range_scale.py` reads the `range_m` parameter from `control/state`; after a failed startup range send that is the launch value while `_commanded_range_m` stays 0 (node.py:566-570). Fix: "the `range_m` value advertised on the driver's marine_control `control/state` topic" — `garmin_sidescan/tools/README.md:32`
- [x] (suggestion, Local Review (Pre-Push) @ 9c511c0) transmit wording: the README row says the parameter mirrors the "last commanded" transmit state, but `transmit_state_after` keeps the prior state on a failed ON (node.py:233-244), so a failed ON reads off; and the node.py comment says "the device status frame is not read here", while `_on_status` (node.py:709) reads it for the diagnostic. Fix: "tracked transmit state (a failed OFF reads on, a failed ON reads off)" and "the device status frame is not used for this parameter" — `garmin_sidescan/README.md:106`, `garmin_sidescan/garmin_sidescan/node.py:353-355`
- [x] (suggestion, Local Review (Pre-Push) @ 9c511c0) README overview still lists the TCP frames as "transmit/range/TVG; works on both generations", contradicting the operator section's "GCV-10 only (TVG is display-side on the GCV-20)" (README.md:111-112). Line predates the branch; the branch sharpened the contradiction. Fix: e.g. "transmit/range on both generations; TVG/interference GCV-10 only" — `garmin_sidescan/README.md:54`
- [x] (suggestion, Local Review (Pre-Push) @ 6727937) startup thread's range send can overwrite an operator `range_m` set during the ~0.9 s OFF repeats; also the `range_m` parameter keeps the launch value when the startup send fails, with no reconcile like `transmit` has — `garmin_sidescan/garmin_sidescan/node.py:565` (deferred: predates the branch; host parked it for a follow-up issue the owner approves)

### False positives

## Checkpoint
**Status**: complete
**When**: 2026-12-04 09:06 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Decided-by**: host (findings: three verified wording suggestions, each a one-line doc or comment fix; address is the host's answer, merging past them is the owner's)
**After**: findings
**Decision**: address

Fix the three open suggestions of the Integrated Review at 8ea5cee: S1 tools/README.md:32 overlay label (the range_m value on control/state, not the commanded range; a failed startup send shows the launch value); S2 README.md:106 transmit wording (a failed ON keeps the previous state) and the node.py:353-355 comment (_on_status reads the status frame for the diagnostic); S3 README.md:54 TVG line contradicts "GCV-10 only". The deferred startup-range item stays deferred for the owner's follow-up issue.

## Implementation
**Status**: complete
**When**: 2026-12-04 09:08 -05:00
**By**: Claude Code Agent (claude-opus-5-5)

**PR**: #105 at `2d47ed2`
**Addressed**: Integrated Review at `a99de07` (2026-12-04 09:05 -05:00)
**Commits**: 4bb77bf, 0e4cf5e, 2d47ed2

Each sentence checked against node.py and commands.py: the overlay reads the `range_m` item of `control/state` (verify_range_scale.py:133); `transmit_state_after` returns `prior` on a failed ON; `_on_status` sets `_device_transmitting`, used only by the transmit diagnostic; commands.py marks the TVG and interference encoders GCV-10 only. Build: `Summary: 1 package finished` (stderr is the usual setuptools pytest-repeat egg warning). Tests: `Summary: 98 tests, 0 errors, 0 failures, 0 skipped` (flake8 and pep257 included). The four review-* scratch files stay untracked.

### Actions
- [x] tools README overlay labelled as the `range_m` value advertised on `control/state`, noting it shows the launch value after a failed startup send — `garmin_sidescan/tools/README.md:31-33`
- [x] transmit row now "tracked transmit state (a failed OFF reads on, a failed ON keeps the previous state) ... not taken from the device status frame"; node.py comment says the status frame is not used for this parameter and `_on_status` reads it only for the transmit diagnostic — `garmin_sidescan/README.md:106`, `garmin_sidescan/garmin_sidescan/node.py:353-357`
- [x] README overview TCP line now "transmit/range on both generations; TVG/interference GCV-10 only" — `garmin_sidescan/README.md:54-55`
- [x] startup range send vs operator `range_m`, no range reconcile — `garmin_sidescan/garmin_sidescan/node.py:565` (deferred: predates the branch; parked for the owner-approved follow-up issue, unchanged this pass)

## Local Review
**Status**: complete
**When**: 2026-12-04 09:08 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Verdict**: approved

**PR**: #105 at `14d4852`
**Depth**: Light (reason: narrow re-review of the fix diff 8ea5cee..14d4852 per handoff: 3 files, +12/-9, docs and one code comment; no cross-model reviewers per handoff)
**Must-fix**: 0 | **Suggestions**: 0

Each of the three Integrated Review suggestions is closed, checked against the code at the head: the tools README overlay matches verify_range_scale.py:133 (reads the `range_m` item of `control/state`) and the failed-startup-send note matches node.py:568-572 (`_commanded_range_m` only set on success, parameter keeps the launch value); the transmit row and the node.py comment match `transmit_state_after` (failed ON returns `prior`) and `_on_status`/`_device_transmitting`, used only by the transmit diagnostic (node.py:968); the overview TCP line now agrees with commands.py (TVG and interference encoders GCV-10 only) and README.md:111-112. No new contradictions introduced. Cross-model: skipped (narrow fix check, per handoff). The four untracked review-* files remain uncommitted.

### Findings
- [ ] No issues found. LGTM.

## Integrated Review
**Status**: complete
**When**: 2026-12-04 09:09 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Reviews-read**: none

**PR**: #105 at `244a9f5`
**Sources**: 2 (Local Review @ `14d4852` (covers 244a9f5 via bookkeeping), CI rollup)
**Cross-source confirmations**: 0
**CI**: pending

Second triage, after the fix pass. No GitHub reviews or conversation comments on the PR (no Copilot review requested; not a gap). The three wording suggestions ruled in the Integrated Review at `a99de07` are closed at the head, spot-checked here: `garmin_sidescan/tools/README.md:30-34` labels the overlay as the `range_m` value on `control/state` with the failed-startup-send note; `garmin_sidescan/README.md:106` and `garmin_sidescan/garmin_sidescan/node.py:353-357` describe the tracked transmit state and the status frame's diagnostic-only use; `garmin_sidescan/README.md:54-55` now reads "transmit/range on both generations; TVG/interference GCV-10 only". The PR-mode Local Review at `14d4852` approved with 0 findings. The round 2 pre-push entry at `9c511c0` is stale (code changed since) and its three findings were ruled in the `a99de07` triage and are fixed. CI: run on 244a9f5 and 14d4852 still in progress at triage; a99de07 passed. The startup-range item (operator `range_m` overwrite during startup, no range reconcile; predates the branch) stays deferred for the owner's follow-up issue, as ruled at `a99de07`.

### Findings
- [x] (suggestion, Local Review (Pre-Push) @ 6727937) startup thread's range send can overwrite an operator `range_m` set during the ~0.9 s OFF repeats; the `range_m` parameter keeps the launch value when the startup send fails, with no reconcile like `transmit` has — `garmin_sidescan/garmin_sidescan/node.py:565` (deferred: predates the branch; parked for the owner-approved follow-up issue)

### False positives

## Local Review
**Status**: complete
**When**: 2026-12-04 09:12 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Verdict**: changes-requested

**PR**: #105 at `d353a18`
**Depth**: Deep (reason: cold read, cross-model only: codex, per handoff)
**Must-fix**: 1 | **Suggestions**: 2

Codex ran and completed (EXIT=0). Findings are Codex's, judged by the lead; the lead confirmed finding 1 against the BizzyBoat platform repo.

### Findings
- [x] (must-fix) Companion-change list in the PR body misses `bizzyboat_project11/scripts/record_sidescan_debug.sh` (unh_echoboats_project11), which still records `${NODE}/change_state` (L40) and `${NODE}/state` (L49); it must record `control/change` and `control/state` or new debug captures lose the range overlay and command history — PR body, merge-order section (resolved by the host: the PR 105 body now lists `unh_echoboats_project11` `bizzyboat_project11/scripts/record_sidescan_debug.sh` L40/L49 (`change_state`/`state` → `control/change`/`control/state`) as a companion change; no repo change)
- [x] (suggestion) `range_m` descriptor advertises 0.0..range_max_m, so the now-sole panel offers values below range_min_m that the node rejects; expose the real runtime bounds while keeping the startup 0 sentinel (predates this PR; design call) — `garmin_sidescan/garmin_sidescan/node.py:352` (deferred: predates this branch and is a design call (0 is the startup sentinel); parked by the host for an owner-approved follow-up)
- [x] (suggestion) The import-only test passes even if the marine_control bindings vanish; add a node-level check that `transmit` and `range_m` are bound and the retired endpoints are absent — `garmin_sidescan/test/test_safety.py:551`

## Implementation
**Status**: complete
**When**: 2026-12-04 09:17 -05:00
**By**: Claude Code Agent (claude-opus-5-5)

**PR**: #105 at `129e0c1`
**Addressed**: Local Review at `d353a18` (2026-12-04 09:12 -05:00)
**Commits**: e50f842, 129e0c1

### Actions
- [x] PR body companion-change list missed `record_sidescan_debug.sh` — PR body, merge-order section (resolved by the host: PR 105 body now lists `unh_echoboats_project11` `bizzyboat_project11/scripts/record_sidescan_debug.sh` L40/L49 `change_state`/`state` → `control/change`/`control/state`; no repo change)
- [x] Import-only test would pass if the marine_control bindings vanished — `garmin_sidescan/test/test_safety.py:551`: new `test_node_exposes_transmit_and_range_only_through_marine_control` builds a real node (sockets and `_send` faked, as in `test_shutdown_joins.py`), checks the ControlSet carries `transmit` (bool, group sonar) and `range_m` (float, m, max = `range_max_m`), that `~/control/state` and `~/control/change` exist, and that `~/state` and `~/change_state` do not. Mutation check: removing the `range_m` binding makes it fail.
- [x] `range_m` descriptor allows 0.0 below `range_min_m` — `garmin_sidescan/garmin_sidescan/node.py:352` (deferred: predates this branch and is a design call (0 is the startup sentinel); parked by the host for an owner-approved follow-up)

### Checks
- `MAKEFLAGS=-j4 ./build.sh --parallel-workers 2 --packages-up-to garmin_sidescan`: `Summary: 1 package finished`
- `./test.sh --parallel-workers 2 --packages-select garmin_sidescan`: `99 passed` / `Summary: 99 tests, 0 errors, 0 failures, 0 skipped`
- Untracked `review-*` files under `.agent/work-plans/issue-64/` left uncommitted. Not pushed.

## Local Review
**Status**: complete
**When**: 2026-12-04 09:17 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Verdict**: approved

**PR**: #105 at `c4bd171`
**Depth**: Deep (reason: round 3 convergence check per handoff; scope = the cold read's findings at `eb310f6` and the fix diff eb310f6..c4bd171 excluding .agent)
**Must-fix**: 0 | **Suggestions**: 0

Both actioned cold-read findings are closed. The PR body's new companion-change bullet for `unh_echoboats_project11` `bizzyboat_project11/scripts/record_sidescan_debug.sh` matches the script on disk (`${NODE}/change_state` at L40, `${NODE}/state` at L49). The new test `test_node_exposes_transmit_and_range_only_through_marine_control` (e50f842) is behavioural: it builds a real node with `_open_mcast` and `_send` faked (same pattern as test_shutdown_joins.py), reads the ControlSet from `build_control_set()` and the node's real publisher/subscription topic names; no live graph or spin, no timing assertion, and the node is destroyed (threads joined) in a finally with `rclpy.try_shutdown()` after. Ran it 3 times at c4bd171: pass each time (about 1.3 s). Mutation check in a scratch script: re-adding a `~/state` publisher, re-adding a `~/change_state` subscription, or dropping the `transmit` binding each makes it fail. The fix pass's 99-test run is not re-run here. Cross-model: skipped (round-3 convergence check, per handoff). The two deferred items (range_m descriptor lower bound, startup range send) stay with the owner's follow-up. The untracked review-* files remain uncommitted.

### Findings
- [ ] No issues found. LGTM.

## Integrated Review
**Status**: complete
**When**: 2026-12-04 09:18 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Reviews-read**: none

**PR**: #105 at `6a0298d`
**Sources**: 2 (Local Review @ `c4bd171` (covers 6a0298d via bookkeeping), CI rollup)
**Cross-source confirmations**: 0
**CI**: pending

Third triage, after the cold read at `eb310f6` (changes-requested) and its round-3 convergence check. No GitHub reviews or conversation comments on the PR (no Copilot review requested; not a gap). The Local Review at `c4bd171` approved with 0 findings and covers the head (6a0298d differs only in this issue's progress.md). The cold read's three items are closed or parked, spot-checked here: the PR body's companion-change list now names `unh_echoboats_project11` `bizzyboat_project11/scripts/record_sidescan_debug.sh` (L40/L49 `change_state`/`state` → `control/change`/`control/state`), and the PR body carries a `## Decision summary`; `garmin_sidescan/test/test_safety.py:572` holds the new node-level binding test (e50f842). The range_m descriptor lower bound and the startup range send stay deferred for owner-approved follow-ups, as ruled earlier. The `sources` helper reports only the round-2 pre-push entry at `9c511c0` as stale; its findings were ruled at `a99de07` and fixed. CI: build-and-test on c4bd171 (code head) and 6a0298d still in progress at triage; eb310f6, 244a9f5, 14d4852 and a99de07 passed.

### Findings

### False positives

## Checkpoint
**Status**: complete
**When**: 2026-12-04 09:23 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Decided-by**: owner
**After**: merge
**Decision**: merge

Owner's answer: "Merge". Shown with: no open findings; Codex cold read done (eb310f6) and its fix approved (6a0298d); CI success on the code head c4bd171 (later commits are progress records only); companion changes in unh_echoboats_project11 (bizzyboat.yaml L952, record_sidescan_debug.sh L40/L49) and rqt_operator_tools#82 named as follow-ons.
