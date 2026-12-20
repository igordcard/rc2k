# Eleven reverse engineering repositories: an analysis

**Analysis performed by Claude Sonnet 5.5** (Anthropic), as of 2026-12-13. The OpenCMR2,
OpenScreamer, rc2k_decomp and Rally Championship Remaster entries were added by Claude Opus 5.5
on 2026-12-19.

## Scope and limits

This looks at [CMR2Decomp], [OpenCMR2], [MotoRacerRecomp], [GT3 Revisited], [OpenScreamer],
[Rally Championship Remaster], [rc2k_decomp], Darner, [reccmp], [rea] and [Ghidra].
OpenScreamer was read from a clone made on 2026-12-19, and OpenCMR2 and rc2k_decomp from local
checkouts as they stood that day. Rally Championship Remaster was read through GitHub's API that
day, without a clone. The others were read as they stood in local checkouts on 2026-12-13.
It comes from reading their files and git history. Nothing was built, run or tested, and
nothing was fetched to bring the checkouts up to date.
Match percentages, test results and playability are what each project reports about itself.

## Summary

| Repository | What it is | License | Commit read |
|---|---|---|---|
| [CMR2Decomp] | Matching decompilation of Colin McRae Rally 2.0 (PC) | GPL-3.0 | `a25706a`, 2026-12-08 |
| [OpenCMR2] | Native port of CMR2Decomp's game code | GPL-3.0 | `c4c2126`, 2026-12-07 |
| [MotoRacerRecomp] | Static recompilation of Moto Racer (PC, 1997) | MIT | `a08ee6e`, 2026-11-17 |
| [GT3 Revisited] | Native reimplementation of Gran Turismo 3 (PS2) | MIT | `4bdb554`, 2026-12-13 |
| [OpenScreamer] | Reimplementation of Screamer and Screamer 2 (MS-DOS) | GPL-3.0 | `96109a8`, 2026-10-23 |
| [Rally Championship Remaster] | Reimplementation of Rally Championship 2000 (PC) | PolyForm Noncommercial | `cedbaea`, 2026-11-16 |
| [rc2k_decomp] | Rust port of Rally Championship 2000 (PC) | GPL-3.0+ | `ccd544934`, 2026-11-30 |
| Darner | Runs an Xbox Series game on Windows | GPL-3.0+ | `b4d4d782`, 2026-12-13 |
| [reccmp] | Compares a recompiled binary with the original | AGPL-3.0+ | `12fa7539`, 2026-12-12 |
| [rea] | Lets AI agents drive reverse engineering tools | MIT | `0b40a5fe9d`, 2026-12-14 (+08:00) |
| [Ghidra] | The NSA's reverse engineering framework | Apache-2.0 | `89a3e1f6f0`, 2026-12-11 |

Eight are game projects and three are tools. They connect like this:

- CMR2Decomp was built from Ghidra's decompiler output and is checked with reccmp. No trace of
  rea was found in it.
- OpenCMR2 takes its game code from CMR2Decomp and keeps reccmp's function annotations in it.
  Its own checks record the original game running, with tools of its own. No use of Ghidra or
  rea was found in it.
- MotoRacerRecomp used rea, with the Hopper disassembler, for a first survey of the game, then
  relied on its own analysis code. Ghidra appears nowhere in it.
- GT3 Revisited has its own analysis scripts and documents Ghidra for research. No trace of rea
  was found in it.
- OpenScreamer was read in Ghidra, through Java scripts and a language extension of its own,
  and checks its code with the Unicorn emulator and DOSBox. No trace of rea or reccmp was found
  in it.
- Rally Championship Remaster names the original's functions Ghidra's way (`FUN_004150C9`) and
  cites a disassembly script of its own that is not in the repository. It shares no code with
  rc2k_decomp, and it targets a different build of the same game.
- rc2k_decomp was read in IDA, whose database it keeps in Git LFS. Its checks ran its own code
  inside the original program. No use of Ghidra, rea or reccmp was found in it.
- No use of Ghidra, rea or reccmp was found in Darner.
- reccmp can import a project's names and types into Ghidra, and rea can use Ghidra as one of
  its analysis engines.

## CMR2Decomp

**Goal.** C++ source that compiles back to the original executable, byte for byte.

**Method.**

1. Matt Hadden started the source tree in August 2025, with [reccmp] as the comparison tool, CI,
   and Ghidra for analysis. About 160 functions were written by 15 September 2026.
2. Pablo Caño took over on 20 September 2026. By 30 September all 3,363 functions had source.
   The README calls the project heavily AI-assisted; commit credits name Claude, Codex,
   DeepSeek and GPT models, partly working in parallel git worktrees.
3. Each function is compiled with Visual C++ 6.0 SP3, the compiler the game was built with,
   compared with the original, and adjusted until the bytes agree. The project's `CLAUDE.md`
   records which source changes produce which compiler output.
4. Tests under `tests/` run original and rebuilt machine code side by side in the Unicorn
   emulator.

**State** (from `CMR2PROGRESS/provenance.json`):

| Measure | Value |
|---|---|
| Functions with source | 3,364 |
| Byte-identical | 2,957 (88% of functions) |
| Code bytes in byte-identical functions | 58.39% |
| Similarity, ignoring register names and branch targets | 95.04% |

The project says the rebuilt game is playable for the most part, with bugs left. An SDL3 port
is a stated goal, and is carried out in its companion repository, OpenCMR2 (next section).

**Strengths.** An objective check for every function; readable, editable source; a large,
specific record of how to match MSVC6 output.

**Weaknesses.** "All functions have source" is not "all functions match": 407 do not, and by the
two percentages above they are mostly large ones. The README warns that names, types and
comments are reconstructions that may be wrong and that not every line was reviewed. The
repository publishes source derived from a commercial game, which carries more legal risk than
MotoRacerRecomp's approach (this is not legal advice).

**Was rea involved?** There is no sign of it in the tracked files or commit history, and rea
does not mention the project. Ghidra was already in use in August 2025, before rea's first
commit in April 2026. The code carried Ghidra-style names such as `FUN_…`, `iVar1` and
`local_…`, and commit messages mention things Ghidra missed. This cannot rule out that an agent
used rea on a contributor's machine during the September 2026 work: the repository does not
record how Ghidra was driven.

## OpenCMR2

**Goal.** Run Colin McRae Rally 2.0 natively on Linux, Windows, macOS and Android from the
player's own installation, with no emulator, Wine or DirectX wrapper.

**Where it fits.** With CMR2Decomp, as its port: the game code is the decompilation's, made
portable, not a reimplementation. Windows is only one of its targets, and even there the
original's DirectX is not used.

**Method.**

1. `tools/sync_upstream.py` copies CMR2Decomp's source into `game/`; the `UPSTREAM` file names
   the commit it came from. All but a handful of the decompilation's 3,369 functions keep their
   `// FUNCTION: CMR2 0x…` annotation, so each can still be compared with the original.
2. About 300 functions call Win32 or DirectX. They are rewritten in place against the port's
   own API, each marked with a `// PORT:` comment saying what changed. The rest of `game/` is
   changed only for portability or real bugs, to keep upstream syncs easy.
3. Beneath it, `src/` replaces DirectDraw, Direct3D 7, DirectSound, DirectInput, DirectPlay and
   Bink with SDL3 and code of its own. A shader reproduces Direct3D 7's fixed-function
   pipeline on Vulkan, Direct3D 12, Metal or OpenGL 3.3. Bink video gets a decoder of its own,
   and DirectPlay a UDP replacement.
4. For 64-bit targets, a generated audit sorts every raw memory access in the game code
   against the 32-bit and the 64-bit layouts: 7,228 judged safe, 56 unresolved, none a bug.

**Checks.** The port is compared with the original executable running with SilentPatch. 500
car updates on part of Finland's first stage, at five frame rates and a variable one, match
the original field by field, bit for bit. The docs say this covers that excerpt only, not the
whole game. Reaching it meant restoring MSVC6's rounding conversions, which Clang's casts
truncate. It also meant reproducing the single precision that Direct3D 7 sets on the x87,
which the first captures under Wine missed. All 16,896 entries of the startup math tables
match a dump from the original.

**State.** Version 1.9.2. The README says everything tested so far works: intro videos, menus,
stages, and network races over LAN and the internet. It lists Linux x86-64 and Windows x86-64
as matching the original physics, and Android as playable with touch controls. A 32-bit Linux
build with the original memory layout serves as the reference for the tests. 231 commits from
9 October to 7 December 2026, all but one by Pablo Caño, and 191 of them credit Claude Opus 5.5.
It holds about 139,000 lines of game code, 16,600 of platform code and 6,400 of tests. CI builds
Linux, macOS, Windows and Android packages and runs 33 test definitions. The tests that need
the game's data, such as physics parity and movies, run only where a data folder is given.
This checkout's game code is from CMR2Decomp `18b24cc`, 37 commits behind the CMR2Decomp
checkout read here.

**Strengths.**

- A playable game on many platforms, built on code that can still be checked against the
  original function by function.
- A narrow, marked boundary between the decompiled game and the port.
- CI, a frozen reference recording with its provenance, and plainly stated limits.
- Fixes of its own that sharpen the original without changing it: SilentPatch's improvements,
  wide screens and high frame rates that keep the physics.

**Weaknesses.**

- It inherits CMR2Decomp's gaps and its legal position. The decompiled game source is
  published here too (this is not legal advice).
- Physics parity is proven on one 500-update excerpt. The Windows build has only been tested
  under Wine.
- Code that kept the original's raw offsets has to be audited one access at a time on 64-bit
  targets, and 56 accesses are still unresolved.

## MotoRacerRecomp

**Goal.** Run the game natively on modern machines, not recover its source.

**Method.** A Python tool finds every function in `game.EXE` and translates each x86
instruction to C. A C++ runtime built on SDL3 stands in for the parts of Windows and DirectX
that the game uses. Hot functions have been rewritten by hand, and each rewrite can be run
against the translated version on the same input during a real race.

**State.** 261 commits by Diego Segovia between 13 October and 17 November 2026, 247 of them
crediting Claude Opus 5.5. It was logged as playable on macOS on the first day. The README now
lists macOS, Windows, Linux, the Steam Deck and the PSP, with widescreen, 4K and gamepads.

| Measure (project's own figures) | Value |
|---|---|
| Functions found and translated | 4,106 |
| Share of the code section covered | 97.1% |
| Instruction forms tested against Unicorn | 2,405, with 16 trials each and no mismatches |

**rea's part.** The notes record a survey through rea's Hopper backend. Hopper reported 9,219
functions, splitting too finely and reading data as code, so the author wrote their own
function finder.

**Strengths.** Fast route to a playable game on many platforms; testing aimed at the riskiest
parts; thorough notes, including `docs/decomp/`, which would help a later decompilation; nothing
derived from the game is published, since each player builds it from their own copy.

**Weaknesses.**

- The result is mostly machine-generated C, which is hard to read or change.
- Only one exact build of the game, GOG's, is accepted.
- The only CI workflow publishes the website, so tests are run by hand.
- On desktop, the translator ignores the x87 precision setting and always uses double
  precision. The author lists this as a known gap. CMR2Decomp found that its own game ran at
  single precision once Direct3D started, so small physics differences are possible here. The
  PSP build does use single precision, and the author reports it plays the same.
- Parts of `docs/README.md` are out of date: it still lists Windows and Linux as not done.

## GT3 Revisited

**Goal.** A native C++ version of the Gran Turismo 3 A-Spec engine for Windows, macOS, Linux,
Android, iOS, Meta Quest and PC VR. It reads everything else from the player's own disc image.
The project describes itself as neither an emulator nor a recompilation.

**Method.**

1. Study the program with its own scripts (`tools/re/`), optionally in Ghidra.
2. Write down file formats and behaviour under `docs/`, with the original's addresses.
3. Implement from those descriptions. Physics, AI and race rules are ported routine by routine,
   with the PS2's single-precision rounding reproduced in software.
4. Compare. A harness runs single original functions, taken from the user's disc, in its own
   small R5900 (PS2 CPU) interpreter and compares their results with the new code.

Contribution rules forbid committing any original code, disassembly or decompiler output, and a
script checks a checkout against the disc for it.

**State.** Version 0.9.6; the README says the whole game is playable, and lists the differences
from the original. This checkout has 438 commits from 18 October to 13 December 2026, and 366
of them credit Claude Opus 5.5. The history begins with an import of about 119,000 lines, so
the earlier work cannot be seen. It now holds about 214,000 lines under `src/` and 66,000 under
`tests/`, with about 1,400 tests defined. CI builds desktop, Android and iOS and runs the unit
tests that need no disc; the disc tests and the harness are run by hand.

**Strengths.** Behaviour is checked against the original's own routines; the widest feature
set of the game projects here (online racing, VR, mods, save import and export); detailed
format and behaviour documents; no game code or data in the repository.

**Weaknesses and cautions.**

- There is no byte-level check, so fidelity is only as good as the tests and specifications.
  Some presentation details are measured from captures or approximated.
- The rules say to implement from written descriptions, while the README says the simulation is
  ported routine by routine in the original order. The repository does not show how separate
  those two steps were, so how independent the code is of the original cannot be judged here.
- Its size makes it a large thing to learn from.

## OpenScreamer

**Goal.** Make two MS-DOS racing games, *Screamer* (1995) and *Screamer 2* (1996), playable on
Linux and Windows from the player's own copies, and on the MiSTer FPGA as a hybrid core. The
project calls itself a reimplementation "written by reading the original programs".

**Where it fits.** With GT3 Revisited: the renderer, sound mixer, save formats and the
platform layer are new. The game logic is ported routine by routine and checked against the
original. It stays closer to the original's code than GT3 Revisited does (see the cautions).

**Method.**

1. Unpack each game's program (Watcom C, a DOS/4GW executable in LE format) into a flat image
   with a tool of its own, because Ghidra has no LE loader. Then decompile it in Ghidra 12.1.2,
   with a Watcom calling convention the project adds. Screamer's whole game-logic range was
   read. The 3D engine and drivers were not, because the port replaces them.
2. Record file formats, and where each rule of the game sits in the original, in
   `docs/NOTES.md` and `docs/NOTES2.md`: about 5,200 lines, with addresses, proofs and dead
   ends.
3. Screamer's logic was ported "line for line where the decompiler output was complete", into
   code with names of its own.
4. Screamer 2 went through two stages. First a converter, `tools/s2c.py`, turned Ghidra's output
   for 464 routines (about 29,500 lines) into C, which ran in the port on the original's memory
   layout. Then every routine was written again by hand, from the notes and the machine code's
   order of arithmetic, so that the published code would need neither the game's program nor
   the converted file. Each rewrite had to give the same results to the last bit as the
   converted routine. The check compares every car's whole record on every frame of ten fixed
   races, byte for byte. The converted file is kept out of git and survives only as a
   developer's reference build.
5. Two checks compare the converted code with the original. `tools/s2emu.py` runs the
   original's race frame in the Unicorn emulator and compares the car's record frame by frame.
   `tools/s2dos.py` drives the original in DOSBox, reads its memory every frame, and gives the
   port the same inputs. The notes report the player's car matching the original "to the unit"
   on one track.

**State.** Version 0.6.0b, a beta. The README says Screamer is complete. For Screamer 2 it says
two players, network play and the 65,000-colour versions are missing. There are 57 commits by
one author, from 11 to 23 October 2026, and 56 of them credit Claude Opus 5.5. The project's
rules say its author writes no code, and judges look and feel against the original. The
history begins with an import of about 21,700 lines. The notes date the work from 7 October:
DeepSeek on the first day, Claude from the next. They also record one history rewrite, made
with the author's agreement, that removed the converted file from four unpushed commits. The
port is about 29,000 lines of C, besides the libraries it includes. There is no CI and no test
suite: checks are environment switches, headless screenshots and trace scripts, run by hand.
The Windows build has only been tried under Wine.

**Strengths.**

- Checks against the original's own machine code and against the original running in DOSBox.
- x87 floating-point arithmetic reproduced to the bit, including the order of operations and
  the precision the game's runtime sets.
- Notes that record each routine's address, what it does and how it was checked.
- No game code or data in the repository.
- A racing game from a few years before Rally Championship.

**Weaknesses and cautions.**

- There is no byte-level check. The hand-written Screamer 2 routines are compared with the
  converted ones, and those with the original. Each link covers only what the test races
  reach, and the notes name a routine the races never reached.
- The trace scripts behind the bit-exact claims live in an ignored scratch folder. A fresh
  checkout cannot rerun them.
- Screamer 2's hand-written code keeps the original's addresses as function names
  (`FUN_00019aaa`), its memory offsets and its order of arithmetic. In substance it is a
  hand-made, non-matching decompilation of those routines, written without the decompiler's
  text but not clean-room. The notes give legal conformity as the reason for the rewrite.
  Whether that reason holds is a legal question (this is not legal advice).
- It is young: twelve days of visible history and a single author.

## Rally Championship Remaster

**Goal.** A playable reimplementation of Rally Championship 2000 (Mobil 1 Rally Championship)
for Windows, Linux and Linux handhelds. It keeps the original's handling, physics, damage and
race rules "as faithful as measurement allows", and its quirks.

**Where it fits.** With GT3 Revisited and OpenScreamer, as a reimplementation. It calls itself
"evidence-led reverse-engineering", not a byte-matching decompilation. It is the second
project for rc2k's game, after rc2k_decomp, and works independently of it.

**Method.**

1. The original's logic is reconstructed from its disassembly, read "instruction by
   instruction" with a script of its own (`tools/ralimg.py`, not in the repository), and from
   captures of the running game. Its comments cite Ghidra's names, such as `FUN_004206D8`.
2. DirectDraw, DirectSound and DirectInput are replaced by SDL2, OpenGL or OpenGL ES 2, and
   miniaudio. The file-format parsers are written again as standalone C tools for `.ro3`,
   `.bun`, `.sq`, `cdat`, `localdat`, `.lwo` and `.pcx`.
3. **It reads the player's own `RAL.EXE` at run time.** Numbers such as the cars' handling
   records and physics constants are read from it, "never transcribed into a checked-in
   array". Some menu screens go further: the original's straight-line drawing code is *run*
   over a copy of the image's data. A debug build runs it in a small x86 interpreter,
   `x86vm.c`. The shipped build links only the data store and the hooks the port answers
   natively.
4. Ported code is compared with the interpreted original on "gates", and with captures of the
   running game. One comment records 99.89% agreement with a capture on one axis when the x87's
   rounding is reproduced, against 50.50% with a plain C cast.

**State.** Version 1.1.0, published on 16 November 2026 as a single commit, so the work's
history cannot be seen. A fork, Noneawe/rally-championship-remaster, adds nine commits from 22
to 23 November: an Android build, touch controls and a wider HUD. About 3.3 MB of C in 172
files, beside miniaudio and stb_image. Its README marks Windows 10/11 as tested and playing
well, and one Anbernic handheld as tested at about 48 frames a second. Other rows are untested.
Screens wider than 4:3 get black bars. No tests or CI were found in the repository.

**Strengths.**

- A playable game from a modest code base.
- Format tools that can be used on their own.
- Nothing of the game in the repository: the numbers and drawing code it needs come from the
  player's copy at run time.

**Weaknesses and cautions.**

- **It targets a different build of `RAL.EXE` than ours.** Its addresses `0x4150C9` and
  `0x4028FF` fall mid-instruction in our 5.30 copy. Since it reads the exe at run time, it may
  not work with our copy at all. That was not tested here.
- Its licence, PolyForm Noncommercial 1.0.0, is not an open-source licence. Its code cannot be
  combined into a GPL project such as rc2k_decomp.
- The gates and the disassembly script are not published, and the history is one commit, so
  neither its checks nor how it was made can be reviewed.
- Some behaviour is changed on purpose ("PATCHED here, by the user's decision", as one comment
  puts it). Only some of those changes can be switched back to the original's
  (`RALLY_FAITHFUL_CULL`, for example).

## rc2k_decomp

**Goal.** Make Rally Championship 2000 (Magnetic Fields, 1999; `RAL.EXE` version 5.30) a
program of its own that runs on current systems from the player's copy. Menus, physics, stages,
replays and save files stay as they were, and the original's bugs are fixed. It is the game rc2k
is about, and the build it was ported from is the one in our copy (see
[ral-exe.md](ral-exe.md)).

**Where it fits.** In a bucket of its own: a port made function by function, each function
checked *inside the running original*, which then became a standalone program. Unlike
CMR2Decomp it never compiled back to the original's bytes. Unlike OpenScreamer it had no
machine translation to compare against: the original program itself was the reference while
the port was built. The result is a Rust program that runs none of the original's code.

**Method.** Its wiki's project history describes four stages:

1. **Inside the game.** The first commit, on 30 September 2026, is a DLL built with the
   `detour` crate and loaded into `RAL.EXE`. Functions were read in IDA, from those that call
   nothing upwards. Each was rewritten in Rust and put in place of the original. Each could be
   switched between the two while the game ran, or run in a comparing mode: both ran on the same
   inputs, the original's result was used, and any difference in results or memory written was
   logged. Each function also had a test feeding both versions made-up inputs. The original's
   bugs were kept so the two would agree. The stage ended when all of about 2,400 reached
   functions were ported and whole sessions made no call into original code.
2. **Standalone.** Windows and DirectX were not ported one to one but replaced: SDL3, a
   software rasteriser, film decoders (from FFmpeg at first, now its own in Rust), and a file
   in place of the registry. Then the hooking, the comparing mode and the original's data image
   were removed. The image's tables became Rust source.
3. **Typed Rust.** Variables at fixed addresses became fields of typed stores. Addresses kept
   in data became handles. The x87 arithmetic became plain Rust that rounds as the original
   did. Windows calls became the standard library and SDL. That made 64-bit, Linux and macOS
   builds possible. The original's bugs were fixed here.
4. **Speed, ports and improvements.** GPU renderers (SDL's GPU device, OpenGL, OpenGL ES),
   wide screens, anti-aliasing, frame rates above 100, controllers and touch, network play
   over its own protocol or Steam, and the ports.

**Checks.** While the original was still there, each function was compared with it in tests
and in play. Since then, the results the original's arithmetic gave are kept as recorded vectors
(`data/vectors/`) and frozen hashes. Old replays, which store the cars' state every second,
show any drift in the physics. "Held races" are repeatable races compared step by step between
two builds, and screenshots are compared too. Each change has to leave all of these identical.

**State.**

- **History:** 1,430 commits by one author from 30 September to 30 November 2026, 166 of them
  crediting Claude models. Stable and experimental releases are published from CI.
- **Size:** about 441,000 lines of Rust in five crates. The game crate holds 270,000;
  `rc2k_core` holds 133,000 lines of pure game rules with no `unsafe`. There are 2,371 tests.
- **Platforms:** Windows (64 and 32 bits), Linux, macOS, Steam Deck, an Anbernic handheld,
  Android, iOS, and an experimental web build. CI builds them all except 32-bit Windows; it
  does not run the tests.
- **What works,** by its README: the whole game, including split screen, replays, the intro
  films and the installer, plus network play between copies of the port.
- **Fixes:** 108 entries in `wiki/Fixed-bugs.md`.
- **Speed:** on a desktop, holding the frame rate on the GPU renderer, it used between a
  seventh (Linux) and a third (Windows under Proton) of the original's processor time.

**Strengths.**

- Every reached function was checked against the original program itself, in place, before
  the port stood alone.
- A complete, playable game on more platforms than any other project here.
- Editable, typed source for both the game's logic and its drawing.
- A 94-page wiki covering every file format, the modules and how a frame is drawn.
- A strict regime of identical replays, held races and screenshots for every change.

**Weaknesses and cautions.**

- There is no byte-level check, and since the hooks were removed the original is no longer in
  the loop. Fidelity now rests on frozen vectors, replays and held races recorded earlier.
- It keeps a 76.6 MB IDA database of `RAL.EXE` in Git LFS (`ida_db/`). That database carries
  the original program's disassembly and bytes, so the repository effectively publishes the
  game's code. Its README also says the original's built-in tables, menu definitions,
  constants and texts sit in the source, outside the project's licence. Both are real legal
  exposure (this is not legal advice).
- One author, about two months of work, and most Windows testing done under Wine or Proton.
- Its network protocol is its own, so it cannot play against the original program.

## Darner

**What it is.** A compatibility layer, written in Rust, that runs an Xbox Series game on
Windows from files the user supplies. It is neither a decompilation nor a recompilation: the
game's logic runs from its own x86-64 executable, with hooks and patches placed in it, while
Darner stands in for the console's system services and translates its graphics calls and
shaders to the PC's. It is hosted on a Forgejo server, `git.gtahub.st/TrustNo1/Darner`,
deliberately not linked here.

**What the code does.** About two thirds is graphics: translating the console's graphics calls
and shaders, upscaling, and the in-game menu. Much of the rest stands in for system services
such as controller input, storage, audio, memory and saves. A small share, roughly a
twentieth, changes the game itself: crowd and traffic density, mouse and keyboard driving,
camera and map control, button prompts, a weather fix and graphics settings. None of it
rewrites the game's missions, physics or AI.

**Which game.** The repository avoids naming it. Its store documentation lists a "Vintage Vice
City Pack" and an "Ultimate Edition Upgrade", which together with the host's name point to
Grand Theft Auto VI. That is an inference.

**Lineage.** It builds on other people's work, credited in its `NOTICE.md`: a base called
`larp`, a successor of it, several related forks, and an earlier Darner.

**State.** 1,160 commits (920 without merges) from 151 author names, dated 5 to 13 December
2026, on top of an initial import. About 359,000 lines of Rust and about 1,900 tests. There is
no CI: tests, reviews and hardware measurements are run by hand. Its rules for AI agents are
strict and worth reading: a new test must fail without the fix, performance claims need before
and after numbers, and regressions are reverted first.

**Legal concerns.** These set it apart from the other projects (this is not legal advice).

- The repository holds no game files and says users need their own copy. It needs that game
  unpacked, and does not say how a purchased console copy becomes such files, which would
  normally mean getting around the console's copy protection.
- Recent work adds an "offline Store" that unlocks paid add-ons locally, with checkout and
  payment disabled, and a setting that declares add-ons as owned. Giving access to paid content
  without payment is very hard to defend as interoperability or preservation.

## How the eight game projects compare

| | CMR2Decomp | OpenCMR2 | MotoRacerRecomp | GT3 Revisited | OpenScreamer | RC Remaster | rc2k_decomp | Darner |
|---|---|---|---|---|---|---|---|---|
| Original | PC, x86 | PC, x86 | PC, x86 | PS2, MIPS | MS-DOS, x86 | PC, x86 | PC, x86 | Xbox Series, x86-64 |
| Approach | Matching decompilation | Decompilation, ported | Translation to C | Reimplementation | Reimplementation | Reimplementation | Function-by-function port, checked in the original | Compatibility layer |
| Game source to work with | Yes | Yes (CMR2Decomp's) | Only rewritten parts | Yes (new) | Yes (rewritten) | Yes (new) | Yes (Rust) | No |
| Checked by | Bytes, side-by-side tests | Recorded original runs | Translator and race checks | Tests, original routines | Traces, emulator, DOSBox | Unpublished gates, captures | In-game comparisons, then replays and held races | Tests, hardware runs |
| History read | Aug 2025 to Dec 2026 | Oct to Dec 2026 | Oct to Nov 2026 | Oct to Dec 2026 | Oct 2026 | Nov 2026 (one commit) | Sep to Nov 2026 | Dec 2026 |
| Platforms | Windows (Wine) | Four | Five | Seven | Linux, Windows, MiSTer | Windows, Linux, handhelds | Eight | Windows, Linux via Proton |
| What is published | Decompiled source | Decompiled source, port | Translator, runtime | New engine | New port | New port | New port, IDA database | The layer only |

## reccmp

**What it is.** A set of Python tools that tells a decompilation how close it is. Source code
carries comments giving each function's address in the original
(`// FUNCTION: LEGO1 0x100b12c0`); reccmp reads the rebuilt binary and its debug file (PDB),
pairs the functions, and compares their assembly. It also checks global data, virtual tables,
stack layouts and exports, produces HTML and JSON reports, and can import results into Ghidra
12.0 or newer. It grew out of the LEGO Island decompilation.

**State.** About 1,700 commits from 49 author names since April 2023, about 240 of them in the
last year. It is at version 0.1.11 in development, and its newest commit extends its own PDB
reader.

**What "match" means.** Besides identical code, reccmp recognizes an "effective match", where
two functions differ only in instruction order or register choice. That is useful while
working, but it is not the same as identical bytes. CMR2Decomp treats its own byte audit as
the authoritative figure, and notes that reccmp sometimes scores identical functions below
100%. It pins a version of reccmp that is 78 commits behind the one read here.

**Limits.** It supports 32-bit x86 built with old versions of Microsoft Visual C++; support for
newer versions is in progress, and other compilers and processors are not supported. It would
suit a decompilation of Moto Racer (built with Visual C++ 4.2), but not of the PS2's Gran
Turismo 3, the Watcom-built Screamer games, or Rally Championship 2000, whose program shows no
Visual C++ runtime and much assembly. Its AGPL license is stricter than the others here, so
read it before changing or building on the tool.

## rea

**What it is.** A TypeScript MCP server and command-line tool, version 7.0.0 in this checkout,
that lets an AI agent inspect programs: native binaries, JavaScript and Electron apps, .NET
assemblies, websites and many file formats. For native code it drives Hopper, Ghidra, IDA or
Kuna, and returns results with their evidence and limits.

**State.** Very active. It began in April 2026 as an MCP server for Hopper alone; Ghidra
support arrived in July 2026. This checkout has about 14,500 commits. A 7.1.0 release tag
also exists, outside the checked-out branch.

**Relevance to game work.** It helps with the reading stage: listing functions, decompiling,
following references. It does not do matching or recompilation, and neither game project
depends on it. For Windows users, note that its Ghidra backend on Windows is marked
experimental and read-only. It accepts Ghidra 12.x from 12.2 up, and is verified with 12.2 and
JDK 25.

## Ghidra

**What it is.** A full disassembler and decompiler with a graphical interface, a command-line
mode (`analyzeHeadless`) and scripting in Java or Python (PyGhidra). It comes from the NSA's
Research Directorate and has public history from 2019.

**State.** This checkout is development version 12.3; the newest release tag in it is 12.2. In
the year before this analysis it had about 3,300 commits from about 170 authors. No MCP or AI
agent integration was found in the source tree, which is the gap tools such as rea fill.

**Relevance to game work.**

- Function ID recognizes known library functions. Its databases, fetched at build time, cover
  Visual Studio 2012 to 2019 and "older" versions. It may help separate compiler library code
  from game code in 1990s executables; this was not tested.
- Version Tracking and BSim compare binaries, which helps when a game has several builds.
- Its decompiler output is a starting point, not source: CMR2Decomp's history shows it
  dropping statements and folding constants that had to be restored by hand. OpenScreamer's
  notes add floating-point results dropped, statements printed out of order, and float
  arguments passed on the stack left out.
- Not every project uses it: rc2k_decomp, the most complete port here, was read in IDA.
- Use an official release for work. The README warns that some versions have known security
  vulnerabilities, so check its security advisories when choosing one.

## What this suggests for rc2k

rc2k's target is now known: Rally Championship 2000, from our own copy of `RAL.EXE` 5.30.
The goal is to play it on current hardware, with fewer glitches, better performance and room
for mods, from source we can edit.

1. **Build on rc2k_decomp rather than start another port.** It already is the editable,
   portable source of this exact build, with the original as its reference while it was made.
   Rally Championship Remaster is a reference only: it targets another build, and its
   non-commercial licence keeps its code out of a GPL project. rc2k becomes the place for our
   notes and evaluation. Fixes and mod features go upstream to
   rc2k_decomp as pull requests.
2. **Evaluate it on our copy before relying on it.** Build it, run its tests (its CI does not),
   and play it next to the original under dgVoodoo, on a copy of the game folder. Write down
   the glitches, the speed and what mods would need.
3. **Keep its checks the bar for our changes.** Replays, held races and screenshots must stay
   identical unless a change is meant to alter them, and then behind a switch.
4. **The general lessons still hold.** Study the target executable early: ours is largely
   assembly, so reccmp does not apply and a matching decompilation has nothing to match. Build
   the automatic check before writing much code, as every project here did. Use Ghidra or IDA
   as the base, checking function boundaries against your own evidence.
5. **Keep game files and anything generated from them out of git.** That includes
   rc2k_decomp's IDA database, which we keep locally for study and never republish.
   OpenScreamer had to rewrite unpushed history to remove a file converted from the game's
   program. And stay clear of anything that unlocks paid content or depends on defeating copy
   protection.

[CMR2Decomp]: https://github.com/pablocpas/CMR2Decomp
[OpenCMR2]: https://github.com/pablocpas/OpenCMR2
[MotoRacerRecomp]: https://github.com/segovia-no/MotoRacerRecomp
[GT3 Revisited]: https://github.com/matt-pulsipher/GT3-revisited
[OpenScreamer]: https://github.com/ItsDanik/openscreamer
[Rally Championship Remaster]: https://github.com/novocast/rally-championship-remaster
[rc2k_decomp]: https://github.com/Diatosta/rc2k_decomp
[reccmp]: https://github.com/isledecomp/reccmp
[rea]: https://github.com/morluto/rea
[Ghidra]: https://github.com/NationalSecurityAgency/ghidra
