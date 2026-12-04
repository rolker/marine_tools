# Plan: garmin_sidescan: move the driver into its own repository, usable without Project11

## Issue

https://github.com/rolker/marine_tools/issues/103

## Context

`garmin_sidescan` (ament_python, 104 of marine_tools' 512 commits) moves to a
new public repo `rolker/garmin_sidescan`, with a frame description, an example
launch, a README another group can follow, a LICENSE and its own `.repos`.
Owner answers (12-04): repo `rolker/garmin_sidescan`; no live XTF; no
standalone viewer or panel. Host answers (Checkpoint): copy the xacro in; own
`.repos` (#87 stays on marine_tools); drawing parked, README text now;
`git subtree split`; transfer #22 #23 #32 #81 (#64 is closed). The stale-text
item is already resolved. Nothing outward happens without an owner gate.

## Approach

### Stage A: local only, in `/home/roland/agent_workspace/.agent/scratchpad/garmin_sidescan_repo/`

1. **Extract history.** In a fresh clone of marine_tools at `jazzy`:
   `git subtree split --prefix=garmin_sidescan -b garmin_sidescan-split`, then
   clone that branch into `repo/` and rename it `jazzy`. Check: commit count
   about 104, `git log --follow` works on `garmin_sidescan/node.py`.
2. **Layout: the package at the repo root.** The split already puts it there.
   This matches rolker's single-package driver repos (`imagenex_deltat`,
   `edgetech_sonar`). colcon finds `package.xml` at the root, and the package
   README becomes the repo landing page. If a second package is ever needed,
   it moves into a subfolder then.
3. **Frame xacro**: `urdf/garmin_sidescan.xacro`, carried by the
   `garmin_sidescan` package and installed to `share/` by `setup.py`. It is
   copied from `bizzyboat_project11/urdf/sensors/sidescan.xacro` with two
   changes, so that a reusable package does not encode BizzyBoat (veto if
   unwanted):
   - a `prefix` parameter (default empty) in place of the hard-coded `bizzy/`;
   - a `<name>_nadir` link (+X down, `rpy="0 ${pi/2} 0"`). The driver
     publishes nadir `Range` on `<frame_id>_nadir`, and the BizzyBoat xacro
     has no such frame.
   The calibration comment stays (grazing 35 deg, measured). Issue references
   in it are written as `unh_echoboats_project11#305` and so on.
4. **Example launch**: `launch/example.launch.py` with `urdf/example.urdf.xacro`
   (the macro under `base_link`). It runs `robot_state_publisher` for the
   static sensor frames, a `static_transform_publisher` `earth`→`base_link`
   (identity, labelled as a stand-in for navigation) and the driver with
   transmit off. New `exec_depend`s: `xacro`, `robot_state_publisher`,
   `tf2_ros` (all binary).
5. **README**: the package README, restructured with the issue's sections:
   supported hardware (GCV-10, GCV-20, transducer); network and chartplotter
   requirement (the existing Marine Network section); power and mounting
   (text, drawing marked "to come"); timestamps and time sync; navigation
   needed (`earth`→`base_link` in TF); topics and controls; install
   (`vcs import < garmin_sidescan.repos`, `rosdep install`, `colcon build`);
   protocol provenance and attribution (from `docs/gcv_protocol.md`: Dan
   Tauriello's reverse engineering, field observations). It links
   `rqt_operator_tools` (waterfall and control), marine_control, marine_tools
   `bag_analysis` (`bag_to_xtf`) and `unh_echoboats_project11` (worked example).
6. **LICENSE**: BSD-3-Clause, which matches `package.xml` and every
   marine_tools package. marine_tools itself has no LICENSE file. The
   copyright holder is **Q1**.
7. **`garmin_sidescan.repos`**: `marine_control` (jazzy) is required.
   `rqt_operator_tools` (jazzy) is optional, with a comment. `marine_acoustic_msgs`
   is not listed because rosdep resolves it (`ros-jazzy-marine-acoustic-msgs`).
8. **CI**: prepared as `ci/ci.yml.proposed` in the scratch clone only, adapted
   from marine_tools' workflow (clones marine_control only). It is not
   committed under `.github/workflows`, because our token lacks `workflow`
   scope and could not push it. After gate 1 the owner adds it, either through
   the web UI or with a token refreshed via `gh auth refresh -s workflow`.
9. **Housekeeping**: `.gitignore` copied from marine_tools. `AGENTS.md` gets the
   Garmin lines of marine_tools' review context (protocol evidence,
   `gcv_protocol.md` authority, driver conventions), so Copilot review keeps
   them.
10. **Build and test** in the scratch workspace `ws/`: `vcs import` from the
    new `.repos` (this proves the file), then `rosdep install --from-paths src
    --ignore-src -s` (dry run). Then
    `colcon build --packages-up-to garmin_sidescan --parallel-workers 4` and
    `colcon test --packages-select garmin_sidescan --parallel-workers 4`. Add
    `test/test_xacro.py`: render `example.urdf.xacro`, assert the five frames
    and the port boresight +Z ≈ [0, 0.819, -0.574], which is the xacro's own
    manual check made automatic. Smoke-test `ros2 launch garmin_sidescan
    example.launch.py` (no GCV present; the node starts, TF resolves, Ctrl-C
    exits cleanly). Stage A commits stay local; nothing is pushed.

### Owner gate 1: create and push (owner, or agent on his explicit yes)

Create `rolker/garmin_sidescan`: public, default branch **`jazzy`** (as
marine_tools, marine_control, rqt_operator_tools, udp_bridge and
unh_marine_autonomy use), merge commits allowed. Push the branch `jazzy` only.
The owner then adds CI (step 8). A gitcloud `field/garmin_sidescan` mirror
is also needed, because the OPERATOR and BOAT manifests use gitcloud URLs.

### Stage B: after gate 1, each step owner-gated

1. `gh issue transfer` #22, #23, #32, #81 to `rolker/garmin_sidescan`.
2. **Manifests** (before or together with the removal; BizzyBoat's
   `sidescan_launch.py` uses the package by name): add `garmin_sidescan` to
   DEV `unh_marine_autonomy/config/repos/sensors.repos` (github URL),
   OPERATOR `ccomjhc_project11/config/repos/sensors.repos` and BOAT
   `unh_echoboats_project11/config/repos/sensors.repos` (gitcloud URLs). That
   is one PR per repo.
3. **marine_tools PR**: `git rm -r garmin_sidescan`; add a short top-level
   `README.md` (package list, plus "garmin_sidescan moved to
   rolker/garmin_sidescan"); update `AGENTS.md` review context. Three comments
   in other packages that point at garmin_sidescan stay, because they are
   precedents only. `ci.yml` keeps its now-unneeded marine_control clone and
   garmin comment: we cannot push workflow edits, so that is an owner
   one-liner.
4. Follow-on issue on `unh_echoboats_project11`: switch to the new xacro,
   with `prefix:=bizzy/`, and drop the local copy.

## Files to Change

| File | Change |
|------|--------|
| new repo: `urdf/garmin_sidescan.xacro`, `urdf/example.urdf.xacro` | copied macro + prefix + nadir frame; example |
| new repo: `launch/example.launch.py`, `setup.py`, `package.xml` | example launch; install urdf; new exec_depends |
| new repo: `README.md`, `LICENSE`, `garmin_sidescan.repos`, `.gitignore`, `AGENTS.md`, `test/test_xacro.py` | new |
| marine_tools (Stage B): `garmin_sidescan/` removed, `README.md` new, `AGENTS.md` | removal and pointer |
| three `sensors.repos` manifests (Stage B) | add the repo |

## Prior Art

The `git subtree split` comes from the Checkpoint (filter-repo is not
installed). The root layout follows `imagenex_deltat` and `edgetech_sonar`. CI
is adapted from marine_tools' `ci.yml`. The xacro is BizzyBoat's own, measured
calibration kept. No new tooling.

## Serves

Project goals and design document: none (marine_tools is not registered with
a goals or design doc). The issue's own goal: a driver another group can pick
up.

## Design Picture

No design document for marine_tools. The repo-to-package map changes
(manifests, marine_tools README).

## Principles Self-Check

| Principle | Consideration |
|---|---|
| Only what's needed | No live XTF, no viewer, no drawing; `.repos` lists one required repo |
| A change includes its consequences | Manifests, README pointer, AGENTS.md, follow-on BizzyBoat issue |
| Test what breaks | Build and test from the new layout; xacro test; `.repos` exercised by `vcs import` |
| Put each thing at the level it applies to | Generic xacro in the driver repo; BizzyBoat prefix and mount stay in its URDF |
| Verify before claiming | Commit count, `--follow` history, launch smoke test |

## ADR Compliance

| ADR | Triggered | How addressed |
|---|---|---|
| 0002 worktree isolation | Yes | Scratch clone outside any tracked tree; marine_tools edits only in this worktree |
| 0013 progress vocabulary | Yes | Plan Authored entry; later phases append |
| 0003 / 0011 project-agnostic | No | No workspace infrastructure change |

## Consequences

| If we change... | Also update... | Included in plan? |
|---|---|---|
| Package leaves marine_tools | 3 manifests, marine_tools README and AGENTS.md | Yes (Stage B) |
| Xacro now in the driver | BizzyBoat URDF include | No: follow-on issue |
| marine_tools no longer needs marine_control | `ci.yml` clone list | No: owner edit (workflow scope) |
| #87 install path | stays on marine_tools | Yes (no transfer) |

## Open Questions

- **Q1**: LICENSE copyright holder: "University of New Hampshire" or "Roland
  Arsenault"? (manda_coverage uses the latter.)

## Estimated Scope

Stage A: one local branch in the scratch clone. Stage B: 3 manifest PRs, 1
marine_tools PR and 4 issue transfers, each after its gate.

## Outward actions (all owner-gated; none done in planning)

1. Create public `rolker/garmin_sidescan`, default branch `jazzy`; push `jazzy`.
2. Add `.github/workflows/ci.yml` (owner, or after `gh auth refresh -s workflow`).
3. Set up the gitcloud `field/garmin_sidescan` mirror.
4. Transfer #22, #23, #32, #81.
5. Manifest PRs: unh_marine_autonomy, ccomjhc_project11, unh_echoboats_project11.
6. marine_tools PR that removes the package and adds the pointer; owner trims `ci.yml`.
7. File the follow-on issue: BizzyBoat uses the new xacro.
