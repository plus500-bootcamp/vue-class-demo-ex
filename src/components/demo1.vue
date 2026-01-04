<script setup lang="ts">
// TypeScript logic using Composition API
import { ref, computed } from "vue";

interface User {
  id: number;
  name: string;
}

const user = ref<User>({
  id: 1,
  name: "Jane Developer",
});

const greeting = computed(() => `Hello, ${user.value.name}!`);
</script>

<template>
  <div class="user-card">
    <h2>{{ greeting }}</h2>
    <p>User ID: {{ user.id }}</p>
  </div>
</template>

<style scoped>
.user-card {
  padding: 1rem;
  border-radius: 8px;
  background: #f5f5f5;
}
</style>
