---
name: upgrade
description: Move exiftool-rs to a new Perl ExifTool release — fetch the release, regenerate the embedded data, port the subs it changed by hand, and run the judges until they are clean. Use when asked to upgrade, update the baseline, or follow a new ExifTool version.
---

# Upgrading the ExifTool baseline

The port follows one Perl ExifTool release. Moving to the next one is a piece
of work with a settled procedure: `docs/port/UPGRADING.md` is the procedure,
and this skill is its order and the things that are easy to miss.

Read `docs/port/UPGRADING.md` whole before the first command, and
`docs/port/PORTING.md` and `docs/port/CLI.md` for the subs you port by hand.

## 1. Know what changed

First, cost the upgrade out before any code moves:

```sh
gh workflow run parity.yml -f exiftool_version=<new>
```

`parity.yml` diffs the port against that ExifTool and reports the subs the
release adds, removes or changes — what the port has to take. It is reported,
not enforced, and it is the cheapest way to see the size of the job.

Then fetch the release into `target/scratch/` and read its `Changes` file,
then `python3 -I scripts/upgrade_diff.py OLD NEW`. The regenerated data
covers the tables, their Perl strings, the anonymous subs, the module data
and the Lang modules. It covers no named sub: every one the release changed or added is
ported by hand, and one that is not ported does not exist in the port.

## 2. Regenerate and port

Regenerate `data/` with the scripts in `scripts/`, as
`docs/port/UPGRADING.md` section 3 has it. Never edit `data/` by hand, and
never edit either ExifTool tree.

Then port the native changes, sub by sub, following the Perl line by line.

## 3. Move the version references together

The baseline is named in more than one place, and the lint job fails when
they disagree:

- `src/api/mod.rs`'s `EXIFTOOL_VERSION`
- `.github/workflows/ci.yml`'s `EXIFTOOL_VERSION`
- `Cargo.toml`'s version, whose first two parts are the baseline
  (`docs/RELEASING.md`)

## 4. The judges

Run the judges of `docs/port/CLI.md` against the new release's tree:
ExifTool's own test suite, every test image, and the CLI case files. A
difference is a port bug until `docs/port/UPGRADING.md` lists it as known.

Refresh the oracles the release moved, and no others.

## 5. Record it

In the same commit as the port:

- a `CHANGELOG.md` entry under `## [Unreleased]`, saying which baseline the
  port now follows and what of the port changed with it;
- a section in `docs/port/UPGRADING.md`'s history, `## OLD to NEW (date)`,
  with the subs ported and any known difference left.

Commit to `dev`. Releasing it is the `release` skill's.
