# CLAUDE.md — ZombieSurvival2D

Single source of permanent project rules. Full design context: `docs/HANDOVER.md`.

## Status
Visible working title **Red Thaw**; latest work is iteration 015 "The World Reborn" (a larger world with five
wilderness regions and edge travel, a geographic world map, timber architecture and dressed interiors, player
visibility, a dirty-ink UI with object-anchored panels, progressive scavenging, locks and lockpicking, roaming
hordes with AI level of detail, dangerous wildlife, three hideouts, three factions) on `iteration/015-world-reborn`
(recovery branch `backup/pre-world-reborn`), built on iteration 014 "The Five Settlements" and 013 "The
Scavenger's Circuit". Internal project name and save id remain `Aftergrowth`. Systems from iterations 001–014 are
preserved. Windows acceptance pending for 001–015.
Gameplay decision register: `docs/DESIGN_DECISIONS.md` (keep it updated each iteration).
Do not implement anything that has not been explicitly approved as an assignment by the
creator. Brainstorms are not feature requests.

## Mandatory repository verification (every implementation task)
Before modifying any file — including after context compaction or a new session — verify:
local repo path, Git remote (`github.com/crosenlund79/ZombieSurvival2D`), active branch,
`project.godot` name (`Aftergrowth`) and the relevant project files. If anything is wrong,
ambiguous or unverifiable, STOP and ask. Never modify files belonging to another project.

## Stack
Godot **4.7.2 stable**, GDScript, Compatibility renderer, target Windows desktop.
Do not upgrade the engine version silently.
Creator tests on Windows: GitHub → branch → Download ZIP → open `project.godot` → run.
Architecture: `docs/guides/ARCHITECTURE.md`. Tests/launch: `docs/guides/TESTING_AND_LAUNCH.md`.

## Checks before pushing
- `godot --headless --path . --import` (refreshes class cache after new `class_name` scripts)
- `godot --headless --path . res://tests/run_tests.tscn` (unit tests + content check)
- `python3 tools/mp_test.py` when networking, saves, sessions or interactions change
- `python3 tools/check_script_guides.py`; update EN + DA script guides for new/removed scripts

## Architecture rules
- Game state lives in plain data; scenes display it and request changes. Never store
  authoritative state in presentation nodes.
- One owner per responsibility (session, simulation/clock, save, settings, audio, log).
  No duplicate managers; no autoload for every minor concept.
- Multiplayer is host-authoritative. Clients request; the host validates and commits.
  Shared-world changes (items, building, damage, resources) are never committed client-side.
- World simulation must not depend on which scene any player (including the host) is viewing.
- Local menus never pause the shared simulation.
- One authoritative world clock; seeded, reproducible randomness; nothing important tied to frame timing.
- Saves: versioned schema, stable IDs, validate-before-apply, migrations, safe write
  (temp → validate → backup → replace). Never serialize the scene tree or asset binaries.
- Assets: `assets/templates/.../template_<name>` overridden by `assets/overrides/.../<name>`
  (same relative path, prefix removed). Missing/invalid overrides fall back safely. Never
  overwrite creator-owned art or audio.
- Build small, understandable foundations. No speculative frameworks.

## Visual direction
- Source of truth: `docs/visual_direction/` (spec v0.1 + moodboard; README holds the
  APPROVED / EXPLORING / DEFERRED register).
- Adopt palette, hand-drawn non-pixel illustration, lighting contrast and atmosphere.
  Never infer camera perspective, composition, proportions or content from the moodboard.
- Gameplay perspective and surface/bunker presentation are undecided. Red Thaw winter direction and the
  Burnt One concept are APPROVED (register RT-xx); exact Burnt One design is EXPLORING.

## Workflow
- Small fixes stay small. Major iterations: verify base branch + SHA, numbered iteration
  branch, meaningful commits, relevant tests, docs updated, verified push.
- Never force-push or rewrite release references.
- Reports distinguish: Proposed / Implemented / Tested / Remotely verified / Deferred /
  Known limitation / Windows acceptance pending. Never claim completion from source alone,
  and never claim multiplayer works merely because two clients connect.

## GitHub workflow (mandatory)
- Work only in a clone of this game's GitHub repository; if `origin` is missing or not on GitHub, stop and ask.
- Before the first edit of a commission run `git remote get-url origin && git fetch -q origin && git status -sb` once.
  Behind: `git merge --ff-only @{u}` (if git refuses because of local changes, stop and ask). Ahead: fine.
  Diverged or unexpected branch: stop and ask.
- Never overwrite or discard local work, force-push, rewrite history or silently resolve divergence.
- When the commission is complete, commit and push the working branch unless told otherwise.

## Verification and reporting

- Tests (after `godot --headless --path . --import`): `bash .claude/gdt/gdt.sh run --kind test -- godot --headless --path . res://tests/run_tests.tscn`.
- A verdict you can only read from output (import errors, manual or visual checks): record it with `bash .claude/gdt/gdt.sh result --kind test|check|build --result succeeded|failed|not_run`.
- Exports/builds only when approved: `bash .claude/gdt/gdt.sh run --kind build -- <export command>`.

<!-- >>> FrogBox GDT (managed by the GameDevTracker installer; edits inside are replaced) -->
## FrogBox status reporting (GameDevTracker)

Hooks report session activity automatically. Reporting is best-effort: if it fails or is silent, carry on and don't debug it unless asked.
- Run real builds, compile checks and tests through the reporter so their results are recorded honestly (exit 3 = not run; pass `--dry-run` for a dry run):
  `bash .claude/gdt/gdt.sh run --kind build|check|test -- <command>` (PowerShell tool: `powershell -NoProfile -ExecutionPolicy Bypass -File .claude/gdt/gdt.ps1 run --kind ... -- <command>`)
- When the whole commission is finished and verified, not merely at the end of a reply: `bash .claude/gdt/gdt.sh commission completed` (same `gdt.ps1` form in PowerShell).
- Claude Code on the web (`CLAUDE_CODE_REMOTE=true`): publishing needs the tracker repository (`tracker_repo` in `.claude/gdt/config.json`) attached to the session. At the start of your first turn, if it isn't attached yet, attach it once with `add_repo` (push access; no clone or other work in it is needed), then run `bash .claude/gdt/gdt.sh flush` to publish what the hooks queued. Later hooks publish on their own. If attaching is unavailable, refused or fails, don't try again in this session and carry on: reporting never blocks the work.
- Never claim a build, check or test result you didn't run. Don't edit `.claude/gdt/`.
<!-- <<< FrogBox GDT -->
