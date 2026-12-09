# Patched eframe 0.37.0 for BeamCraft

This repository carries the exact `eframe` 0.37.0 crate as published on crates.io
(archive SHA-256 `9c5642501a65ca657d05f00c643a5c14ff2346cb3818032bfe23d58e1f8e5f84`,
verified against the checksum pinned in BeamCraft's `Cargo.lock`) as its base.

- [Apibim-com/BeamCraft#149](https://github.com/Apibim-com/BeamCraft/issues/149):
  `data/icon.png` is deleted and the `load_default_egui_icon` fallback in
  `src/native/epi_integration.rs` is replaced by a generated opaque 16x16 placeholder,
  so the upstream default icon (author and licence not provable) is never compiled into
  a BeamCraft binary. The manifest `include` list is updated accordingly.
- [Apibim-com/BeamCraft#225](https://github.com/Apibim-com/BeamCraft/pull/225): on
  Windows, when the executable carries an icon group as resource 1, `set_app_icon_windows`
  in `src/native/app_icon.rs` sets that resource (loaded with `LR_SHARED`) as the big and
  the small window icon instead of resampling the runtime image, so the shell draws the
  exact size from the ICO (such as the 24 px taskbar icon). Without the resource the
  upstream behaviour is unchanged. The `windows-sys` feature `Win32_System_LibraryLoader`
  is added to the manifest for `GetModuleHandleW`.

## wgpu 31 compatibility

The workspace includes the `egui-wgpu` 0.37.0 crate from crates.io, with archive SHA-256
`0309cbe1febed48af5b974e4bcc424b35e9664863a4d402697147b57a488c864`.
The verified archive identifies [upstream commit `7c0b4040`](https://github.com/emilk/egui/tree/7c0b40402271e8d40cda69f87cf3c2617c2e4382/crates/egui-wgpu).
Both native and web builds of eframe use that local package. The workspace lockfile covers both
crates and they resolve one `wgpu` 31.0.1.

The texture descriptor and sRGB API updates follow [emilk/egui#9018](https://github.com/emilk/egui/pull/9018).
The web setup uses `web-sys` directly to check for a secure context without relying on wgpu's
feature-gated re-export.
The existing eframe icon and Windows resource changes above remain part of this branch.
Both crates use the upstream `MIT OR Apache-2.0` licence. The original
`LICENSE-APACHE` and `LICENSE-MIT` texts from the egui 0.37.0 tag cover both packages.

Maintained by the BeamCraft contributors (Apibim). Drop this fork once upstream eframe
stops embedding an unattributed default icon (or ships one with a provable author and
licence) and BeamCraft moves to that release.
