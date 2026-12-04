## Issue Review
**Status**: complete
**When**: 2026-12-04 13:38 -05:00
**By**: Claude Code Agent (Claude Sonnet 5.5)

**Issue**: #103
**Comment**: (best-effort post follows this entry; not recorded inline)
**Scope verdict**: well-scoped, ready to plan; the outward steps are owner-gated

### Owner answers to the open questions (2026-12-04, in session)
- Repository: "rolker/garmin_sidescan" ("yes, use garmin_sidescan").
- Live XTF logging: "no". Offline conversion from bags is enough.
- Separate or standalone control panel or viewer: "no". The rqt plugins and Marine Control are enough.

### Checks
- Prerequisites merged: #64 (PR #105, f55df61), BizzyBoat recording companion (unh_echoboats_project11 PR #497), rqt_operator_tools#82 (PR #119, d8ef664), marine_tools#106 (PR #107, 4c0b8fb: Marine Network isolation-coupler README section).
- `marine_radar_control_msgs`: gone from `garmin_sidescan/package.xml`. The only remaining mention is `test_safety.py::test_node_import_does_not_load_radar_control_msgs`, a guard test. Extra repositories are as the issue predicted: `marine_control_py` and `marine_control_interfaces` (marine_control), plus `marine_acoustic_msgs`.
- Issues to transfer: #22 open, #23 open, #32 open, #81 open, #64 CLOSED (drop it from the list; nothing to transfer). #87 is still OPEN (0 comments) and bears on the install path and `.repos`.
- `urdf/sensors/sidescan.xacro` exists: `/home/roland/project11/platforms/src/unh_echoboats_project11/bizzyboat_project11/urdf/sensors/sidescan.xacro` (inside the `bizzyboat_project11` package).
- Stale text, waterfall README: no longer applies. `rqt_sonar_waterfall/README.md` (rewritten by rqt_operator_tools#82) has no "Garmin does not display yet" text.
- Stale text, launch docstring: the file is `garmin_sidescan/launch/garmin_sidescan.launch.py`; there is no `sidescan_launch.py`. Its docstring has no sound-speed interlock text. The only interlock mentions are in the README and `node.py`, and both say none is needed. So the whole stale-text item is already resolved and can be dropped from the scope.
- Drawing for "power and mounting": none found. `/home/roland/src/marine_robotics_drawings` has DriX, BEN and similar vehicle drawings and no Garmin, GCV or sidescan drawing. A new drawing is needed, or the README starts with text and a photo.

### Owner-gated (outward or hard to undo; not done, for the plan checkpoint)
- Create the public repository rolker/garmin_sidescan.
- Transfer issues #22, #23, #32, #81 (and #87 if it moves).
- Remove the package from marine_tools.
- Project11 manifest changes and the unh_echoboats_project11 switch to the new frame description.

### Actions
- [ ] Plan: drop live XTF and any standalone viewer or panel from scope; README links the rqt plugins and Marine Control instead.
- [ ] Plan: drop the stale-text item and #64 from the transfer list.
- [ ] Plan: decide whether the frame description is copied into the new repository or stays in unh_echoboats_project11 and is only linked (the issue says it moves).
- [ ] Plan: decide on #87 (resolve first, or let the new repository carry its own `.repos`); the launch example needs a static transform.
- [ ] Plan: a drawing for power and mounting does not exist; say whether to create one or ship text and a photo.
- [ ] Plan: history-preserving extraction (e.g. filter-repo of `garmin_sidescan/`) is one step, owner-gated like the rest.

## Checkpoint
**Status**: complete
**When**: 2026-12-04 13:39 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Decided-by**: host (mechanism only; scope unchanged; owner may veto)
**After**: issue-actions
**Decision**: proceed

Host answers to the review's open actions:
- Frame description: copy sidescan.xacro into the new repo, as the issue's "Moves to the new repository" list says. BizzyBoat switching to it is the follow-on change, done separately.
- #87 (ci_local cannot attest: no upstream.repos): the new repo ships its own .repos with marine_control and marine_acoustic_msgs. #87 stays on marine_tools for what remains there; the radar dependency is already gone.
- Power/mounting drawing: README text now; the drawing is parked for the owner (it needs his photos or hardware details).
- History-preserving extraction: `git subtree split --prefix=garmin_sidescan` (git-filter-repo is not installed; no bare pip).
- Drop #64 from the transfer list (closed); transfer #22, #23, #32, #81.

## Plan Authored
**Status**: complete
**When**: 2026-12-04 13:41 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Plan**: `.agent/work-plans/issue-103/plan.md` at `68ede77`

Stage A (local only): subtree-split into a scratch clone, package at the repo root (as imagenex_deltat/edgetech_sonar), generic copy of the sidescan xacro (prefix param + missing _nadir frame), example launch with static TF, README per the issue, BSD-3-Clause LICENSE, .repos (marine_control), CI prepared but not committed (no workflow scope); build/test with --parallel-workers 4. Owner gate 1: create public rolker/garmin_sidescan, default branch jazzy, push jazzy, owner adds CI, gitcloud mirror. Stage B (gated): transfer #22 #23 #32 #81, three manifest PRs, marine_tools removal PR with README pointer, follow-on BizzyBoat xacro issue. One open question: LICENSE copyright holder.

## Plan Review
**Status**: complete
**When**: 2026-12-04 13:44 -05:00
**By**: Claude Code Agent (claude-sonnet-5-5)
**Verdict**: approve with one must-fix and two small fixes

- **Reusability**: sound. The prefix parameter and the nadir link remove the BizzyBoat coupling. Driver default `frame_id` is `garmin_sidescan`, so the xacro default must match it. node.py derives the nadir frame as `<frame_id>_nadir` (line 392), so the plan's `<name>_nadir` link matches. Check: the README line 95 names "BizzyBoat deployment bags" and line 271 mentions a wrapper. Scrub both, and the BizzyBoat issue references, from README, AGENTS.md (the copied review context), xacro comments and launch; add a grep for bizzy/macors/echoboat to the Stage A checks. Worked-example links to unh_echoboats_project11 are fine as pointers.
- **MUST-FIX (build)**: use `MAKEFLAGS=-j4 colcon build --parallel-workers 2`, not `--parallel-workers 4`, and give colcon test a job count too.
- **Ordering**: gate 1 then stage B is right. Add: the gitcloud mirror must exist before the OPERATOR and BOAT manifest PRs merge, and all three manifests must merge before the marine_tools removal PR merges (BizzyBoat's sidescan_launch.py needs the package by name).
- **Interim CI**: acceptable. The new repo has no CI between gate 1 and the owner adding ci.yml. Nothing downstream depends on it and the build/test is proven in scratch first. State it in the gate 1 hand-off so it is not forgotten.
- **Q1 facts for the owner**: garmin_sidescan package.xml: maintainer Roland Arsenault, BSD-3-Clause. imagenex_deltat: maintainer Roland Arsenault, Apache-2.0. edgetech_sonar: maintainer Roland Arsenault, license BSD. Neither driver repo has a LICENSE file. manda_coverage uses Roland Arsenault in its LICENSE (per the plan). Every maintainer field carries Roland, none names UNH. The choice stays with the owner. Note that the other two drivers are Apache-2.0 and BSD, so BSD-3-Clause is consistent with this package.

## Checkpoint
**Status**: complete
**When**: 2026-12-04 13:49 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Decided-by**: host (plan review: approve; must-fix is mechanical and folded into Stage A), with the owner's answer on Q1
**After**: plan
**Decision**: proceed

- Q1, owner (2026-12-04): the LICENSE copyright holder is "University of New Hampshire".
- Fold in from the plan review:
  - builds use `MAKEFLAGS=-j4 colcon build --parallel-workers 2`;
  - scrub BizzyBoat text from the reusable repo (README L95, L271, xacro comments, AGENTS.md, launch);
  - add a grep for bizzy/macors/echoboat to Stage A's checks; links to unh_echoboats_project11 as a worked example are fine;
  - the xacro default name must match the driver's default frame_id `garmin_sidescan`.
- Ordering for stage B: the gitcloud mirror exists before the OPERATOR and BOAT manifest PRs merge; all three manifests merge before the marine_tools removal PR.
- Stage A only. Nothing outward until owner gate 1.

## Implementation
**Status**: complete (Stage A only; nothing outward)
**When**: 2026-12-04 13:59 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Branch**: feature/issue-103

Scratch repo: `/home/roland/agent_workspace/.agent/scratchpad/garmin_sidescan_repo/repo`, branch `jazzy`, no remote. 114 commits: 104 from `git subtree split --prefix=garmin_sidescan` of a fresh clone of marine_tools at origin/jazzy (`4c0b8fb`; split head `ab3a64f`, first commit `761e83e` 2026-06-05), plus 10 new. `git log --follow garmin_sidescan/node.py` gives 46 commits back to `761e83e`.

New commits (agent identity, oldest first):
- `0e825fe` Add BSD-3-Clause LICENSE (University of New Hampshire), year 2026 = first commit's year
- `f62e648` Add .gitignore (copied from marine_tools)
- `c76ce64` Add the sensor frame xacro with prefix and nadir frames (`urdf/garmin_sidescan.xacro`, `urdf/example.urdf.xacro`; name defaults to `garmin_sidescan` = driver default frame_id; setup.py installs urdf; xacro exec dep)
- `d32c16c` Add an example launch (`launch/example.launch.py`: robot_state_publisher, static earth->base_link stand-in, driver with transmit off; robot_state_publisher + tf2_ros exec deps)
- `dc0803f` Test the sensor frame xacro (`test/test_xacro.py`, 6 tests; xacro test dep)
- `6e6eb18` Add garmin_sidescan.repos (marine_control jazzy)
- `fc0aff6` Remove vehicle-specific names from the protocol and tools docs
- `ef56f3b` Restructure the README as the repository landing page
- `85b415f` Add AGENTS.md with the driver's review context
- `95aa87b` Propose a CI workflow in `ci/ci.yml.proposed` (not under .github/workflows)

Checks:
- **Build**: pass. Scratch ws `.../garmin_sidescan_repo/ws`, src = symlink to the repo + `vcs import` from `garmin_sidescan.repos` (marine_control `9e40585`); only `/opt/ros/jazzy` sourced, project11 layers not used; `rosdep check` all satisfied. `MAKEFLAGS=-j4 colcon build --parallel-workers 2 --packages-up-to garmin_sidescan`: 3 packages finished; urdf and both launch files installed.
- **Test**: pass. `colcon test --parallel-workers 2 --packages-select garmin_sidescan`; `colcon test-result --verbose`: 105 tests, 0 errors, 0 failures, 0 skipped (includes the 6 xacro tests, flake8, pep257).
- **Launch**: pass, with a shutdown finding. `timeout --foreground -s INT 20 ros2 launch garmin_sidescan example.launch.py`, ROS_DOMAIN_ID 78, localhost discovery, no GCV present. Nodes up: robot_state_publisher, earth_to_base_link, garmin_sidescan. `/tf_static` carries earth->base_link, base_link->garmin_sidescan, and garmin_sidescan->_port/_starboard/_down/_nadir. tf2_echo: base_link->garmin_sidescan_port +Z = [0, 0.819, -0.574], +X = [1, 0, 0]; earth->garmin_sidescan_nadir +X = [0, 0, -1]. Script: `.../garmin_sidescan_repo/smoke_test.sh`, logs in `ws/smoke_fg/`.
- **Scrub**: pass. `grep -rniE 'bizzy|macors|echoboat'` over the tree: 4 hits, all `unh_echoboats_project11` (2 worked-example links in README, 2 calibration issue references in the xacro comment); 0 other hits.

Shutdown finding (pre-existing driver code, unchanged by the move): with the GCV unreachable, a single SIGINT to launch makes the driver outlast launch's 5 s, so launch escalates to SIGTERM; it then exits cleanly and logs "shutdown: could not confirm transmit OFF". When SIGINT reaches the whole process group (plain `timeout -s INT`, as a terminal Ctrl-C does), the node gets a second SIGINT from launch, which raises KeyboardInterrupt inside the bounded worker join (`destroy_node` -> `_join_workers`, node.py:1128/1091); the node exits -2 and no shutdown transmit-OFF attempt is logged. Seen only with no GCV on the wire. Open question for the owner: file it on the new repo after gate 1, or on marine_tools now.

Decisions taken practically (veto if unwanted):
- `rqt_operator_tools` is listed commented out in the .repos: its viewers need further source repos (marine_interfaces, marine_colormap, marine_contacts), which would break a plain rosdep install.
- Bare pre-move issue numbers (about 60 in code and docs) are not rewritten; README and AGENTS.md say they refer to rolker/marine_tools.
- Host names gabby/mercat stay in the proxy tools as example hosts (outside the grep set).
- Xacro joint names are now `<prefix><name>_mount` / `_to_down` / `_to_port` / `_to_starboard` / `_to_nadir`; link names match the old ones with `prefix:=bizzy/`. This matters for the BizzyBoat follow-on.
- README corrected against node.py: the driver subscribes to no sound-speed topic (line removed); debug/raw_status, debug/raw_config and /diagnostics added.
- `.agents/README.md` does not exist in marine_tools (its AGENTS.md says so); AGENTS.md was used.

Outward steps for owner gate 1 (none done):
1. Create public `rolker/garmin_sidescan`, default branch `jazzy`, merge commits allowed.
2. Add the remote to the scratch repo and push branch `jazzy` only.
3. Add CI: move `ci/ci.yml.proposed` to `.github/workflows/ci.yml` (web UI, or after `gh auth refresh -s workflow`). Until then the repo has no CI.
4. Set up the gitcloud `field/garmin_sidescan` mirror (needed before the OPERATOR and BOAT manifest PRs merge).
