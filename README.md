# DogFish

**A chess engine written in C++.**

DogFish is a personal project exploring chess engine development, from board representation and move generation to position evaluation and search.

## Overview

The engine uses bitboards to represent the board and implements its own move generation, evaluation, and search algorithms. It also includes a basic UCI-style interface so it can be tested from a terminal or used with compatible chess GUIs.

## Features

| Feature | Description |
|---|---|
| Board representation | 64-bit bitboards |
| Attack generation | Precomputed leaper attacks and magic bitboards for sliding pieces |
| Move generation | Generates chess moves, including castling, en passant, and promotions |
| Move encoding | Compact move representation |
| Position evaluation | Material, piece-square tables, pawn structure, mobility, and king safety considerations |
| Game phases | Phase-aware evaluation for opening, middlegame, and endgame |
| Search | Negamax with alpha-beta pruning |
| Quiescence search | Extends searches through tactical positions |
| Move ordering | Prioritizes captures |
| Position hashing | Zobrist hashing |
| Repetition detection | Detects repeated positions |
| Transposition table | Stores previously evaluated positions |
| Communication | Basic UCI-style command interface |

## Evaluation

The evaluation function considers several aspects of a position:

- Material balance.
- Piece-square tables that vary by game phase.
- Isolated, doubled, and passed pawns.
- Piece mobility.
- Rook activity on open and semi-open files.
- King safety considerations.

## Search

DogFish uses Negamax with alpha-beta pruning to search for promising moves.

The search also includes quiescence search to reduce the horizon effect, move ordering to improve pruning, repetition detection, Zobrist hashing, and a transposition table.

## Communication

The engine supports a basic subset of UCI-style commands:

| Command | Description |
|---|---|
| `uci` | Identifies the engine |
| `isready` | Responds when the engine is ready |
| `position startpos` | Sets up the starting position |
| `position fen ...` | Sets up a position from FEN |
| `position ... moves ...` | Applies moves to a position |
| `ucinewgame` | Resets the game state |
| `go depth N` | Searches to a specified depth |
| `quit` | Exits the engine |

## Download, Build & Run

You can download the source code and compile DogFish yourself.

### 1. Download the source

Clone the repository:

```bash
git clone https://github.com/lunaa-0/DogFish.git
```

Alternatively, use GitHub's **Code → Download ZIP** option and extract the archive.

### 2. Open the project directory

```bash
cd DogFish
```

### 3. Compile

You need a C++ compiler that supports the features used by the source code. The following command uses GCC:

```bash
g++ -O3 src/*.cpp -o DogFish
```

This compiles all `.cpp` files in `src` and produces an executable named `DogFish`.

### 4. Run

On Linux or macOS:

```bash
./DogFish
```

On Windows, if you're using MinGW:

```bash
DogFish.exe
```

### 5. Try it out

Once the engine is running, you can enter commands through its UCI-style interface:

```text
uci
isready
position startpos
go depth 8
```

The engine will search the starting position and return its selected move.

To exit:

```text
quit
```

## Project Structure

```text
DogFish/
└── src/
    ├── headers/
    ├── AttacksGen.cpp
    ├── BoardRep.cpp
    ├── Evaluation.cpp
    ├── HelperFunctions.cpp
    ├── MagicNumbers.cpp
    ├── Main.cpp
    ├── Move.cpp
    ├── MoveGenerator.cpp
    ├── OpeningTable.cpp
    ├── Perft.cpp
    ├── RandomNumberGen.cpp
    ├── Search.cpp
    ├── Transposition.cpp
    ├── UCI-Protocol.cpp
    └── ZoobristKeys.cpp
```

## Current State

DogFish is a work in progress. Some components, such as the opening table, are not yet integrated into the main engine workflow.

The project is primarily an exploration of chess programming and engine architecture. Its implementation and features may change as development continues.

## Motivation

The goal of DogFish is to understand how chess engines work by implementing the core components from scratch, experimenting with different approaches, and gradually improving the engine.
