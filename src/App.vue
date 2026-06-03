<script setup>
import SnakeGame from './components/SnakeGame.vue'
</script>

<template>
  <main>
    <SnakeGame />
  </main>
</template>

<style>
body {
  margin: 0;
  display: flex;
  place-items: center;
  min-width: 320px;
  min-height: 100vh;
  background-color: #f6f6f6;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

#app {
  width: 100%;
  margin: 0 auto;
  text-align: center;
}
</style>
