# Releasing

This project ships as a set of scripts people `git clone` or `curl` directly,
not as a package with a build step, so a "release" here is just a tagged,
named snapshot of the repo with a changelog attached, done via GitHub
Releases. `.github/workflows/release.yml` does the actual publishing; this
file is the human-facing half: when to tag, what the two channels mean, and
what to check first.

## Two channels, one workflow

Every tag matching `vX.Y.Z` or `vX.Y.Z-label.N` triggers
`release.yml`. Which channel it lands in depends only on the tag's shape:

| Tag looks like | Channel | Marked on GitHub |
|---|---|---|
| `v1.4.0` | **Stable** | Regular release |
| `v1.4.0-rc.1` | **Pre-release** | "Pre-release" |
| `v1.4.0-beta.2` | **Pre-release** | "Pre-release" |

Both channels go through the exact same workflow, same release notes
generation, same everything, the only difference is the `--prerelease` flag
passed to `gh release create` based on whether the tag has a hyphen after
its `X.Y.Z` core. There's no separate pre-release branch or process to
maintain.

## What the version number means

This is a monorepo of several independently-versioned scripts
(`install-game-server.sh` is `SCRIPT_VERSION="1.0.0"`,
`install-valheim-server.sh` is separately at `"2.0.0"`, `manage-mods.sh` at
`"1.0.0"`), not one program with one version. The **tag** is a snapshot of
the whole repo at a point in time, it does not need to match any individual
script's internal `SCRIPT_VERSION`, and bumping a tag does not require
bumping those. If you're changing a script's actual behavior in a way
someone relying on its output would care about, bump that script's own
`SCRIPT_VERSION` too, but that's a separate decision from cutting a repo
tag.

## Cutting a release

1. **Confirm CI is green on `main`** for the commit you're about to tag
   (`syntax-check.yml` and, if `docker/` changed recently,
   `docker-build.yml`). The release workflow doesn't re-run either check,
   it only builds the GitHub Release itself, so this step is on you.

2. **Pick the tag.**
   - Testing something before it's final: `vX.Y.Z-rc.1` (bump the `.N`
     for each additional round on the same target version).
   - Ready for real use: `vX.Y.Z` with no suffix.
   - Version bump follows plain semver intent: patch (`v1.4.1`) for
     fixes, minor (`v1.5.0`) for new games/features that don't break an
     existing setup, major (`v2.0.0`) for anything that would require an
     existing install to change how it's used.

3. **Tag and push:**

   ```bash
   git tag v1.4.0
   git push origin v1.4.0
   ```

4. **Check the Actions tab.** `release.yml` runs automatically, generates
   notes from `git log` since the previous tag, and publishes the release.
   Nothing needs to be typed by hand into GitHub's release UI, if the notes
   need a correction, edit the published release afterward rather than
   re-running the workflow (re-pushing the same tag doesn't re-trigger it;
   delete and re-push the tag if a release genuinely needs to be redone).

5. **For a pre-release**, once it's been tested and nothing turned up,
   cut the real stable tag separately (`v1.4.0`, not a rename of the `-rc.1`
   tag) so the pre-release stays in the release history as exactly what it
   was.

## What gets attached

Nothing beyond the auto-generated source archive GitHub attaches to every
release automatically (`Source code (zip)` / `Source code (tar.gz)`). There's
no compiled artifact to build, the scripts run directly from a checkout.
