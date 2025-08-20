<script setup>
import { RouterView, RouterLink } from 'vue-router'
</script>

<template>
  <main>
    <div class="container">
      <RouterLink to="/">Home</RouterLink>
      |
      <RouterLink to="/about">About</RouterLink>
    </div>
    <Transition name="router">
      <RouterView />
    </Transition>
  </main>
</template>

<style scoped>
.container {
  max-width: 300px;
  margin: 0 auto;
}
.router-enter-from {
  opacity: 0;
  transform: translateX(-50px);
}
.router-enter-to {
  opacity: 1;
  transform: translateX('');
}
.router-enter-active {
  transition: all 1s ease;
}
</style>
