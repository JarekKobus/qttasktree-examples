# QtTaskTree Examples

Runnable C++17 examples demonstrating declarative task composition with **QtTaskTree** (introduced in Qt 6.11), accompanying the LinkedIn newsletter series **QtTaskTree as a State Machine**.

## Requirements

* **Qt 6.11 or newer** (`Qt6::Core` and `Qt6::TaskTree` are required; individual examples optionally use `Qt6::Widgets`, `Qt6::Quick`, etc. and are automatically skipped if a module is not installed).
* **C++17** compatible compiler and **CMake 3.16+**.

## Building

```bash
git clone https://github.com/JarekKobus/qttasktree-examples.git
mkdir qttasktree-examples-build && cd qttasktree-examples-build
/path/to/Qt/6.11.x/<compiler>/bin/qt-cmake ../qttasktree-examples
cmake --build . --parallel
```

## Examples

| Example | Description | Optional Dependencies | Article |
| :--- | :--- | :--- | :--- |
| [`moveblocks`](moveblocks/) | Parallel elastic block animations with staggered delays and scoped `Storage` (93 LOC vs. 199 LOC in `QtStateMachine`) | `Qt6::Widgets` | Part 1 |

