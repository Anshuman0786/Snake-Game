# 🐍 Snake Game

A classic **Snake Game** built using **C++ and raylib**, featuring smooth movement, food collection, collision detection, and sound effects.

## 🎮 Features

- Classic snake gameplay
- Smooth grid-based movement
- Random food generation
- Snake grows after eating food
- Wall and self-collision detection
- Sound effects for eating and game over
- Score tracking
- Retro-inspired graphics

## 📥 Download

| OS | Download |
|---|---|
| Windows | [SnakeGame-Windows.zip](https://github.com/Anshuman0786/Snake-Game/releases/latest/download/SnakeGame-Windows.zip) |
| Linux | [SnakeGame-Linux.tar.gz](https://github.com/Anshuman0786/Snake-Game/releases/latest/download/SnakeGame-Linux.tar.gz) |
| macOS (Apple Silicon) | [SnakeGame-macOS.tar.gz](https://github.com/Anshuman0786/Snake-Game/releases/latest/download/SnakeGame-macOS.tar.gz) |

**Install:** extract the archive and run the game from inside the extracted folder. Keep `Graphics/` and `Sounds/` next to the executable.

- **Windows:** double-click `SnakeGame.exe`. If SmartScreen warns you, click *More info → Run anyway*. If you get a missing `VCRUNTIME140.dll` error, install the [Microsoft Visual C++ Redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe).
- **Linux:** `tar -xzf SnakeGame-Linux.tar.gz && cd SnakeGame-Linux && ./SnakeGame`
- **macOS:** `tar -xzf SnakeGame-macOS.tar.gz && cd SnakeGame-macOS && xattr -dr com.apple.quarantine . && ./SnakeGame`

## 🛠️ Built With

- **C++** – Game logic and programming
- **raylib** – Graphics, input, and audio
- **STL deque** – Snake body management

## 📁 Project Structure

```text
Snake-Game/
├── Graphics/
│   └── food.png
├── Sounds/
│   ├── eat.mp3
│   └── wall.mp3
└── snake.cpp
```

## 🚀 How to Run

### Requirements
- C++ compiler (G++)
- raylib
- pkg-config

### Compile

```bash
g++ -std=c++20 snake.cpp -o snake $(pkg-config --cflags --libs raylib)
```

### Run

```bash
./snake
```

## 🎯 Controls

| Key | Action |
|---|---|
| ↑ | Move Up |
| ↓ | Move Down |
| ← | Move Left |
| → | Move Right |

## 📌 About

This project was built as a hands-on learning experience to explore **C++, object-oriented programming, game loops, collision detection, and graphics programming** using raylib.

