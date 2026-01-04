<template>
  <div class="user-counter">
    <div v-if="loading">Loading user data...</div>
    <div v-else>
      <h2>Welcome, {{ userName }}!</h2>
      <p>Count: {{ count }}</p>
      <p>Double Count: {{ doubleCount }}</p>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from "vue";

// ============================================
// STEP 1: Define TypeScript Interface
// ============================================
// Create an interface that matches the API response structure
// This provides type safety throughout the component
interface User {
  id: number;
  name: string;
  username: string;
  email: string;
  // Add other properties as needed from the API
}

// ============================================
// STEP 2: User-Fetching Logic (Grouped Together)
// ============================================
// All user-related state and logic in one place
// This is much cleaner than having them scattered across data/methods/computed

// User state with proper typing: can be a User object or null
const user = ref<User | null>(null);
// Loading state to track API call status
const loading = ref<boolean>(false);

// Computed property for displaying the user's name
// Using optional chaining (?.) for safe access
const userName = computed(() => user.value?.name || "Guest");

// Async function to fetch user data from API
async function fetchUser(): Promise<void> {
  loading.value = true;
  try {
    const res = await fetch("https://jsonplaceholder.typicode.com/users/1");
    user.value = await res.json();
  } catch (error) {
    console.error("Failed to fetch user:", error);
  } finally {
    loading.value = false;
  }
}

// ============================================
// STEP 3: Counter Logic (Grouped Together)
// ============================================
// All counter-related state and logic in one place
// Notice how this is completely separate from user logic

// Counter state with proper typing
const count = ref<number>(0);
// Store the interval ID so we can clear it later
// Using ReturnType<typeof setInterval> to handle both browser and Node.js environments
const intervalId = ref<ReturnType<typeof setInterval> | null>(null);

// Computed property for double the count
const doubleCount = computed(() => count.value * 2);

// Function to increment the counter
function increment(): void {
  count.value++;
}

// Function to start the auto-incrementing counter
function startCounter(): void {
  intervalId.value = setInterval(() => {
    increment();
  }, 1000);
}

// ============================================
// STEP 4: Lifecycle Hooks (Modern Composition API)
// ============================================
// Replace mounted() with onMounted()
// This runs after the component is mounted to the DOM
onMounted(() => {
  fetchUser(); // Fetch user data when component loads
  startCounter(); // Start the auto-incrementing counter
});

// Replace beforeUnmount() with onUnmounted()
// This runs before the component is unmounted
// IMPORTANT: Clean up the interval to prevent memory leaks!
onUnmounted(() => {
  if (intervalId.value) {
    clearInterval(intervalId.value);
  }
});
</script>

<style scoped>
.user-counter {
  padding: 2rem;
  text-align: center;
}
</style>
