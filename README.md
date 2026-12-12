# exiftool-rs

[![Parity report](https://github.com/julund/exiftool-rs/actions/workflows/parity-report.yml/badge.svg)](https://julund.github.io/exiftool-rs/)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)

`exiftool-rs` is a compiled Rust port of
[ExifTool](https://exiftool.org/) for reading and writing metadata in images,
audio, video, and documents. It runs ExifTool's own modules through a Perl
interpreter implemented in Rust, so it provides ExifTool-compatible behaviour
without requiring a Perl installation.

This repository is a CLI-focused fork of
[Le-Syl21/exiftool-rs](https://github.com/Le-Syl21/exiftool-rs). It provides:

- the `exiftool-rs` command-line application;
- a Rust API through `exiftool_rs::ExifTool`;
- a single compiled executable with ExifTool's modules embedded; and
- prebuilt binaries from [GitHub Releases](https://github.com/julund/exiftool-rs/releases).

## Command-line use

```bash
# Read metadata
exiftool-rs photo.jpg

# Print JSON
exiftool-rs -j photo.jpg

# Write metadata
exiftool-rs -Artist="Jane Doe" -overwrite_original photo.jpg

# Extract embedded metadata from a video
exiftool-rs -ee video.mp4
```

The executable follows ExifTool's command-line interface. Run
`exiftool-rs -h` for its options and `exiftool-rs -listf` for readable file
types.

## Rust API

```rust
use exiftool_rs::ExifTool;

let exiftool = ExifTool::new();
let tags = exiftool.extract_info("photo.jpg").expect("metadata extraction failed");

for tag in tags {
    println!("{}: {}", tag.name, tag.print_value);
}
```

See [the API documentation](docs/port/API.md) and
[migration notes](docs/MIGRATION.md) for compatibility details.

## Building

```bash
git clone https://github.com/julund/exiftool-rs
cd exiftool-rs
cargo build --release
```

A C compiler is required to build the bundled native dependencies. The binary
is written to `target/release/exiftool-rs` (`.exe` on Windows).

## Documentation

- [Architecture](docs/port/ARCHITECTURE.md)
- [CLI implementation and parity testing](docs/port/CLI.md)
- [Rust API](docs/port/API.md)
- [Migration notes](docs/MIGRATION.md)
- [Release workflow](docs/RELEASING.md)

## License and attribution

This project is licensed under GPL-3.0-or-later. ExifTool is created by
[Phil Harvey](https://exiftool.org/), and its embedded modules retain their
original licensing terms.

[Sylvain Gargasson](https://github.com/Le-Syl21) created the original
[exiftool-rs](https://github.com/Le-Syl21/exiftool-rs) project. This fork is
maintained by [Julian](https://github.com/julund).
