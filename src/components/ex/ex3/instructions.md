# Lab 3: Refactor Options API to Composition API

## Your Challenge

You have a legacy component written with the Options API (`legacy.vue`). Your task is to refactor it to use modern Vue 3 Composition API with TypeScript.

### Task 1: Create TypeScript Interfaces
Define a `User` interface with appropriate properties based on the component usage.
- The user has at least a `name` property
- Consider what other properties might come from the API

### Task 2: Refactor to Composition API
Rewrite using `<script setup lang="ts">`. 
- Group user-fetching logic together
- Group counter logic together
- This improves code organization and readability

### Task 3: Use Proper Lifecycle Hooks
- Replace `mounted()` with `onMounted()`
- Replace `beforeUnmount()` with `onUnmounted()`

### Task 4: Add Type Safety
Ensure all refs have proper generic types:
- `ref<User | null>` for user data
- `ref<boolean>` for loading state
- `ref<number>` for counter
- `ref<ReturnType<typeof setInterval>` for intervalId

### Task 5: Build the Template
Display:
- Loading state
- User name
- Count
- Double Count

The template syntax remains the same.

## Key Learning
Notice how much cleaner it is to see all user-related logic in one place, and all counter-related logic in another, rather than scattered across data/methods/computed/lifecycle.

## Hints
- Import from `vue`: `ref`, `computed`, `onMounted`, `onUnmounted`
- Use `async`/`await` in composition functions
- Remember to clean up intervals in `onUnmounted()`
- The API endpoint is: `https://jsonplaceholder.typicode.com/users/1`

