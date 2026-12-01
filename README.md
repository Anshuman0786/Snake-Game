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

