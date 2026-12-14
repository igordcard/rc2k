# Four reverse engineering repositories: an analysis

**Analysis performed by Claude Sonnet 5.5** (Anthropic), as of 2026-12-13.

## Scope and limits

This looks at [CMR2Decomp], [MotoRacerRecomp], [rea] and [Ghidra] as they stood in local
checkouts on that date. It comes from reading their files and git history. Nothing was built,
run or tested, and nothing was fetched to bring the checkouts up to date. Match percentages,
test results and playability are what each project reports about itself.

## Summary

| Repository | What it is | License | Commit read |
|---|---|---|---|
| [CMR2Decomp] | Matching decompilation of Colin McRae Rally 2.0 (PC) | GPL-3.0 | `a25706a`, 2026-12-08 |
| [MotoRacerRecomp] | Static recompilation of Moto Racer (PC, 1997) | MIT | `a08ee6e`, 2026-11-17 |
| [rea] | Lets AI agents drive reverse engineering tools | MIT | `0b40a5fe9d`, 2026-12-14 (+08:00) |
| [Ghidra] | The NSA's reverse engineering framework | Apache-2.0 | `89a3e1f6f0`, 2026-12-11 |

Two are game projects and two are tools. They connect like this:

- CMR2Decomp was built from Ghidra's decompiler output. No trace of rea was found in it.
- MotoRacerRecomp used rea, with the Hopper disassembler, for a first survey of the game, then
  relied on its own analysis code. Ghidra appears nowhere in it.
- rea can use Ghidra as one of its analysis engines.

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

## How the two game projects compare

| | CMR2Decomp | MotoRacerRecomp |
|---|---|---|
| Approach | Rewrite in C++ until the compiler reproduces the original | Translate x86 to C automatically |
| Source you can work with | Yes | Only the hand-rewritten parts |
| Measure of correctness | Byte comparison, then side-by-side tests | Translator tests, in-race checks, scripted runs |
| History | August 2025 to December 2026 | October to November 2026 |
| Platforms | Windows executable (runs under Wine) | Five, listed above |
| What is published | Decompiled source | Translator and runtime only |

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

1. **Decide what success means first.** For a game that runs well on modern systems, follow
   MotoRacerRecomp. For source you can understand and change, follow CMR2Decomp. Starting with a
   recompilation and replacing functions with readable code over time is a middle way.
2. **Study the target executable early:** which compiler built it, whether it is protected or
   self-modifying, and which exact build to support. Both projects pin one SHA-256.
3. **Build the automatic check before writing much code.** Both projects depend on comparing
   against the original, which is what makes agent-written code trustworthy.
4. **Use Ghidra as the base,** with rea as an optional front end for agents. Check its function
   boundaries against your own evidence.
5. **Keep game files and anything generated from them out of git.**

[CMR2Decomp]: https://github.com/pablocpas/CMR2Decomp
[MotoRacerRecomp]: https://github.com/segovia-no/MotoRacerRecomp
[rea]: https://github.com/morluto/rea
[Ghidra]: https://github.com/NationalSecurityAgency/ghidra
[reccmp]: https://github.com/isledecomp/reccmp
