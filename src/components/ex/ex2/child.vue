<template>
  <div class="child">
    <!-- TODO: Display user.name and user.email -->
    <!-- TODO: Add an input field for new name -->
    <!-- TODO: Add a button that emits updateUser event with new name -->
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";

// TODO: Define User interface with id: number, name: string, email: string

// TODO: Define props with defineProps<{ user: User }>()

// TODO: Define emits with defineEmits<{ (e: "updateUser", name: string): void }>()

// TODO: Create newName ref for input binding

// TODO: Create handleUpdate function that emits updateUser event with newName
</script>

<style scoped>
.child {
  padding: 2rem;
  border: 2px solid #42b983;
  border-radius: 8px;
  margin: 1rem;
}
</style>
