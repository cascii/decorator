# glib 0.18 security backport

This is the unmodified crates.io `glib` 0.18.5 release, except for the upstream
`VariantStrIter::impl_get` safety fix and its additional regression test. The
license text is preserved with its trailing empty line removed for Git whitespace
validation.

- Release archive SHA-256: `233daaf6e83ae6a12a52055f568f9d7cf4671dabb78ff9560ab6da230ce00ee5`.
- Advisory: [RUSTSEC-2024-0429 / GHSA-wrw7-89jp-8q8g](https://rustsec.org/advisories/RUSTSEC-2024-0429.html).
- Upstream fix: [gtk-rs-core PR #1343](https://github.com/gtk-rs/gtk-rs-core/pull/1343),
  merged as `05dff0ee696f9bcd8617cd48c4b812d046d440cb`.

The C variadic out-argument must receive `&mut p`, where `p` is a mutable
pointer variable. Passing `&p` permits the optimizer to retain the original null
pointer and makes subsequent string reads undefined behavior.

Tauri's GTK3 dependency requires glib 0.18, whose latest published release is
0.18.5. Updating this dependency to 0.20 alone is incompatible with GTK3's Rust
types. The workspace therefore uses this local backport instead of suppressing
the advisory or changing the GUI toolkit.

The version remains 0.18.5 for GTK3 compatibility. A version-only scanner may
still flag that number; the code change and tests are the evidence of the fix.
Do not remove this patch until the GTK dependency accepts an upstream fixed
glib release. Retain the upstream MIT license and review future glib advisories
against this source as well as the registry dependencies.

With GLib development libraries and pkg-config installed, run the upstream
string-iterator tests and the UTF-8 regression in an optimized build:

```sh
cargo test --manifest-path vendor/glib/Cargo.toml --lib test_variant_str_iter --release
```
