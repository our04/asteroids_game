# Asteroids

A minimalist **Asteroids-inspired arcade game** built with **Python** and **Pygame**.

This project was created as part of the **Boot.dev learning path** and served as a hands-on way to practice object-oriented programming, game loops, collision systems, sprite groups, and real-time game logic.

## Preview

Pilot your ship through space, shoot incoming asteroids, and survive as long as you can.

## Features

- Smooth player movement and rotation
- Shooting with cooldown control
- Asteroid spawning system
- Bullet-asteroid collision detection
- Asteroid splitting mechanics
- Player collision and game over state
- Clean object management using Pygame sprite groups

## Controls

- **W** — Move forward
- **S** — Move backward
- **A** — Rotate left
- **D** — Rotate right
- **Space** — Shoot

## Tech Stack

- **Python 3**
- **Pygame**

## Project Purpose

This game was built as a **Boot.dev project** as part of the platform’s programming learning path.  
The goal was not just to recreate a classic arcade mechanic, but to strengthen core programming skills through a real, playable project.

## Run Locally

1. Clone the repository
2. Create and activate a virtual environment
3. Install dependencies
4. Run the game

```bash
uv sync
uv run main.py
```

## What I Learned 

- Structuring a game with a real game loop
- Managing entities with inheritance and composition
- Using sprite groups to simplify updates and rendering
- Implementing collision detection with geometric logic
- Building interactive gameplay systems step by step