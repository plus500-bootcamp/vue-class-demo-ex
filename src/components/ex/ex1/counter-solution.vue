<template>
  <div class="counter">
    <h2>Count: {{ count }}</h2>
    <p>Parity: {{ parity }}</p>
    <div class="buttons">
      <button @click="increment">Increment</button>
      <button @click="decrement">Decrement</button>
      <button @click="reset">Reset</button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from "vue";

// Create count ref with type number
const count = ref<number>(0);

// Create computed property for parity (Even/Odd)
const parity = computed(() => {
  return count.value % 2 === 0 ? "Even" : "Odd";
});

// Create increment function
const increment = () => {
  count.value++;
};

// Create decrement function
const decrement = () => {
  count.value--;
};

// Create reset function
const reset = () => {
  count.value = 0;
};
</script>

<style scoped>
.counter {
  padding: 2rem;
  text-align: center;
}

.counter h2 {
  font-size: 2rem;
  margin-bottom: 1rem;
}

.counter p {
  font-size: 1.5rem;
  color: #42b983;
  margin-bottom: 1.5rem;
}

.buttons {
  display: flex;
  gap: 1rem;
  justify-content: center;
}

.buttons button {
  padding: 0.5rem 1rem;
  font-size: 1rem;
  cursor: pointer;
  background-color: #42b983;
  color: white;
  border: none;
  border-radius: 4px;
  transition: background-color 0.3s;
}

.buttons button:hover {
  background-color: #35a372;
}
</style>
