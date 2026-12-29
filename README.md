# Snake Game

A Snake game for Windows, written in C++ with SDL3, where the snake's body is a hand-written singly linked list.

## Overview

This is a project for a university Data Structures and Algorithms course. It shows a linked list doing real work: each node holds the position of one body segment, the list grows when the snake eats, and collision checks walk the list from head to tail.

![The snake moving toward the food on a green grid](docs/gameplay.png)

## Features

- Moves on a 32 x 18 grid, drawn in a borderless 1920 x 1080 window
- Grows by one segment each time it eats
- Wraps around: leaving one edge brings the snake back on the opposite edge
- Ends the game when the head touches the body
- Never places new food on top of the snake
- Turns the head image to face the direction of movement

### Controls

| Key | Action |
| --- | --- |
| Arrow keys | Change direction |
| Esc | End the game |

When the game ends, the screen darkens for three seconds and the program closes.

## Tech stack

- C++20
- SDL 3.2.26 for the window, drawing and keyboard input (included in `Snake/Frameworks`)
- Visual Studio 2026 project, toolset v145, x64

## How it works

`main.cpp` creates the window and runs the game loop. The loop reads input all the time, and updates and redraws the game about every 90 ms.

| Class | Job |
| --- | --- |
| `Game` | Owns the snake and the food, handles input, places food, draws the grid |
| `Snake` | The linked list: movement, growth, collision checks, drawing |
| `Food` | Stores the food position and draws it |

The `Snake` class keeps a pointer to the first node (the head) and one to the last node (the tail). In the table, *n* is the length of the snake.

| Operation | How it is done | Time |
| --- | --- | --- |
| Move | Each segment takes the position of the one before it, then the head moves one cell | O(n) |
| Grow | A new node is added after the tail pointer | O(1) |
| Check for self-collision | Compare the head with every other node | O(n) |
| Check if a cell is on the snake | Walk the list | O(n) |

While moving, two small `std::queue` objects hold the old positions until the next segment needs them.

## Project structure

```text
Snake.slnx              Visual Studio solution
Snake/
  main.cpp              Window setup and game loop
  Game.h, Game.cpp      Game rules, input and grid drawing
  Snake.h, Snake.cpp    Linked list and snake logic
  Food.h, Food.cpp      Food position and drawing
  Direction.h, Color.h  Small shared types
  assets/               Head and food images (BMP)
  Frameworks/           SDL3 headers, library and DLL
docs/                   Screenshot
```

## Setup and run (Windows PowerShell)

You need Visual Studio with the **Desktop development with C++** workload. SDL3 is already included.

### Option 1: command line

Run these from the folder that contains `Snake.slnx`:

```powershell
cd Snake

# Load the Visual Studio compiler into this PowerShell window
$vs = & "${env:ProgramFiles(x86)}\Microsoft Visual Studio\Installer\vswhere.exe" -latest -property installationPath
& "$vs\Common7\Tools\Launch-VsDevShell.ps1" -Arch amd64 -SkipAutomaticLocation

# Build
New-Item -ItemType Directory -Force build
cl /std:c++20 /EHsc /MD /I Frameworks\include *.cpp /Fo:build\ /Fe:build\Snake.exe /link /LIBPATH:Frameworks\lib SDL3.lib
Copy-Item Frameworks\lib\SDL3.dll build\

# Run
.\build\Snake.exe
```

Tested with Visual Studio 2026. The build gives type conversion warnings but no errors. The game was started without a visible window. Growth, wrap-around, self-collision and the Esc key were checked separately with a small test program that is not part of this repo.

Start the game from the inner `Snake` folder, as shown. It loads its images from `assets/`, relative to the current folder.

### Option 2: Visual Studio (not tested)

1. Open `Snake.slnx` and select **x64**. The x86 settings have no SDL3 paths.
2. Build the solution.
3. Copy `Snake\Frameworks\lib\SDL3.dll` into the folder that contains the new `Snake.exe`.
4. Run it from Visual Studio.

## Limitations

- There is no score, restart, pause, menu or "game over" text.
- The window size is fixed at 1920 x 1080, so it does not adapt to other screens.
- Food usually lands on only half of the grid cells. The random generator is normally given the same seed for the column and the row, so the two values are linked.
- The game can freeze for up to about a second, or longer with a long snake, when the chosen food cell is on the snake, because the seed only changes once per second.
- Two quick turns within one step can send the snake back into itself and end the game.
- The game loop never sleeps, so it uses a lot of CPU.
- Missing image files are not reported.
- Gamepad support is switched on in SDL, but no gamepad input is handled.
- There are no automated tests.

<!-- TEAM AND MY ROLE: add names and who did what, or say it was a solo project -->
