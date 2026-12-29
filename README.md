<div align="center">
 
# The Branded Warrior

**A turn-based roguelike dungeon crawler written in modern C++ and SFML 3.** 

Every floor is generated fresh. Every enemy thinks differently. Clear the floor, find the exit, go deeper.

[![C++ CI](https://github.com/OmarSorin/The_Branded_Warrior/actions/workflows/cmake.yml/badge.svg)](https://github.com/OmarSorin/The_Branded_Warrior/actions/workflows/cmake.yml)
![C++23](https://img.shields.io/badge/C%2B%2B-23-00599C?logo=cplusplus)
![SFML 3.0.2](https://img.shields.io/badge/SFML-3.0.2-8CC445)
![Platforms](https://img.shields.io/badge/platforms-Linux%20%7C%20macOS%20%7C%20Windows-lightgrey)
[![License: AGPL v3](https://img.shields.io/badge/license-AGPLv3-blue)](LICENSE)

<!-- Record ~10 s of gameplay and save it as docs/gameplay.gif -->
<img src="docs/gif_branded_warrior.gif" alt="Gameplay: the hero fights a goblin and descends to the next floor" width="720">

[**Download a build**](https://github.com/OmarSorin/The_Branded_Warrior/releases) · [Build from source](#build-from-source) · [How it works](#how-it-works)

</div>

---
 
## Highlights

- **Procedural dungeons.** Each floor is a new 50×37 map: random rooms, carved corridors, auto-placed doors and obstacles, and an exit pushed far from where you spawn.
- **Four enemy types with their own AI.** They use BFS pathfinding and Bresenham line-of-sight, with different detection ranges, speeds and special abilities.
- **Three floors that scale up.** Every floor adds rooms, obstacles and tougher enemies. The exit stays sealed until the floor is cleared.
- **Progression.** Earn XP from kills, level up for more max HP, and unlock stronger blades. Enemies drop healing potions.
- **Engineered, not just written.** Uses Factory, Prototype and Observer patterns, a custom exception hierarchy and RAII ownership throughout. Every push is checked by cppcheck, clang-tidy, AddressSanitizer and Valgrind on Linux, macOS and Windows.

## Controls

| Key | Action |
|---|---|
| <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> | Move up / left / down / right |
| Move into an adjacent enemy | Attack |
| <kbd>U</kbd> | Small potion (+25 HP) |
| <kbd>I</kbd> | Medium potion (+50 HP) |
| <kbd>O</kbd> | Large potion (+100 HP) |
| <kbd>Esc</kbd> | Quit |

Moving, attacking and drinking a potion each take one turn, and enemies act after you. The combat log in the lower-left corner shows every hit dealt and taken.

## Bestiary

| Enemy | HP | Damage | Behaviour | Drop | XP |
|---|---:|---|---|---|---:|
| **Goblin** | 30 | 8, never varies | Needs line of sight to notice you (6 tiles), then chases with BFS | Small potion | 40 |
| **Hobbit** | 50 | 15, or 75 on a lucky hit (20%) | Always closing in with a simple greedy step | Medium potion | 50 |
| **Orc** | 60 | 15, doubled when enraged | Below 30% HP it **enrages**: detection grows from 5 to 9 tiles and it switches from BFS to a direct charge | Medium potion | 70 |
| **Troll** | 100 | 18–28 | Senses you **through walls** (8 tiles), acts only every 2nd turn, **regenerates** 5 HP per turn | Large potion | 100 |

Enemies appear by floor: goblins from floor 1, hobbits and orcs from floor 2, trolls on floor 3.

## How it works

### Dungeon generation (`Map.cpp`)

1. Fill the grid with walls.
2. Place up to `6 + 2·depth` rooms (4–9 tiles per side), rejecting any room that overlaps an existing one or comes within 2 tiles of it.
3. Join each new room to the previous one with an L-shaped corridor. A coin flip decides whether the horizontal or vertical leg goes first.
4. Turn one-tile chokepoints between walls into **doors**.
5. Scatter `8 + 4·depth` **obstacles** only in open areas (at least 6 walkable neighbours) and never next to a door, so they can't block a path.
6. Place the **exit** in the farthest 20% of floor tiles (by Manhattan distance) from the spawn point.

### Enemy AI (`Pathfinding.cpp`, `Goblin/Hobbit/Orc/Troll.cpp`)

- **Pathfinding.** Breadth-first search on the 4-connected grid. Visited tiles are stored in a hash map keyed by a packed 64-bit `(x, y)`. Enemies take one step along the shortest path each turn.
- **Perception.** Bresenham line-of-sight checks against walls. Trolls skip it and detect you by proximity.
- **Per-type behaviour.** Each enemy overrides one virtual `updateAI()`, so adding a new enemy type doesn't touch the game loop.

### Architecture

```mermaid
classDiagram
    direction LR
    GameEngine --> Map
    GameEngine --> EnemyManager
    GameEngine --> Character
    GameEngine --> MapRenderer
    GameEngine --> HudRenderer
    GameEngine ..> Levelmanager : configFor(depth)
    EnemyManager --> "*" Enemy : unique_ptr
    EnemyManager ..> EnemyFactory : create(type)
    Enemy <|-- Goblin
    Enemy <|-- Hobbit
    Enemy <|-- Orc
    Enemy <|-- Troll
    CombatSubject <|-- EnemyManager
    CombatSubject --> "*" CombatObserver : notify()
    CombatObserver <|.. MessageLog
```

| Pattern / idiom | Where | Why |
|---|---|---|
| **Factory** | `EnemyFactory` | Turns a level's spawn list (`"orc"`, `"troll"`, …) into objects without the level code knowing concrete classes |
| **Prototype** | `Enemy::clone()` | Copies enemies polymorphically through a base pointer |
| **Observer** | `CombatSubject` / `CombatObserver` | Combat events go to the message log without combat code depending on the UI |
| **Templates** | `util::Range<T>`, `util::clamp<T>` | Type-safe random ranges for both `int` damage rolls and `float` luck rolls |
| **Exception hierarchy** | `GameException` and subclasses | Invalid positions, dead actors, bad inventory indices and unknown enemy types fail loudly, and `main` catches them |
| **RAII** | `std::unique_ptr` ownership | No manual `new`/`delete`. AddressSanitizer and Valgrind run clean in CI |

Floor scaling lives entirely in `Levelmanager::configFor(depth)`, which returns room count, obstacle count and an enemy roster with randomized counts. Balancing a floor means editing one function.

## Build from source

**Requirements:** CMake ≥ 3.26 and a C++23 compiler (GCC 12+, Clang 18+, Apple Clang 15+ or MSVC 19.44+). SFML 3.0.2 is downloaded automatically with `FetchContent`.

On Linux, install SFML's system dependencies first:

```bash
./scripts/install-sfml-deps.sh
```

Then build and run:

```bash
git clone https://github.com/OmarSorin/The_Branded_Warrior.git
cd The_Branded_Warrior
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release -j
cd build && ./oop          # assets/ is copied next to the binary
```

## Quality checks

The GitHub Actions pipeline builds and runs the game on **6 configurations**:

| Platform | Compiler | Extra checks |
|---|---|---|
| Ubuntu 24.04 | Clang 18 | n/a |
| Ubuntu 22.04 | GCC 12 | AddressSanitizer |
| Ubuntu 22.04 | GCC 12 | Valgrind |
| macOS 15 | Apple Clang | n/a |
| Windows 2022 | MSVC 19.44 | AddressSanitizer |
| Windows 2022 | MinGW GCC 13 | n/a |

**cppcheck** and **clang-tidy** run as separate jobs. Tagged commits publish a release automatically. To run the checks locally:

```bash
./scripts/run_cppcheck.sh
./scripts/run_sanitizers.sh
./scripts/run_valgrind.sh
```

## Project layout

```
├── main.cpp            entry point; top-level exception handling
├── include/            headers (one per class, plus Range.h / MathUtils.h templates)
├── src/
│   ├── GameEngine.cpp      game loop, input, turn order, floor transitions
│   ├── Map.cpp             procedural generation, line-of-sight
│   ├── Pathfinding.cpp     BFS shortest path
│   ├── EnemyManager.cpp    spawning, AI updates, drops
│   ├── Levelmanager.cpp    per-floor difficulty config
│   ├── Goblin/Hobbit/Orc/Troll.cpp
│   └── MapRenderer.cpp, HudRenderer.cpp
├── assets/             sprites, tiles, font
├── cmake/              compiler flags, sanitizer config, asset copying
└── scripts/            build, cppcheck, sanitizer and Valgrind helpers
```

## Roadmap

- [ ] Replace the placeholder hero sprite with original art
- [ ] Textured exit tile
- [ ] Armour and character classes
- [ ] Endless mode: keep descending past floor 3 with procedurally scaled rosters

## Credits

- Environment tiles: [Free Top-Down Roguelike Game Kit](https://craftpix.net/freebies/free-top-down-roguelike-game-kit-pixel-art/) by CraftPix, plus tiles drawn by me in [Piskel](https://www.piskelapp.com/)
- Enemy sprites: [Bitcrawl free pixel-art assets](https://aamatniekss.itch.io/bitcrawl-free-pixelart-assets) by aamatniekss
- Hero sprite: placeholder fan sprite, to be replaced
- Font: PixelPurl
- [SFML](https://github.com/SFML/SFML/tree/3.0.2) (zlib licence)
- Project scaffolding and CI: [mcmarius/oop-template](https://github.com/mcmarius/oop-template) (Unlicense)

## License

Released under the [GNU AGPLv3](LICENSE). The [template repository](https://github.com/mcmarius/oop-template) is licensed under the [Unlicense](LICENSE.template).
