# Pong

A lightweight **C++ arcade game recreation** built using **SFML** and structured as a practical demonstration of the **SFMLEngine** framework.

The project recreates classic Pong gameplay while focusing on real-time input handling, collision detection, ball physics, scoring systems, and modular object-oriented game architecture.

---

## 🎥 Preview

<table>
  <tr>
    <td align="center"><strong>VS Mode</strong></td>
    <td align="center"><strong>Practice Mode</strong></td>
  </tr>
  <tr>
    <td align="center">
      <img src="https://github.com/MoAgilah/Pong/blob/master/Game/Preview/GIFs/VsMode.gif?raw=true" width="360">
    </td>
    <td align="center">
      <img src="https://github.com/MoAgilah/Pong/blob/master/Game/Preview/GIFs/PracticeMode.gif?raw=true" width="360">
    </td>
  </tr>
</table>

---

## 🧠 Overview

Pong demonstrates how a simple arcade game can be built on top of a reusable C++ game engine architecture.

The project validates key engine systems such as windowing, rendering, keyboard input, timing, game state flow, collision handling, and object updates within a small and contained codebase.

---

## ⚙️ Key Features

- Paddle movement and keyboard controls
- Ball physics and collision detection
- Real-time score tracking
- Adjustable gameplay mechanics
- Player vs Player, Player vs AI, AI vs AI, and Practice modes
- Practice mode with wall-based rally tracking
- Modular object-oriented game architecture
- SFML rendering integration through SFMLEngine
- Menu, loading, gameplay, and pause state flow

---

## 🤖 AI & Gameplay Modes

The game includes multiple gameplay modes to test both player interaction and automated behaviour:

- **Player vs Player**
- **Player vs AI**
- **AI vs AI**
- **Player vs Wall** / Practice Mode

AI behaviour can adjust shot selection and gameplay responses based on match flow, allowing the project to demonstrate simple decision-making systems alongside classic Pong mechanics.

---

## 🧱 Architecture

The project is structured using modular C++ classes to separate gameplay logic, input handling, rendering, collision detection, and scoring systems.

Pong is built on top of the `SFMLEngine` framework, using its engine interface layer for rendering, input, and windowing rather than directly coupling gameplay code to SFML.

```text
Pong/
├── Game/
│   ├── Code/        → Game-specific source code
│   ├── Resources/   → Game-specific assets
│   └── Preview/     → Screenshots and GIFs
├── SFMLEngine/       → Engine submodule
└── README.md
```

---

## 🛠 Technologies

- C++
- SFML
- Visual Studio
- SFMLEngine
- Object-oriented programming
- Real-time gameplay systems
- Collision detection

---

## 🚀 Build & Run

### Clone with Submodules

```bash
git clone https://github.com/MoAgilah/Pong.git
cd Pong
git submodule update --init --recursive
```

### Build

1. Open the Visual Studio solution.
2. Select **Debug** or **Release**.
3. Build and run the project.

A standalone executable is also available in the repository download section.

---

## 🏓 Screenshots

<table>
  <tr>
    <td align="center">
      <strong>Title Screen</strong><br>
      <img src="https://raw.githubusercontent.com/MoAgilah/Pong/master/Game/Preview/Screenshots/Title.jpeg" width="250">
    </td>
    <td align="center">
      <strong>Loading Screen</strong><br>
      <img src="https://raw.githubusercontent.com/MoAgilah/Pong/master/Game/Preview/Screenshots/Loading.jpeg" width="250">
    </td>
    <td align="center">
      <strong>Mode Selection</strong><br>
      <img src="https://raw.githubusercontent.com/MoAgilah/Pong/master/Game/Preview/Screenshots/ModeSelect.jpeg" width="250">
    </td>
  </tr>
  <tr>
    <td align="center">
      <strong>Difficulty Selection</strong><br>
      <img src="https://raw.githubusercontent.com/MoAgilah/Pong/master/Game/Preview/Screenshots/DiffSelect.jpeg" width="250">
    </td>
    <td align="center">
      <strong>Side Selection</strong><br>
      <img src="https://raw.githubusercontent.com/MoAgilah/Pong/master/Game/Preview/Screenshots/SideSelect.jpeg" width="250">
    </td>
    <td align="center">
      <strong>Practice Mode</strong><br>
      <img src="https://raw.githubusercontent.com/MoAgilah/Pong/master/Game/Preview/Screenshots/PracticeMode.jpeg" width="250">
    </td>
  </tr>
</table>

---

## 🔭 Future Work

- Sound effects and music
- Improved AI opponent behaviour
- Multiplayer support
- Improved physics tuning
- Particle and visual effects
- Additional backend experiments through SFMLEngine

---
