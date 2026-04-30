# Story Deck Builder Prototype

A story-based deck-builder game prototype built using **Godot Mono** and leveraging the **.NET SDK 8**.

## 🌟 Overview

This project is a foundation for an immersive, narrative-driven deck-building game. It utilizes C# scripting within the Godot environment to manage complex game states, story progression, and combat mechanics.

## 🛠️ Prerequisites

Before running this project, ensure you have the following software installed and configured:

1.  **Godot Engine:** (4.6.x).
2.  **.NET SDK:** Version 8 or newer.

## ▶️ How to Run the Game

There are two recommended ways to launch the game:

### Option 1: Via the Godot Editor (Development Recommended)
1.  Open the Godot Editor.
2.  Import the project
3.  Click the **Play Scene** button (▶️) within the editor.

### Option 2: From the Command Line (Direct Execution)
Navigate to the root directory of the project in your terminal and execute the following command:
```bash
godot-mono .
```

## 🗺️ Current Status & Next Steps

**Status:** Prototype Core Functionality
**Goals:** To establish the core loop of story progression tied to deck-building mechanics.

**Future Roadmap:**
This project is designed for expansion. Planned features include:
*   🚀 **Roguelike Mode:** Implementing procedural generation for maps, enemy encounters, and narrative branches.
*   ⚔️ **PvP Mode:** Developing dedicated multi-player combat and competitive structure.

## 📂 Project Structure Guide

*   **`project.godot`**: The main project configuration file.
*   **`Scenes/`**: Contains major scene files (`.tscn`) that define game levels or states.
*   **`Scripts/`**: Houses the primary C# logic files (`.cs`).
*   **`Resources/`**: Stores game-data assets (e.g., card templates, item definitions) intended to be reusable across scenes.

---
*Feel free to modify this README as the project grows!*
