# UniLife Visual Novel – Wiki

Welcome to the UniLife project documentation.

This wiki describes the main systems implemented in the Unity project.

---

## 📦 Systems Overview

- Dialogue System
- Choices & Branching System
- Save / Load System
- Main Menu System
- Backlog System
- Background System
- Character & Portrait System
- UI System

---

## 🎮 How the game works

The game is a visual novel where:

- Dialogue is controlled by `DialogueManager.cs`
- Player choices are handled by `Choices.cs` and `ChoiceUIManager.cs`
- Progress is saved via `SaveSystem.cs`
- UI is controlled by `DialogueUIController.cs` and menu managers

---

## 📁 Core Architecture

- `/Scripts/Dialogue/`
- `/Scripts/Save/`
- `/Scripts/Main Menu/`
- `/Scripts/character/`
- `/Scripts/Background/`