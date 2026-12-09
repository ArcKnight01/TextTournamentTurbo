<h1 align="center">TextTournamentTurbo</h1>

<p align="center">
  <a href="https://isocpp.org/"><img src="https://img.shields.io/badge/language-C%2B%2B-00599C" alt="C++" /></a>
  <a href="https://visualstudio.microsoft.com/"><img src="https://img.shields.io/badge/IDE-Visual%20Studio-5C2D91" alt="Visual Studio" /></a>
  <a href="https://www.microsoft.com/windows"><img src="https://img.shields.io/badge/platform-Windows-0078D6" alt="Windows" /></a>
</p>

A text-based tournament game written in C++: two characters fight with d6 dice rolls in the terminal, and each character's stats (strength, defense, armor, skill) and win count are saved to a file so they can come back for the next fight. Created December 2021.

**Repository:** [github.com/ArcKnight01/TextTournamentTurbo](https://github.com/ArcKnight01/TextTournamentTurbo)

## Installation

- Windows with [Visual Studio](https://visualstudio.microsoft.com/) and the "Desktop development with C++" workload

```bash
git clone https://github.com/ArcKnight01/TextTournamentTurbo.git
```

It builds two ways from the same code: **Visual Studio** (`TextTournamentTurbo.sln`, as before) or **CMake**, which works for the terminal and VS Code on Linux/macOS. Visual Studio ignores `CMakeLists.txt`, so the two don't interfere. It's a plain console program: no SFML or other libraries.

For CMake you need a C++17 compiler and CMake ≥ 3.16. On Ubuntu:

```bash
sudo apt install build-essential cmake
```

## Build

### Visual Studio

Open `TextTournamentTurbo.sln` in Visual Studio, select a configuration (Debug/Release, x86/x64), and build with **Build > Build Solution**. Run from Visual Studio with **Debug > Start Without Debugging** (Ctrl+F5).

### Quickest: `run.sh`

```bash
./run.sh
```

This builds (only what changed) and starts the game. Use `./run.sh --clean` to wipe `build/` and rebuild from scratch first.

### From the terminal, step by step

```bash
cmake -S . -B build
```

```bash
cmake --build build
```

```bash
cd TextTournamentTurbo && ../build/TextTournamentTurbo
```

Run it from inside `TextTournamentTurbo/`. That's where the saved characters live (`Aidan.txt`, `Arc.txt`, `A.txt`, `Aidan Carrier.txt`, `Unamed.txt`), and the Visual Studio build uses the same folder.

### From VS Code

1. Open this folder in VS Code. Install the recommended **C/C++** and **CMake Tools** extensions if asked.
2. When CMake Tools asks for a *kit*, pick **GCC**.
3. Click **Build** in the bottom status bar, then **▷ Run** (or the 🐞 button to debug). The game runs in VS Code's terminal, and the debugger starts it in `TextTournamentTurbo/` so the saved characters load.

## Usage

### How to play

1. **Player 1** types a name. If `<name>.txt` exists, that character loads. Otherwise you get **20 points** to spend on **Str**, **Def**, **Armor** and **Skill**; spend more than 20 and you're asked again.
2. **Player 2** does the same.
3. They fight automatically, up to 100 rounds, and the winner's win count goes up. Both characters are saved.

### Combat rules (from `main.cpp`)

Each round, each player attacks once:

- **Hit?** `Skill + d6 ≥ 3 + opponent's Def`
- **Damage:** `Str + d6 − opponent's Armor`. If that's 0 or less, the armor blocks the hit.
- Everyone starts with **20 HP**. When someone reaches 0 or below the fight ends. If both are still standing after 100 rounds, it's a draw.

## File Structure

Tracked in git:

```text
TextTournamentTurbo/
├── .vscode/
│   ├── extensions.json
│   └── settings.json
├── TextTournamentTurbo/
│   ├── A.txt
│   ├── Aidan Carrier.txt
│   ├── Aidan.txt
│   ├── Arc.txt
│   ├── main.cpp
│   ├── main.h
│   ├── TextTournamentTurbo.vcxproj
│   ├── TextTournamentTurbo.vcxproj.filters
│   └── Unamed.txt
├── .gitattributes
├── .gitignore
├── CMakeLists.txt
├── run.sh
├── TextTournamentTurbo.sln
└── README.md
```

## Key Files

Everything is in `TextTournamentTurbo/main.cpp` (`main.h` only has the `#include`s).

- [`TextTournamentTurbo.sln`](TextTournamentTurbo.sln): Visual Studio solution.
- [`TextTournamentTurbo/main.h`](TextTournamentTurbo/main.h): Declarations for `main`.
- [`TextTournamentTurbo/main.cpp`](TextTournamentTurbo/main.cpp): Implementation of `main`: game loop, player setup, and stat saving.
  - `main()`: Declares each player's stats as separate variables (`player1Str`, `player1Def`, …), sets both players up, runs the fight loop, prints the result and saves both players.
  - `random_device rd` + `uniform_int_distribution<int> d6(1, 6)`: The dice: `d6(rd)` rolls a number from 1 to 6.
  - `setupPlayerStats(name, str, def, armor, skill, wins)`: Asks for the name, then loads `<name>.txt` or asks for new stats. All parameters are **references** (`int&`), so the function fills in the caller's variables.
  - `savePlayerStats(...)`: Writes the 5 numbers (Str, Def, Armor, Skill, Wins), one per line, to `<name>.txt`. Parameters are passed **by value**, since it only reads them.
- `TextTournamentTurbo/*.txt`: Saved player stat files.
- `CMakeLists.txt` / `run.sh`: CMake build and build-and-run script.

Save file format, `<name>.txt`:

```text
5     Str
5     Def
5     Armor
5     Skill
3     Wins
```

## Authors and Contributors

- [ArcKnight01](https://github.com/ArcKnight01): Repository owner.

## Notes

- Tracked project files are currently deleted from the working tree (unstaged); this README describes the committed `HEAD` contents.
- **Fixed: a new player 1 used to skip player 2's name.** `cin >> skill` leaves the Enter key in the input, so player 2's `getline` read an empty line and player 2 became "Unamed". `setupPlayerStats` now calls `cin.ignore(numeric_limits<streamsize>::max(), '\n');` after reading the stats. This is the standard fix whenever `cin >>` is followed by `getline`.
- **Known issue: draws when both reach exactly 0 HP.** The draw check only catches both players *below* 0. If both land on exactly 0 in the same round, player 2 is declared the winner.
- **Known issue: typing a non-number for a stat** puts `cin` into an error state, and the stat prompts repeat without waiting for input.
