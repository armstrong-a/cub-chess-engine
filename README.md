# Cub

A free UCI chess engine for 64-bit Windows, in the style of Leela Chess Zero.

**[Download the latest version](../../releases/latest)**

This page offers the program only. The source code is not public.

## The download

One file, `cub-1.0-avx2.exe`. The neural network is inside it, so no other file is needed.

It needs a processor with AVX2 (most computers since about 2015). It does not need a graphics card.

Unpack the folder, then add the `.exe` as a UCI engine in a chess program such as Arena, Cute Chess or Banksia.

## Options

| Option | Meaning |
|---|---|
| `Searchless` | Play the network's move at once, without any search (default off) |
| `TacticalCheck` | A short alpha-beta check of the chosen move (default on) |
| `KeepTree` | Reuse the search tree between moves (default off: it showed no gain) |
| `SyzygyPath` | One folder of Syzygy endgame tablebases (optional) |

There is no opening book of its own and no pondering.

## About the engine

Monte Carlo tree search (PUCT), guided by a small transformer network of our own design: one token per square, 8 layers, a move head, a win/draw/loss head and a moves-left head. It uses one processor thread. A short alpha-beta search checks the chosen move for blunders.

## Origin

- The program was written with major help from Claude, an AI model by Anthropic. It is not a copy of another engine.
- The network was trained from scratch by us on public training games of the Leela Chess Zero project (test80). It is not a Leela network. That [data](https://storage.lczero.org/files/training_data/) is made available under the [Open Database License](https://opendatacommons.org/licenses/odbl/1.0/).
- The tablebase reader is the [Fathom](https://github.com/jdart1/Fathom) library (MIT licence, see `LICENCE.txt`).

## Strength

Our own estimate for the previous network was about 2550 on the CCRL 40/15 scale (80 games at 20s + 0.2s, one thread, 5-piece tablebases, against Toga II 1.3.1, Ruffian 1.0.5, SOS 5.1, AnMon 5.75 and Hermann 2.8). The network in this version then beat that one by about 60 Elo (plus or minus 41) in 200 games. These are estimates, not official ratings.
