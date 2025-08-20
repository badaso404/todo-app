<script setup>
import { ref } from 'vue'

const tasks = ref(['Learn Vue.js', 'Learn Next.js', 'Learn React.js'])
const newTask = ref('')

function addTask() {
  if (newTask.value) {
    tasks.value.unshift(newTask.value)
    newTask.value = ''
  }
}

function removeTask(index) {
  tasks.value.splice(index, 1)
}
</script>

<template>
  <main>
    <div class="container">
      <input type="text" v-model="newTask" @keyup.enter="addTask()" autofocus />
      <TransitionGroup name="list" appear @enter="enter">
        <div
          class="card-list"
          v-for="task in tasks"
          :key="task"
          @click="removeTask(tasks.indexOf(task))"
        >
          {{ task }}
        </div>
      </TransitionGroup>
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

.list-enter-from {
  opacity: 0;
  transform: scale(0.4);
}
.list-enter-to {
  opacity: 1;
  transform: scale(1);
}
.list-enter-active {
  transition: all 0.8s ease;
}

.list-leave-from {
  opacity: 1;
  transform: scale(1);
}
.list-leave-to {
  opacity: 0;
  transform: scale(0);
}
.list-leave-active {
  transition: all 0.8s ease;
}
.list-move {
  transition: all 0.8s ease;
}
</style>
