# RAL.EXE: the copy we work from

**Recorded by Claude Opus 5.5** (Anthropic) on 2026-12-19, from reading the file. The game
was not run.

## The copy

The copy is a portable installation by The Collection Chamber, at
`C:\Games\Collection Chamber\Mobil 1 Rally Championship`. It runs through dgVoodoo 2.78
(DirectX wrapped onto modern APIs) with the game's own files beside it. Its notes say the game
was "patched to v530 with the NoCD hack applied". The retail CD is to be compared with it when
it turns up. Until then, this exe is a patched file, not a clean reference.

| | |
|---|---|
| Version string | `$VER: Rally 5.30 (4.8.2000)` |
| Size | 5,694,976 bytes |
| MD5 | `4a709a8bf35c029e70d64c59936c2521` |
| SHA-256 | `c7d3594083829697e0c5c984ced3a66948dc5908076035714e7bbe54e8ed320f` |
| Linked | 2000-08-04 17:52 UTC, the same day as the version string |
| Format | PE32, i386, Windows GUI, image base `0x400000`, entry point at the start of `.text` |

## Sections

| Section | Virtual size | Raw size | What it holds |
|---|---|---|---|
| `.text` | 0xD6CD4 | 0xD6E00 | Code |
| `GURUS` | 0x1F8B | 0x2000 | Code: the game's error stubs, which set an error code and jump to its "Rally: Guru Meditation" handler |
| `.rdata` | 0x51D8 | 0x5200 | Read-only data |
| `.data` | 0x5AC5B0 | 0x45E200 | 4.5 MB of tables and state, mostly initialised |
| `.idata` | 0xCDC | 0xE00 | Imports |
| `STACK` | 0x4000 | 0x4000 | Stack reserve |
| `.rsrc` | 0x97C | 0xA00 | Resources |
| `.reloc` | 0x2C734 | 0x2C800 | Relocations |

41 jumps in `.text` lead into `GURUS`, and 322 lead back. That looks like a hot patch, but it
is not one: [rc2k_decomp] lists `.text` and `GURUS` as the program's two code sections. It
also places the game's own error chunks inside `GURUS`, such as "initialisation failed - no
best line" at `0x4D917B`.

## How it was made

There is no Rich header, the linker version reads 2.60, and no C runtime is linked: no CRT
strings and no CRT imports. Only 16 of about 5,100 returns sit in a standard
`push ebp; mov ebp, esp` frame. The entry point is a bare run of `call`s, and x87 code is
dense. rc2k_decomp describes the original as written in C and assembly, and this evidence
points to a large share of assembly.

A byte-matching decompilation would therefore have no compiler output to match, and reccmp,
which works with Visual C++ builds, does not apply.

## What it talks to

DirectX 5 era interfaces, found by their GUIDs and imports:

- **Graphics:** DirectDraw (`DirectDrawCreate`, `IDirectDraw2`) and Direct3D (`IDirect3D2`),
  hardware device only. The log strings say "Cannot find d3d hal".
- **Sound:** DirectSound with 3D buffers and listener, Aureal A3D (registry key), and MCI for
  CD audio.
- **Input:** DirectInput (`IDirectInputDevice2A`) with force feedback (`IDirectInputEffect`).
- **Network:** DirectPlay and its lobby, through COM (`DPLAYX.dll`, no named imports).
- **Windows:** KERNEL32, USER32 (including DDE), ADVAPI32 (registry
  `SOFTWARE\Magnetic Fields\RC99`), WINMM, GDI32 and ole32.

Command-line switches found in its strings include `forcedx5`, `forceno3dcard`, `force3dtrans`,
`force3dalpha`, `force3dshadow`, `force3dfogging`, `noforcefeedback`, `nonetwork` and
`nocdaudio`.

## The game's files

The `Files` folder holds 609 MB:

- **Models:** 317 LightWave `.LWO` files (IFF `FORM LWOB`) next to 361 compiled `.RO3` files.
  The source models ship with the game.
- **Pictures:** about 1,200 `.PCX` files and 380 `.PNG` files.
- **Stages:** 48 level folders, each with `LOCALDAT` and `.SQ` files (header `SQSL`), and 36
  maps.
- **Sound:** about 450 `.WAV` files, including the music and 322 speech files.
- **Films:** MPG and AVI files.

## Matching it with rc2k_decomp

rc2k_decomp was ported from this same build. Its source of 25 October 2026 writes 355
addresses that fall in `.text`. In this exe, 353 of them (99%) sit right after a return, a jump
or padding, that is, at a function boundary. For random addresses the same test gives 2%.

The other project for this game, novocast/rally-championship-remaster, targets a different
build: its addresses `0x4150C9` and `0x4028FF` fall mid-instruction here.

## To do when the retail CD turns up

Install it, apply the official 5.30 update, hash the result and compare it with this file. The
difference should be the no-CD change alone. Nothing from either file goes into git.

[rc2k_decomp]: https://github.com/Diatosta/rc2k_decomp
