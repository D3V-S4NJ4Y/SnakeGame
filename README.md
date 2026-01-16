# 🐍 Snake Game

A classic snake game built with Python using the `turtle` graphics library.

## Features

- 🎮 Interactive gameplay with smooth controls
- 🍎 Randomly spawned food items
- 📊 Live score tracking
- 🔄 Replay functionality
- ⚡ Screen wrapping (snake goes through edges and appears on opposite side)
- 🎯 Self-collision detection for game over

## Requirements

- Python 3.x
- `turtle` module (included with Python)
- `random` module (included with Python)

## Installation

1. Clone or download the project
2. No additional dependencies needed!

## How to Run

```bash
python snackgame.py
```

## Controls

| Key | Action |
|-----|--------|
| **↑ Up Arrow** | Move Up |
| **↓ Down Arrow** | Move Down |
| **← Left Arrow** | Move Left |
| **→ Right Arrow** | Move Right |
| **R** | Restart/Replay |

## Gameplay

1. Use arrow keys to control the snake
2. Eat the red food circles to grow and increase your score
3. Avoid hitting yourself!
4. The snake wraps around the screen edges
5. Game Over appears when you hit yourself
6. Click on "REPLAY" text or press **R** to play again

## Game Settings

You can modify these constants in the code:

```python
WIDTH = 500          # Screen width
HEIGHT = 500         # Screen height
FOOD_SIZE = 10       # Food size
DELAY = 125          # Speed (lower = faster)
```

## Files

- `snackgame.py` - Main game file

## Author

**Mr. Sanjay**

## Enjoy the Game! 🎮

---
*Created with Python Turtle Graphics*
