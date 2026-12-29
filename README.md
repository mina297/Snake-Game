<div align="center">

<img src="docs/banner.png" alt="The word SNAKE spelled out in snake segments on the game's green grid, with the head moving toward an apple" width="100%">

# Snake Game

**The classic Snake, built in C++ and SDL3 on a hand-written linked list.**<br>
Every segment of the snake is a node. Eat an apple, and the list grows by one.

![C++20](https://img.shields.io/badge/C%2B%2B-20-344AA6?style=for-the-badge&logo=cplusplus&logoColor=white)
![SDL 3.2.26](https://img.shields.io/badge/SDL-3.2.26-4D6DF3?style=for-the-badge)
![Windows x64](https://img.shields.io/badge/Windows-x64-5C9A1E?style=for-the-badge)
![Course: Data Structures and Algorithms](https://img.shields.io/badge/Course-Data_Structures_%26_Algorithms-D2342C?style=for-the-badge)

[How it works](#how-it-works) · [Build and play](#build-and-play) · [Project structure](#project-structure) · [Known limitations](#known-limitations)

<img src="docs/gameplay.gif" alt="The snake eating apples, growing longer and wrapping around the edges of the grid" width="800">

<sub>Drawn by the game's own code at normal speed, with a script pressing the arrow keys.</sub>

</div>

## Features

- **Grows as it eats:** each apple adds one segment to the tail.
- **No walls:** leave one edge and the snake comes back on the opposite side.
- **Self-collision:** the game ends when the head touches the body.
- **Safe food placement:** an apple never appears on top of the snake.
- **A head that turns:** the head image rotates to face the direction of movement.
- **Large board:** a 32 x 18 grid in a borderless 1920 x 1080 window.

### Controls

| Key | Action |
| :---: | --- |
| <kbd>↑</kbd> <kbd>↓</kbd> <kbd>←</kbd> <kbd>→</kbd> | Change direction |
| <kbd>Esc</kbd> | End the game |

When the game ends, the screen darkens for three seconds and the program closes.

## How it works

### The snake is a linked list

This project was made for a university Data Structures and Algorithms course, and the linked list does the real work. Each node stores the position of one segment. `frontPtr` points to the head and `backPtr` points to the tail.

<div align="center">
<img src="docs/linked-list.svg" alt="Three rows of linked nodes. After move, each node holds the position of the node before it. After eat, one new node is linked at the tail." width="860">
</div>

Growing takes the same time for a snake of 3 segments or 300, because `backPtr` already points to the last node:

```cpp
void Snake::eat() {
	Node* newNode = new Node(lastTailPosx, lastTailPosy);
	backPtr->next = newNode;
	backPtr = newNode;
	size++;
}
```

The cost of each operation, where *n* is the length of the snake:

| Operation | Method | How it is done | Time |
| --- | --- | --- | :---: |
| Grow | `eat()` | Link a new node after `backPtr` | **O(1)** |
| Move | `move()` | Each segment takes the position of the one before it, then the head moves one cell | O(n) |
| Self-collision | `Lose()` | Compare the head with every other node | O(n) |
| Is this cell free? | `isSnake()` | Walk the list from head to tail | O(n) |

While moving, two small `std::queue` objects hold the old positions until the next segment needs them.

### The game loop

`main.cpp` reads the keyboard all the time, and moves the snake about every 90 ms.

```mermaid
flowchart LR
    A[Read keys] --> B{Esc?}
    B -- yes --> G[Darken screen<br>and close]
    B -- no --> C{90 ms passed?}
    C -- no --> A
    C -- yes --> D{Head on body?}
    D -- yes --> G
    D -- no --> E[Eat if on food,<br>then move]
    E --> F[Draw grid,<br>food and snake]
    F --> A
```

### The classes

| Class | Job |
| --- | --- |
| `Game` | Owns the snake and the food, handles input, places food, draws the grid |
| `Snake` | The linked list: movement, growth, collision checks, drawing |
| `Food` | Stores the food position and draws it |

## Build and play

You need Windows and Visual Studio with the **Desktop development with C++** workload. SDL3 is already in the repo, so there is nothing else to install.

### Option 1: PowerShell

```powershell
git clone https://github.com/mina297/Snake-Game.git
cd Snake-Game\Snake

# Load the Visual Studio compiler into this PowerShell window
$vs = & "${env:ProgramFiles(x86)}\Microsoft Visual Studio\Installer\vswhere.exe" -latest -property installationPath
& "$vs\Common7\Tools\Launch-VsDevShell.ps1" -Arch amd64 -SkipAutomaticLocation

# Build
New-Item -ItemType Directory -Force build
cl /std:c++20 /EHsc /MD /I Frameworks\include *.cpp /Fo:build\ /Fe:build\Snake.exe /link /LIBPATH:Frameworks\lib SDL3.lib
Copy-Item Frameworks\lib\SDL3.dll build\

# Play
.\build\Snake.exe
```

> [!IMPORTANT]
> Start the game from the inner `Snake` folder, as shown. It loads its images from `assets/`, relative to the current folder.

Tested with Visual Studio 2026. The build gives type conversion warnings but no errors.

### Option 2: Visual Studio (not tested)

1. Open `Snake.slnx` and select **x64**. The x86 settings have no SDL3 paths.
2. Build the solution.
3. Copy `Snake\Frameworks\lib\SDL3.dll` into the folder that contains the new `Snake.exe`.
4. Run it from Visual Studio.

The project uses toolset v145, which comes with Visual Studio 2026.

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
docs/                   Images for this README
```

## Known limitations

**Gameplay**

- There is no score, restart, pause, menu or "game over" text.
- Two quick turns within one step can send the snake back into itself and end the game.
- Food usually lands on only half of the grid cells. The random generator is normally given the same seed for the column and the row, so the two values are linked.
- The game can freeze for up to about a second, or longer with a long snake, when the chosen food cell is on the snake. The seed only changes once per second.

**Technical**

- The window size is fixed at 1920 x 1080, so it does not adapt to other screens.
- The game loop never sleeps, so it uses a lot of CPU.
- Missing image files are not reported.
- Gamepad support is switched on in SDL, but no gamepad input is handled.
- There are no automated tests.

<!-- TEAM AND MY ROLE: add names and who did what, or say it was a solo project -->
