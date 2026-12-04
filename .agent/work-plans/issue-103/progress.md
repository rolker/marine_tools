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
