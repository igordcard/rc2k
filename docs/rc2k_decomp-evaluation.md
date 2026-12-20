# rc2k_decomp on our copy: a first evaluation

**Recorded by Claude Opus 5.5** (Anthropic) on 2026-12-19. The build and checks below were run
by Claude; the play was Igor's.

[rc2k_decomp] is the Rust port of Rally Championship 2000 described in the
[analysis](repo-analysis-2026-12-13.md#rc2k_decomp). This records how it built and ran on this
machine with our copy of the game (see [ral-exe.md](ral-exe.md)).

## The machine and the source

- Windows 11 Pro (10.0.26200), 64-bit.
- rc2k_decomp at `ccd544934` (2026-11-30), cloned to `C:\Users\rando\git\Diatosta\rc2k_decomp`
  with every Git LFS object, its IDA database included.
- Toolchain: rustup with the pinned Rust 1.100.0, and Visual Studio 2022 Build Tools with the
  C++ workload.

## Build and checks

| Check | Result |
|---|---|
| Windows 64-bit build (`tools\windows\build.ps1 -Target windows-x64`) | Built: `dist\windows-x64\rc2k.exe` (13.3 MB) and `SDL3.dll` |
| `cargo test -p rc2k_core -p rc2k_base -p rc2k_platform`, native 64-bit Windows | 1,649 passed, 0 failed, 2 ignored |
| `cargo clippy --target i686-pc-windows-msvc` | No warnings |

The README runs the unit tests for 32-bit Windows under Wine. Here they ran natively on 64-bit
Windows, which its CI does not do. The game crate's own tests, which the README runs for Linux,
were not run.

## Play

Igor played our copy on 2026-12-19 with a release zip from rc2k_decomp's releases page, not the
build above. Which release was not recorded; the newest stable one then was
`stable-20261130-ccd5449`, built from the same commit as above. His verdict: "it works really
really well and at high performance, instant loading times". It ran in the original game
folder, `C:\Games\Collection Chamber\Mobil 1 Rally Championship`, not in the test copy.

Its log, `rc2k.log`, and settings, `var\rc2k.toml`, add these facts:

- **Renderer:** SDL's GPU device, with the 3D on a GPU backend.
- **Display:** exclusive fullscreen, menus at 800 × 600, a 60.32 Hz display. The 3D drew at
  3840 × 2160 (`race_size`).
- **Films:** the intro films played (`mflogo.mpg`, `intro.mpg`).
- **Stages:** three loaded, in 228, 184 and 201 ms. That matches "instant loading".

Which stages, cars and controllers he played are still to be recorded.

## What it changed in the game folder

Comparing the folder with hashes taken before the run:

- **Added:** `rc2k.lock`, `rc2k.log` and `var\rc2k.toml`.
- **Updated:** three of the game's own files, `var\hst.dat`, `var\ral.dat` and `var\tmprpl`.
  rc2k_decomp reads and writes the original's save files as they are.
- Copies of those three files from before the run are in the test copy,
  `C:\Games\rc2k-test\var\`.

## Not yet checked

- Side by side with the original under dgVoodoo: the same stages, feel and frame pacing.
- Processor use against the original; rc2k_decomp's `tools/vanilla_bench.py` measures it.
- Controllers and force feedback, wide screen at the desktop resolution, network play.
- Whether the original still reads the save files rc2k_decomp wrote.

## Candidate contributions

- **Mods.** rc2k_decomp has no mod loader yet. Its wiki says modding recipes are "planned for
  later", and it documents every file format a mod layer would need. Ideas: an override folder
  over the game's files, texture and model replacement (including the `.LWO` sources that ship
  with the game), and data-driven cars and stages.
- **Native Windows testing.** Its Windows testing was mostly under Wine or Proton, and its CI
  does not run the tests. Results from real Windows 11 are useful to it.

Anything sent upstream waits for Igor's go-ahead.

[rc2k_decomp]: https://github.com/Diatosta/rc2k_decomp
