# Story Deck Builder Prototype

A story-based deck-builder game prototype built using **Godot Mono** and leveraging the **.NET SDK 8**.

## 🌟 Overview

This project is a foundation for an immersive, narrative-driven deck-building game. It utilizes C# scripting within the Godot environment to manage complex game states, story progression, and combat mechanics.

## 🕹️ Controls & Gameplay Flow

The game has distinct control schemes depending on the current state:

### 🗺️ Overworld Exploration (World State)
*   **Movement:** Use **WASD** keys to move the character.
*   **Interaction:** Press the **Spacebar** to interact with objects (e.g., talking to an NPC, triggering an event).
*   **Entering Buildings:** Simply walk into a doorway/door object to transition to the interior scene.

### ⚔️ Battle Sequence (Combat State)
*   **Card Selection:** **Hover** over a card in your hand (bottom display) to highlight it, then **click** to select a card for play.
*   **Enemy Targeting:** Select an enemy card from the top display to target the card you played.
*   **Game End Conditions:**
    *   **Defeat:** If *all* of your character's health bars reach zero, you will be sent back to the Main Menu.
    *   **Victory:** If you successfully defeat all enemies, you will be returned to the main World Map.

## 🛠️ Prerequisites

Before running this project, ensure you have the following software installed and configured:

1.  **Godot Engine:** (4.6.x) \[.Net/Mono Version\].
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

