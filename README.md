# rc2k

Notes and evaluation for running *Rally Championship 2000* (Magnetic Fields, 1999; also sold as
*Mobil 1 Rally Championship*) on current hardware, from copies of the game we own.

The aim is to play it with fewer glitches, better performance and room for mods, from source we
can edit. That source already exists: [rc2k_decomp], a GPL-3.0 Rust port of the whole game,
ported function by function from the same `RAL.EXE` 5.30 build as our copy. So this repository
does not hold a port. It holds what we learn, and fixes and mod features go upstream to
rc2k_decomp as pull requests.

## What is here

| | |
|---|---|
| [docs/ral-exe.md](docs/ral-exe.md) | The facts of the `RAL.EXE` we work from: version, hashes, sections, interfaces, files, and how it matches rc2k_decomp. |
| [docs/rc2k_decomp-evaluation.md](docs/rc2k_decomp-evaluation.md) | How rc2k_decomp built, tested and played on our copy, and what to contribute. |
| [docs/repo-analysis-2026-12-13.md](docs/repo-analysis-2026-12-13.md) | An analysis of eleven reverse-engineering repositories, rc2k_decomp and the other Rally Championship project among them, and what they suggest for this work. |

## The legal rule

Never commit the game's files, its program (`RAL.EXE`), rc2k_decomp's IDA database, or
anything made from them: unpacked files, disassembly, decompiler output, memory dumps.
Everything here is our own writing about the game. The game itself comes from each player's
own copy.

*Rally Championship 2000* and its data belong to their owners. This project is not affiliated
with or endorsed by its developers or publishers. "Mobil 1" is a trademark of its owner, used
only to name the game.

[rc2k_decomp]: https://github.com/Diatosta/rc2k_decomp
