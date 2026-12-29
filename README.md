# gpui (pilgrimagesoftware fork)

The published [`gpui`](https://crates.io/crates/gpui) and
[`gpui_platform_macos`](https://crates.io/crates/gpui_platform_macos) 0.3.0
crates (`zed-industries/gpui` at `531fd5d`). The first commit after `main`
imports both crates' published sources unchanged. Branches for gpui-kit
0.12 and older carry the `gpui-pre` snapshots instead, which this repository
is named after.

Branches carry small patches on top of that import, each meant to go
upstream:

- `knot/menu-alternates-gpui-0.3.0`: native alternate menu items
  (`MenuItem::alternate`, `NSMenuItem.alternate` on macOS).

Used by [Knot](https://github.com/pilgrimagesoftware/Knot-App) through
`[patch.crates-io]`. Licensed under Apache-2.0, as the crates are
(`LICENSE-APACHE` in each crate directory).
