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

## Local Review (Pre-Push)
**Status**: complete
**When**: 2026-12-04 14:05 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Verdict**: changes-requested
**Round**: 1

Target: scratch repo `/home/roland/agent_workspace/.agent/scratchpad/garmin_sidescan_repo/repo`, branch `jazzy`, the 10 new commits `0e825fe..95aa87b`. File:line below refer to that repo at `95aa87b`.

Split faithfulness: pass. Tree of `0e825fe^` = `f144208` = `marine_tools 4c0b8fb:garmin_sidescan`; the diff is empty.

Checked and fine: LICENSE (BSD-3-Clause, (c) 2026 University of New Hampshire) matches `package.xml`/`setup.py` `BSD-3-Clause`. Xacro rotations verified by hand (port +Z = [0, cos g, -sin g], starboard [0, -cos g, -sin g], down and nadir axes point down); default `name` `garmin_sidescan` = node.py:296 `frame_id`; `_nadir` = node.py:392. `setup.py` installs `urdf/`, deps added. `.repos`: `rolker/marine_control` is public, branch `jazzy`, and its three packages need only binary deps; `rqt_operator_tools` left commented out is right. CI proposal is sound apart from S9. `/diagnostics`, `debug/raw_status`/`raw_config` and the removed sound-speed subscription now match node.py.

Cross-model: Codex ran once on the 10-commit diff (Gemini skipped). Its confirmed findings are merged below. Rejected or downgraded: "transmit-safety guarantee" (README.md:251; the README already says the dry-transducer stop is unconfirmed, and the startup-failure case is S3); `<GCV IP>` placeholders not valid bash (a doc convention); a path with spaces breaking `Command` (the standard ROS pattern).

### Must-fix
- **M1** Project host names, and those hosts' addresses as defaults, in the proxy tools. This breaks the no-project-hosts rule, and an outside user who runs the defaults gets one specific install's wiring. `tools/garmin_marine_network_proxy.py:6-12,36,40,256` (gabby, mercat, "BRIDGE"); defaults at `:213` (`172.16.55.235`, mercat's NIC), `:220` (`192.168.20.8`), `:223` (`192.168.20.5`, gabby). `tools/garmin_marine_network_proxy.ps1:7-13,38,53,61,65,75,80,81,108`. `tools/README.md:69-70` ("e.g. mercat", "e.g. gabby") and the default-wiring note at `tools/README.md:113-116`. Fix: neutral roles ("relay host", "ROS host"), and make the install-specific addresses required arguments or documented placeholders instead of defaults. The protocol-fixed defaults (GCV IP, groups, ports) can stay.
- **M2** `docs/gcv_protocol.md:16` ("Captures (gabby, ...)") and `:512` ("same gabby clock") still name a project host. Commit fc0aff6 cleaned line 514 but missed these two. Fix: "the ROS host".
- **M3** `README.md:202`: the topic table tells consumers `range = sound_speed·bins/(2·sample_rate)`. The driver derives `sample_rate` from the full 2048-sample grid and publishes `sample0` (node.py:900-932), so the right formula is `sound_speed·(sample0 + j)/(2·sample_rate)`, as README.md:342 says. The landing page contradicts itself, and a consumer who follows the table mis-scales every sample. (Pre-existing text; it now reaches outside readers.) Also `docs/gcv_protocol.md:228` (`bin_size = v2 / n_bins`): align it or label it as the grid-free view.

### Should-fix
- **S1** `README.md:232`: "the udp_bridge carries it to the operator station" describes a Project11 component as part of the system. Reword as an option ("a bridge such as udp_bridge can carry it to a remote station") or drop it.
- **S2** `README.md:376-377`: Status says the GCV-20 still needs "live ... validation over a real bottom". That contradicts `README.md:23` ("used in survey (2026)") and the GCV-20 wet captures in `docs/gcv_protocol.md:24-27`. Bring it up to date. The follow-up issues it mentions live in marine_tools.
- **S3** `README.md:56,68`: without a GCV the startup OFF send fails. The node then logs ERROR "could not assert transmit OFF", publishes `transmitting: true` and raises the transmit diagnostic (node.py:542-561). The quick start says only that the node "still starts". Say what a run without hardware looks like, so an outside tester does not read it as a fault.
- **S4** `README.md:107` and the diagram at `:88-100` say the status stream `8e03` carries "transmit flag + depth" and CDP config "owns range". decode.py:94-108 reads only the transmit flag, and `docs/gcv_protocol.md:444-455` records that CDP carries no range field. `tools/garmin_marine_network_proxy.py:25` repeats "carries the active range under auto-range".
- **S5** `README.md:198`: "Published (relative to the node namespace)" is wrong. These are node-private (`~/`) names, resolving to `/garmin_sidescan/...`, and `/diagnostics` is absolute (node.py:459-484).
- **S6** `setup.py:23`: the description still says "sound-speed safety". The driver has no sound-speed interlock (README.md, Transmit safety).
- **S7** `README.md:26`: the GCV-10 row says "8-bit samples", but only its side-scan is 8-bit. The down-look is a 16-bit echo layer (node.py:446-447, decode.py:570-582).
- **S8** `test/test_xacro.py:88-89`: `_close` zips, so a short or empty vector passes. Add a length check. Codex mutated the rendered joints in memory (type `continuous`, zero translation) and all six tests still passed. Assert joint type `fixed` and the example mount translation.
- **S9** `ci/ci.yml.proposed:53`: `rosdep install ... -r` continues past unresolved keys, while the README install (no `-r`) would stop. Drop `-r` so CI exercises the documented path.
- **S10** `README.md:206`: "driver versions before 2026-06-15" is a deployment logging date. The driver added the topic in fb8c76b on 2026-06-13 (marine_tools #37). Say "driver versions before marine_tools #37".
- **S11** `launch/example.launch.py:34-44,59-74`: `prefix`/`name` exist in `urdf/example.urdf.xacro:7-8` but the launch does not expose them, and the driver `frame_id` and static TF frames are hard-coded. Either plumb a `prefix` argument through all three, or say in README.md:71 that the example is unprefixed.
- **S12** `README.md:30-40` install: add the first-use prerequisites (`source /opt/ros/jazzy/setup.bash`, `rosdep init` and `rosdep update`, colcon from `ros-dev-tools`).
- **S13** The shutdown finding from Stage A is pre-existing and not caused by the move. A second SIGINT raises KeyboardInterrupt in `_join_workers` and skips the shutdown OFF (node.py:1091/1128). Agree it should be filed on the new repo after gate 1. The example launch makes it the quick-start path, so it should not wait long.

### Nits (no action required)
- The `.agent/work-plans/issue-28/` and `issue-48/progress.md` files came over with the split. They are fine as history; the owner may choose to drop them from the public repo.
- `README.md:205` "M3-validated" means nothing to an outsider. Say "validated against a multibeam".
- `README.md:151` "A mounting drawing is to come."
- `AGENTS.md:49` "no vendor trademarks in names or topics" reads oddly in a repo named `garmin_sidescan`. Scope it to topics and parameters.
- The links to `unh_echoboats_project11` (README.md:73,393) and the provenance issue references in the xacro comment (`urdf/garmin_sidescan.xacro:43,58,64`) are allowed.

## Implementation
**Status**: complete (findings addressed, round 1; Stage A, nothing outward)
**When**: 2026-12-04 14:13 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Branch**: feature/issue-103

Scratch repo `/home/roland/agent_workspace/.agent/scratchpad/garmin_sidescan_repo/repo`, branch `jazzy`, no remote: 12 new commits `29e84fb..6a60b15` on top of `95aa87b`.

Findings:
- **M1** fixed, `29e84fb`: proxy tools say "proxy host" / "ROS host"; `--garmin-iface-ip`, `--listen-ip`, `--relay-to` (Python) and `-GarminIfaceIp`, `-ListenIp`, `-RelayTo` (PowerShell, Mandatory) have no defaults; examples use placeholders; the NSSM installer requires `-ProxyArgs` and starts the proxy `-NonInteractive`. GCV IP, groups and ports keep their defaults. No proxy tests exist; Python proxy smoke-tested on loopback (control relay delivered; missing addresses rejected by argparse). No pwsh on this host, so the .ps1 changes are unrun.
- **M2** fixed, `7ac3dbd`: gcv_protocol.md :16 and :512 say the ROS host.
- **M3** fixed, `40c5426`: README topic table gives `sound_speed·(sample0 + j)/(2·sample_rate)` (node.py 900-932), linking the range-scale section; gcv_protocol.md :228 now gives `v2 / 2048` and says the delivered bins are the grid's tail.
- **S1** fixed, `4ef6de6`: "a topic bridge can carry it to a remote operator station".
- **S2** fixed, `4ef6de6`: status lists GCV-10 and GCV-20 validation (multibeam-checked, protocol doc §5), what is not done, and the open pre-move issues marine_tools #81, #32, #23. The "separate issues" for slant range, mosaicking and chartplotter-free operation did not exist, so the text no longer claims them.
- **S3** fixed, `04c7a1d`, with one correction to the finding: without a GCV the node logs WARN per failed send, ERROR "could not assert transmit OFF", `transmitting` true, `status` tx=ON, and it is the **imagery** diagnostic that goes ERROR ("transmitting but no imagery received"); the transmit diagnostic stays OK unless the device status disagrees (node.py imagery_diag_level, _publish_diagnostics). Confirmed in a launch run.
- **S4** fixed, `04c7a1d` (README diagram and stream text) and `29e84fb` (proxy docstrings): 8e03 = transmit flag, no depth; CDP = ping-schedule records, no range field.
- **S5** fixed, `04c7a1d`: topics, `control/change` and `set_transmit` are node-private, `/diagnostics` absolute (ControlServer defaults are `~/control/...`).
- **S6** fixed, `4136a5f`: setup.py description "imagery decode, transmit and range control".
- **S7** fixed, `04c7a1d`: GCV-10 row says 8-bit side-scan, 16-bit down-look.
- **S8** fixed, `fe276b9`: `_close` checks lengths; new tests for the length check and for every joint fixed with only the mount carrying (0.5, 0, -0.3). In-memory mutations (continuous joint, zero mount xyz, offset child joint, empty axis) each fail a test; before, none did.
- **S9** fixed, `6c71aab`: `-r` dropped from the proposed CI rosdep step.
- **S10** fixed, `04c7a1d`: "a driver from before marine_tools #37 (added 2026-06-13)"; fb8c76b confirmed as 2026-06-13.
- **S11** fixed, `7e520ae`: example launch declares `prefix` and `name` and feeds the xacro, the static earth -> `<prefix>base_link` and the driver `frame_id`; README documents them. Launch run with `prefix:=boat1/`: `frame_id` = `boat1/garmin_sidescan`, earth -> `boat1/garmin_sidescan_nadir` resolves (translation 0.5, 0, -0.3).
- **S12** fixed, `812009b`: install adds `ros-dev-tools`, `rosdep init`/`update` once, and `source /opt/ros/jazzy/setup.bash`.
- **S13** not changed, as agreed: the shutdown bug predates the move; to be filed on the new repo once it exists.
- Nits: work plans for marine_tools issues 28 and 48 removed (`c341fec`, history keeps them); "M3-validated" -> "validated against a multibeam" (`04c7a1d`); mounting-drawing promise dropped (`4ef6de6`); AGENTS.md trademark rule scoped to topic and parameter names (`6a60b15`). Allowed `unh_echoboats_project11` links untouched.

Checks:
- **Build**: pass. `MAKEFLAGS=-j4 colcon build --parallel-workers 2 --packages-up-to garmin_sidescan`: 3 packages finished.
- **Test**: pass. `colcon test --parallel-workers 2 --packages-select garmin_sidescan`; `colcon test-result --verbose`: 107 tests, 0 errors, 0 failures, 0 skipped (105 before + 2 new xacro tests).
- **Scrub**: pass. `git grep -niE 'gabby|mercat|bizzy|macors|echoboat|project11'`: 4 hits, all `unh_echoboats_project11` (README.md:93, :421; urdf/garmin_sidescan.xacro:58, :64); 0 others. `192.168.20` / `172.16.55`: 0 hits.

## Local Review (Pre-Push)
**Status**: complete
**When**: 2026-12-04 14:14 -05:00
**By**: Claude Code Agent (claude-sonnet-5-5)
**Verdict**: approved
**Round**: 2

Target: scratch repo `/home/roland/agent_workspace/.agent/scratchpad/garmin_sidescan_repo/repo`, commits `29e84fb..6a60b15` against round 1 and the fixer entry. Not built (fixer: 107 tests, 0 failures).

- **M1** resolved: Python proxy `--garmin-iface-ip`, `--listen-ip`, `--relay-to` are `required=True`; PowerShell `GarminIfaceIp`, `ListenIp`, `RelayTo` are Mandatory; only protocol-fixed defaults remain (GCV 172.16.3.0, groups, ports); host names gone. The .ps1 is unrun (no pwsh), as the fixer said.
- **M2** resolved: gcv_protocol.md :16 and :512 no longer name a host.
- **M3** resolved: README topic table now gives `sound_speed*(sample0 + j)/(2*sample_rate)`, matching node.py:900-932 (sample_rate from the 2048-sample grid, sample0 = max(0, GRID_BINS - bins)); gcv_protocol.md :228 now `v2 / 2048` with the delivered bins as the grid tail.
- **S1-S12** resolved as claimed (S1 reworded; S2 status now matches the three open marine_tools issues, which I confirmed exist and are OPEN: #81, #32, #23; S3 README text matches node.py:84, 560, 592 including the correction that the imagery diagnostic is the one that goes ERROR; S4 diagram and stream text, section 4.5 reference exists; S5 node-private names; S6 setup.py; S7 GCV-10 row; S8 xacro tests; S9 `-r` dropped from CI rosdep; S10 reworded; S11 prefix/name args; S12 install prerequisites). S13 deferred as agreed.
- **Nits** resolved: issue-28/48 work plans gone (`git ls-files` finds no work-plans), "M3-validated" reworded, AGENTS.md trademark rule scoped to topic and parameter names.
- **New inaccuracy**: none found in the README passages the fixes touched.
- **Scrub grep**: only `unh_echoboats_project11` hits (README.md:93, :421; xacro comments :58, :64, issue references to that repo, which are allowed provenance). No gabby, mercat, bizzy, macors, 192.168.20 or 172.16.55.

## Checkpoint
**Status**: complete
**When**: 2026-12-04 14:15 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Decided-by**: owner ("Create and push (Recommended)", gate 1)
**After**: publish
**Decision**: publish

Done: public https://github.com/rolker/garmin_sidescan created, default branch jazzy, jazzy pushed at 6a60b15 (126 commits). No CI yet; ci/ci.yml.proposed waits for the owner (the token has no workflow scope). Stage B steps each wait for the owner.

## Implementation
**Status**: complete (Stage B, marine_tools removal; local only, not pushed)
**When**: 2026-12-04 14:22 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Branch**: feature/issue-103

Commits on `feature/issue-103` (after `8db880c`):
- `a277c22` Remove garmin_sidescan: it moved to rolker/garmin_sidescan (`git rm -r garmin_sidescan`).
- `5047cc3` Point garmin_sidescan references at its new repository: AGENTS.md review context (protocol reference now `docs/gcv_protocol.md` in the new repo), bag_analysis/README.md (`bag_to_xtf` timestamp note, section now "Timestamps and time sync"), kongsberg_em_bridge/README.md, kongsberg_em_bridge/tools/README.md, `m3_zda_udp_relay.ps1` (its relative path `../../garmin_sidescan/tools/...` no longer resolved) and `install_zda_relay_service.ps1`.
- `0c6afaf` Add a top-level README listing the packages (bag_analysis, kongsberg_em_bridge, marine_tools, sound_speed_bridge, zda_serial_bridge) and the move.

Dependencies: no remaining package depends on garmin_sidescan (package.xml, setup.py, CMakeLists.txt, imports: 0 hits). `bag_to_xtf` uses only its topic names as CLI defaults (bag_to_xtf.py:106-108), no import.

Results:
- **Build**: pass. `MAKEFLAGS=-j4 ./build.sh --parallel-workers 2 --packages-select bag_analysis kongsberg_em_bridge marine_tools sound_speed_bridge zda_serial_bridge`: 5 packages finished (existing -Wsign-compare warnings in marine_tools only).
- **Test**: pass. `./test.sh` same selection: 565 tests, 0 errors, 0 failures, 2 skipped.
- **pre-commit**: not configured in marine_tools.

Leftover references, kept on purpose: code comments citing garmin_sidescan as precedent (sound_speed_bridge node.py:546, :833, test_node.py:1095, test_shutdown_guard.py:10; zda_serial_bridge node.py:494, test_shutdown_guard.py:10; kongsberg_em_bridge node.py:116, :128, :664, test_main_shutdown.py:28) and the bag_to_xtf topic defaults. The package name is unchanged, so they stay correct.

CI note for the owner: `.github/workflows/ci.yml:46-47, :71-72` still clones marine_control (marine_control_py, marine_control_interfaces) with a comment saying garmin_sidescan needs it. No remaining package uses marine_control; drop the clone and comment by hand (our token cannot push workflow files).

## Local Review (Pre-Push)

**Status**: complete
**When**: 2026-12-04 14:23 -05:00
**By**: claude-code (claude-sonnet-5-5)
**Verdict**: approved
**Round**: 1

- Removed tree: file list of 4c0b8fb garmin_sidescan equals the new repo's 0e825fe^ tree exactly (no diff).
- No build/run dependency left: no garmin refs in any package.xml/setup.py/CMakeLists/launch/yaml; remaining mentions are comments, docs, and default topic-name strings in bag_to_xtf (data only).
- Links resolve on rolker/garmin_sidescan jazzy: repo root, README.md (section "Timestamps and time sync" exists), docs/gcv_protocol.md, tools/garmin_marine_network_proxy.ps1, tools/install_proxy_service.ps1.
- README package descriptions match each package.xml/README (bag_analysis, kongsberg_em_bridge, sound_speed_bridge, zda_serial_bridge, marine_tools node exists).
- No .github change in the branch. Note (non-blocking): .github/workflows/ci.yml comment still says "garmin_sidescan's ControlServer"; stale wording only, outside this scope.

## Checkpoint
**Status**: complete
**When**: 2026-12-04 14:23 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Decided-by**: owner ("Yes for all", Stage B item Q4) and host (pre-push review approved, round 1)
**After**: publish
**Decision**: publish

## Integrated Review
**Status**: complete
**When**: 2026-12-04 14:31 -05:00
**By**: Claude Code Agent (claude-haiku-5-5)
**Reviews-read**: none

**PR**: #108 at `61bf700`
**Sources**: 3 (Local Review (Pre-Push) rounds 1-2 and the 14:23 Local Review (Pre-Push), all approved at HEAD; CI rollup)
**Cross-source confirmations**: 0
**CI**: all-pass

### Findings
- none open

### False positives
- none

## Checkpoint
**Status**: complete
**When**: 2026-12-04 14:31 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Decided-by**: owner ("Merge all four (Recommended)")
**After**: merge
**Decision**: merge

Merge together: this PR (marine_tools #108), then unh_marine_autonomy #452, CCOMJHC/ccomjhc_project11 #106, unh_echoboats_project11 #500.
