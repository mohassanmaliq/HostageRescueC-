# HostageRescueC-

A 2D top-down, multi-floor hostage rescue stealth game built in **C++17** and **SFML 3.1** with **CMake**.

![C++17](https://img.shields.io/badge/C%2B%2B17-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![SFML 3.1](https://img.shields.io/badge/SFML-3.1-8CC445?style=for-the-badge&logo=sfml&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-3.28+-064F8C?style=for-the-badge&logo=cmake&logoColor=white)

## Overview

Navigate a 4-floor building (`20×15` tile maps per floor), locate and free trapped hostages, evade patrolling guards and their detection radii, and escort everyone back to the Floor 1 extraction zone.

### Key Features

- **4 playable floors** connected by stairs and an elevator.
- **Stealth & patrolling guards** on Floors 2, 3, and 4 with visible red detection zones.
- **Hostage escort AI**: freed hostages follow the player across floors and extract on Floor 1 exit tiles.
- **Wall-sliding collision** and normalized diagonal movement.
- **Live window-title HUD** displaying the current floor, rescued count, and win/loss state.
- **Instant restart** with `R`.

## Controls

| Action | Key(s) |
| :--- | :--- |
| Move | `W` `A` `S` `D` or Arrow Keys |
| Free nearby hostage | `F` |
| Stairs (while standing on stairs tile) | `E` (up) / `Q` (down) |
| Elevator (while standing on elevator tile) | `1` / `2` / `3` / `4` |
| Restart game | `R` |

## Project Structure

```text
HostageRescueC-/
├── .github/workflows/ci.yml
├── CMakeLists.txt
├── LICENSE.md
├── README.md
└── src/
    └── main.cpp
```

## Quick Setup & Build

Requires **Git** and **CMake 3.28+**. CMake automatically fetches **SFML 3.1.0** via `FetchContent`.

```bash
# Configure
cmake -B build

# Build
cmake --build build

# Run (executable is placed in build/bin/)
./build/bin/main          # Windows: .\build\bin\main.exe (or build\bin\Debug\main.exe)
```