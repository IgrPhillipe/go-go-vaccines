# Go-Go Vaccines

Pandemic-themed 2D platformer inspired by Super Mario: a nurse dodges coronavirus particles, collects vaccines and hearts, and vaccinates crocodiles to turn them back into humans. It uses memes to poke fun at early-pandemic anti-vaccine talk while encouraging vaccination.

![Go-Go Vaccines menu](images_readme/GoGo-Vaccines.png)

## Features
- Mouse-driven main menu with start, credits and quit options
- Arrow keys move the nurse, Up or Space jumps and Down squats
- Viruses cost a life on contact; lost lives can be recovered by collecting hearts
- Collected vaccines are spent on crocodiles, turning them into humans for bonus points; touching a crocodile without a vaccine costs a life
- Time-based score shown during play and on the game over screen
- Background music and sound effects for jumping, collecting, losing a life and menu selection

| Jump | Squat | Crocodile |
|:---:|:---:|:---:|
| ![Jump](images_readme/jump.png) | ![Squat](images_readme/turn-down.png) | ![Crocodile](images_readme/crocodile.png) |
| **Crocodile collision** | **Human transformation** | |
| ![Crocodile collision](images_readme/Crocodile-Collision.png) | ![Human transformation](images_readme/transformation.png) | |

## Tech Stack
- **Game:** Python 3.8, Pygame 2.0.1
- **Tooling:** pylint, autopep8

## Getting Started

### Prerequisites
- Python 3.8, pip

### Installation
```bash
git clone git@github.com:IgrPhillipe/go-go-vaccines.git
cd go-go-vaccines
pip3 install -r requirements.txt
```

### Running
```bash
python3 Game.py
```
Run it from the repository root: assets, fonts and sounds are loaded with relative paths.

## Project Structure
```text
Game.py          entry point: menu, gameplay and game over loop
GamePlay.py      main gameplay loop and collision handling
player/          nurse movement, jump and squat
virus/           virus sprites and wave movement
crocodile/       crocodile enemy
humans/          humans that crocodiles turn into
collectables/    hearts and vaccines
collision/       collision checks per entity
menu/            main menu and credits
gameover/        game over screen
sound/           sound effects and background music
assets/          sprites, backgrounds and logo
```

## Context
Final project of the Introduction to Programming course taught by Filipe Calegario and Ricardo Massa, built in April 2021 by Alex Damascena ([@apfdamascena](https://github.com/apfdamascena)), Sofia Melo ([@Sofiamdl](https://github.com/Sofiamdl)) and Igor Phillipe ([@IgrPhillipe](https://github.com/IgrPhillipe)). Background music: "Bum Bum Tam Tam" by MC Fioti. No longer maintained.
