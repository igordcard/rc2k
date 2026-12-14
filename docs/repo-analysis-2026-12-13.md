# Seven reverse engineering repositories: an analysis

**Analysis performed by Claude Sonnet 5.5** (Anthropic), as of 2026-12-13.

## Scope and limits

This looks at [CMR2Decomp], [MotoRacerRecomp], [GT3 Revisited], Darner, [reccmp], [rea] and
[Ghidra] as they stood in local checkouts on that date. It comes from reading their files and git history.
Nothing was built, run or tested, and nothing was fetched to bring the checkouts up to date.
Match percentages, test results and playability are what each project reports about itself.

## Summary

| Repository | What it is | License | Commit read |
|---|---|---|---|
| [CMR2Decomp] | Matching decompilation of Colin McRae Rally 2.0 (PC) | GPL-3.0 | `a25706a`, 2026-12-08 |
| [MotoRacerRecomp] | Static recompilation of Moto Racer (PC, 1997) | MIT | `a08ee6e`, 2026-11-17 |
| [GT3 Revisited] | Native reimplementation of Gran Turismo 3 (PS2) | MIT | `4bdb554`, 2026-12-13 |
| Darner | Runs an Xbox Series game on Windows | GPL-3.0+ | `b4d4d782`, 2026-12-13 |
| [reccmp] | Compares a recompiled binary with the original | AGPL-3.0+ | `12fa7539`, 2026-12-12 |
| [rea] | Lets AI agents drive reverse engineering tools | MIT | `0b40a5fe9d`, 2026-12-14 (+08:00) |
| [Ghidra] | The NSA's reverse engineering framework | Apache-2.0 | `89a3e1f6f0`, 2026-12-11 |

Four are game projects and three are tools. They connect like this:

- CMR2Decomp was built from Ghidra's decompiler output and is checked with reccmp. No trace of
  rea was found in it.
- MotoRacerRecomp used rea, with the Hopper disassembler, for a first survey of the game, then
  relied on its own analysis code. Ghidra appears nowhere in it.
- GT3 Revisited has its own analysis scripts and documents Ghidra for research. No trace of rea
  was found in it.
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
is a stated goal; its companion repository, OpenCMR2, was not analyzed here.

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

**Strengths.** Behaviour is checked against the original's own routines; by far the widest
feature set of the three (online racing, VR, mods, save import and export); detailed format and
behaviour documents; no game code or data in the repository.

**Weaknesses and cautions.**

- There is no byte-level check, so fidelity is only as good as the tests and specifications.
  Some presentation details are measured from captures or approximated.
- The rules say to implement from written descriptions, while the README says the simulation is
  ported routine by routine in the original order. The repository does not show how separate
  those two steps were, so how independent the code is of the original cannot be judged here.
- Its size makes it a large thing to learn from.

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

## How the four game projects compare

| | CMR2Decomp | MotoRacerRecomp | GT3 Revisited | Darner |
|---|---|---|---|---|
| Original | PC, x86 | PC, x86 | PS2, MIPS | Xbox Series, x86-64 |
| Approach | Matching decompilation | Translation to C | Reimplementation | Compatibility layer |
| Game source to work with | Yes | Only rewritten parts | Yes (new) | No |
| Checked by | Bytes, side-by-side tests | Translator and race checks | Tests, original routines | Tests, hardware runs |
| History read | Aug 2025 to Dec 2026 | Oct to Nov 2026 | Oct to Dec 2026 | Dec 2026 |
| Platforms | Windows (Wine) | Five | Seven | Windows, Linux via Proton |
| What is published | Decompiled source | Translator, runtime | New engine | The layer only |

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
Turismo 3. Its AGPL license is stricter than the others here, so read it before changing or
building on the tool.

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
  dropping statements and folding constants that had to be restored by hand.
- Use an official release for work. The README warns that some versions have known security
  vulnerabilities, so check its security advisories when choosing one.

## What this suggests for rc2k

No target game or goal for rc2k has been stated, so these are conditional.

1. **Decide what success means first.** For a quick route to running on modern systems, follow
   MotoRacerRecomp. For the original's source, follow CMR2Decomp. For a modern engine with new
   features, follow GT3 Revisited. Starting with a recompilation and replacing functions with
   readable code over time is a middle way.
2. **Study the target executable early:** its platform and compiler, whether it is protected or
   self-modifying, and which exact build to support. This decides which tools apply: reccmp
   only helps with 32-bit Visual C++ programs.
3. **Build the automatic check before writing much code.** CMR2, Moto Racer and GT3 all compare
   against the original, which is what makes agent-written code trustworthy.
4. **Use Ghidra as the base,** with rea as an optional front end for agents. Check its function
   boundaries against your own evidence.
5. **Keep game files and anything generated from them out of git.** And stay clear of anything
   that unlocks paid content or depends on defeating copy protection.

[CMR2Decomp]: https://github.com/pablocpas/CMR2Decomp
[MotoRacerRecomp]: https://github.com/segovia-no/MotoRacerRecomp
[GT3 Revisited]: https://github.com/matt-pulsipher/GT3-revisited
[reccmp]: https://github.com/isledecomp/reccmp
[rea]: https://github.com/morluto/rea
[Ghidra]: https://github.com/NationalSecurityAgency/ghidra
