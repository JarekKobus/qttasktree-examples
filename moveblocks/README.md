# Move Blocks (`QtTaskTree`)

A concise, declarative C++17 reimplementation of the classic [Qt 6 Move Blocks](https://qt.io) example using **QtTaskTree** instead of `QStateMachine`.

> Accompanies **Part 1** of the LinkedIn series *QtTaskTree as a State Machine* *(see the [root README](../README.md) for build instructions)*.

## Overview

Four blocks animate smoothly across a 2D scene between seven predefined layouts in a random, non-repeating sequence with staggered start offsets (`200ms`, `150ms`, `100ms`, `0ms`).

## Key Differences vs. `QStateMachine`

- **Code footprint:** 93 lines of C++ vs. 199 lines in the `QStateMachine` version (more than 2x shorter).
- **Zero routing boilerplate:** Replaces custom event and transition subclasses with a scoped `Storage<int>` index updated in `QSyncTask(selectRandomState)`.
- **Declarative concurrency:** Replaces nested `QParallelAnimationGroup` and `QSequentialAnimationGroup` trees with a `Group { parallel, ... }` block running four reusable `animateBlockTask` subtrees.
- **Reusable task adapter:** Wraps `QPropertyAnimation` into a `PropertyAnimationTask` via an 8-line `PropertyAnimationTaskAdapter`.

## Choreography Structure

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
