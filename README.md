# MiniGame

MiniGame is a simple 2D Unity game made with **Unity 2017.2.0f3** and **C#**.  
You control a small ball-shaped player and move around the arena to collect all the floating boxes.  
Each time you pick up a box, your score increases. When you collect them all, a **“You win!”** message appears.

---

## Features

- Built with **Unity 2017.2.0f3**
- Written in **C#**
- Simple pickup & score system
- UI text showing current score
- Win condition with “You win!” message when all pickups are collected

---

## Getting Started

### Prerequisites

- **Unity 2017.2.0f3** (or a newer, compatible version)
- .NET / C# support installed with Unity

### Opening the Project

1. Clone or download this repository.
2. Open Unity Hub.
3. Click **Add**, select the project folder, and open it with **Unity 2017.2.0f3** (or later).
4. Open the main scene (usually found in the `_scenes` folder, e.g. `MiniGame.unity`).

### Building the Game

1. In Unity, go to **File → Build Settings…**
2. Add the main scene to **Scenes In Build**.
3. Choose your target platform (e.g. PC, Mac & Linux Standalone).
4. Click **Build** and select a folder for the executable.

---

## How to Play

- Use the keyboard (for example **W/A/S/D** or the arrow keys, depending on how you map the inputs) to move the player.
- Move into the grey cube pickups to collect them.
- Watch your **Score** increase as you collect each box.
- When all pickups in the level have been collected, a **“You win!”** message appears on the screen.

---

## Project Structure (example)

- `_scenes/` – Contains the main Unity scene (`MiniGame.unity`).
- `Prefabs/` – Player, pickups, and other reusable game objects.
- `Material/` – Materials used for the ground, pickups, walls, etc.
- `Script/` – C# scripts that control player movement, score, and win condition.
- `Builds/` – (Optional) Built game binaries.

---

## Scripts (high-level)

- **Player Movement Script**  
  Handles keyboard input and moves the player object around the arena.

- **Pickup / Score Script**  
  Detects collisions with pickups, deactivates or destroys them, and updates the score UI.

- **Game Manager / Win Condition Script**  
  Tracks how many pickups remain and shows the **“You win!”** message when all have been collected.

---

## Renaming / Packages & Namespaces

In the code you should rename the packages, namespaces, and any company or project identifiers to match **your own project** before reusing this code in another game or publishing it.

Things you may want to change:

- C# **namespace** names (e.g. from a default or tutorial namespace to your own).
- **Company Name** and **Product Name** under  
  `Edit → Project Settings → Player`.
- **Bundle Identifier / Package Name** (for mobile builds).
- Script names or class names if you integrate this into a larger project.

Doing this will help avoid naming conflicts and keep your project clean and identifiable.
