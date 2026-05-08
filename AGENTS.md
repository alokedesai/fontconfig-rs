## Cursor Cloud specific instructions

This is a Rust library crate (`fontconfig`) that wraps freedesktop.org's Fontconfig C library. It is a Cargo workspace with two crates: `fontconfig` (high-level wrapper) and `fontconfig-sys` (raw FFI bindings).

### System dependency

`libfontconfig1-dev` must be installed for the build to succeed (the `build.rs` uses `pkg-config` to locate it). The update script handles this automatically.

### Build and test commands

- `cargo build` — build the workspace
- `cargo test` — run all unit tests + doc-tests (7 total)
- `cargo test --features dlopen --manifest-path fontconfig/Cargo.toml` — test with runtime dlopen instead of link-time binding
- `RUST_FONTCONFIG_DLOPEN=on cargo test` — alternative dlopen mode via env var

See `.github/workflows/ci.yml` for the full CI matrix.

### Notes

- There is no binary target or dev server; this is a pure library.
- Tests require at least one font installed on the system (DejaVu is pre-installed in the Cloud VM).
- The `dlopen` feature allows loading `libfontconfig.so` at runtime rather than linking at compile time.
