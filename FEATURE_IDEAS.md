# Feature Ideas

Things nobody's built yet, roughly ordered by how much they'd actually get
used. None of this is a promise or a roadmap, just a list of gaps worth
knowing about if you're looking for something to build. Each idea names
the closest existing piece it would extend, so start there.

## Backups and restores

1. **Off-host backup destinations.** `backup-instance.sh` currently writes
   to a local directory only (`backup_one()` stages the data with `rsync -a`
   and zips it into `BACKUP_DIR`, see `install-game-server.sh`). A host that
   loses its disk loses its backups too. An `--backup-dest s3://...` or
   `--backup-dest user@host:path` flag, using `rclone` or plain `rsync` over
   SSH, would fix the single biggest blind spot in the whole backup story
   without touching how backups are taken in the first place.

2. **Restore dry-run.** `--dry-run` already exists for installs and
   destructive commands; `restore-instance.sh` doesn't have an equivalent.
   Right now the only way to know what a restore will overwrite is to read
   the zip contents yourself first. A `--dry-run` pass that lists exactly
   which files would change (and their sizes) before touching
   `INSTANCE_DATA_DIR` would make restores much less nerve-wracking on a
   live server.

3. **Re-verify backups already on disk, not just at creation time.**
   `backup_one()` already runs `unzip -tq` right after writing an archive
   and alerts on Discord if that fails, but that's the only time any backup
   ever gets checked. A week-old archive that's since suffered disk
   corruption or silent bit rot won't be caught until someone actually
   needs to restore from it, usually the worst possible time to discover a
   bad backup. A weekly cron job that re-runs `unzip -tq` against each
   instance's existing backups on disk, not just the newest one, would
   catch that kind of decay early.

4. **Backup encryption at rest.** For anyone using idea #1 to ship backups
   off-host, an unencrypted zip of a world save sitting on someone else's
   storage is a real exposure (player data, sometimes admin passwords
   baked into config files). `gpg --symmetric` piped into the existing zip
   step, gated behind an opt-in flag, covers this without adding a
   dependency beyond what most Ubuntu installs already have.

## Notifications

5. **Generic webhook support, not just Discord.** `DISCORD_WEBHOOK_URL`
   is the only notification channel today. A lot of people run Slack or
   Matrix instead, and the payload Discord expects is already close enough
   to a generic JSON POST that supporting a second `NOTIFY_WEBHOOK_URL` +
   `NOTIFY_FORMAT=slack|discord|generic` would cover most of them without
   a rewrite.

6. **Pre-restart player warnings via RCON.** The Minecraft and
   Source-engine profiles (`minecraft.profile.sh`, `teamfortress2.profile.sh`)
   already implement RCON for `profile_trigger_save`. Scheduled restarts
   and updates currently give players zero warning. A `profile_broadcast(msg)`
   hook, called at 10/5/1 minutes before a scheduled update if the profile
   supports RCON, reuses infrastructure that already exists in two
   profiles.

## Operations and diagnostics

7. **`--doctor`.** `--check` verifies the host is ready for a fresh
   install. Nothing currently diagnoses an *existing*, already-installed
   instance that's misbehaving: is the systemd unit actually enabled, does
   the firewall rule for its port still exist, is the golden install
   directory still correctly symlinked, is the registry entry consistent
   with what's actually on disk. A `--doctor <instance>` command that
   walks through this checklist and prints a plain PASS/FAIL per item
   would save a lot of manual `systemctl status` / `ufw status` /
   `readlink` archaeology.

8. **Instance cloning.** Setting up a second instance of a game you
   already run means answering every prompt again from scratch, even
   though most of the answers (world name conventions, backup schedule,
   Discord webhook) are usually "same as the last one." A
   `--clone-instance <existing> <new-name>` that copies config.env,
   substitutes the new name/ports, and skips the interactive prompts
   would make running several shards of the same game much less tedious.

9. **A staging/scratch clone for testing updates.** Before a game update
   lands on `--update-check`'s schedule, there's no way to try it against
   a copy of the real world first. A `--stage-update <instance>` that
   spins up a throwaway instance from the latest backup, runs the update
   against that copy, and reports whether it started cleanly, would catch
   update-breaks-the-save problems before they hit players.

10. **Resource limits per instance.** Nothing stops one instance from
    starving the others for CPU or memory on a host running several shards
    at once. `configure_firewall_ports` already templates per-instance
    systemd units; adding `CPUQuota=` / `MemoryMax=` to that same
    templating step (configurable per instance, off by default) would let
    someone protect a production shard from a misbehaving test one on the
    same box.

11. **Update changelogs before applying.** The update-check cron currently
    just applies whatever SteamCMD or the publisher serves next. For games
    with public patch notes (most of them), fetching and logging a link or
    summary before the update runs would give an admin a chance to notice
    "this update changes the save format" before it's already applied.

## Web control panel

12. **Read-only historical charts.** `control-panel.py` shows live status
    only, nothing is retained between page loads. Even a simple
    once-a-minute cron appending player count and memory usage to a
    per-instance CSV, graphed with nothing fancier than an inline sparkline
    in the existing dashboard, would answer "when do people actually play"
    without pulling in a real metrics stack.

13. **A public, permanently read-only status page.** The control panel's
    read-only view still requires reaching the panel itself (typically via
    a tunnel, per its own README warning against public exposure). A
    separate, deliberately minimal script that publishes just
    "online/offline + player count" per instance to a static HTML file
    (for a status.example.com page, safe to expose because it can't take
    any action) is a much smaller trust boundary than opening up the real
    panel.

14. **Scheduled maintenance mode.** There's no way to mark an instance
    "expect downtime, don't alert" ahead of a planned change. A
    `maintenance-mode.sh <instance> --until <time>` that suppresses Discord
    crash alerts and shows a "scheduled maintenance" banner in the control
    panel for that window would cut down on false-alarm pages during
    planned work.

## Multi-game platform specific

15. **Steam Workshop mod support for non-Valheim profiles.** `manage-mods.sh`
    covers Valheim's Thunderstore ecosystem well, but profiles like Rust,
    ARK, and Space Engineers all have their own active Steam Workshop mod
    scenes and nothing in the platform touches Workshop at all today.
    `steamcmd`'s `+workshop_download_item` is already the same tool
    `install_steamcmd` sets up for the base game download, so this is
    mostly plumbing, not a new dependency.

16. **A shared allowlist/banlist across instances of the same game.** Someone
    running three Rust shards on one box currently manages three separate
    ban lists by hand. A `--sync-bans <game>` that pushes one canonical
    list out to every instance of that game via each profile's RCON/admin
    mechanism would matter a lot to anyone running more than one shard of
    the same game.

17. **Cost estimate report.** `status-dashboard.sh` already knows RAM and
    port usage per running instance. Multiplying that against a small,
    editable table of rough per-GB-RAM VPS pricing and printing an
    estimated monthly cost alongside the existing status output would help
    someone decide whether to consolidate or split instances, without
    needing to leave the terminal to do napkin math against a cloud
    provider's pricing page.

18. **Time-zone-aware scheduling.** Backup and update-check times
    (`--time HH:MM`) are currently interpreted in the host's local time
    zone with no way to say otherwise. For a host running Discord alerts
    to an admin in a different time zone than the server itself, an
    optional `--tz` on the scheduling prompts would remove a recurring
    source of "why did the backup run at 3am my time" confusion.

19. **A `--validate-profile --strict` mode.** `--validate-profile` today
    confirms a profile satisfies the platform's contract (matches what
    `syntax-check.yml`'s CI step checks). A stricter opt-in pass that also
    flags profiles whose header comment doesn't state a confidence level
    (see CONTRIBUTING.md's "long-stable, high confidence" vs. "best
    understanding" convention) would help keep that convention from
    quietly rotting as new profiles get added.

20. **Instance migration between hosts.** Moving a shard to a bigger box
    today means manually copying `/srv/gameservers/instances/<name>`,
    re-registering it, and redoing firewall rules by hand. A
    `--export-instance` / `--import-instance` pair that packages the
    config, data, and registry entry into one archive, and unpacks it
    cleanly on a target host that already has the platform installed,
    would make outgrowing a host a lot less error-prone.
