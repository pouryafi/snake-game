# Snake Game in C++

A classic Snake game implemented in C++ for the Windows console. The player controls a snake that moves around a grid, eats fruit to grow longer, and avoids colliding with its own tail. The game ends if the snake collides with itself, and the score increases each time the snake eats a fruit.

## Features
- Simple console-based interface using ASCII characters.
- Snake movement controlled with `W`, `A`, `S`, `D` keys.
- Press `K` to end the game.
- Snake wraps around the edges of the game board.
- Randomly generated fruit that doesn't spawn on the snake's tail.
- Score tracking based on fruits eaten.
- Snake grows longer with each fruit consumed.

## Prerequisites
- A Windows operating system (due to the use of `windows.h` and `conio.h`).
- A C++ compiler (e.g., MinGW, MSVC, or any compiler supporting Windows).
- Standard C++ libraries.

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/snake-game.git
   ```
2. Navigate to the project directory:
   ```bash
   cd snake-game
   ```
3. Compile the source code using a C++ compiler, e.g.:
   ```bash
   g++ snake.cpp -o snake
   ```
4. Run the executable:
   ```bash
   ./snake
   ```

## How to Play
- Use `W` to move up, `A` to move left, `S` to move down, and `D` to move right.
- The snake (`@`) moves continuously in the chosen direction.
- Eat the fruit (`*`) to increase your score and grow the snake's tail (`o`).
- Avoid colliding with the snake's tail, or the game will end.
- Press `K` to quit the game.
- The snake wraps around the edges of the game board (e.g., moving off the right edge brings it back to the left).

## Game Mechanics
- The game board is a 20x20 grid, surrounded by borders (`-` and `|`).
- The snake starts at the center of the board.
- Fruits spawn randomly but avoid the snake's tail.
- The score increments by 1 for each fruit eaten.
- The game ends if the snake collides with its tail or if the player presses `K`.

## Code Structure
- **snake.cpp**: The main source file containing all game logic.
  - `Setup()`: Initializes the game state (snake position, fruit position, score, etc.).
  - `Draw()`: Renders the game board, snake, fruit, and score to the console.
  - `Input()`: Handles keyboard input for snake movement and game exit.
  - `Logic()`: Updates the game state, including snake movement, collision detection, and fruit spawning.
  - `ClearScreen()`: Clears the console for redrawing the game board.
  - `main()`: Runs the game loop.

## Dependencies
- Standard C++ libraries (`iostream`, etc.).
- Windows-specific libraries (`windows.h` for `Sleep`, `conio.h` for `_kbhit` and `_getch`).

## Limitations
- Windows-only due to reliance on `windows.h` and `conio.h`.
- Fixed game board size (20x20).
- No high score saving or menu system.
- Basic ASCII graphics.

## Potential Improvements
- Add cross-platform support (e.g., using `ncurses` for Linux/macOS).
- Implement a high score system with file I/O.
- Add difficulty levels (e.g., adjustable speed).
- Include a start/pause menu.
- Enhance visuals with colored ASCII characters or a graphical library.

## Contributing
Contributions are welcome! Please fork the repository and submit a pull request with your changes. Ensure your code compiles and runs on Windows.



## Acknowledgments
- Inspired by the classic Snake game.
- Built as a simple C++ console application for learning purposes.