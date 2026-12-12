# Migration notes

These are the compatibility constraints to preserve as exiftool-rs evolves.
For version numbers, branches, and tags, see [the release workflow](RELEASING.md).

## From Perl ExifTool

exiftool-rs aims to produce ExifTool-compatible tags, values, groups, ordering,
warnings, and command-line output. The intentional operational differences are:

- The program is named `exiftool-rs`, never `exiftool`.
- It is a compiled executable and does not require a Perl installation.
- Optional Perl modules used by ExifTool are implemented or bundled by the
  port, so their features do not depend on modules installed on the host.
- `-ver -v` reports the Rust build, interpreter, and bundled libraries instead
  of a host Perl environment.
- ExifTool configuration files, argument files, and `-if` expressions remain
  Perl and are evaluated by the port's interpreter.

Behavioural differences from the matching ExifTool release should be treated
as port bugs unless they are explicitly documented. See
[CLI parity testing](port/CLI.md) and [the architecture](port/ARCHITECTURE.md).

## From earlier exiftool-rs implementations

The public API keeps the established crate and import names, including
`exiftool_rs::ExifTool`, `Options`, `Tag`, and `Value`. Code should not depend
on internal modules from the old reimplementation, such as `formats`,
`metadata`, `tags`, `writer`, `encoding`, or `geolocation`.

The current implementation returns ExifTool's names, values, groups, ordering,
and formatting. Preserve that behaviour instead of restoring output conventions
from the earlier independent implementation. API-specific compatibility notes
are maintained in [the API documentation](port/API.md).
