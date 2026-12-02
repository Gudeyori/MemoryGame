# 🧠 Memory Game

A classic tile-matching Memory game built using **C++** and the **raylib** graphics library. This project was developed as a student programming project to explore game development concepts, object-oriented programming, vectors, mouse input, textures, and timed game events.

## 🎮 Overview

Flip tiles two at a time to find matching pairs. If the two tiles match, they stay face-up. If they don't, they flip back over after a short delay. Match every pair to clear the board!

<img width="1188" height="1188" alt="MemoryBoi" src="https://github.com/user-attachments/assets/3d086491-1dcd-40de-a162-87dd5dc37703" />

The game features a resizable grid, an image mode and a number mode, mouse controls, and instant restart.

## ✨ Features

- **Tile Matching:** Click two tiles to flip them and check whether they match.
- **Randomized Board:** Tile pairs are shuffled into random positions each time the board is created.
- **Adjustable Grid Size:** Change the board between 2x2, 4x4, 6x6, and 8x8.
- **Image Mode:** Tiles display pictures when flipped (up to 32 unique images).
- **Number Mode:** Toggle to show numbers on flipped tiles instead of images.
- **Match Feedback:** Matched tiles stay visible and turn dark purple.
- **Timed Comparison:** Mismatched tiles stay visible briefly (0.75 seconds) before flipping back.
- **Restart Functionality:** Reshuffle and restart the board at any time.

## 🕹️ Controls

| Key | Action |
|:---:|---|
| `Left Mouse Button` | Flip a tile |
| `↑` | Increase grid size (up to 8x8) |
| `↓` | Decrease grid size (down to 2x2) |
| `I` | Toggle Image / Number mode |
| `R` | Restart Game |
| `ESC` | Close Game |

## 🛠️ Built With

- **C++** – Core programming language.
- **[raylib](https://www.raylib.com/)** – Graphics, mouse and keyboard input, textures, drawing, and game window management.
- **Standard C++ Library** – Uses `std::vector` and `std::string`.

## 📂 Project Structure

The project is organized around a `Memory` class that runs the game and a `MemoryTile` class that represents each tile on the board.

```text
MemoryGame/
│
├── MemoryGame.slnx          # Visual Studio solution
└── MemoryGame/
    ├── Memory.h             # Memory class, game variables, and function declarations
    ├── Memory.cpp           # Game loop, board setup, input handling, and tile comparison
    ├── MemoryTile.h         # MemoryTile class and tile status enum
    ├── MemoryTile.cpp       # Tile drawing (image mode and number mode)
    ├── main.cpp             # Program entry point
    ├── resources/           # Tile images (0.png – 31.png)
    └── packages.config      # NuGet package config (raylib)
```

## 🚀 Getting Started

### Prerequisites

Before running the project, make sure you have:

- A C++ compiler (GCC, Clang, or MSVC) with C++20 support.
- [raylib](https://www.raylib.com/) installed and configured.
- A development environment such as Visual Studio, VS Code, or CLion.

> **Note:** The project is set up for Visual Studio and pulls in raylib through NuGet (`packages.config`), so opening the solution in Visual Studio should restore it automatically.

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Gudeyori/MemoryGame.git
   ```

2. Navigate into the project directory:

   ```bash
   cd MemoryGame
   ```

3. Open `MemoryGame.slnx` in Visual Studio (or configure raylib in your own development environment).

4. Build the project.

5. Run the compiled executable.

> **Note:** The game loads images from `resources/` relative to the working directory, so make sure the `resources` folder is next to the executable (or set the working directory to the `MemoryGame/MemoryGame` folder).

## ⚙️ How It Works

The game is built around two classes: `Memory`, which manages the board, input, and game loop, and `MemoryTile`, which stores and draws each individual tile.

### Game Initialization

The `Main()` function sets up the board, opens a 1200x1200 window, and loads all 32 tile images from the `resources` folder. When the window closes, every texture is unloaded to prevent memory leaks.

### Board Setup

The `Start()` function calculates tile size from the window size, grid size, and gap between tiles. It creates a list containing two of each number, then fills the grid by picking numbers at random from that list, so every tile has exactly one matching partner.

### Tile States

Each tile has one of three states:

- **Hidden:** Face-down, showing a `?`.
- **Flipped:** Face-up, waiting to be compared.
- **Matched:** Permanently face-up and shown in dark purple.

### Flipping and Comparing

When a hidden tile is clicked, it flips over and is stored as the first or second selection. After the second tile is flipped, the game enters compare mode and records the time of the click.

Once 0.75 seconds have passed, the two tiles are compared:

- If their numbers match, both are marked as **Matched**.
- If they don't, both flip back to **Hidden**.

Clicks are ignored while a comparison is in progress.

### Grid Size and Restart

Pressing `↑` or `↓` changes the grid size by 2 in each direction (keeping an even number of tiles) and restarts the game. The `Restart()` function clears the current selections and tiles, then rebuilds the board.

## 📚 What I Learned

This project provided an opportunity to practice several programming and game development concepts:

- Object-oriented programming using classes and enums.
- Working with `std::vector` to manage tiles and textures.
- Using pointers to track the currently selected tiles.
- Loading, drawing, and unloading textures with raylib.
- Handling mouse input and point-in-rectangle collision.
- Generating a randomized, paired game board.
- Using elapsed time to delay game events.
- Calculating layouts dynamically based on grid and window size.
- Separating game logic and tile rendering into different classes.

## 🔮 Future Improvements

Some ideas for future development include:

- Seed the random number generator so each game has a different layout.
- Add a move counter and timer.
- Add a win screen when all pairs are matched.
- Add a high-score / best-time system.
- Add sound effects and flip animations.
- Add a main menu and difficulty selection.

## 👨‍💻 Author

Created as a student programming project.

---

**Thanks for checking out my Memory Game!** 🧠
