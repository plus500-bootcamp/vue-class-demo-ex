<template>
  <div class="child">
    <h3>Child Component</h3>
    <!-- TODO: Display user.name and user.email -->
    <div class="user-info">
      <p><strong>Name:</strong> {{ user.name }}</p>
      <p><strong>Email:</strong> {{ user.email }}</p>
    </div>

    <!-- TODO: Add an input field for new name -->
    <!-- TODO: Add a button that emits updateUser event with new name -->
    <div class="update-section">
      <input
        v-model="newName"
        type="text"
        placeholder="Enter new name"
        class="name-input"
      />
      <button @click="handleUpdate" class="update-btn">Update User Name</button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";

// TODO: Define User interface with id: number, name: string, email: string
interface User {
  id: number;
  name: string;
  email: string;
}

// TODO: Define props with defineProps<{ user: User }>()
const props = defineProps<{
  user: User;
}>();

// TODO: Define emits with defineEmits<{ updateUser: [name: string] }>()
const emit = defineEmits<{
  (e: "updateUser", name: string): void;
}>();

// TODO: Create newName ref for input binding
const newName = ref<string>("");

// TODO: Create handleUpdate function that emits updateUser event with newName
const handleUpdate = () => {
  if (newName.value.trim()) {
    emit("updateUser", newName.value);
    newName.value = "";
  }
};
</script>

<style scoped>
.child {
  padding: 2rem;
  border: 2px solid #42b983;
  border-radius: 8px;
  margin: 1rem;
  background-color: #ffffff;
}

.user-info {
  margin: 1rem 0;
  padding: 1rem;
  background-color: #f0f9ff;
  border-radius: 4px;
}

.user-info p {
  margin: 0.5rem 0;
}

.update-section {
  margin-top: 1.5rem;
  display: flex;
  gap: 1rem;
  align-items: center;
}

.name-input {
  flex: 1;
  padding: 0.5rem;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1rem;
}

.update-btn {
  padding: 0.5rem 1rem;
  background-color: #42b983;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 1rem;
}

.update-btn:hover {
  background-color: #35a372;
}
</style>
