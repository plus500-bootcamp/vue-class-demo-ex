<template>
  <div class="parent">
    <h2>Parent Component</h2>
    <!-- TODO: Import and use Child component -->
    <!-- TODO: Pass user as prop with :user -->
    <!-- TODO: Listen to @updateUser event and call handleUpdateUser -->
  </div>
</template>

<script setup lang="ts">
import { reactive } from "vue";
// TODO: Import Child component

// TODO: Define User interface with id: number, name: string, email: string

// TODO: Create reactive user object with initial data:
// { id: 1, name: 'Alice', email: 'alice@example.com' }

// TODO: Create handleUpdateUser function that takes newName: string
// and updates user.name with the new value
</script>

<style scoped>
.parent {
  padding: 2rem;
  border: 2px solid #42b983;
  border-radius: 8px;
  background-color: #f9f9f9;
}
</style>
