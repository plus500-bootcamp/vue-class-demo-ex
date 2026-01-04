<!-- Composition API -->

<template>
  <div class="hello">
    <h2>Welcome to Vue 2.7 | COMPOSITION API</h2>
    <p>
      This is a Vue 2.7 template with TypeScript support.
    </p>
    <h3>Project Setup</h3>
    <ul>
      <li><strong>Vue:</strong> {{ vueVersion }}</li>
      <li><strong>TypeScript:</strong> Enabled</li>
      <li><strong>Build Tool:</strong> Webpack</li>
    </ul>
    <div class="counter">
      <button @click="decrement">-</button>
      <span class="count">{{ count }}</span>
      <button @click="increment">+</button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { defineComponent, ref, computed } from "vue";
import Vue from "vue";

const count = ref(0);

const increment = (): void => {count.value++;}

const decrement = (): void => {count.value--;}

const vueVersion = computed((): string => Vue.version);
</script>

<style scoped>
.hello {
  max-width: 600px;
  margin: 0 auto;
}

h2 {
  color: #42b983;
}

ul {
  list-style-type: none;
  padding: 0;
}

li {
  margin: 10px 0;
}

.counter {
  margin-top: 30px;
}

.counter button {
  background-color: #42b983;
  color: white;
  border: none;
  padding: 10px 20px;
  font-size: 18px;
  cursor: pointer;
  border-radius: 4px;
  margin: 0 10px;
}

.counter button:hover {
  background-color: #35a372;
}

.count {
  font-size: 24px;
  font-weight: bold;
  color: #2c3e50;
}
</style>
