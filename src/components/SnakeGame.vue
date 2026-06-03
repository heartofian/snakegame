<script setup>
import { ref, onMounted, onUnmounted } from 'vue';

// Game constants
const GRID_SIZE = 20;
const INITIAL_SPEED = 150;
const SPEED_INCREMENT = 2;
const MIN_SPEED = 60;

// Game state
const snake = ref([{ x: 10, y: 10 }, { x: 10, y: 11 }, { x: 10, y: 12 }]);
const food = ref({ x: 5, y: 5 });
const direction = ref({ x: 0, y: -1 });
const score = ref(0);
const isGameOver = ref(false);
const isPaused = ref(true);
const gameInterval = ref(null);
const speed = ref(INITIAL_SPEED);

// UI state
const boardSize = 400; // 400px / 20px = 20x20 grid

// Movement logic
const moveSnake = () => {
  if (isGameOver.value || isPaused.value) return;

  const head = { 
    x: snake.value[0].x + direction.value.x, 
    y: snake.value[0].y + direction.value.y 
  };

  // Check collision with walls
  if (head.x < 0 || head.x >= GRID_SIZE || head.y < 0 || head.y >= GRID_SIZE) {
    gameOver();
    return;
  }

  // Check collision with self
  if (snake.value.some(segment => segment.x === head.x && segment.y === head.y)) {
    gameOver();
    return;
  }

  snake.value.unshift(head);

  // Check collision with food
  if (head.x === food.value.x && head.y === food.value.y) {
    score.value += 10;
    generateFood();
    increaseSpeed();
  } else {
    snake.value.pop();
  }
};

const generateFood = () => {
  let newFood;
  while (true) {
    newFood = {
      x: Math.floor(Math.random() * GRID_SIZE),
      y: Math.floor(Math.random() * GRID_SIZE)
    };
    // Ensure food doesn't spawn on snake
    if (!snake.value.some(segment => segment.x === newFood.x && segment.y === newFood.y)) {
      break;
    }
  }
  food.value = newFood;
};

const increaseSpeed = () => {
  if (speed.value > MIN_SPEED) {
    speed.value -= SPEED_INCREMENT;
    clearInterval(gameInterval.value);
    gameInterval.value = setInterval(moveSnake, speed.value);
  }
};

const handleKeydown = (e) => {
  if (isGameOver.value) return;

  switch (e.key) {
    case 'ArrowUp':
      if (direction.value.y !== 1) direction.value = { x: 0, y: -1 };
      break;
    case 'ArrowDown':
      if (direction.value.y !== -1) direction.value = { x: 0, y: 1 };
      break;
    case 'ArrowLeft':
      if (direction.value.x !== 1) direction.value = { x: -1, y: 0 };
      break;
    case 'ArrowRight':
      if (direction.value.x !== -1) direction.value = { x: 1, y: 0 };
      break;
    case ' ':
      togglePause();
      break;
  }
};

const togglePause = () => {
  if (isGameOver.value) return;
  isPaused.value = !isPaused.value;
  if (!isPaused.value) {
    startGameLoop();
  } else {
    clearInterval(gameInterval.value);
  }
};

const startGameLoop = () => {
  clearInterval(gameInterval.value);
  gameInterval.value = setInterval(moveSnake, speed.value);
};

const gameOver = () => {
  isGameOver.value = true;
  clearInterval(gameInterval.value);
};

const resetGame = () => {
  snake.value = [{ x: 10, y: 10 }, { x: 10, y: 11 }, { x: 10, y: 12 }];
  direction.value = { x: 0, y: -1 };
  score.value = 0;
  isGameOver.value = false;
  isPaused.value = true;
  speed.value = INITIAL_SPEED;
  generateFood();
};

onMounted(() => {
  window.addEventListener('keydown', handleKeydown);
  generateFood();
});

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown);
  clearInterval(gameInterval.value);
});

// Styles
const getCellStyle = (x, y) => {
  const isSnakeHead = snake.value[0].x === x && snake.value[0].y === y;
  const isSnakeBody = snake.value.some((s, index) => index !== 0 && s.x === x && s.y === y);
  const isFood = food.value.x === x && food.value.y === y;

  return {
    width: `${boardSize / GRID_SIZE}px`,
    height: `${boardSize / GRID_SIZE}px`,
    backgroundColor: isSnakeHead ? '#4CAF50' : isSnakeBody ? '#81C784' : isFood ? '#FF5252' : '#f0f0f0',
    border: '1px solid #ddd',
    boxSizing: 'border-box'
  };
};
</script>

<template>
  <div class="game-container">
    <h1>Snake Game</h1>
    <div class="score-board">
      <span>Score: {{ score }}</span>
      <span v-if="isGameOver" class="game-over-text">GAME OVER!</span>
    </div>

    <div class="game-board" :style="{ width: boardSize + 'px', height: boardSize + 'px' }">
      <div v-for="y in GRID_SIZE" :key="'row-' + y" class="row">
        <div 
          v-for="x in GRID_SIZE" 
          :key="'cell-' + x + '-' + y" 
          class="cell"
          :style="getCellStyle(x-1, y-1)"
        ></div>
      </div>

      <div v-if="isPaused && !isGameOver" class="overlay">
        <button @click="togglePause">Start / Resume</button>
        <p>Use Arrow Keys to Move</p>
      </div>

      <div v-if="isGameOver" class="overlay">
        <h2>Game Over!</h2>
        <p>Final Score: {{ score }}</p>
        <button @click="resetGame">Try Again</button>
      </div>
    </div>

    <div class="controls">
      <button @click="resetGame">Reset Game</button>
      <button @click="togglePause">{{ isPaused ? 'Resume' : 'Pause' }}</button>
    </div>
  </div>
</template>

<style scoped>
.game-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  color: #333;
  padding: 20px;
}

h1 {
  margin-bottom: 10px;
  color: #2c3e50;
}

.score-board {
  font-size: 24px;
  font-weight: bold;
  margin-bottom: 15px;
  display: flex;
  gap: 20px;
  align-items: center;
}

.game-over-text {
  color: #FF5252;
  animation: blink 1s infinite;
}

@keyframes blink {
  0% { opacity: 1; }
  50% { opacity: 0; }
  100% { opacity: 1; }
}

.game-board {
  position: relative;
  border: 4px solid #2c3e50;
  background-color: #fff;
  display: flex;
  flex-direction: column;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}

.row {
  display: flex;
}

.overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.6);
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  color: white;
  z-index: 10;
}

.overlay h2 {
  font-size: 32px;
  margin-bottom: 20px;
}

.overlay button {
  padding: 12px 24px;
  font-size: 18px;
  cursor: pointer;
  background-color: #4CAF50;
  color: white;
  border: none;
  border-radius: 4px;
  transition: background 0.3s;
}

.overlay button:hover {
  background-color: #45a049;
}

.controls {
  margin-top: 20px;
  display: flex;
  gap: 10px;
}

.controls button {
  padding: 10px 20px;
  cursor: pointer;
  border: none;
  border-radius: 4px;
  background-color: #2c3e50;
  color: white;
  font-weight: bold;
}

.controls button:hover {
  background-color: #34495e;
}
</style>
