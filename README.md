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

## Techniques used

A general overview; well-known methods from chess programming and machine learning, in our own program.

![Diagram: a neural network looks at the position and guides a tree search; a blunder check follows before the move is played](how-it-chooses-a-move.svg)

- **Neural network:** a small transformer (attention-based) network of our own design.
- **What the network predicts:** good moves, the chances of a win, draw or loss, and how long the game will last.
- **Training:** supervised learning from scratch, continued in rounds. Each new round must do well in a match against the previous one.
- **Search:** Monte Carlo tree search (PUCT), guided by the network, with a cache for positions already evaluated.
- **Blunder check:** a short alpha-beta search checks the chosen move.
- **Searchless mode:** the network can also play at once, without any search.
- **Speed:** hand-tuned processor instructions (AVX2), so no graphics card is needed. It uses one processor thread.
- **Endgames:** Syzygy tablebases (optional).

![Diagram: in the search tree, the best move gets most of the search](growing-the-tree.svg)

## Origin

- The program was written with major help from Claude, an AI model by Anthropic. It is not a copy of another engine.
- The network was trained from scratch by us on public training games of the Leela Chess Zero project (test80). It is not a Leela network. That [data](https://storage.lczero.org/files/training_data/) is made available under the [Open Database License](https://opendatacommons.org/licenses/odbl/1.0/).
- The tablebase reader is the [Fathom](https://github.com/jdart1/Fathom) library (MIT licence, see `LICENCE.txt`).

## Strength

Our own estimate is about 2640 on the CCRL 40/15 scale (95% range 2590 to 2700): 160 games at 20s + 0.2s, one thread, 5-piece tablebases, against Toga II 1.3.1, Ruffian 1.0.5, SOS 5.1, AnMon 5.75 and Hermann 2.8. It is an estimate, not an official rating.
