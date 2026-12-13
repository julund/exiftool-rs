---
name: release
description: Cut a release of exiftool-rs — choose the version from the baseline and the port revision, close the changelog, merge dev into main, tag it, and let CI publish the packages. Use when asked to release, cut, ship or tag a version.
---

# Releasing exiftool-rs

`docs/RELEASING.md` holds the rules: the version scheme, the branches, and
what CI refuses. This skill is the order to do them in.

Do the steps in order. Stop and say so where one fails; never leave a
half-made release commit or tag behind, and never move a published tag.

## 1. Choose the version

`EXIFTOOL_MAJOR.EXIFTOOL_MINOR.PORT_REVISION`. The first release on a
baseline is `.0`; a further release on the same baseline is the next
revision. A new baseline resets the revision to `0`.

## 2. Prepare it on `dev`

- Set the version in `Cargo.toml` and `Cargo.lock` (`cargo update -w`).
- Check `src/api/mod.rs`'s and the workflow's `EXIFTOOL_VERSION` are the
  baseline the version names.
- Turn `CHANGELOG.md`'s `## [Unreleased]` into `## [<version>] - <date>`,
  and leave a fresh empty `## [Unreleased]` above it.
- Commit on `dev`, push, and let CI pass. **That run is the release**: the
  tag builds nothing and takes what this run built, so it must exist and be
  green before step 3.

## 3. Release it

```sh
git switch main && git merge --ff-only dev
cargo pkgid -p exiftool-rs            # the exact version being released
git status --short                    # clean
git tag -a v<version> -m "exiftool-rs <version>"
git push origin main v<version>
```

The tag's run runs the judges, takes `dev`'s build of the same commit, and
publishes the packages; it builds nothing itself, so a release is the program
that passed. CI refuses a tag whose commit is not on `main`, whose name does
not match the crate version, whose version does not begin with the configured
baseline, or which has no passing `dev` run to release.

## 4. After it

Bring any release-only correction on `main` back into `dev`, and switch back
to `dev`. Check the release's assets are the ones
`docs/RELEASING.md` describes, one archive per platform with the notices in
it, and the sums beside them. Its description is only the `Full Changelog`
link from the previous published tag to this one.

A release that went wrong is not re-tagged: fix it on `dev` and release the
next port revision.
