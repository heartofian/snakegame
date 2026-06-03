# Project Report: Snake Game

## 1. Project Description
This project is a browser-based Snake Game developed using **Vue.js 3** and **Vite**. It was designed for the local youth center's ICT training sessions to provide a fun and educational example of modern web development. The game features a classic grid-based movement system where the player controls a snake to collect food, grow in size, and avoid obstacles.

## 2. Features Implemented
- **Snake Movement**: Responsive controls using arrow keys for directional movement.
- **Food Generation**: Random food spawning that avoids the snake's body.
- **Scoring System**: Points are awarded for each piece of food collected, with the current score displayed in real-time.
- **Dynamic Difficulty**: The game speed gradually increases as the player scores more points.
- **Game Over Logic**: Detection for collisions with the game board boundaries and the snake's own body.
- **User Interface**: A clean, modern UI with a play/pause toggle, reset functionality, and an interactive overlay for game states.
- **Mobile Friendly**: Designed to fit standard screen sizes with a responsive board.

## 3. Challenges Encountered
- **Game Loop Synchronization**: Ensuring the movement interval correctly cleared and restarted when changing speeds or pausing.
- **Collision Detection**: Implementing precise logic to check for self-collision and boundary hits in a reactive Vue environment.
- **State Management**: Managing the reactive snake array and food position efficiently within the `SnakeGame.vue` component.
- **Input Handling**: Preventing the snake from reversing direction (e.g., going directly from 'Up' to 'Down'), which would cause an immediate self-collision.
