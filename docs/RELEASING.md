# Release workflow

This document describes the maintainer workflow for versions, branches, tags,
and releases. For upgrading the embedded Perl ExifTool baseline itself, also
follow `port/UPGRADING.md`.

## Version numbers

Starting with 13.61.0, versions use:

```text
EXIFTOOL_MAJOR.EXIFTOOL_MINOR.PORT_REVISION
```

The first exiftool-rs release for an ExifTool baseline has port revision `0`.
Later Rust-port, dependency, or packaging releases on the same
baseline increment that revision. Moving to a new ExifTool baseline resets it
to `0`.

For example, if the ExifTool baseline is `M.N`:

- `M.N.0` is the first release for that baseline.
- `M.N.1` is a follow-up port release on the same baseline.
- `M.(N+1).0` is the first release after upgrading to the next baseline.

Keep the version synchronized in every place checked by the build and CI,
including `Cargo.toml`, `Cargo.lock`, `src/api/mod.rs`, CLI version metadata,
and the CI `EXIFTOOL_VERSION`. The crate version includes the port revision;
the ExifTool baseline does not.

## Branches

`dev` is the permanent integration branch. Normal development, fixes, and
ExifTool upgrades are committed there, and every push to it is built and
tested by CI.

`main` is release-ready. Do not use it as the day-to-day development branch.
When `dev` has passed the required checks and is ready to release, merge `dev`
into `main`. The release commit must be contained in `main` before it is tagged.

A tag builds nothing of its own: it releases `dev`'s run of the same commit,
so a release is the program that passed and a commit is built once. `main` is
fast-forwarded from a green `dev`, so both name the same commit and the run
is found by its sha.

This has one consequence worth stating: **a commit that only ever existed on
`main` has no `dev` run and cannot be released.** A release-only correction
goes through `dev` like anything else — which is what `AGENTS.md` already
requires — and is then fast-forwarded into `main`. After any such correction,
check that the branches have not diverged.

## Preparing a release

1. Decide the version using the scheme above.
2. Update all version references and release notes on `dev`.
3. Run the tests and parity checks appropriate to the change. ExifTool baseline
   upgrades must satisfy the checks in `port/UPGRADING.md` and
   `port/CLI.md`.
4. Commit the release preparation on `dev`, push it, and let its run pass.
   That run is what the release is made from, so it has to exist and be
   green before the tag is pushed.
5. Merge `dev` into `main` without rewriting the tested history
   (`git merge --ff-only dev`), so the commit is the one `dev` built.
6. Confirm that `Cargo.toml` contains the exact version being released.
7. Create an annotated tag named `v<VERSION>` on the release commit, for
   example `v<CRATE_VERSION>`.
8. Push `main` and the tag. The tag workflow runs the judges, takes `dev`'s
   build of the commit, and publishes the release artifacts; it builds
   nothing itself.

Useful checks before tagging:

```bash
cargo pkgid -p exiftool-rs
git merge-base --is-ancestor HEAD main
git status --short
```

The worktree should be clean, and `HEAD` should be the intended release commit
on `main`.

## What a release publishes

One archive per platform, named

```text
exiftool-rs-<version>-<os>-<arch>.<ext>
```

with `ext` `zip` on Windows and `tar.gz` elsewhere, for these five
platforms:

```text
linux-x86_64  linux-aarch64  macos-aarch64  windows-x86_64  windows-aarch64
```

Each archive holds three files at its root: the program (`exiftool-rs`,
`.exe` on Windows), `NOTICES.txt` with the licences of everything built into
it, and `LICENSE`.

There is no `macos-x86_64`: Apple sold its last Intel Mac in 2023 and macOS
27 dropped the architecture, and the only way to build it here was to
cross-build on an arm64 runner, which cannot run the binary it produces — so
the one platform whose program was never tested is the one no longer
released. Nothing stops `cargo build` on an Intel Mac; it simply is not
built or published here.

Beside the archives is `exiftool-rs-<version>-SHA256SUMS.txt`, the sha256 of
each, so a download can be checked before it is unpacked.

The release description contains only a `Full Changelog` comparison link from
the previous published tag to this one.

Releases are immutable, so a program that runs exiftool-rs pins the version
alone; every asset name follows from it.

## CI release rules

CI rejects a release tag when:

- the tag does not point to a commit contained in `main`;
- the tag name without its leading `v` differs from the crate version;
- the crate's ExifTool version prefix differs from the configured
  `EXIFTOOL_VERSION` baseline; or
- the commit has no passing run on `dev`, so there is no tested build to
  release.

Tags containing a suffix such as `-rc.1` or `-beta.1` are published as
pre-releases. A normal version tag publishes a regular release only after the
judges pass and `dev`'s build of the commit has been taken.

Do not move or reuse a published version tag. Fix the problem on `dev`, choose
the next appropriate port revision, and run the release workflow again.
