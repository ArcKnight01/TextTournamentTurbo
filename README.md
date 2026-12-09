<h1 align="center">TextTournamentTurbo</h1>

<p align="center">
  <a href="https://isocpp.org/"><img src="https://img.shields.io/badge/language-C%2B%2B-00599C" alt="C++" /></a>
  <a href="https://visualstudio.microsoft.com/"><img src="https://img.shields.io/badge/IDE-Visual%20Studio-5C2D91" alt="Visual Studio" /></a>
  <a href="https://www.microsoft.com/windows"><img src="https://img.shields.io/badge/platform-Windows-0078D6" alt="Windows" /></a>
</p>

Two-player text tournament game with dice-based combat; player stats are saved to and loaded from `.txt` files.

**Repository:** [github.com/ArcKnight01/TextTournamentTurbo](https://github.com/ArcKnight01/TextTournamentTurbo)

## Installation

- Windows with [Visual Studio](https://visualstudio.microsoft.com/) and the "Desktop development with C++" workload

```bash
git clone https://github.com/ArcKnight01/TextTournamentTurbo.git
```

## Build

Open `TextTournamentTurbo.sln` in Visual Studio, select a configuration (Debug/Release, x86/x64), and build with **Build > Build Solution**.

## Usage

Run from Visual Studio with **Debug > Start Without Debugging** (Ctrl+F5).

## File Structure

```text
TextTournamentTurbo/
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
├── README.md
└── TextTournamentTurbo.sln
```

## Key Files

- [`TextTournamentTurbo.sln`](TextTournamentTurbo.sln): Visual Studio solution.
- [`TextTournamentTurbo/main.cpp`](TextTournamentTurbo/main.cpp): Implementation of `main`.
- [`TextTournamentTurbo/main.h`](TextTournamentTurbo/main.h): Declarations for `main`.

## Authors and Contributors

- [ArcKnight01](https://github.com/ArcKnight01): Repository owner.

## Notes

- Tracked project files are currently deleted from the working tree (unstaged); this README describes the committed `HEAD` contents.
