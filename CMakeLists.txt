# CMake build for Linux/macOS/VS Code. Visual Studio users can keep using TextTournamentTurbo.sln:
# Visual Studio ignores this file unless you open the folder with File > Open > Folder.
cmake_minimum_required(VERSION 3.16)
project(TextTournamentTurbo CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE Debug)   # breakpoints work out of the box
endif()

# Plain console program: no SFML or other libraries needed.
add_executable(TextTournamentTurbo
  TextTournamentTurbo/main.cpp
)

# Characters are saved as "<name>.txt" in the folder the game runs from.
# Run it from TextTournamentTurbo/ (run.sh and the VS Code settings do) so the
# saved characters (Aidan.txt, Arc.txt, ...) are shared with the Visual Studio build.
