# rusted-pack

A 7z and zip archiver in Rust, built on a standalone parser crate.

7-Zip is C++, effectively one maintainer, and has a CVE history. Its archive
handling is welded to the GUI, so anything that wants to read a `.7z` shells out
to a binary or reimplements the format badly. Rust is the right language for
parsing hostile archive data: malformed input fails loudly instead of overrunning
a buffer.

## Layout

- `crates/rusted-pack-core` — format parsing. No I/O, no CLI, no GUI. This is the
  part meant to be depended on.
- `crates/rusted-pack-cli` — the command-line front end.

## Status

Early. The container parser is the first target; packing comes after extraction
works against a conformance corpus.

## Roadmap

- [ ] 7z container parsing (signature, headers, encoded header)
- [ ] LZMA and LZMA2 decoding
- [ ] zip read support
- [ ] fuzz harness with a malformed-input corpus
- [ ] CLI over the core crate
- [ ] write support

## License

Core crate: MIT OR Apache-2.0. CLI: GPL-3.0.
