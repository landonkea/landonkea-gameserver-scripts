# Build Log: How This Repo Got Here, and How to Rebuild It

This is a different kind of document than `DESIGN.md` (which shows the
finished shape) or `HOW-TO-READ-THIS-CODE.md` (which teaches Bash). This one
is about time: what actually happened, commit by commit, and -- if this
whole repository vanished tonight -- the exact, ordered, self-checking steps
to build it back to its current state without a human having to make a
single judgment call along the way.

Everything below is reconstructed from real `git log` output, not from
memory or intention. If a claim here stops matching `git log --reverse`,
this file is wrong and should be fixed, not the other way around.

---

## Part 1: What actually happened

### The first commit was not a first draft

`a2d9c84` ("feat: game server management platform with 29 game profiles,
shared library, and status dashboard") is the oldest commit in this repo,
and it already contains the whole platform: `install.sh`, `lib/common.sh`,
`install-game-server.sh`, all 29 profiles, `status-dashboard.sh`, the
Valheim installer, every top-level doc, and a working CI syntax-check
workflow. Its own commit message says it plainly: 6,180 lines of duplicated
per-profile logic had already been refactored into `lib/common.sh`'s 34
shared functions before this commit landed. In other words, `git log`
starts partway through this project's life, not at the very beginning --
the earliest design work (deciding on the profile contract, extracting the
shared library) happened before version control was ever initialized here.

### The hardening pass, same day

`80235b4` ("fix: critical bugfixes, shared function extraction, and missing
features"), merged via `b0c029c` from a branch called
`feat/critical-bugfixes-and-features`, landed a few hours after the initial
commit. This is the first real signal of how this project gets worked on:
build something substantial, then immediately go back over it looking for
what's actually broken, rather than treating the first version as done.
`b095edf` followed right after, fixing a stale function count, a false
Debian-compatibility claim, and an out-of-date Wine-tier list in the docs --
docs drifting from code the moment code changes is treated as a bug, not
background noise.

### A week of hardening (August 1-2)

`826eb7a` fixed a regex-injection guard in the instance registry, dead
code, and `set -e` footguns, and added ShellCheck to CI for the first time.
`1739564` made `--dry-run` genuinely side-effect-free (it hadn't been) and
brought it to the Valheim installer, which hadn't had it at all. `e92ff99`
did a full beginner-oriented comment pass over `install-game-server.sh` and,
while doing it, found and fixed a silent-abort bug in `log_line`. Real
features landed in the same window: `cea7d4f` added Discord webhook
notifications, `eb6213f` added dry-run safety to destructive commands plus
JSON status output and a profile validator, and `ee65af9` fixed OpenTTD's
save-directory flags and a missing `PROFILE_REQUIRES_JAVA` on Project
Zomboid -- the kind of per-game detail bug that only surfaces once someone
actually reads a profile closely.

### Dependabot shows up

`7d70896` configured Dependabot for the `github-actions` ecosystem on
August 1. It opened its first PR within the minute (`e52ee92`, bumping
`actions/checkout` from v4 to v7 -- `dependabot[bot]`'s commits are
recorded in UTC, so a plain `git log` shows this one dated a calendar day
later than the human commits sitting right next to it; check author time,
not just the date, before trusting an apparent gap in this history),
merged that same evening as this repo's only Dependabot-authored merge
commit so far (`4565958`). This is why `.github/dependabot.yml` exists and
why a `dependabot/*` branch still shows up in `git branch -a`.

### The feature-heavy week (August 3-5)

This is where the platform gained most of what makes it "production-grade"
rather than "a script that installs a game":

- `9dc7bb3` -- structured JSON install logging, automatic port-conflict
  resolution, a config-drift validator, and `tests/profile_smoke_test.sh`
  itself (the no-root contributor smoke harness CONTRIBUTING.md points
  everyone at).
- `8a180a8` -- the smoke test started writing `test-results/latest.md` and
  CI started uploading it as a build artifact.
- `29f4190` -- the containerized `docker/` option was born, starting with
  OpenTTD and Minecraft, explicitly framed as additive, never a
  replacement for the host installer.
- `973d567` -- `--simulate-crash`, a real (not simulated-simulated) test of
  the auto-restart + Discord-alert loop against a genuinely stopped or
  killed instance.
- `462cfae` -- Factorio and Mindustry joined the Docker option.
- `9fdc0e3` -- `manage-mods.sh`, a full Thunderstore client for Valheim
  shards, independent of the BepInEx-for-max-players path the installer
  already had.
- `37108c0` -- the opt-in, token-gated web control panel: `control-panel.py`,
  `setup-control-panel.sh`, and `control-panel-instance-action.sh`, shipped
  together with its own audit log and its own functional test.
- `c59e7a7` and `3170489` -- two CI-specific bugfixes found only by running
  the checks for real: the syntax-check job had been silently broken by
  copying scripts to `/tmp` (breaking `BASE_DIR` resolution -- see the
  comment block in `syntax-check.yml` for the full explanation), and the
  control panel test's mode-600 check needed to try GNU `stat` before BSD
  `stat`.

### Locking down provenance (August 7)

`23dad5e` added `ai-attribution-check.yml`, a CI job that fails a PR or
push if any commit's author, committer, or message references an AI coding
tool. `416cbbb` extended it days later to cover the author/committer
fields specifically, not just commit message text. `0f31fbe` is a
no-op commit whose only purpose, per its message, was triggering a GitHub
re-index.

### The documentation cleanup (August 8-12)

`9258707` added `docs/DESIGN.md` (the Mermaid-diagram architecture
overview). `3d27b87` swept every em dash out of README.md and the other
top-level markdown files project-wide, standardizing on plain double
hyphens instead (this file follows that same convention -- see the note at
the bottom of this section if you're writing a new doc here). `ebc2795`,
the most recent commit as of this writing, fixed the README undercounting
how many games the Docker option actually supports.

### The shape of how this repo gets worked on

Reading the whole log in order, a pattern holds from the very first day to
the most recent commit: ship something real, then go back and find what's
actually wrong with it (a save path, a stale doc, a CI job that was
silently no-op-ing), fix that specifically, and only then move on to the
next feature. Nothing in this history is a revert or a rewrite -- every
commit either adds a capability or fixes something concrete that was
verified broken, which is exactly why `git log --reverse` doubles as an
honest changelog.

---

## Part 2: Rebuilding this from an empty directory, with zero human input

This section is the recipe. Every step names the exact file(s) it produces
and the exact command that has to pass before moving to the next step --
that's what "zero manual/human input" means here: each stage is verified by
running something in this repo, not by a person eyeballing the result.

**0. Prerequisites the recipe assumes:** a Ubuntu (or Ubuntu-like) shell
with `bash`, `git`, `shellcheck`, and (for later steps) `docker` available.
None of this needs to run as root until an actual install is attempted.

**1. Repo skeleton.**
Create `LICENSE`, `.gitignore` (ignoring `__pycache__/`, `*.log`,
`/test-results/`, editor junk, and the CI-only scratch file
`multi-game-platform/.ci-check.sh`), and an empty `git init`.
*Verification:* `git status` shows a clean, empty repo with no untracked
noise.

**2. The shared library first, before any profile exists.**
Write `lib/common.sh`: logging, the interactive/`-y` prompt-and-validate
engine, instance registry read/write, firewall (UFW) helpers, systemd unit
templating, backup/restore, and the port-conflict resolver. This has to
exist before step 3, because every profile and the core installer both
source it.
*Verification:* `bash -n lib/common.sh` and `shellcheck -s bash -S error
lib/common.sh` both exit 0.

**3. The core installer, against a profile contract that doesn't have any
real profiles yet.**
Write `multi-game-platform/install-game-server.sh`: argument parsing
(`--add-instance`, `--list-games`, `--check`, `--dry-run`, `--uninstall`,
etc.), `load_game_profile()` (which enforces that a profile defines every
required `PROFILE_*` variable and `profile_*` function), the on-demand
sleep/wake listener, host-capacity monitor, and the `BASH_SOURCE` guard at
the bottom that lets this file be sourced by CI without running its `main`
logic.
*Verification:* `bash -n` and `shellcheck -S error` as above, plus
`./install-game-server.sh --list-games` runs without a real profile
present and reports zero games cleanly (not an error) -- proving the
contract-loading code doesn't assume at least one profile exists.

**4. One profile, to prove the contract end-to-end.**
Write `multi-game-platform/profiles/terraria.profile.sh` -- picked because
it's native Linux, has no Wine/JVM/custom-download branches to get right,
and is explicitly named in `PROFILE-AUTHORING.md` as the simplest starting
template.
*Verification:* `./install-game-server.sh --list-games` now lists exactly
one game, and `load_game_profile terraria` (sourced, per the CI pattern in
`syntax-check.yml`) succeeds.

**5. The remaining 28 profiles, each independently.**
Write every other file in `multi-game-platform/profiles/*.profile.sh`,
following the same contract: native-Linux SteamCMD games first (easiest),
then the non-Steam/JVM games (Minecraft, Mindustry -- implement
`profile_custom_download`), then the six Wine-tier games (ARK: Survival
Ascended, Enshrouded, Space Engineers, Astroneer, V Rising, Empyrion --
set `PROFILE_REQUIRES_WINE=1`, `PROFILE_STEAM_PLATFORM="windows"`).
*Verification, per profile, before moving to the next:* `bash -n`,
`shellcheck -S error`, and `load_game_profile <id>` succeeding -- exactly
the loop `syntax-check.yml`'s "Confirm every profile satisfies the
platform's contract" step runs today.

**6. The standalone Valheim installer, independently of the multi-game
platform.**
Write `valheim/install-valheim-server.sh` (multi-shard, BepInEx +
MaxPlayerCount for raising the player cap past 10, on-demand mode) and
`valheim/manage-mods.sh` (the general Thunderstore client). This tree is
deliberately self-contained -- it doesn't source `lib/common.sh` or depend
on anything under `multi-game-platform/`.
*Verification:* `bash -n` and `shellcheck -S error` on both files, plus
`--check` (no root, no real install) exits 0 on a machine meeting the
stated Ubuntu/x86_64/RAM/disk minimums.

**7. The single entry point.**
Write `install.sh`, which only routes: `--game valheim` strips that flag
and hands off to the Valheim script, every other `--game` value passes
through unchanged to the platform script, and `--all`/`--list-games`/
`--list-instances` query both underlying systems and merge the results.
*Verification:* `bash -n install.sh`, `shellcheck -S error install.sh`, and
`./install.sh --list-games` shows both Valheim and all 29 platform games in
one combined list.

**8. Operational scripts.**
Write `multi-game-platform/scripts/status-dashboard.sh` (the unified
health-check view, with `--json`), then the opt-in control panel trio
(`control-panel.py`, `setup-control-panel.sh`,
`control-panel-instance-action.sh`) -- built so the panel refuses every
write action until `setup-control-panel.sh --enable` has explicitly been
run, never on by default.
*Verification:* `bash -n`/`shellcheck` on the shell scripts; the control
panel's own functional test (step 10 below) is what actually proves the
Python side works, since a syntax check alone can't verify its auth logic.

**9. The containerized alternative (additive, never a dependency of steps
1-8).**
Write `docker/openttd/`, `docker/minecraft/`, `docker/factorio/`, and
`docker/mindustry/` (`Dockerfile` + `entrypoint.sh` each), plus
`docker/docker-compose.yml`. Each downloads its game directly over HTTP(S)
from the publisher, the same source the matching host profile already
uses -- no SteamCMD, no interactive first-run, which is exactly why these
four and not the other 25+ games.
*Verification:* `docker build` succeeds for each image, the container
starts, and the expected port opens within 90 seconds -- the same
matrix job `docker-build.yml` runs in CI.

**10. Tests, written against the real scripts above (not the other way
around).**
Write `tests/profile_smoke_test.sh` (`bash -n` + `shellcheck -S error` +
unit tests for the JSON logger and port-conflict resolver + functional
`validate-config.sh` cases + a `--validate-profile` pass over every
profile) and `tests/control_panel_test.sh` (starts the real control panel
server against a mocked `systemctl`, proves both the auth-rejection paths
and the auth-success path against a real running server, not mocked
responses).
*Verification:* both scripts exit 0 on their own, and
`tests/profile_smoke_test.sh` writes a PASS report to
`test-results/latest.md`.

**11. CI, wired to everything steps 1-10 already made true.**
Write `.github/workflows/syntax-check.yml` (bash -n + ShellCheck + the
contract check + both test scripts, on every push/PR to `main`),
`.github/workflows/docker-build.yml` (path-scoped to `docker/**`, additive,
never blocks a PR that doesn't touch that directory), and
`.github/dependabot.yml` (weekly `github-actions` ecosystem checks).
*Verification:* a real PR against a real GitHub repo turns green on both
workflows.

**12. Documentation, written last because it describes what steps 1-11
actually built.**
Write `README.md`, `CONTRIBUTING.md`, `HOW-TO-READ-THIS-CODE.md`,
`multi-game-platform/README.md`, `multi-game-platform/PROFILE-AUTHORING.md`,
`valheim/README.md`, `docker/README.md`, and `docs/DESIGN.md`.
*Verification:* every command shown in a doc's Quick Start section is
copy-pasted and run for real, and every file/line-count/function-count
claim (like "54 functions" or "29 profiles") is checked against the actual
files rather than typed from memory -- `b095edf`'s whole commit, fixing a
stale function count and a false Debian claim, exists specifically because
this step was skipped once.

**13. Provenance and release automation.**
Write `.github/workflows/ai-attribution-check.yml` (blocks AI-tool
attribution in commit authorship, committer identity, or message text) and
`RELEASING.md` plus `.github/workflows/release.yml` (see `RELEASING.md`
for the full release-channel design).
*Verification:* a commit deliberately containing a blocked keyword in its
message fails the workflow; a real `vX.Y.Z` tag push produces a GitHub
Release automatically.

Following steps 1 through 13 in order, with every verification command
actually run (not assumed) before moving to the next step, reproduces this
repository's current functional state without needing a person to decide
anything beyond "did the last command actually exit 0."

---

*A style note for anyone extending this file: this project standardized on
plain double hyphens (`--`) over em dashes as of `3d27b87` -- match that
here, not the em-dash style that snuck back into `multi-game-platform/README.md`
and `valheim/README.md` after that cleanup pass.*
