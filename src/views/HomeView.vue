<script setup>
import { ref } from 'vue'
</script>

<template>
  <main>
    <div class="container">
      <input type="text" autofocus />
      <div class="card-list">Text 1</div>
      <div class="card-list">Text 2</div>
      <div class="card-list">Text 3</div>
    </div>
  </main>
</template>

<style scoped>
.container {
  max-width: 300px;
  margin: 0 auto;
}

.container input {
  width: 100%;
  border-radius: 5px;
  border: 1px solid #ccc;
  padding: 10px;
  margin-top: 30px;
  margin-bottom: 10px;
  box-shadow: 1px 1px 10px rgb(0, 0, 0, 0.1);
}
.card-list {
  width: 300px;
  padding: 5px 10px;
  border-radius: 5px;
  margin-top: 5px;
  box-shadow: 1px 1px 10px rgb(0, 0, 0, 0.1);
  text-align: center;
  cursor: pointer;
}
</style>
