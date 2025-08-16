# Dodge the Creeps 2D

This project is a simple 2D game built with the Godot Engine, inspired by the official Godot tutorial: [Your first 2D game](https://docs.godotengine.org/en/stable/getting_started/first_2d_game/index.html).

## Game Overview

In Dodge the Creeps, you control a player character and must avoid incoming mobs for as long as possible. The game demonstrates basic Godot concepts such as scenes, scripting, signals, and UI.

## Features
- Player movement using keyboard input
- Randomly spawning mobs with different movement patterns
- Score tracking and display
- Game over and restart functionality
- Simple UI (HUD)
- Sound and music

## Project Structure
- `Main.cs`, `main.tscn`: Main game scene and logic
- `Player.cs`, `player.tscn`: Player character and movement
- `Mob.cs`, `mob.tscn`: Enemy mobs
- `HUD.cs`, `HUD.tscn`: Heads-up display for score and messages
- `art/`: Sprites and audio assets
- `fonts/`: Font files for UI
- `project.godot`: Godot project configuration

## Getting Started

### Prerequisites
- [Godot Engine](https://godotengine.org/download) (version 3.x or 4.x recommended)

### Running the Game
1. Open Godot and select "Import Project".
2. Choose the `project.godot` file in this directory.
3. Click "Run" (F5) to start the game.

### Controls
- **Arrow keys** or **WASD**: Move the player
- **Enter**: Restart after game over

## How It Works
This project follows the official Godot tutorial structure:
- Scenes are used to organize game objects (Player, Mob, HUD, Main).
- Scripts (C#) control behavior and interactions.
- Signals are used for communication between objects (e.g., game over, score updates).
- Assets are imported for visuals and sound.

For more details, see the [Godot documentation](https://docs.godotengine.org/en/stable/getting_started/first_2d_game/index.html).

## Credits
- Sprites and sounds from [Kenney.nl](https://kenney.nl/)
- Font: Xolonium
- Music: "House In a Forest Loop"

## License
This project is for educational purposes, following the Godot tutorial. See `fonts/LICENSE.txt` for font license details.
