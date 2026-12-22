# QtTaskTree Move Blocks

A concise, declarative C++20 implementation of the classic [Move Blocks](https://qt.io) animation demo, built with **QtTaskTree** (Qt 6.11+) instead of `QStateMachine`.

## Overview

Four blocks animate smoothly across a 2D scene between seven predefined layouts in a random, non-repeating sequence with staggered start offsets (`200ms`, `150ms`, `100ms`, `0ms`).

Instead of constructing an imperative graph of states, events, and custom transition classes, the temporal choreography is expressed directly as a readable task tree.

## Key Differences vs. QStateMachine

- **Code footprint:** 93 lines of clean C++ vs. 199 lines in the `QStateMachine` version (more than 2x shorter).
- **Zero routing boilerplate:** Replaces custom event/transition subclasses with a plain `Storage<int>` index updated in `QSyncTask(selectRandomState)`.
- **Declarative concurrency:** Replaces nested `QParallelAnimationGroup` and `QSequentialAnimationGroup` trees with a `Group { parallel, ... }` block running four reusable `animateBlockTask` subtrees.
- **Reusable task adapter:** Wraps `QPropertyAnimation` into a `PropertyAnimationTask` via an 8-line `PropertyAnimationTaskAdapter`.

## Choreography Structure

Separating the reusable subtree factory (`animateBlockTask`) and state selection (`selectRandomState`) keeps the execution flow self-documenting:

```cpp
const Group choreography {
    lastState,
    Forever {
        timeoutTask(1250ms, DoneResult::Success),
        QSyncTask(selectRandomState),
        Group {
            parallel,
            animateBlockTask(0, 200ms),
            animateBlockTask(1, 150ms),
            animateBlockTask(2, 100ms),
            animateBlockTask(3, 0ms)
        }
    }
};
```

## Requirements

- **Qt 6.11** or newer (`Qt6::Widgets`, `Qt6::TaskTree`)
- **CMake 3.16** or newer
- **C++20** compiler

## Build & Run

```bash
qt-cmake -S . -B build
cmake --build build
./build/qttasktree-moveblocks
```
