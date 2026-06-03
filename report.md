# Snake Game Project Report

## 1. Project Description
This project is a browser-based Snake Game developed using **Vue.js 3** and **Vite**. The application was designed for a local youth center to be used during ICT training sessions. It provides a simple yet engaging gaming experience where players control a snake to collect food items, earn points, and grow in length, all while avoiding collisions with walls or the snake's own body.

## 2. Features Implemented
The application fulfills all the project requirements through the following features:
- **Responsive Snake Movement**: Players can control the snake's direction using the Arrow keys (Up, Down, Left, Right).
- **Random Food Generation**: Food items appear at random locations on the 20x20 grid, ensuring they never overlap with the snake's body.
- **Real-time Scoring**: A scoring system that awards 10 points for every food item collected.
- **Dynamic Difficulty**: The game speed increases as the player's score rises, providing a progressive challenge.
- **Game Over Detection**: Robust logic to detect collisions with the game board boundaries and self-collisions.
- **User Interface (UI)**:
    - Interactive **Start/Pause** toggle.
    - **Reset** functionality to restart the game at any time.
    - **Visual Overlays** for game states (Paused, Game Over).
    - Modern and clean styling using CSS flexbox and grid concepts.

## 3. Challenges Encountered
During the development process, several technical challenges were addressed:
- **Game Loop Management**: Coordinating the `setInterval` game loop with Vue's reactivity system to ensure smooth movement and proper speed updates without memory leaks.
- **Input Conflict Prevention**: Implementing logic to prevent the snake from reversing its direction instantly (e.g., moving Up then immediately Down), which would cause an unintentional self-collision.
- **Coordinate System**: Mapping a 1D array of cells to a 2D coordinate system (x, y) for collision detection and food placement logic.
- **Component Communication**: Organizing the code into a modular structure where `App.vue` manages the high-level layout while `SnakeGame.vue` encapsulates all game-specific logic and styling.
