# TextTournamentTurbo

A text-based tournament game written in C++: two characters fight with dice rolls in the terminal, and each character's stats and
win count are saved to a file so they can come back for the next fight.

Created December 2021.

---

## Running it

It builds two ways from the same code: **Visual Studio** (`TextTournamentTurbo.sln`, as before) or **CMake**, which works for the
terminal and VS Code on Linux/macOS. Visual Studio ignores `CMakeLists.txt`, so the two don't interfere. It's a plain console
program: no SFML or other libraries.

### What you need (CMake)
A C++17 compiler and CMake ≥ 3.16. On Ubuntu:
```bash
sudo apt install build-essential cmake
```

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
Run it from inside `TextTournamentTurbo/`. That's where the saved characters live (`Aidan.txt`, `Arc.txt`, `A.txt`,
`Aidan Carrier.txt`, `Unamed.txt`), and the Visual Studio build uses the same folder.

### From VS Code
1. Open this folder in VS Code. Install the recommended **C/C++** and **CMake Tools** extensions if asked.
2. When CMake Tools asks for a *kit*, pick **GCC**.
3. Click **Build** in the bottom status bar, then **▷ Run** (or the 🐞 button to debug). The game runs in VS Code's terminal, and the
   debugger starts it in `TextTournamentTurbo/` so the saved characters load.

### From Visual Studio
Open `TextTournamentTurbo.sln` as before.

---

## How to play
1. **Player 1** types a name. If `<name>.txt` exists, that character loads. Otherwise you get **20 points** to spend on
   **Str**, **Def**, **Armor** and **Skill**; spend more than 20 and you're asked again.
2. **Player 2** does the same.
3. They fight automatically, up to 100 rounds, and the winner's win count goes up. Both characters are saved.

### Combat rules (from `main.cpp`)
Each round, each player attacks once:
- **Hit?** `Skill + d6 ≥ 3 + opponent's Def`
- **Damage:** `Str + d6 − opponent's Armor`. If that's 0 or less, the armor blocks the hit.
- Everyone starts with **20 HP**. When someone reaches 0 or below the fight ends. If both are still standing after 100 rounds, it's a draw.

---

## How the code works
Everything is in `TextTournamentTurbo/main.cpp` (`main.h` only has the `#include`s).

| Part | What it does |
|---|---|
| `main()` | Declares each player's stats as separate variables (`player1Str`, `player1Def`, …), sets both players up, runs the fight loop, prints the result and saves both players. |
| `random_device rd` + `uniform_int_distribution<int> d6(1, 6)` | The dice: `d6(rd)` rolls a number from 1 to 6. |
| `setupPlayerStats(name, str, def, armor, skill, wins)` | Asks for the name, then loads `<name>.txt` or asks for new stats. All parameters are **references** (`int&`), so the function fills in the caller's variables. |
| `savePlayerStats(...)` | Writes the 5 numbers (Str, Def, Armor, Skill, Wins), one per line, to `<name>.txt`. Parameters are passed **by value**, since it only reads them. |

Save file format, `<name>.txt`:
```
5     Str
5     Def
5     Armor
5     Skill
3     Wins
```

---

## Known issues (left as is)
- **A new player 1 skips player 2's name.** After player 1 types their stats with `cin >> skill`, the Enter key is left in the input.
  Player 2's `getline` then reads an empty line, so player 2 becomes **"Unamed"**, and whatever you type next is read as stats.
  Existing characters aren't affected. The usual fix is `cin.ignore(numeric_limits<streamsize>::max(), '\n');` after reading the
  numbers.
- **Draws when both reach exactly 0 HP.** The draw check only catches both players *below* 0. If both land on exactly 0 in the
  same round, player 2 is declared the winner.
- **Typing a non-number for a stat** puts `cin` into an error state, and the stat prompts repeat without waiting for input.
