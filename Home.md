Welcome to the photocraft wiki!
fix on both cosmo and hsyyu

```
Install PhotoCraft (`https://github.com/storytold/photocraft`) and `craft-libs` (`https://github.com/storytold/craft-libs`, pinned rev `a6b9d9c986f7c4c399632d72d9a4a8c8ea0b86e9`) on `cosmo` (under `D:\repos\aiegoo\ai\` or `/home/ubuntu/repos/` — build Windows `--release` binaries via Windows `cargo.exe` so MCP/CLI work seamlessly alongside `C:\Program Files\Adobe\Adobe Photoshop 2022\Photoshop.exe` v23.2), and patch the PSD exporter + `craft-psd` so exported `.psd` files open cleanly in Adobe Photoshop 23.2 (Photoshop 2022) without version/update errors:

1. Bootstrap toolchain & repos on `cosmo`:
   - Install Rust (`rustup` / MSVC build tools on Windows if targeting `photocraft.exe` + `photocraft-cli.exe`, or Linux toolchain if headless WSL CLI-only) since `cargo`/`rustc` are not currently installed on `cosmo`.
   - Clone `https://github.com/storytold/photocraft` and `https://github.com/storytold/craft-libs` (checkout rev `a6b9d9c986f7c4c399632d72d9a4a8c8ea0b86e9`), and add `[patch."https://github.com/storytold/craft-libs"] craft-psd = { path = "../craft-libs/crates/psd" }` to `photocraft/Cargo.toml` while editing `craft-psd`.

2. Pad all layer-level tagged blocks to 4 bytes (`crates/io/src/psd_export.rs` around line 393 in `Ex::record`):
   - Replace `if b.data.len() % 2 == 1 && b.padding.is_none() { b.data.push(0); }` with `while b.data.len() % 4 != 0 { b.data.push(0); }` when `b.padding.is_none()`, covering `vmsk`, `vstk`, `vogk`, `TySh`, `PtFl`, `grdm`.
   - Verify with `cargo test -p photocraft-io --test it psd_block_alignment psd_block_layout`.

3. Add Photoshop compatibility/version option for Resource `1057` (`VersionInfo`):
   - In `craft-psd` (`crates/psd/src/resources.rs`), parameterize `version_info_resource` instead of hardcoding `reader: UnicodeString::new("Adobe Photoshop 2026")`.
   - Expose `PsdCompatibility` / `version_reader` (supporting `"Adobe Photoshop 2022"` for PS 23.x) through `PsdExportOptions`, `crates/io/src/psd_export/document.rs` (line 278), `photocraft-cli` (`--psd-compat 2022`), and MCP `doc_save` / `doc_export`.

4. Only write `TextIndex` in `TySh` when `Txt2` is emitted (`crates/io/src/psd_export.rs` line 459 & `crates/io/src/psd_export/document.rs` line 209):
   - In `document.rs`, `txt2` is skipped when `previous.is_none() && !needs_txt2(&text_layers)`. Pass `emit_txt2: bool` into `Ex::type_tysh` so `set_text_index` is skipped whenever no `Txt2` block is written.

5. Emit Photoshop's 16-byte default `GlobalLayerMask` when `has_layers` is true (`crates/io/src/psd_export/document.rs` line 315):
   - Instead of 0-byte `GlobalLayerMask::default()`, emit the standard 16-byte default (`00 00 ff ff 00 00 00 00 00 00 00 32 80 00 00 00`) when layers are present.

6. Build, install & verify against Photoshop 2022 (`23.2`) on `cosmo`:
   - Build `photocraft` and `photocraft-cli` in `--release`.
   - Test `photocraft-cli convert --psd-compat 2022` on a `.pcraft` with shapes, smart objects, and text layers (such as `phase4_counter_uas_detection.pcraft`), inspect Resource `1057` and 4-byte layer-block alignment on the generated `.psd`, and verify it opens cleanly in `C:\Program Files\Adobe\Adobe Photoshop 2022\Photoshop.exe`.

```