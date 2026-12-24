# rusted-pack

A 7z and zip archiver written in Rust, built on a standalone parser crate.

> **Status:** early development. It can't extract or create archives yet.

## Why

Archive files often come from untrusted sources, so the code reading them
has to handle broken or malicious input safely. rusted-pack aims to provide
a parser that other Rust projects can depend on, separate from any
user interface.

## Goals

- Return errors on malformed input instead of crashing
- Keep parsing separate from file access and the command line
- Test against a collection of valid and malformed archives

## Layout

| Crate | Purpose | License |
|---|---|---|
| `crates/rusted-pack-core` | Format parsing, meant to be reused | MIT OR Apache-2.0 |
| `crates/rusted-pack-cli` | Command-line front end | GPL-3.0-only |

## Roadmap

- [ ] 7z signature and header parsing
- [ ] LZMA and LZMA2 decoding
- [ ] 7z encoded headers
- [ ] Zip read support
- [ ] Fuzz testing
- [ ] Command-line interface
- [ ] Write support
