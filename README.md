# JavaScript Turn-Based Game 🎮  
> A simple turn‐based combat game built with vanilla JavaScript, HTML & CSS — designed to demonstrate stateful logic, modular architecture and client-side interaction.

## Table of Contents  
- [Demo](#demo)  
- [Features](#features)  
- [Getting Started](#getting-started)  
- [How It Works](#how-it-works)  
- [Architecture & Code Structure](#architecture-code-structure)  
- [Technologies](#technologies)  
- [Future Enhancements](#future-enhancements)  
- [License](#license)  

---

## Demo  
Open `index.html` (in the root of the repo) in your browser, or host it via a local dev server to play the game.  
_(Optional: include a live demo link if hosted)_

---

## Features  
- Two players or player vs AI turn‐based combat system.  
- Modular JavaScript logic handling turns, events, damage calculation, and game over state.  
- Custom UI built with CSS and dynamic updates driven via JS.  
- State tracking, event logging and scoreboard.  
- Fully client-side: no back-end required.

---

## Getting Started  
### Prerequisites  
- Modern web browser: Chrome, Firefox, Edge, Safari.  
- (Optional) Local dev server (e.g., `live-server`, VSCode Live Server, etc.)

### Installation  
1. Clone the repository:  
   ```bash
   git clone https://github.com/RobotSpaceKitty/javascript-turn-based-game.git  
cd javascript-turn-based-game  
live-server .  

How It Works:
The Game module handles the main game loop: turn management, win/loss detection.
Player and Enemy classes define health, attack logic and abilities.
UI event handlers capture user input (attack, heal, etc.) and update the DOM accordingly.
A log of events is maintained and displayed to the user.
CSS handles layout, responsive design and visual feedback (health bars, animations).
Code is written in modular format to allow extension (new abilities, multiple players, etc.).

/assets/
  ├── css/
  ├── js/
index.html

index.html – Entry point and UI markup.
assets/css – Styles, reset, classes for UI, responsive layout.
assets/js – Core modules: game.js, player.js, enemy.js, ui.js, etc.

Key design patterns:
Modular ES6 classes/functions.
Clear separation of concerns: game logic, UI logic, state management.
Easy to extend for new features or complexities.

Technologies:
Vanilla JavaScript (ES6+)
HTML5 & CSS3
Responsive layout for desktop/mobile
No frameworks or libraries (keeping it lightweight)
Optional: can be served via any static web server

Future Enhancements:
Multiplayer support (WebSocket or local two-player)
Additional abilities, items and player classes
AI improvements (adaptive behavior)
Scoreboard and persistent state
Animation/graphics enhancements (Canvas or WebGL)
Localization and accessibility improvements
