<template>
  <div class="parent">
    <h2>Parent Component</h2>
    <p class="description">
      The parent owns the state and passes it to the child component
    </p>

    <!-- TODO: Import and use Child component -->
    <!-- TODO: Pass user as prop with :user -->
    <!-- TODO: Listen to @updateUser event and call handleUpdateUser -->
    <Child :user="user" @updateUser="handleUpdateUser" />

    <div class="state-info">
      <h4>Current State:</h4>
      <pre>{{ JSON.stringify(user, null, 2) }}</pre>
    </div>
  </div>
</template>

<script setup lang="ts">
import { reactive } from "vue";
// TODO: Import Child component
import Child from "./child.vue";

// TODO: Define User interface with id: number, name: string, email: string
interface User {
  id: number;
  name: string;
  email: string;
}

// TODO: Create reactive user object with initial data:
// { id: 1, name: 'Alice', email: 'alice@example.com' }
const user = reactive<User>({
  id: 1,
  name: "Alice",
  email: "alice@example.com",
});

// TODO: Create handleUpdateUser function that takes newName: string
// and updates user.name with the new value
const handleUpdateUser = (newName: string) => {
  user.name = newName;
};
</script>

<style scoped>
.parent {
  padding: 2rem;
  border: 2px solid #42b983;
  border-radius: 8px;
  background-color: #f9f9f9;
}

.description {
  color: #666;
  font-style: italic;
  margin-bottom: 1rem;
}

.state-info {
  margin-top: 2rem;
  padding: 1rem;
  background-color: #fff;
  border: 1px solid #ddd;
  border-radius: 4px;
}

.state-info h4 {
  margin-top: 0;
  color: #42b983;
}

.state-info pre {
  margin: 0;
  font-family: monospace;
  font-size: 0.9rem;
  color: #333;
}
</style>
