# Credits

* **Hustler**, the PC renderer and system: CoinTosser, and those who worked on its `main` after version d148.
* **VODKA**, which it began from (v0.7.0): skuza and contributors. **larp**, which that began from: its authors and contributors, including the CNF build contributors.
* **larp more-better** 0.7.0: the rules by which the game's own ray tracing becomes ray queries of Direct3D (`crates/larp-shader/src/emit/sites`).
* The corrections of the graphics programs in the first lines of `CHANGELOG.md`: contributors of Hustler (FTP and others), after work in **larp more-better** (ZakME, Pina Colada, Bionov) and **DropItLikeItsHot** (RicerBoy and contributors).
* **larp-dilih** 1.2.2 and **Darner**: DLSS, frame generation and Reflex (`crates/hustler-pc/src/render/dlss.rs`, `streamline.rs`).
* **Tequila** 0.5.1: the native replacement of a console instruction (`crates/larp-loader/src/console_insn/insertq_thunk.rs`) and the log on a thread of its own (`crates/larp-core/src/logging.rs`).
* **Beer** (`crates/hustler-input`): the DualSense's speaker, haptics over Bluetooth, trigger strength and stiffness, light bar colours and wanted stars.
* **DS5Dongle** by awalol: how the speaker's sound goes to a DualSense over Bluetooth (the layout of report 0x36; the code here is our own).
* **Kerosene** (MIT): the numbers of three of the game's script functions (`crates/hustler-pc/src/scene/natives.rs`).
* `apps/shadermaker` and `crates/larp-gpu/src/packmake.rs`: made for this release.

All of these are GPL-3.0-or-later or GPL-3.0. What came from where in detail stands in the comments of the source and in `CHANGELOG.md`; those notes were kept.

Libraries: libdeflate 1.27 (MIT), Opus 1.5.2 (BSD-3-Clause), D3D12 Memory Allocator (MIT, AMD), and the Rust crates in `THIRD-PARTY-LICENSES.txt`.
