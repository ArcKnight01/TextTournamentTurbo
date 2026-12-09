<h1 align="center">TextTournamentTurbo</h1>

<p align="center">
  <a href="https://isocpp.org/"><img src="https://img.shields.io/badge/language-C%2B%2B-00599C" alt="C++" /></a>
  <a href="https://visualstudio.microsoft.com/"><img src="https://img.shields.io/badge/IDE-Visual%20Studio-5C2D91" alt="Visual Studio" /></a>
</p>

A two-player C++ text combat game using d6 rolls, with player stats (strength, defense, armor, skill, wins) saved to and loaded from text files.

## Build

Open `TextTournamentTurbo.sln` in Visual Studio and build. (Several tracked files, including the solution, are deleted from this working copy; restore them from `HEAD` first.)

## File Structure

Tracked in git at `HEAD`:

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
├── TextTournamentTurbo.sln
└── README.md
```

## Key Files

- `TextTournamentTurbo/main.cpp`: Game loop, player setup, and stat saving.
- `TextTournamentTurbo/*.txt`: Saved player stat files.

## References

- [GitHub repository](https://github.com/ArcKnight01/TextTournamentTurbo)

## Authors and Contributors

- [Aidan Carrier](https://github.com/ArcKnight01): Author.
